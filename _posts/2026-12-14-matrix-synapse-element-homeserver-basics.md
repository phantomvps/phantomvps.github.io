---
layout: post
title: "Your own Matrix homeserver: Synapse, PostgreSQL and Caddy on a VPS"
description: "Install Synapse from the official packages, use PostgreSQL, delegate example.com to matrix.example.com with Caddy, and keep registration closed."
date: 2026-12-14 00:45:01 +0000
tags: ["matrix", "selfhosted", "linux", "opensource"]
canonical_url: "https://dev.to/phantomvps/your-own-matrix-homeserver-synapse-postgresql-and-caddy-on-a-vps-57ag"
---
Matrix is an open, federated chat protocol: your server talks to every other Matrix server, and your users can chat with anyone on the network from apps like Element. Running your own homeserver means your account, history and media live on a machine you control.

This guide installs **Synapse** (the reference homeserver) on Ubuntu 24.04 or Debian 12, the way its documentation recommends for production: official packages, PostgreSQL, a reverse proxy, and closed registration.

## Decide your server name first. It is permanent.

Every user ID ends in your **server name**: `@alice:example.com`. It is baked into every room and event and cannot be changed later without starting over.

The clean setup most people want:

- **Server name:** `example.com` (short, nice user IDs)
- **Synapse runs at:** `matrix.example.com`
- **Delegation:** `example.com` tells the world "my Matrix server is at matrix.example.com:443" through a small `.well-known` file.

This way your main website can live anywhere, and Synapse gets its own subdomain. Create an A (and AAAA) record for `matrix.example.com` pointing at the VPS before you start.

## Sizing

A small homeserver for a family or team starts comfortably at 2 vCPU and 2-4 GB RAM. Joining very large public rooms is what makes Synapse hungry: the server has to fetch and store their state. Disk use grows with media; plan for it.

## 1. Install Synapse from the official repository

From the Synapse installation docs:

```bash
sudo apt install -y lsb-release wget apt-transport-https
sudo wget -O /usr/share/keyrings/matrix-org-archive-keyring.gpg \
  https://packages.matrix.org/debian/matrix-org-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/matrix-org-archive-keyring.gpg] https://packages.matrix.org/debian/ $(lsb_release -cs) main" \
  | sudo tee /etc/apt/sources.list.d/matrix-org.list
sudo apt update
sudo apt install -y matrix-synapse-py3
```

The installer asks for the server name: enter `example.com` (not `matrix.example.com`). It is stored in `/etc/matrix-synapse/conf.d/server_name.yaml`.

The package starts Synapse with SQLite. Stop it now, before any user exists, and switch to PostgreSQL:

```bash
sudo systemctl stop matrix-synapse
```

## 2. PostgreSQL

SQLite is fine for testing only. Synapse requires the database to use `C` collation, which is why the docs create it from `template0`:

```bash
sudo apt install -y postgresql
sudo -u postgres createuser --pwprompt synapse_user
sudo -u postgres createdb --encoding=UTF8 --locale=C --template=template0 \
  --owner=synapse_user synapse
```

Tell Synapse to use it. The package reads every file in `/etc/matrix-synapse/conf.d/`, so keep your changes there instead of editing `homeserver.yaml`:

```bash
sudo tee /etc/matrix-synapse/conf.d/database.yaml >/dev/null <<'EOF'
database:
  name: psycopg2
  args:
    user: synapse_user
    password: "THE_PASSWORD_YOU_CHOSE"
    dbname: synapse
    host: 127.0.0.1
    cp_min: 5
    cp_max: 10
EOF
sudo chown root:matrix-synapse /etc/matrix-synapse/conf.d/database.yaml
sudo chmod 640 /etc/matrix-synapse/conf.d/database.yaml
```

## 3. Base URL, registration and media retention

```bash
sudo tee /etc/matrix-synapse/conf.d/site.yaml >/dev/null <<'EOF'
public_baseurl: "https://matrix.example.com/"
enable_registration: false
media_retention:
  remote_media_lifetime: 90d
EOF
```

- `enable_registration: false` (the default) means nobody can sign up through an app. Open registration on a public homeserver attracts spam accounts quickly. You create accounts yourself (step 6).
- `remote_media_lifetime` drops cached copies of media from *other* servers after 90 days. Your own users' uploads are kept.

