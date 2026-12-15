---
layout: post
title: "Fail2ban one-command SSH protection (beta)"
description: "Block SSH password guessing on Ubuntu or Debian with Fail2ban, set up by one short script that does not touch your SSH settings."
date: 2026-12-15 16:45:02 +0000
tags: ["security", "linux", "ssh", "tutorial"]
canonical_url: "https://phantomvps.com/blog/fail2ban-one-command-install"
---
This free script installs Fail2ban and protects SSH on the ports your server really uses. It is new (beta): read it first.

## Requirements and run

Ubuntu 22.04/24.04 or Debian 12/13 with root access, at any provider. Download, compare the SHA-256 (`60d38f27c35c186cb02d89270267c01420841585f6275e2e849adf641d8eb5bd`), read it, then run:

```bash
wget https://phantomvps.com/blog/fail2ban.sh
sha256sum fail2ban.sh
less fail2ban.sh
sudo bash fail2ban.sh
```

## What it changes

- Installs fail2ban
- Writes one file: /etc/fail2ban/jail.d/sshd-local.local
- Bans an address for 1 hour after 5 failures in 10 minutes (adjustable)
- Does not change SSH settings or passwords

## Good to know

- Fail2ban slows down guessing; SSH keys are still the stronger protection
- With sudo, your own address may not be detected; add it to ignoreip if you want it never banned
- Unban with: fail2ban-client set sshd unbanip ADDRESS

## Where to run it

Need a server? See our [Instant VPS plans](https://phantomvps.com/products/fast-vps): no ID documents, pay with Monero or Bitcoin. Use them within our [acceptable use policy](https://phantomvps.com/aup).

## Questions and answers

**Can it lock me out?**
Repeated wrong logins from your address get it banned for the ban time. Your provider console still works.

**How do I change the limits?**
Set MAXRETRY, BANTIME or FINDTIME when running it.

**Is it tested?**
It is a beta. Please report problems to support@phantomvps.com.

**Does it work on other providers?**
Yes, on any server with a supported system and root access.

## The whole script

```bash
#!/usr/bin/env bash
# Protect SSH against password guessing with Fail2ban. Ubuntu 22.04/24.04, Debian 12/13.
# Guide: https://phantomvps.com/blog/fail2ban-one-command-install
# Status: BETA. Read it before you run it. Problems: support@phantomvps.com
# It does NOT change your SSH settings or passwords. It writes one file: /etc/fail2ban/jail.d/sshd-local.local
# Settings (environment): MAXRETRY (5), BANTIME (1h), FINDTIME (10m). No telemetry.
set -euo pipefail
die() { echo "Error: $*" >&2; exit 1; }
main() {
  [ "$(id -u)" -eq 0 ] || die "run this as root (sudo bash fail2ban.sh)"
  . /etc/os-release
  case "${ID}:${VERSION_ID:-}" in
    ubuntu:22.04|ubuntu:24.04|debian:12|debian:13) ;;
    *) die "supported: Ubuntu 22.04/24.04 and Debian 12/13 (this is ${PRETTY_NAME:-unknown})" ;;
  esac
  local jail=/etc/fail2ban/jail.d/sshd-local.local maxretry=${MAXRETRY:-5} bantime=${BANTIME:-1h} findtime=${FINDTIME:-10m} port me
  [[ "$maxretry" =~ ^[0-9]{1,3}$ ]] || die "MAXRETRY must be a number"
  [[ "$bantime" =~ ^[0-9]+[smhdw]?$ && "$findtime" =~ ^[0-9]+[smhdw]?$ ]] || die "BANTIME / FINDTIME look like 10m, 1h, 1d"
  [ ! -e "$jail" ] || die "$jail already exists; nothing changed"
  port=$(sshd -T 2>/dev/null | awk '$1=="port"{print $2}' | paste -sd, - || true)
  [ -n "$port" ] || port=22
  me=${SSH_CLIENT:-}
  me=${me%% *}
  export DEBIAN_FRONTEND=noninteractive
  apt-get update -q
  apt-get install -y -q fail2ban python3-systemd
  cat >"$jail" <<CONF
[sshd]
enabled = true
port = $port
backend = systemd
maxretry = $maxretry
findtime = $findtime
bantime = $bantime
ignoreip = 127.0.0.1/8 ::1${me:+ $me}
CONF
  chmod 644 "$jail"
  fail2ban-client -t >/dev/null || { rm -f "$jail"; die "fail2ban rejected the settings; file removed"; }
  systemctl enable fail2ban
  systemctl restart fail2ban
  sleep 3
  fail2ban-client status sshd || die "the sshd jail did not start: journalctl -u fail2ban"
  echo
  echo "Done. SSH port(s) $port are protected.${me:+ Your current address $me is never banned.}"
  echo "Unban an address: fail2ban-client set sshd unbanip ADDRESS"
}
# The whole file is read before anything runs, so a half-finished download does nothing.
main "$@"
```

This is our own project (we are the PhantomVPS team). It works with any provider.

Pay privately: [Monero VPS](https://phantomvps.com/monero-vps) and [no-KYC VPS hosting](https://phantomvps.com/no-kyc-vps), no ID documents.
