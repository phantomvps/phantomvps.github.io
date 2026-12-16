---
layout: post
title: "Tor obfs4 bridge one-command setup (beta)"
description: "Run a Tor obfs4 bridge on a VPS with one short script. It helps people whose network blocks Tor. It is not an exit relay."
date: 2026-12-16 00:45:03 +0000
tags: ["tor", "privacy", "linux", "tutorial"]
canonical_url: "https://phantomvps.com/blog/tor-bridge-one-command-install"
---
This free script sets up a Tor obfs4 bridge: a private entry point for people whose network blocks Tor. A bridge is not an exit relay. It is new (beta): read it first.

## Requirements and run

Ubuntu 22.04/24.04 or Debian 12/13 with root access, at any provider. Download, compare the SHA-256 (`bb82f56f5d24e6796ab39d990f3425ff722df15a27c6004d70b888d1ecf43a72`), read it, then run:

```bash
wget https://phantomvps.com/blog/tor-bridge.sh
sha256sum tor-bridge.sh
less tor-bridge.sh
sudo CONTACT="you@example.org" bash tor-bridge.sh
```

## What it changes

- Installs tor and obfs4proxy from your distribution
- Replaces /etc/tor/torrc and keeps a copy of the old one
- Opens its two TCP ports in ufw only if ufw is already on
- Needs a contact address (CONTACT), which becomes public

## Good to know

- Allow TCP 9001 and 8443 in your provider's firewall too
- Check the log for the reachability test: journalctl -u tor@default
- Check that your provider allows Tor bridges and that you have enough monthly traffic

## Where to run it

Need a server? See our [Instant VPS plans](https://phantomvps.com/products/fast-vps): no ID documents, pay with Monero or Bitcoin. Use them within our [acceptable use policy](https://phantomvps.com/aup).

## Questions and answers

**Is a bridge an exit node?**
No. Traffic does not leave to the internet from your address.

**Where is my bridge line?**
In /var/lib/tor/pt_state/obfs4_bridgeline.txt.

**Is it tested?**
It is a beta. Please report problems to support@phantomvps.com.

**Does it work on other providers?**
Yes, on any server with a supported system and root access.

## The whole script

```bash
#!/usr/bin/env bash
# Set up a Tor obfs4 bridge (a private entry point for people whose network blocks Tor). NOT an exit relay.
# Ubuntu 22.04/24.04, Debian 12/13. Guide: https://phantomvps.com/blog/tor-bridge-one-command-install
# Status: BETA. Use it on a fresh server and read it before you run it. Problems: support@phantomvps.com
#
#   sudo CONTACT="you@example.org" bash tor-bridge.sh
#
# Settings (environment): CONTACT (required, becomes public), OR_PORT (9001), OBFS4_PORT (8443), NICKNAME (random).
# It replaces /etc/tor/torrc (a copy is kept as torrc.before-bridge). No telemetry.
set -euo pipefail
die() { echo "Error: $*" >&2; exit 1; }
port_ok() { [[ "$1" =~ ^[0-9]{4,5}$ ]] && [ "$1" -ge 1024 ] && [ "$1" -le 65535 ]; }
main() {
  [ "$(id -u)" -eq 0 ] || die "run this as root (sudo bash tor-bridge.sh)"
  . /etc/os-release
  case "${ID}:${VERSION_ID:-}" in
    ubuntu:22.04|ubuntu:24.04|debian:12|debian:13) ;;
    *) die "supported: Ubuntu 22.04/24.04 and Debian 12/13 (this is ${PRETTY_NAME:-unknown})" ;;
  esac
  local or=${OR_PORT:-9001} ob=${OBFS4_PORT:-8443} contact=${CONTACT:-} nick=${NICKNAME:-bridge$RANDOM$RANDOM} torrc=/etc/tor/torrc
  [[ "$contact" =~ ^[A-Za-z0-9._+@\ -]{5,100}$ ]] || die 'set CONTACT, for example: sudo CONTACT="you@example.org" bash tor-bridge.sh'
  port_ok "$or" && port_ok "$ob" && [ "$or" != "$ob" ] || die "OR_PORT and OBFS4_PORT: two different ports from 1024 to 65535"
  [[ "$nick" =~ ^[A-Za-z0-9]{1,19}$ ]] || die "NICKNAME: 1-19 letters or digits"
  [ ! -e "$torrc.before-bridge" ] || die "this script already ran here; nothing changed"
  export DEBIAN_FRONTEND=noninteractive
  apt-get update -q
  apt-get install -y -q tor obfs4proxy
  cp -p "$torrc" "$torrc.before-bridge"
  cat >"$torrc" <<CONF
BridgeRelay 1
ORPort $or
ExitRelay 0
SocksPort 0
ServerTransportPlugin obfs4 exec /usr/bin/obfs4proxy
ServerTransportListenAddr obfs4 0.0.0.0:$ob
ExtORPort auto
ContactInfo $contact
Nickname $nick
CONF
  tor --verify-config -f "$torrc" >/dev/null || { cp -p "$torrc.before-bridge" "$torrc"; rm -f "$torrc.before-bridge"; die "tor rejected the settings; old file restored"; }
  if command -v ufw >/dev/null && ufw status | grep -q '^Status: active'; then
    ufw allow "$or/tcp" >/dev/null
    ufw allow "$ob/tcp" >/dev/null
    echo "ufw is active: opened TCP $or and $ob."
  fi
  systemctl enable tor
  systemctl restart tor@default
  echo
  echo "Done. Allow TCP $or and $ob in your provider's firewall too."
  echo "Check:  journalctl -u tor@default -n 50   (look for 'reachable from the outside')"
  echo "Your bridge line (appears after a minute): /var/lib/tor/pt_state/obfs4_bridgeline.txt"
}
# The whole file is read before anything runs, so a half-finished download does nothing.
main "$@"
```

This is our own project (we are the PhantomVPS team). It works with any provider.

Pay privately: [Monero VPS](https://phantomvps.com/monero-vps) and [no-KYC VPS hosting](https://phantomvps.com/no-kyc-vps), no ID documents.