Check the `listeners` section in `/etc/matrix-synapse/homeserver.yaml`: you want port 8008 bound to `127.0.0.1` / `::1` only, with `x_forwarded: true`, because Caddy will sit in front. Fix it there if your version differs.

Start it:

```bash
sudo systemctl start matrix-synapse
journalctl -u matrix-synapse -f
curl -s http://127.0.0.1:8008/_matrix/client/versions | head -c 200
```

## 4. Caddy in front, plus delegation

Install Caddy from its official repository (see the Caddy docs) or your distribution. `/etc/caddy/Caddyfile`:

```caddyfile
matrix.example.com {
	reverse_proxy /_matrix/* localhost:8008
	reverse_proxy /_synapse/client/* localhost:8008
}

example.com {
	header /.well-known/matrix/* Content-Type application/json
	header /.well-known/matrix/* Access-Control-Allow-Origin *
	respond /.well-known/matrix/server `{"m.server": "matrix.example.com:443"}`
	respond /.well-known/matrix/client `{"m.homeserver": {"base_url": "https://matrix.example.com"}}`

	# your normal website config for example.com goes here
}
```

- `/.well-known/matrix/server` tells other homeservers to federate with `matrix.example.com:443`, so you do not need to open port 8448.
- `/.well-known/matrix/client` lets apps find your server when a user types only `example.com`.

If `example.com` is hosted elsewhere, serve those two JSON files there instead. Without delegation, the alternative from the Synapse docs is a second Caddy site on `example.com:8448` proxying `/_matrix/*`, with 8448 open in the firewall.

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo systemctl reload caddy
```

`/_synapse/admin` is deliberately not proxied, so the admin API stays reachable only from the server itself.

## 5. Test federation

Open the public federation tester at `https://federationtester.matrix.org`, enter `example.com`, and look for green checks on delegation, certificates and the server version. Also:

```bash
curl -s https://example.com/.well-known/matrix/server
curl -s https://matrix.example.com/_matrix/federation/v1/version
```

## 6. Create users

`register_new_matrix_user` needs a shared secret from the config file you pass with `-c`. Put it in its own file:

```bash
SECRET=$(openssl rand -hex 32)
echo "registration_shared_secret: \"$SECRET\"" \
  | sudo tee /etc/matrix-synapse/conf.d/registration.yaml >/dev/null
sudo chown root:matrix-synapse /etc/matrix-synapse/conf.d/registration.yaml
sudo chmod 640 /etc/matrix-synapse/conf.d/registration.yaml
sudo systemctl restart matrix-synapse

sudo register_new_matrix_user -c /etc/matrix-synapse/conf.d/registration.yaml http://localhost:8008
```

It asks for a username, password and whether the user is an admin. Make yourself an admin, everyone else a normal user.

## 7. Clients

Users sign in with any Matrix client by entering `example.com` as the homeserver. Element runs on the web, desktop, Android and iOS. If you want your own copy of Element Web, it is a static bundle you can serve with Caddy on another subdomain (e.g. `chat.example.com`) with a `config.json` that points at `https://matrix.example.com`.

## 8. Backups

Four things matter:

1. **The database:** `sudo -u postgres pg_dump -Fc synapse > /var/backups/synapse.dump`
2. **The signing key:** `/etc/matrix-synapse/homeserver.signing.key`. Losing it causes trouble with federation. Keep a copy offline.
3. **Configuration:** `/etc/matrix-synapse/`
4. **Media:** `/var/lib/matrix-synapse/media` (the largest part)

Run the dump from cron and send all four off the server, for example with restic. Restore-test once.

## 9. Upkeep

- `apt upgrade` keeps Synapse current from the official repository. Read release notes for major versions.
- Watch disk use: `sudo du -sh /var/lib/matrix-synapse/media` and the database size (`\l+` in `psql`).
- Leaving huge public rooms you do not need is the single best way to cut CPU and disk use.

## Where to host it

I work with PhantomVPS. Our [use cases page](https://phantomvps.com/use-cases?ref=github-pages) lists Matrix among the self-hosted services people run, and the guide on [self-hosting Vaultwarden, Nextcloud and Matrix](https://phantomvps.com/blog/self-hosting-vaultwarden-nextcloud-matrix?ref=github-pages) helps plan several services on one server. Pick a plan with NVMe storage and room for media to grow.
