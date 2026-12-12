---
layout: post
title: "Private ad-blocking DNS on a VPS: AdGuard Home (or Pi-hole) reachable only through WireGuard"
description: "Run AdGuard Home or Pi-hole on a VPS, answer DNS only inside your WireGuard tunnel, and never become an open resolver. Ubuntu 24.04 / Debian 12."
date: 2026-12-12 00:45:03 +0000
tags: ["wireguard", "dns", "selfhosted", "linux"]
canonical_url: "https://dev.to/phantomvps/private-ad-blocking-dns-on-a-vps-adguard-home-or-pi-hole-reachable-only-through-wireguard-30on"
---
A network-wide ad blocker is great at home. Put the same thing on a VPS, behind your WireGuard tunnel, and every device you own gets filtered DNS wherever it is: phone on mobile data, laptop on hotel Wi-Fi.

The one thing you must not do is expose it on the public IP. This guide puts AdGuard Home on the WireGuard address only, so it answers your peers and nobody else. Pi-hole notes are at the end.

## Why DNS must never listen on the public IP

An open resolver (port 53 answering anyone on the internet) gets found by scanners within hours. Attackers send it small queries with a forged source address, and your server sends much larger answers to the victim. That is a DNS amplification attack, and your VPS is the weapon. The usual results are abuse reports, a saturated uplink, and a server you have to shut down.

So the rule for the whole guide is simple: **DNS binds to `10.8.0.1` (the WireGuard address) and the firewall allows port 53 only on `wg0`.** Two separate layers, so one mistake does not open it.

## Prerequisites

