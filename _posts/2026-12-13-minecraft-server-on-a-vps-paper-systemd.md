---
layout: post
title: "Minecraft server on a VPS: Paper, Java 25, systemd, RCON and safe backups"
description: "Run a Paper Minecraft server on Ubuntu 24.04 or Debian 12: RAM sizing, the right Java, API download, systemd unit, clean shutdowns and backups."
date: 2026-12-13 16:45:01 +0000
tags: ["minecraft", "linux", "gamedev", "selfhosted"]
canonical_url: "https://dev.to/phantomvps/minecraft-server-on-a-vps-paper-java-25-systemd-rcon-and-safe-backups-3e7e"
---
A Minecraft server is a long-running Java process that cares about three things: single-thread CPU speed, enough RAM, and not being killed in the middle of a world save. This guide sets up [Paper](https://papermc.io) (a fast, plugin-compatible server) the way you would run any production service: its own user, systemd, a clean stop through RCON, and backups that do not corrupt chunks.

## 1. Size the server

Minecraft's main game loop runs mostly on one thread, so per-core speed matters more than core count. Rough starting points for Paper:

| Use | Java heap (`-Xmx`) | VPS RAM |
|---|---|---|
| A few friends, vanilla-like | 2-3 GB | 4 GB |
| 10-20 players, some plugins | 4-6 GB | 8 GB |
| Larger community, many plugins | 8-12 GB | 16 GB |

Leave at least 1-1.5 GB outside the heap for the JVM itself, the OS and backups. More heap is not always better: oversized heaps lead to longer garbage-collection pauses. View distance and simulation distance in `server.properties` affect load far more than most plugins.

## 2. Install the right Java

Each Paper version declares its minimum Java version in the PaperMC API. At the time of writing, current releases (26.x) need **Java 25**; 1.21.x needed Java 21. Check for the version you plan to run:

```bash
sudo apt update && sudo apt install -y curl jq
curl -s -H "User-Agent: my-mc-setup/1.0 (you@example.com)" \
  https://fill.papermc.io/v3/projects/paper/versions/26.3 | jq '.version.java.version'
```

The Eclipse Temurin repository has current JDKs for both Ubuntu 24.04 and Debian 12 (Debian 12's own repository stops at Java 17). Following the Adoptium installation docs:

```bash
sudo apt install -y wget apt-transport-https gpg
wget -qO - https://packages.adoptium.net/artifactory/api/gpg/key/public \
  | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/adoptium.gpg >/dev/null
echo "deb https://packages.adoptium.net/artifactory/deb $(awk -F= '/^VERSION_CODENAME/{print$2}' /etc/os-release) main" \
  | sudo tee /etc/apt/sources.list.d/adoptium.list
sudo apt update
sudo apt install -y temurin-25-jre
java -version
```

On Ubuntu you can check `apt-cache policy openjdk-25-jre-headless` first; if your release offers it, the distribution package is fine too.

## 3. A dedicated user and directory

Never run the server as root. A plugin bug should not own your VPS.

```bash
sudo useradd --system --create-home --home-dir /opt/minecraft --shell /usr/sbin/nologin minecraft
sudo -u minecraft mkdir -p /opt/minecraft/server
```

## 4. Download Paper from the API

PaperMC's download service (API v3) lists builds newest first, each with a channel and a SHA-256 checksum. The service asks for a descriptive User-Agent, not a bare `curl` default. This fetches the newest **stable** build of a version you choose and verifies it:

```bash
cd /opt/minecraft/server
UA="my-mc-setup/1.0 (you@example.com)"
VERSION="26.3"    # pick from: curl -s -H "User-Agent: $UA" https://fill.papermc.io/v3/projects/paper | jq '.versions'

BUILD_JSON=$(curl -s -H "User-Agent: $UA" \
  "https://fill.papermc.io/v3/projects/paper/versions/$VERSION/builds" \
  | jq 'first(.[] | select(.channel == "STABLE"))')
URL=$(echo "$BUILD_JSON" | jq -r '.downloads."server:default".url')
SHA=$(echo "$BUILD_JSON" | jq -r '.downloads."server:default".checksums.sha256')

sudo -u minecraft curl -fsSL -H "User-Agent: $UA" -o paper.jar "$URL"
echo "$SHA  paper.jar" | sha256sum -c -
```

Run it once to generate files, then accept the EULA (read it at the link in `eula.txt` first):

```bash
sudo -u minecraft java -Xmx2G -jar paper.jar --nogui   # stops after creating eula.txt
sudo -u minecraft sed -i 's/^eula=false/eula=true/' eula.txt
```

## 5. JVM flags

The widely used "Aikar's flags" (G1GC tuned for Minecraft) are now published per version in the same API response, so you do not need to copy them from an old forum post:

```bash
curl -s -H "User-Agent: $UA" \
  "https://fill.papermc.io/v3/projects/paper/versions/$VERSION" \
  | jq -r '.version.java.flags.recommended | join(" ")'
```

Use those flags plus equal `-Xms` and `-Xmx`, as in the unit below.

## 6. Turn on RCON for clean control

Edit `/opt/minecraft/server/server.properties`:

```properties
enable-rcon=true
rcon.port=25575
rcon.password=CHANGE_ME_LONG_RANDOM
white-list=true
enforce-whitelist=true
online-mode=true
```

- `online-mode=true` makes the server verify accounts with Mojang's session servers. Turning it off lets anyone join with any name.
- With the whitelist on, add players from RCON or the console: `whitelist add PlayerName`.
- RCON is unencrypted; keep port 25575 closed in the firewall and use it only locally.

Install an RCON client. `mcrcon` is a small C program; build it from its GitHub repository (`Tiiffi/mcrcon`) or use any RCON client you trust:

```bash
sudo apt install -y build-essential git
git clone https://github.com/Tiiffi/mcrcon.git /tmp/mcrcon
make -C /tmp/mcrcon && sudo install -m 755 /tmp/mcrcon/mcrcon /usr/local/bin/
```

Store the password in a root-only file instead of repeating it on command lines:

```bash
sudo install -m 600 /dev/null /etc/minecraft-rcon.env
echo 'MCRCON_PASS=CHANGE_ME_LONG_RANDOM' | sudo tee /etc/minecraft-rcon.env >/dev/null
```

`mcrcon` reads `MCRCON_HOST`, `MCRCON_PORT` and `MCRCON_PASS` from the environment.

## 7. systemd unit

`/etc/systemd/system/minecraft.service`:

```ini
[Unit]
Description=Minecraft (Paper)
After=network-online.target
Wants=network-online.target

[Service]
User=minecraft
WorkingDirectory=/opt/minecraft/server
EnvironmentFile=/etc/minecraft-rcon.env
ExecStart=/usr/bin/java -Xms4G -Xmx4G <RECOMMENDED_FLAGS> -jar paper.jar --nogui
ExecStop=/usr/local/bin/mcrcon -H 127.0.0.1 -P 25575 stop
TimeoutStopSec=120
Restart=on-failure
RestartSec=15
SuccessExitStatus=0 1 143
NoNewPrivileges=true
ProtectSystem=full
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

Replace `<RECOMMENDED_FLAGS>` with the output from step 5. The `stop` command saves all worlds before exiting; `TimeoutStopSec` gives it time on large worlds. Then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now minecraft
journalctl -u minecraft -f
```

Talk to the server any time:

```bash
sudo bash -c 'set -a; . /etc/minecraft-rcon.env; mcrcon -H 127.0.0.1 -P 25575 "list"'
```

## 8. Firewall

```bash
sudo ufw allow 25565/tcp
sudo ufw status
```

Do not open 25575 (RCON). If you add Bedrock support via a plugin, open its UDP port separately.

## 9. Backups that do not corrupt the world

Copying region files while the server writes them can capture half-written chunks. Pause saving, flush, copy, resume:

```bash
#!/bin/bash
# /usr/local/sbin/mc-backup.sh
set -euo pipefail
source /etc/minecraft-rcon.env
export MCRCON_PASS
R="/usr/local/bin/mcrcon -H 127.0.0.1 -P 25575"

$R "save-off" "save-all flush"
sleep 5
trap '$R "save-on"' EXIT

STAMP=$(date +%F-%H%M)
tar -C /opt/minecraft/server -czf /var/backups/mc-$STAMP.tar.gz \
  world world_nether world_the_end server.properties plugins
find /var/backups -name 'mc-*.tar.gz' -mtime +7 -delete
```

```bash
sudo chmod 700 /usr/local/sbin/mc-backup.sh
echo '30 4 * * * root /usr/local/sbin/mc-backup.sh' | sudo tee /etc/cron.d/mc-backup
```

The `trap` turns saving back on even if `tar` fails (adjust the folder list to what exists on your server, or `tar` will stop with an error). Local archives protect against griefing and bad plugins, not against losing the server: copy them off the VPS too, for example with restic to object storage. Test a restore on a copy before you need it.

## 10. Keep it updated

Paper ships frequent builds with fixes. To update within the same Minecraft version: back up, rerun step 4, `systemctl restart minecraft`. A jump to a new Minecraft version is bigger: check that your plugins support it and that the Java version still matches.

## Where to run it

I work with PhantomVPS; our [use cases page](https://phantomvps.com/game-server-vps?ref=github-pages) lists game servers among the things you can run, and there is a shorter [guide to choosing a VPS for a Minecraft server](https://phantomvps.com/blog/vps-for-minecraft-server?ref=github-pages). Pick a location close to most of your players, since latency is what they will feel first.
