---
layout: post
title: "Docker one-command install script (beta)"
description: "Install Docker Engine and the Compose plugin on Ubuntu or Debian from Docker's own repository with one short, readable script."
date: 2026-12-15 00:45:02 +0000
tags: ["docker", "linux", "devops", "tutorial"]
canonical_url: "https://phantomvps.com/blog/docker-one-command-install"
---
This free script installs Docker Engine and Docker Compose from Docker's official apt repository. It is new (beta): use it on a fresh server and read it first.

## Requirements and run

Ubuntu 22.04/24.04 or Debian 12/13 with root access, at any provider. Download, compare the SHA-256 (`35847de6d5e7154ac80b7bb28e934c5d794fb6404f9509a853f537f701aa1681`), read it, then run:

```bash
wget https://phantomvps.com/blog/docker.sh
sha256sum docker.sh
less docker.sh
sudo bash docker.sh
```

## What it changes

- Adds Docker's signing key and apt repository
- Installs docker-ce, the CLI, containerd, Buildx and the Compose plugin
- Starts Docker and enables it at boot
- Stops without changes if Docker is already installed

## Good to know

- Ports published by containers are not filtered by ufw; bind to 127.0.0.1 unless a port must be public
- Run containers as a non-root user where you can
- Adding a user to the docker group gives that user root-level power

## Where to run it

Need a server? See our [Instant VPS plans](https://phantomvps.com/products/fast-vps): no ID documents, pay with Monero or Bitcoin. Use them within our [acceptable use policy](https://phantomvps.com/aup).

## Questions and answers

**Does it replace an existing Docker?**
No. If a docker command exists, it stops and changes nothing.

**Where do the packages come from?**
From download.docker.com, Docker's own repository.

**Is it tested?**
It is a beta. Please report problems to support@phantomvps.com.

**Does it work on other providers?**
Yes, on any server with a supported system and root access.

## The whole script

```bash
#!/usr/bin/env bash
# Install Docker Engine + Compose plugin from Docker's own apt repository.
# Ubuntu 22.04/24.04, Debian 12/13. Guide: https://phantomvps.com/blog/docker-one-command-install
# Status: BETA. Use it on a fresh server and read it before you run it. Problems: support@phantomvps.com
# No telemetry. Network use: download.docker.com and your distribution's apt mirrors.
set -euo pipefail
die() { echo "Error: $*" >&2; exit 1; }
main() {
  [ "$(id -u)" -eq 0 ] || die "run this as root (sudo bash docker.sh)"
  . /etc/os-release
  case "${ID}:${VERSION_ID:-}" in
    ubuntu:22.04|ubuntu:24.04|debian:12|debian:13) ;;
    *) die "supported: Ubuntu 22.04/24.04 and Debian 12/13 (this is ${PRETTY_NAME:-unknown})" ;;
  esac
  command -v docker >/dev/null && die "docker is already installed; nothing changed"
  export DEBIAN_FRONTEND=noninteractive
  apt-get update -q
  apt-get install -y -q ca-certificates curl
  install -m 0755 -d /etc/apt/keyrings
  curl -fsSL "https://download.docker.com/linux/$ID/gpg" -o /etc/apt/keyrings/docker.asc
  chmod a+r /etc/apt/keyrings/docker.asc
  echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/$ID $VERSION_CODENAME stable" >/etc/apt/sources.list.d/docker.list
  apt-get update -q
  apt-get install -y -q docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
  systemctl enable --now docker
  docker --version
  docker compose version
  echo
  echo "Done. Note: ports published by containers are NOT filtered by ufw. Bind to 127.0.0.1 unless a port must be public."
}
# The whole file is read before anything runs, so a half-finished download does nothing.
main "$@"
```

This is our own project (we are the PhantomVPS team). It works with any provider.

Pay privately: [Monero VPS](https://phantomvps.com/monero-vps) and [no-KYC VPS hosting](https://phantomvps.com/no-kyc-vps), no ID documents.
