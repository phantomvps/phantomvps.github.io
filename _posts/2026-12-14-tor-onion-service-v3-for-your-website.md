---
layout: post
title: "Put your website on Tor: a v3 onion service on a VPS, step by step"
description: "Serve your site as a v3 .onion: torrc, a localhost-only vhost, key backup, the Onion-Location header, leak checks, vanity names, client auth."
date: 2026-12-14 16:45:02 +0000
tags: ["tor", "privacy", "webdev", "linux"]
canonical_url: "https://dev.to/phantomvps/put-your-website-on-tor-a-v3-onion-service-on-a-vps-step-by-step-1ecl"
---
An onion service makes your website reachable inside the Tor network at a `.onion` address. Tor Browser users reach it without leaving the network, the connection is end-to-end encrypted and authenticated by the address itself, and it keeps working for people whose networks block or tamper with your normal domain.

It is also easy to run next to an existing site. You do not need to relay traffic for anyone, and you do not need to open a single inbound port: the Tor daemon makes outbound connections only.

Commands are for Ubuntu 24.04 and Debian 12, with nginx or Caddy already serving the site.

## 1. Install tor

The distribution package works. For the newest stable release, the Tor Project's own repository is recommended:

```bash
sudo apt install -y apt-transport-https gpg wget
wget -qO- https://deb.torproject.org/torproject.org/A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89.asc \
  | gpg --dearmor | sudo tee /usr/share/keyrings/deb.torproject.org-keyring.gpg >/dev/null
CODENAME=$(. /etc/os-release && echo "$VERSION_CODENAME")
echo "deb [signed-by=/usr/share/keyrings/deb.torproject.org-keyring.gpg] https://deb.torproject.org/torproject.org $CODENAME main" \
  | sudo tee /etc/apt/sources.list.d/tor.list
sudo apt update
sudo apt install -y tor deb.torproject.org-keyring
```

## 2. A localhost-only vhost for the onion

The onion service forwards to a local port. Give it its own virtual host bound to `127.0.0.1`, so it never answers on the public IP and you can tune it separately from the clearnet site.

**nginx** (`/etc/nginx/sites-available/onion`):

```nginx
server {
    listen 127.0.0.1:8080;
    server_name _;
    root /var/www/example;
    index index.html;

    server_tokens off;
    access_log off;       # optional: Tor clients all appear as 127.0.0.1 anyway
}
```

```bash
sudo ln -s /etc/nginx/sites-available/onion /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

**Caddy** (add to `/etc/caddy/Caddyfile`; `http://` disables automatic HTTPS for this block, and leaving out the hostname matches requests for your `.onion` name):

```caddyfile
http://:8080 {
	bind 127.0.0.1
	root * /var/www/example
	file_server
	header -Server
}
```

For an app behind a proxy, use `proxy_pass` / `reverse_proxy` in this block exactly as you do for the clearnet site.

## 3. Configure the onion service

Edit `/etc/tor/torrc` and add:

```
HiddenServiceDir /var/lib/tor/mysite/
HiddenServicePort 80 127.0.0.1:8080
```

Version 3 addresses are the default in current Tor; v2 support was removed years ago. Restart and read the address:

```bash
sudo systemctl restart tor@default
sudo journalctl -u tor@default --since "5 min ago" | tail
sudo cat /var/lib/tor/mysite/hostname
# e.g. abcd...xyz.onion  (56 characters before .onion)
```

Tor creates the directory itself, owned by `debian-tor` with mode 700. If you create or copy it by hand, set that yourself; Tor refuses to start with looser permissions:

```bash
sudo chown -R debian-tor:debian-tor /var/lib/tor/mysite
sudo chmod 700 /var/lib/tor/mysite
sudo chmod 600 /var/lib/tor/mysite/hs_ed25519_secret_key
```

Open the address in Tor Browser. First publication of the descriptor can take a minute or two.

## 4. Back up the key, now

The address *is* the public key. `hs_ed25519_secret_key` in the service directory is what proves you own it. Lose the file and the address is gone forever; leak it and someone else can impersonate your site.

```bash
sudo tar -C /var/lib/tor -czf /root/onion-mysite-keys.tar.gz mysite
sudo chmod 600 /root/onion-mysite-keys.tar.gz
```

Move that archive off the server to encrypted storage. To restore on a new server, extract it into `/var/lib/tor/`, fix ownership and permissions as above, and use the same `HiddenServiceDir` line.

## 5. Advertise it with Onion-Location

