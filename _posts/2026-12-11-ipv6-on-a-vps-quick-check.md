---
layout: post
title: "IPv6 on a VPS: a 10-minute check (addresses, routes, firewall, DNS, services)"
description: "Does IPv6 really work on your VPS? Test addresses, routes, ICMPv6, ufw, DNS and listeners on Ubuntu 24.04 / Debian 12, plus static config."
date: 2026-12-11 00:45:03 +0000
tags: ["linux", "networking", "ipv6", "devops"]
canonical_url: "https://dev.to/phantomvps/ipv6-on-a-vps-a-10-minute-check-addresses-routes-firewall-dns-services-2lp9"
---
A server can have an IPv6 address and still be broken over IPv6: no default route, a firewall that eats ICMPv6, a web server that listens on IPv4 only, or a stale AAAA record. Clients that prefer IPv6 then see slow or failed connections while your IPv4 tests look perfect.

This checklist goes from the interface outward. Run it after you get a new server, after network changes, and before you publish an AAAA record. Commands are for Ubuntu 24.04 and Debian 12.

## 1. Is there a global address?

```bash
ip -6 addr show scope global
```

You want a line like:

```
inet6 2001:db8:1234::10/64 scope global
```

Only `fe80::` (link-local) addresses means no global IPv6 is configured. Whether a plan includes IPv6, and how it is assigned (a single address, a /64, or something else), depends on the plan; check the plan page or your welcome email, and ask support if it is unclear.

## 2. Is there a default route?

```bash
ip -6 route show default
```

Expected:

```
default via 2001:db8:1234::1 dev eth0 proto static metric 1024
```

Some networks use a link-local gateway such as `fe80::1`, which is valid. No output means your server can't reach anything beyond its own subnet over IPv6.

## 3. Outbound connectivity

```bash
ping -6 -c 3 2606:4700:4700::1111
curl -6 -sS https://ifconfig.co
```

The `ping` checks routing; the `curl` checks real TCP and DNS over IPv6 and prints the address the world sees. If ping works and curl hangs, look at MTU and ICMPv6 (section 5).

## 4. Configure a static address (if your host gives you one)

### Ubuntu 24.04 (netplan)

Edit the file in `/etc/netplan/` (often `50-cloud-init.yaml`; if cloud-init manages it, put your change in a new file such as `60-ipv6.yaml` so it is not overwritten):

```yaml
network:
  version: 2
  ethernets:
    eth0:
      addresses:
        - 2001:db8:1234::10/64
      routes:
        - to: "::/0"
          via: "2001:db8:1234::1"
          on-link: true
```

Apply it with a safety net that rolls back after 120 seconds unless you confirm:

```bash
sudo chmod 600 /etc/netplan/*.yaml
sudo netplan try
```

### Debian 12 (ifupdown)

In `/etc/network/interfaces`, below the existing IPv4 stanza for the same interface:

```
iface eth0 inet6 static
    address 2001:db8:1234::10/64
    gateway 2001:db8:1234::1
```

Then `sudo systemctl restart networking` from the provider's web console, not over SSH, in case something goes wrong. Replace `eth0` with your interface name from `ip link`.

### SLAAC and privacy addresses

On a server you want stable addresses. Privacy extensions (temporary addresses that rotate) are meant for laptops. Check:

```bash
sysctl net.ipv6.conf.all.use_tempaddr
```

`0` disables temporary addresses. Server images usually ship with `0`; if yours shows `2`, set `net.ipv6.conf.all.use_tempaddr = 0` in `/etc/sysctl.d/60-ipv6.conf`.

## 5. Firewall: don't break ICMPv6

IPv6 depends on ICMPv6 far more than IPv4 depends on ICMP. Neighbor discovery (the IPv6 equivalent of ARP) and "Packet Too Big" messages for path MTU discovery are ICMPv6. Block it and you get mysterious hangs on large transfers or no connectivity at all.

With ufw, confirm IPv6 is managed:

```bash
grep IPV6 /etc/default/ufw          # should be IPV6=yes (the default)
sudo ufw status verbose
```

Each `ufw allow` rule then appears twice, once with `(v6)`. ufw's default `/etc/ufw/before6.rules` already allows the required ICMPv6 types; leave them alone.

If you write raw nftables rules, allow at least these:

```
meta l4proto ipv6-icmp icmpv6 type { destination-unreachable, packet-too-big, time-exceeded, parameter-problem, echo-request, nd-router-advert, nd-neighbor-solicit, nd-neighbor-advert } accept
```

A common trap: someone opens ports for IPv4 with iptables rules and never writes ip6tables rules, so IPv6 is either wide open or fully closed. `sudo nft list ruleset` shows everything, including rules created through the iptables-nft compatibility layer.

## 6. Are your services listening on IPv6?

```bash
sudo ss -tlnp
```

Look at the local address column:

- `[::]:443` or `*:443`: listening on all IPv6 (and usually IPv4) addresses.
- `0.0.0.0:443`: IPv4 only.

Typical fixes:

- **nginx:** add `listen [::]:80;` and `listen [::]:443 ssl;` next to the IPv4 `listen` lines.
- **Caddy:** listens on both by default.
- **SSH:** listens on both by default, unless `ListenAddress` restricts it (`sudo sshd -T | grep -i listenaddress`).
- **Docker:** published ports bind on IPv6 too, but containers get no IPv6 connectivity of their own unless you enable it in `/etc/docker/daemon.json`. Remember that Docker-published ports bypass ufw on both protocols.
- **App servers** (Node, Python, Go): binding to `0.0.0.0` means IPv4 only. Bind to `::` for both (Linux maps IPv4 onto an IPv6 socket by default, since `net.ipv6.bindv6only` is `0`).

## 7. DNS

```bash
dig +short AAAA example.com
dig +short A example.com
```

The AAAA must point at the address from step 1. A stale AAAA record (from an old server) is worse than none: IPv6-preferring clients and certificate authorities try it first. If you are not ready to serve IPv6, delete the AAAA record rather than leaving it wrong.

For mail servers, also set reverse DNS (PTR) for the IPv6 address. Many receiving servers reject IPv6 mail without a matching PTR. Ask your host how to set it.

## 8. Test from the outside

Your own server talking to itself proves little. From another IPv6-capable machine:

```bash
ping -6 -c 3 2001:db8:1234::10
nc -6 -vz -w 5 2001:db8:1234::10 443
curl -6 -sv https://example.com/ -o /dev/null
```

No IPv6 at home? Public tools that run ping and TCP checks from many locations (check-host.net, for example) usually offer IPv6 tests too.

## 9. If you don't want IPv6 yet

Not every service needs it. If you choose IPv4 only, be consistent: no AAAA records, and services that are not reachable over IPv6 by accident. Disabling IPv6 in the kernel breaks some software that expects `::1`, so prefer firewall rules and an IPv4-only DNS setup.

## The short version

```bash
ip -6 addr show scope global
ip -6 route show default
ping -6 -c 3 2606:4700:4700::1111
curl -6 -sS https://ifconfig.co
sudo ufw status verbose
sudo ss -tlnp
dig +short AAAA example.com
```

Seven commands, and you know whether IPv6 works or only appears to.

I work with [PhantomVPS](https://phantomvps.com/network?ref=github-pages), which publishes test IPs for its locations so you can check routes and latency before ordering. The checks above apply to any Linux server.
