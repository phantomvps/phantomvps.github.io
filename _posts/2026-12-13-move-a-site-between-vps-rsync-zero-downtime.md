---
layout: post
title: "Move a website to a new VPS with rsync, without visible downtime"
description: "A tested order of operations for migrating a site between servers: lower TTL, rsync, database copy, test before DNS, proxy from the old box."
date: 2026-12-13 00:45:03 +0000
tags: ["linux", "devops", "webdev", "sysadmin"]
canonical_url: "https://dev.to/phantomvps/move-a-website-to-a-new-vps-with-rsync-without-visible-downtime-c92"
---
Moving a site to a new server is mostly about order. Copy too late and you scramble; switch DNS too early and half your visitors hit an empty box. Done in the right sequence, readers never notice, and the only interruption is a short pause on writes (comments, orders, logins that change data) during the final sync.

This guide assumes a typical Linux web stack (Caddy or nginx, PHP/Node/Python, MariaDB/MySQL or PostgreSQL) on Ubuntu 24.04 or Debian 12. Placeholders: `OLD` is the current server's IP, `NEW` the new one, `example.com` your domain.

## Timeline at a glance

| When | Step |
|---|---|
| 2+ days before | Lower DNS TTL |
| Day before | Harden new box, install the stack, first full rsync, first DB copy |
| Switch day | Test via hosts file, final sync with writes paused, switch DNS |
| During propagation | Old server proxies to new |
| A week later | Decommission old server |

## 1. Lower the DNS TTL early

Resolvers cache your A/AAAA records for the TTL. If it is 86400 (one day), lowering it today only takes effect after the old value expires. So lower it at least one old-TTL period before the move:

```bash
dig +noall +answer example.com A
# example.com.  86400  IN  A  198.51.100.10
```

Set the A and AAAA records (and `www`) to 300 seconds in your DNS panel, then wait out the old TTL.

## 2. Prepare the new server

