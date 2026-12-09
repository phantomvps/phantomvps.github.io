---
layout: post
title: "Certbot vs Caddy: automatic HTTPS on a VPS, compared and set up"
description: "Certbot with nginx or Caddy's built-in HTTPS? Install both on Ubuntu 24.04 / Debian 12, test renewal, handle wildcards, rate limits and hooks."
date: 2026-12-09 16:45:04 +0000
tags: ["linux", "nginx", "security", "webdev"]
canonical_url: "https://dev.to/phantomvps/certbot-vs-caddy-automatic-https-on-a-vps-compared-and-set-up-59i0"
---
There are two common ways to get free, automatically renewed TLS certificates on a Linux VPS:

- **Certbot** next to a web server you already run (usually nginx or Apache).
- **Caddy**, a web server that gets and renews certificates by itself.

Both use the ACME protocol with Let's Encrypt (Caddy can also fall back to ZeroSSL). The difference is how much glue you maintain. This guide sets up each one, shows how to prove renewal works, and ends with a short decision guide.

Assumptions: Ubuntu 24.04 or Debian 12, a domain whose A (and AAAA, if you have IPv6) record points at the server, and ports 80 and 443 open:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

## Option A: Certbot with nginx

### Install: snap or apt?

The Certbot project recommends the snap, which always tracks the latest release:

```bash
sudo apt install -y snapd          # Debian 12 needs this; Ubuntu has it
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
```

If you prefer plain Debian packages and don't need the newest version, the distro packages work too:

```bash
sudo apt install -y nginx certbot python3-certbot-nginx
```

Pick one. Installing both leads to two `certbot` binaries and two renewal timers.

### Get a certificate

With an nginx `server` block whose `server_name` matches your domain:

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

Certbot proves control of the domain over HTTP (the HTTP-01 challenge on port 80), saves the certificate in `/etc/letsencrypt/live/example.com/`, and edits your nginx config to use it and redirect HTTP to HTTPS.

If you would rather keep your nginx config hand-written, ask only for the certificate:

```bash
sudo certbot certonly --nginx -d example.com
```

and reference the files yourself:

```nginx
ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
```

### Prove that renewal works

Certificates are short-lived (90 days today, and Let's Encrypt has announced shorter lifetimes over the coming years), so automatic renewal is not optional. Both install methods add a systemd timer:

```bash
systemctl list-timers | grep -i certbot
# snap:  snap.certbot.renew.timer
# apt:   certbot.timer
```

Then run a full rehearsal against the staging environment:

```bash
sudo certbot renew --dry-run
```

If that passes, real renewals will pass too, as long as DNS and port 80 stay the same.

Let's Encrypt no longer sends expiry reminder emails, so a broken renewal can go unnoticed. Check expiry dates now and then, or let an uptime monitor watch the certificate:

```bash
sudo certbot certificates
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -enddate
```

### Deploy hooks

Other services (a mail server, a database, a container) may also use the certificate and need a reload after renewal. Drop an executable script into the deploy hook directory:

```bash
sudo tee /etc/letsencrypt/renewal-hooks/deploy/reload-services.sh >/dev/null <<'EOF'
#!/bin/sh
systemctl reload nginx
systemctl reload postfix 2>/dev/null || true
EOF
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-services.sh
```

Deploy hooks run only after a certificate was actually renewed. The `--nginx` installer already reloads nginx itself; the hook is for everything else.

## Option B: Caddy

Caddy treats HTTPS as the default. Install it from the official repository (commands from the Caddy docs):

```bash
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' \
  | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' \
  | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo chmod o+r /usr/share/keyrings/caddy-stable-archive-keyring.gpg /etc/apt/sources.list.d/caddy-stable.list
sudo apt update && sudo apt install -y caddy
```

Ubuntu 24.04 and Debian 12 also carry a `caddy` package, but it is an older 2.6 release.

The whole configuration for a reverse-proxied app with HTTPS, in `/etc/caddy/Caddyfile`:

```caddy
example.com, www.example.com {
	reverse_proxy 127.0.0.1:3000
}
```

```bash
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
journalctl -u caddy -f      # watch the certificate being obtained
```

No timer, no hooks: Caddy renews certificates in the background well before they expire, redirects HTTP to HTTPS, and keeps certificates under `/var/lib/caddy/.local/share/caddy/`. If you also want HTTP/3, allow `443/udp` in the firewall.

## Wildcards need DNS-01

A wildcard certificate (`*.example.com`) can only be issued with the DNS-01 challenge: you prove control by publishing a TXT record. That needs API access to your DNS host.

- **Certbot:** DNS plugins exist for many DNS hosts (packages and snaps named `certbot-dns-*`). With a plugin, renewal stays automatic. The `--manual` mode works for a one-off test but does not renew by itself.
- **Caddy:** DNS providers are plugins compiled into the binary. Build a custom binary with `xcaddy` (or download one with the module from the Caddy download page) and add a `tls { dns <provider> ... }` block.

If you only need a handful of named subdomains, list them all and stay on HTTP-01. It is simpler.

## Rate limits and the staging environment

Let's Encrypt limits how many certificates you can request, for example a few duplicate certificates for the exact same set of names per week, and a limit on failed validations per hostname per hour. A misconfigured setup that retries in a loop can hit these quickly.

Test against staging while you experiment:

```bash
sudo certbot --nginx --test-cert -d example.com     # Certbot
```

```caddy
{
	acme_ca https://acme-staging-v02.api.letsencrypt.org/directory
}
```

Remove the staging setting once it works. Staging certificates are not trusted by browsers, which is expected.

## Common failures

- **DNS not pointing at the server yet.** `dig +short example.com A` must return your VPS IP before you start.
- **Port 80 closed.** HTTP-01 needs port 80 even if you only serve HTTPS.
- **An old AAAA record.** Let's Encrypt tries IPv6 first when an AAAA record exists. If that record points to a different machine, validation can fail even though IPv4 is correct.
- **Something else on 80/443.** `sudo ss -tlnp '( sport = :80 or sport = :443 )'` shows who is listening.

## Which one should you pick?

| Situation | Pick |
|---|---|
| nginx or Apache already runs with a tuned config | Certbot |
| New server, a few sites or reverse proxies | Caddy |
| You need certificates for mail, databases or other non-web services | Certbot (`certonly` + hooks) |
| You want the fewest moving parts | Caddy |
| Wildcards with a common DNS host | Either; Certbot plugins are easier to install |

Both are mature and well documented. The worst choice is the one where nobody checks that renewal works.

I work with [PhantomVPS](https://phantomvps.com/crypto-vps?ref=github-pages), which offers VPS and dedicated servers paid with crypto; both setups above run fine on any of its Linux plans. For a full nginx walkthrough, see [nginx reverse proxy with HTTPS on a VPS](https://phantomvps.com/blog/nginx-reverse-proxy-https-on-a-vps?ref=github-pages).
