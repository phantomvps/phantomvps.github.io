---
layout: post
title: "Nextcloud on a VPS with Docker Compose and Caddy (HTTPS, Redis, cron, backups)"
description: "A clean Nextcloud install on Ubuntu 24.04 / Debian 12: Docker Compose, MariaDB, Redis, Caddy for HTTPS, background jobs, occ, and backups."
date: 2026-12-10 00:45:05 +0000
tags: ["selfhosted", "docker", "linux", "tutorial"]
canonical_url: "https://dev.to/phantomvps/nextcloud-on-a-vps-with-docker-compose-and-caddy-https-redis-cron-backups-1koj"
---
Nextcloud gives you file sync, calendars, contacts and a lot of optional apps on a server you control. The official Docker image keeps the install tidy and upgrades predictable. This guide builds a setup that holds up in daily use: Nextcloud + MariaDB + Redis in Docker Compose, Caddy in front for automatic HTTPS, proper background jobs, and a backup routine.

## Sizing

- **1 to 3 users, files and calendar:** 2 vCPU, 2 to 4 GB RAM.
- **A family or small team with office apps or previews of large photos:** 4 vCPU, 8 GB RAM.
- **Disk:** the data size plus room to grow. NVMe makes the web interface noticeably faster, because Nextcloud does a lot of small database and file reads.

## 1. Prepare the server