- Ubuntu 24.04 or Debian 12 with root access.
- A working WireGuard server whose interface `wg0` has the address `10.8.0.1/24`, with peers in `10.8.0.0/24`. If you do not have one yet, follow a WireGuard setup first (for example [WireGuard VPN on your own VPS](https://phantomvps.com/blog/wireguard-vpn-on-a-vps?ref=github-pages)), then come back.
- `ufw` active, with SSH and your WireGuard UDP port allowed.

Check the tunnel is up:

```bash
ip -brief addr show wg0
# wg0   UNKNOWN   10.8.0.1/24
```

## 1. Install AdGuard Home

The official install script from the AdGuard Home README installs to `/opt/AdGuardHome` and registers a systemd service. Read it before running it:

```bash
curl -s -S -L -o /tmp/agh-install.sh \
  https://raw.githubusercontent.com/AdguardTeam/AdGuardHome/master/scripts/install.sh
less /tmp/agh-install.sh
sudo sh /tmp/agh-install.sh -v
```

Docker works too (`adguard/adguardhome` image), but then publish the ports on the tunnel address only, e.g. `-p 10.8.0.1:53:53/udp -p 10.8.0.1:53:53/tcp -p 10.8.0.1:3000:3000/tcp`. A bare `-p 53:53` binds every interface and Docker's iptables rules can bypass ufw.

## 2. Make it start after WireGuard

AdGuard Home will bind to `10.8.0.1`, which exists only once `wg0` is up. After a reboot it can start first and fail to bind. A small drop-in orders them:

```bash
sudo systemctl edit AdGuardHome
```

```ini
[Unit]
Wants=wg-quick@wg0.service
After=wg-quick@wg0.service
```

## 3. Run the setup wizard over the tunnel

The first-run wizard listens on port 3000. Do not open that port publicly. Either connect your device to WireGuard and browse to `http://10.8.0.1:3000`, or use an SSH tunnel:

```bash
ssh -L 3000:127.0.0.1:3000 you@YOUR_SERVER_IP
# then open http://127.0.0.1:3000 locally
```

In the wizard:

- **Admin web interface:** listen interface `wg0` (10.8.0.1), port 80 or 3000.
- **DNS server:** listen interface `wg0` (10.8.0.1), port 53.
- Set a strong admin password.

Afterwards confirm the bindings in `/opt/AdGuardHome/AdGuardHome.yaml`:

```yaml
http:
  address: 10.8.0.1:80
dns:
  bind_hosts:
    - 10.8.0.1
  port: 53
```

If you edit the file, restart: `sudo systemctl restart AdGuardHome`.

## 4. If port 53 is "already in use"

On Ubuntu, `systemd-resolved` runs a stub resolver on `127.0.0.53:53`. Binding AdGuard Home to `10.8.0.1` only does **not** conflict with it, because they are different addresses. You only hit "address already in use" if something tries to bind `0.0.0.0:53`. If you deliberately want AdGuard Home to also serve the VPS itself on `127.0.0.1`, turn the stub off:

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d
sudo tee /etc/systemd/resolved.conf.d/adguardhome.conf >/dev/null <<'EOF'
[Resolve]
DNS=127.0.0.1
DNSStubListener=no
EOF
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
sudo systemctl restart systemd-resolved
```

Debian 12 does not run `systemd-resolved` by default, so this step usually does not apply there.

## 5. Firewall: port 53 only on wg0

```bash
sudo ufw allow in on wg0 to any port 53 proto udp
sudo ufw allow in on wg0 to any port 53 proto tcp
sudo ufw allow in on wg0 to any port 80 proto tcp   # admin UI, tunnel only
sudo ufw status verbose
```

There should be no rule that allows 53, 80 or 3000 from `Anywhere` on the public interface.

## 6. Point WireGuard clients at it

In each client config, set the DNS line to the tunnel address:

```ini
[Interface]
PrivateKey = ...
Address = 10.8.0.2/32
DNS = 10.8.0.1
```

On the server, the peer's `AllowedIPs` already covers `10.8.0.2/32`, so DNS traffic to `10.8.0.1` goes through the tunnel even in split-tunnel setups where the client's `AllowedIPs` is only `10.8.0.0/24`.

## 7. Test it, from both sides

From a connected client:

```bash
dig @10.8.0.1 example.com +short          # normal answer
dig @10.8.0.1 doubleclick.net +short      # 0.0.0.0 or empty if blocked
```

From a machine **not** on the tunnel, the public IP must not answer:

```bash
dig @YOUR_SERVER_IP example.com +time=3 +tries=1
# expected: ";; connection timed out; no servers could be reached"
```

On the server, confirm what is listening:

```bash
sudo ss -tulpn | grep -E ':53\b|:80\b|:3000\b'
```

Every line should show `10.8.0.1` (or `127.0.0.x`), never `0.0.0.0` or `*`.

## Tuning worth doing

- **Where queries go next:** under Settings, DNS settings, choose the resolvers AdGuard Home forwards to. DNS-over-HTTPS or DNS-over-TLS entries (`https://...` / `tls://...`) keep those queries encrypted on the way out of your VPS.
- **Blocklists:** start with the default list and add one or two more. Huge stacks of lists mostly add false positives.
- **Query log retention:** the query log shows every domain your devices look up. Keep it short (Settings, General settings) or turn it off if you do not need it.
- **Per-client names:** give each WireGuard peer a name under Settings, Client settings, using its `10.8.0.x` address, so the statistics are readable.

## Pi-hole instead

Pi-hole does the same job. Install with the official script (`curl -sSL https://install.pi-hole.net -o pihole-install.sh`, read it, then `sudo bash pihole-install.sh`), choose `wg0` as the interface during setup, and in Settings, DNS, interface settings, pick the option that binds only to that interface. The ordering drop-in for `pihole-FTL`, the ufw rules and the tests above apply unchanged.

## Choosing a server

DNS filtering for a handful of devices needs almost nothing: the smallest VPS with 1 GB of RAM runs WireGuard and AdGuard Home side by side. Pick a location close to you, because every lookup makes a round trip to it. I work with PhantomVPS, and our [VPN server hosting page](https://phantomvps.com/vpn-vps?ref=github-pages) covers what to look for in a VPS for WireGuard and similar tools, with test IPs you can ping before ordering.

## Checklist

- [ ] DNS bound to `10.8.0.1` only, admin UI too
- [ ] Service starts after `wg-quick@wg0`
- [ ] ufw allows 53/80 only `in on wg0`
- [ ] `dig` from outside the tunnel times out
- [ ] Clients use `DNS = 10.8.0.1`