Tor Browser shows a ".onion available" button when your clearnet site sends an `Onion-Location` header. Add it to the **public HTTPS** site, not the onion vhost.

nginx:

```nginx
add_header Onion-Location http://YOURADDRESS.onion$request_uri;
```

Caddy:

```caddyfile
example.com {
	header Onion-Location http://YOURADDRESS.onion{uri}
	# ...
}
```

Check it:

```bash
curl -sI https://example.com/ | grep -i onion-location
```

The header is only honored over HTTPS, and the value must be a valid `http://` or `https://` onion URL.

## 6. Do you need HTTPS on the onion?

Usually not. Tor already encrypts the connection end to end, and the address authenticates the server. HTTPS on an onion mainly matters for browser features that require a secure context in other browsers, or for organizations that want a certificate tying the onion to their name. Very few certificate authorities issue certificates for `.onion` names, so most sites serve plain `http://` on the onion, and Tor Browser treats onion origins as secure.

## 7. Avoid leaking your clearnet identity

If the point is that the onion stands on its own, check what the site gives away:

- **Absolute links and redirects** to `https://example.com/...` push Tor users back onto the clearnet. Use relative links, and make sure your app does not force a redirect to its configured base URL.
- **Third-party resources:** analytics, web fonts, CDNs and embedded videos load from other hosts and break the "stays inside Tor" property. Self-host what you need.
- **Server banners and error pages:** `server_tokens off` (nginx), `header -Server` (Caddy), and generic error pages that do not print hostnames or paths.
- **Default vhost:** confirm the public IP does not serve the onion vhost, and that the onion vhost does not reveal the clearnet hostname in headers like `Location`.
- **Status pages and debug endpoints:** `/server-status`, `/phpinfo.php`, framework debug pages. Disable them.

A quick look from the server itself:

```bash
curl -sI http://127.0.0.1:8080/ | sed -n '1,15p'
```

If the onion is simply a second door to a public site (the common case), linking the two is fine and intended; that is what `Onion-Location` does.

## 8. Optional: a vanity address

`mkp224o` generates v3 keys whose address starts with a chosen prefix. Each extra character multiplies the search time by about 32, so 5-6 characters is practical on a VPS; 8+ gets expensive.

```bash
sudo apt install -y gcc libc6-dev libsodium-dev make autoconf git
git clone https://github.com/cathugger/mkp224o.git && cd mkp224o
./autogen.sh && ./configure && make
./mkp224o -d keys -n 1 mysite
```

It writes a directory per match containing `hostname`, `hs_ed25519_public_key` and `hs_ed25519_secret_key`. Stop tor, copy those three files into `/var/lib/tor/mysite/`, fix ownership and permissions, start tor.

## 9. Optional: restrict who can connect (client authorization)

For a private admin panel or a staging site, v3 client authorization makes the service unreachable to anyone without a key. Generate an x25519 key pair (commands as in the Tor documentation):

```bash
openssl genpkey -algorithm x25519 -out k.prv.pem
grep -v " PRIVATE KEY" k.prv.pem | base64 -d | tail --bytes=32 | base32 | sed 's/=//g' > k.prv.key
openssl pkey -in k.prv.pem -pubout | grep -v " PUBLIC KEY" | base64 -d | tail --bytes=32 | base32 | sed 's/=//g' > k.pub.key
```

On the server, one file per client in `authorized_clients/`:

```bash
echo "descriptor:x25519:$(cat k.pub.key)" \
  | sudo tee /var/lib/tor/mysite/authorized_clients/alice.auth
sudo chown -R debian-tor:debian-tor /var/lib/tor/mysite/authorized_clients
sudo systemctl restart tor@default
```

On the client, in `ClientOnionAuthDir`, a file ending in `.auth_private` with `ADDRESS_WITHOUT_.onion:descriptor:x25519:PRIVATE_KEY`. Tor Browser also prompts for the private key when you open the address.

## 10. Keep it healthy

- `apt upgrade` regularly; Tor releases carry security fixes.
- `journalctl -u tor@default` shows descriptor publishing and errors.
- Monitor the onion from outside, e.g. a cron job on another machine using `torsocks curl -sI http://YOURADDRESS.onion/`.

## Where to run it

An onion service needs very little: a small VPS handles a typical site and its onion side by side. I work with PhantomVPS; our [Tor relay and bridge hosting page](https://phantomvps.com/tor-relay-hosting?ref=github-pages) covers what we allow for Tor use, and our own site is reachable over Tor too, announced through the same Onion-Location header described above.