Start from an updated, firewalled server with SSH keys (the open-source [vps-first-steps](https://github.com/phantomvps/vps-first-steps) script does this in one pass). Open only SSH and web:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Point an A record (and AAAA if you use IPv6) for `cloud.example.com` at the server.

Install Docker Engine from Docker's own repository (the same commands work on Ubuntu and Debian):

```bash
sudo apt update && sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
. /etc/os-release
sudo curl -fsSL "https://download.docker.com/linux/$ID/gpg" -o /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/$ID $VERSION_CODENAME stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Important: ports that Docker publishes bypass ufw rules. That is why every port below is bound to `127.0.0.1` only.

## 2. The Compose file

```bash
sudo mkdir -p /opt/nextcloud && cd /opt/nextcloud
sudo sh -c 'umask 077; printf "MYSQL_ROOT_PASSWORD=%s\nMYSQL_PASSWORD=%s\n" "$(openssl rand -hex 24)" "$(openssl rand -hex 24)" > .env'
```

`/opt/nextcloud/compose.yaml`:

```yaml
services:
  db:
    image: mariadb:lts
    restart: always
    command: --transaction-isolation=READ-COMMITTED
    volumes:
      - db:/var/lib/mysql
    environment:
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
      - MYSQL_DATABASE=nextcloud
      - MYSQL_USER=nextcloud

  redis:
    image: redis:alpine
    restart: always

  app:
    image: nextcloud:stable
    restart: always
    ports:
      - "127.0.0.1:8080:80"
    depends_on:
      - db
      - redis
    volumes:
      - nextcloud:/var/www/html
    environment:
      - MYSQL_HOST=db
      - MYSQL_DATABASE=nextcloud
      - MYSQL_USER=nextcloud
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
      - REDIS_HOST=redis
      - NEXTCLOUD_TRUSTED_DOMAINS=cloud.example.com
      - OVERWRITEPROTOCOL=https
      - OVERWRITECLIURL=https://cloud.example.com
      - APACHE_DISABLE_REWRITE_IP=1
      - TRUSTED_PROXIES=172.16.0.0/12
      - PHP_UPLOAD_LIMIT=10G
      - PHP_MEMORY_LIMIT=1G

  cron:
    image: nextcloud:stable
    restart: always
    volumes:
      - nextcloud:/var/www/html
    entrypoint: /cron.sh
    depends_on:
      - db
      - redis

volumes:
  db:
  nextcloud:
```

What the less obvious settings do:

- `OVERWRITEPROTOCOL=https` makes Nextcloud generate `https://` links even though Caddy talks to it over plain HTTP on localhost.
- `TRUSTED_PROXIES` covers the Docker bridge range where requests from the host arrive. With `APACHE_DISABLE_REWRITE_IP=1`, Nextcloud reads the real client IP from Caddy's `X-Forwarded-For` header. Without this, brute-force protection would see every login as coming from one internal address.
- The `cron` service runs the same image with `/cron.sh`, which executes Nextcloud's background jobs every five minutes.
- Pin `nextcloud:stable` (or a major version such as `nextcloud:30`) rather than `latest`, so a major upgrade only happens when you choose it.

Start it:

```bash
sudo docker compose up -d
sudo docker compose ps
```

## 3. Caddy in front

Install Caddy from its official repository (see the Caddy docs), then write `/etc/caddy/Caddyfile`:

```caddy
cloud.example.com {
	redir /.well-known/carddav /remote.php/dav/ 301
	redir /.well-known/caldav /remote.php/dav/ 301

	header Strict-Transport-Security "max-age=31536000"

	reverse_proxy 127.0.0.1:8080
}
```

```bash
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
```

Caddy obtains the certificate on the first request. The two `redir` lines let calendar and contacts apps (DAVx5, iOS, Thunderbird) find the DAV endpoints automatically.

## 4. Finish the install

Open `https://cloud.example.com`, create the admin account, and skip the recommended apps if you want a lean start. Then switch background jobs to cron and run the routine repairs:

```bash
cd /opt/nextcloud
occ() { sudo docker compose exec -u www-data app php occ "$@"; }

occ background:cron
occ maintenance:repair --include-expensive
occ db:add-missing-indices
occ config:system:set default_phone_region --value="DE"     # your country code
occ config:system:set maintenance_window_start --type=integer --value=1
```

Check **Administration settings -> Overview**. It lists anything still missing (warnings about a missing email server or optional modules are normal at this stage).

Running `occ` as `www-data` matters: running it as root creates files the web server cannot read later.

## 5. Uploads and large files

`PHP_UPLOAD_LIMIT` sets PHP's upload size. Caddy has no request body limit by default, and the desktop and mobile clients upload in chunks anyway, so large files sync without more tuning. If a browser upload fails, check `occ log:tail` (or **Administration -> Logging**) before you change limits.

## 6. Backups

There are three things to save: the database, the `nextcloud` volume (config, apps and data), and the Compose directory with its `.env`.

```bash
#!/bin/sh
# /usr/local/sbin/nextcloud-backup.sh
set -eu
cd /opt/nextcloud
docker compose exec -T -u www-data app php occ maintenance:mode --on
docker compose exec -T db sh -c 'mariadb-dump --single-transaction -u root -p"$MYSQL_ROOT_PASSWORD" nextcloud' \
  > /var/backups/nextcloud-db.sql
docker compose exec -T -u www-data app php occ maintenance:mode --off
chmod 600 /var/backups/nextcloud-db.sql
```

Then back up `/var/backups`, `/opt/nextcloud` and `/var/lib/docker/volumes/nextcloud_nextcloud/` with an encrypted tool such as restic, to storage **outside** the server. Maintenance mode is only on for the length of the dump. Test a restore on a scratch server before you rely on it.

## 7. Upgrades

```bash
cd /opt/nextcloud
sudo docker compose pull
sudo docker compose up -d
sudo docker compose logs -f app
```

The image runs the database migration itself on start. Nextcloud only supports upgrading one major version at a time, so if you pin a major version, step through them in order (29 -> 30 -> 31), never skipping.

## Hardening checklist

- Two-factor authentication: install the **Two-Factor TOTP** app and enforce it for admins.
- Keep the app list short; every app is code that runs on your server.
- Run **Administration -> Overview** after each upgrade.
- Watch disk space: `df -h /var/lib/docker`.

I work with [PhantomVPS](https://phantomvps.com/blog/self-hosting-vaultwarden-nextcloud-matrix?ref=github-pages), which offers VPS and dedicated servers paid with crypto and has a short overview of self-hosting Nextcloud, Vaultwarden and Matrix. The setup in this article works the same on any Linux server with Docker.