Do the boring security work first: updates, a sudo user with SSH keys, firewall, fail2ban. The open-source [vps-first-steps](https://github.com/phantomvps/vps-first-steps) script does that in one go:

```bash
curl -fsSLO https://raw.githubusercontent.com/phantomvps/vps-first-steps/main/vps-first-steps.sh
less vps-first-steps.sh
sudo bash vps-first-steps.sh --user deploy --allow 80,443
```

Install the same major versions of your stack as on the old server (web server, PHP or runtime, database). Matching versions turns the migration into a copy instead of an upgrade. Upgrade later, separately.

Give the new box SSH access to the old one (or the other way round) for rsync:

```bash
# on NEW, as root
ssh-keygen -t ed25519 -f /root/.ssh/migrate -N ''
cat /root/.ssh/migrate.pub     # add to OLD:/root/.ssh/authorized_keys
```

## 3. First full file sync

Pull from the new server. Trailing slashes matter: `src/` copies the contents of `src` into `dst`.

```bash
rsync -aHAX --numeric-ids --delete --info=progress2 \
  -e "ssh -i /root/.ssh/migrate" \
  root@OLD:/var/www/ /var/www/
```

- `-a` permissions, times, symlinks, owners; `-H` hard links; `-A` ACLs; `-X` extended attributes.
- `--numeric-ids` keeps UIDs/GIDs as numbers. Create the same service users with the same IDs on the new box first (`id www-data` on both), or ownership will be wrong.
- `--delete` makes the destination an exact mirror. Double-check the paths before you run it.

Copy configuration you need, but review it rather than overwriting the new system's files blindly:

```bash
rsync -aHAX -e "ssh -i /root/.ssh/migrate" root@OLD:/etc/caddy/ /root/old-etc/caddy/
rsync -aHAX -e "ssh -i /root/.ssh/migrate" root@OLD:/etc/nginx/ /root/old-etc/nginx/
```

Do not forget cron jobs (`crontab -l` for each user, `/etc/cron.d/`), systemd units in `/etc/systemd/system/`, and `.env` files.

## 4. First database copy

MariaDB / MySQL, streamed straight over SSH (consistent for InnoDB tables without locking):

```bash
ssh -i /root/.ssh/migrate root@OLD \
  "mysqldump --single-transaction --routines --triggers --events --databases appdb" \
  | mysql
```

PostgreSQL, custom format:

```bash
ssh -i /root/.ssh/migrate root@OLD "sudo -u postgres pg_dump -Fc appdb" > /root/appdb.dump
sudo -u postgres createdb -O appuser appdb      # create the role first if needed
sudo -u postgres pg_restore -d appdb --no-owner --role=appuser /root/appdb.dump
```

For large or very busy databases, set up replication from old to new instead, and promote the new side at switch time. For most small sites, dump and restore is simpler and fast enough.

## 5. TLS on the new server before the switch

The new server must serve valid HTTPS the moment DNS points at it. HTTP-01 challenges will not work until DNS moves, so either:

- **Copy the existing certificates.** Certbot: `rsync -aH root@OLD:/etc/letsencrypt/ /etc/letsencrypt/` (`-H` and `-a` preserve the `live/` symlinks). Caddy (Debian/Ubuntu package): copy `/var/lib/caddy/.local/share/caddy/` and `chown -R caddy:caddy` it. Both will renew on their own later.
- **Or use a DNS-01 challenge**, which proves domain control through a TXT record and works regardless of where the A record points.

## 6. Test the new server before anyone else sees it

Point only your own machine at it:

```bash
curl -sS -o /dev/null -w '%{http_code} %{ssl_verify_result}\n' \
  --resolve example.com:443:NEW https://example.com/
# 200 0   -> HTTP 200 and a valid certificate
```

For clicking around in a browser, add `NEW example.com www.example.com` to `/etc/hosts` on your laptop. Log in, submit a form, upload a file, check logs on the new box (`journalctl -u caddy -f` or `tail -f /var/log/nginx/error.log`). Remove the hosts entry when done.

## 7. Final sync with writes paused

1. Put the site into maintenance or read-only mode on OLD (most CMSs have a flag; or temporarily return 503 for POST requests). Static reads can keep flowing.
2. Run the rsync from step 3 again. Only changed files transfer, so it takes seconds to minutes.
3. Repeat the database copy from step 4 (drop and recreate the database on NEW first, or restore into a fresh one).
4. Re-run the `curl --resolve` test.

## 8. Switch DNS, and let the old server proxy

Change the A/AAAA records to `NEW`. Some clients will keep hitting `OLD` for a while because of caches that ignore TTLs. Turn OLD into a reverse proxy so those requests still reach the live site. With Caddy on OLD:

```caddyfile
example.com, www.example.com {
	reverse_proxy https://NEW {
		header_up Host {host}
		transport http {
			tls_server_name example.com
		}
	}
}
```

With nginx on OLD:

```nginx
location / {
    proxy_pass https://NEW;
    proxy_set_header Host $host;
    proxy_ssl_server_name on;
    proxy_ssl_name example.com;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

Now it does not matter which IP a visitor's resolver returns; everyone lands on the new server. Turn maintenance mode off **on NEW**.

Watch traffic on OLD shrink:

```bash
sudo tail -f /var/log/caddy/access.log    # or the nginx access log
```

## 9. Decommission

When OLD has seen almost no traffic for a few days:

- Take a final archive of OLD (files, database dump, `/etc`), and keep it somewhere that is neither server.
- Raise the TTL back to something like 3600.
- Remove the migration key from OLD's `authorized_keys`, then cancel the old server.

## Common mistakes

- **Mismatched UIDs:** files owned by "1001" that should be `www-data`. Fix the users before rsync with `--numeric-ids`.
- **Forgotten cron jobs or timers** that sent emails or cleaned caches.
- **Hard-coded IPs** in configs, firewall rules or third-party allowlists (payment webhooks, APIs).
- **Email:** if the old server sent mail, update SPF records and reverse DNS for the new IP.
- **Skipping the hosts-file test.** It is the one step that turns a gamble into a check.

## A safety net on the new side

I work with PhantomVPS. On our Instant VPS plans, the [Server tools](https://phantomvps.com/server-tools?ref=github-pages) on the service page let you take a snapshot before the final sync (up to 3, with the Backup add-on), so a bad restore is easy to roll back, and upgrade to a bigger plan later without changing the IP.
