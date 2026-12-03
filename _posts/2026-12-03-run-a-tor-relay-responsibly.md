---
layout: post
title: "Run a Tor relay on a VPS responsibly (middle/guard, not exit)"
description: "Install Tor from the Tor Project repository, configure a non-exit relay, cap bandwidth, open the ORPort and monitor it with nyx."
date: 2026-12-03 16:45:05 +0000
tags: ["tor", "privacy", "linux", "selfhosted"]
canonical_url: "https://dev.to/phantomvps/run-a-tor-relay-on-a-vps-responsibly-middleguard-not-exit-3241"
---
The Tor network runs on volunteer relays. A **non-exit relay** (a middle relay that may later become a guard) passes
encrypted traffic between other relays. Traffic never leaves the Tor network from your address, so you do not receive
the abuse complaints that exit operators deal with. It is one of the most useful things a spare VPS with good
bandwidth can do.

This guide sets up a non-exit relay on Ubuntu 24.04 or Debian 12, with bandwidth limits, a firewall rule and
monitoring.

## Before you start

- **Bandwidth matters more than CPU.** The Tor Project's relay guide lists minimum bandwidth and monthly traffic
  figures for a useful relay; read the current numbers in the
  [relay operator guide](https://community.torproject.org/relay/relays-requirements/) and compare them with the
  bandwidth and traffic allowance on your plan.
- **Uptime matters.** A relay that is restarted often loses the stability flags that make it useful. Pick a server
  you can leave running.
- **A fixed public IPv4 address**, ideally with IPv6 as well.
- **Check your host's rules.** Some hosts welcome relays, some do not. Exit relays are a separate conversation.
- **Check local law.** Running Tor is legal in most places, but not everywhere.

Do the usual first-hour hardening first (updates, SSH keys, firewall). The open-source
[vps-first-steps](https://github.com/phantomvps/vps-first-steps) script covers that and can open the relay port for
you with `--allow 443`.

## 1. Install Tor from the Tor Project repository

Distribution packages lag behind. The Tor Project maintains its own repository with current stable releases, and
that is what they recommend for relays.

```bash
sudo apt update
sudo apt install -y apt-transport-https gpg curl

. /etc/os-release   # sets VERSION_CODENAME, e.g. noble or bookworm

curl -fsSL https://deb.torproject.org/torproject.org/A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89.asc \
  | gpg --dearmor | sudo tee /usr/share/keyrings/deb.torproject.org-keyring.gpg > /dev/null

echo "deb [signed-by=/usr/share/keyrings/deb.torproject.org-keyring.gpg] https://deb.torproject.org/torproject.org $VERSION_CODENAME main" \
  | sudo tee /etc/apt/sources.list.d/tor.list

sudo apt update
sudo apt install -y tor deb.torproject.org-keyring
tor --version
```

The `deb.torproject.org-keyring` package keeps the signing key up to date when it rotates.

## 2. Configure a non-exit relay

Edit `/etc/tor/torrc`. Replace the contents with a minimal relay configuration:

```text
# Identity
Nickname      myVpsRelay01
ContactInfo   relay-admin AT example DOT org

# Relay port (TCP). 443 or 9001 are common choices.
ORPort 443

# This is NOT an exit
ExitRelay 0
ExitPolicy reject *:*

# Do not offer a local SOCKS proxy on the server
SocksPort 0

# Bandwidth: average and burst (bytes per second)
RelayBandwidthRate  10 MBytes
RelayBandwidthBurst 20 MBytes

# Monthly traffic cap (optional, see below)
AccountingStart month 1 00:00
AccountingMax   2 TBytes

# Local control port for nyx
ControlPort 9051
CookieAuthentication 1
```

Notes on each part:

- **Nickname**: 1-19 letters and digits, no spaces. It is public.
- **ContactInfo**: a way for the Tor Project and other operators to reach you if something is wrong. Obfuscate the
  email if you like, but make it real.
- **ExitRelay 0** and **ExitPolicy reject \*:\*** together make sure the relay never acts as an exit.
- **RelayBandwidthRate/Burst**: set them below your plan's port speed so the relay does not starve other services.
- **AccountingMax** applies to **each direction separately**: `2 TBytes` means up to 2 TB in and 2 TB out per
  period. When the limit is reached, Tor hibernates until the next period. If your plan has a monthly traffic
  allowance, set this comfortably below it, keeping in mind that in and out are counted separately by Tor while your
  host may count them together.

If you run more than one relay, list all of their fingerprints on each one with `MyFamily`, so clients never pick
two of your relays for the same circuit:

```text
MyFamily $FINGERPRINT1,$FINGERPRINT2
```

To add IPv6, add a second line with the bracketed address, for example `ORPort [2001:db8::1]:443`.

## 3. Open the port and start Tor

```bash
sudo ufw allow 443/tcp
sudo systemctl restart tor@default
sudo systemctl enable tor
```

On Debian-based systems the actual daemon runs as `tor@default`; the `tor` unit is a wrapper.

Now watch the log:

```bash
sudo journalctl -u tor@default -f
```

You are waiting for lines like:

```text
Self-testing indicates your ORPort is reachable from the outside. Excellent. Publishing server descriptor.
```

If instead you see that the ORPort is not reachable after twenty minutes, check `ufw status`, check that nothing else
listens on the port (`sudo ss -tlnp | grep ':443'`), and check any firewall in your host's control panel.

Your relay fingerprint is stored here:

```bash
sudo cat /var/lib/tor/fingerprint
```

## 4. Monitor it with nyx

`nyx` is a terminal monitor for Tor. It talks to the control port you enabled above.

```bash
sudo apt install -y nyx
sudo -u debian-tor nyx
```

It shows bandwidth graphs, connections, flags and log events. Press `q` to quit.

## 5. What to expect: the relay lifecycle

New operators often think something is broken because traffic is low at first. It is not. Roughly:

1. **First hours**: the relay publishes its descriptor and appears in
   [Tor Metrics](https://metrics.torproject.org/rs.html) once directory authorities include it in a consensus.
   Search for your nickname or fingerprint there.
2. **First days**: bandwidth authorities measure the relay and traffic ramps up slowly.
3. **After days to weeks of stable uptime**: the relay can receive the **Stable** and then the **Guard** flag,
   and clients start using it as an entry node. Guard selection is deliberately slow, so traffic changes again.

Restarts and IP changes reset some of this progress, which is why uptime matters.

## 6. Keep it healthy

- **Automatic security updates.** Install `unattended-upgrades` and make sure the Tor repository is included, or
  update Tor manually every few weeks. Old Tor versions are eventually rejected by the network.
- **Keep the keys.** `/var/lib/tor/keys/` holds the relay identity. If you move to a new server, copy this directory
  (with `debian-tor` ownership) to keep the same identity and reputation.
- **Watch traffic against your allowance**, for example with `vnstat`.
- **Read the operator mailing list** (tor-relays) for announcements that affect relay operators.

## Bridges and exits

A **bridge** is an unlisted entry point that helps people in countries where Tor is blocked. It needs less bandwidth
than a relay and is configured with `BridgeRelay 1` plus a pluggable transport such as obfs4; the Tor Project's
bridge guide covers it.

An **exit relay** is different: traffic leaves the network from your address, so you will receive abuse reports and
need a plan for them. Do not turn one on casually, and agree it with your host first.

## Where to run it

I work with PhantomVPS, and our [Tor relay hosting page](https://phantomvps.com/tor-relay-hosting?ref=github-pages) states the rules:
non-exit relays and bridges are welcome; for an exit node, write to support first so abuse handling can be agreed
before you start. Bandwidth is listed on each plan page, which is the number to check for a relay.
