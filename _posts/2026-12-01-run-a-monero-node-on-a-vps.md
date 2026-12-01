---
layout: post
title: "Run your own Monero node on a VPS: pruned vs full, ports, config and systemd"
description: "Verified monerod download, a pruned node under systemd, a restricted RPC port for your wallets, and firewall rules. Ubuntu 24.04 / Debian 12."
date: 2026-12-01 16:45:05 +0000
tags: ["monero", "linux", "privacy", "selfhosted"]
canonical_url: "https://dev.to/phantomvps/run-your-own-monero-node-on-a-vps-pruned-vs-full-ports-config-and-systemd-579b"
---
A Monero wallet has to ask a node about the blockchain. If that node belongs to someone else, they see your wallet's IP address and when it syncs. Running your own node on a VPS fixes that, helps the network, and gives you a reliable endpoint for every wallet you own.

This guide sets up `monerod` on **Ubuntu 24.04** or **Debian 12**: verified download, a dedicated user, a config file, systemd, and a restricted RPC port for your wallets.

## Pruned or full?

| | Full node | Pruned node |
|---|---|---|
| Stores | The entire blockchain | About one third of it |
| Validates everything | Yes | Yes |
| Serves full history to other nodes | Yes | Partially |
| Good for your own wallets | Yes | Yes |

A pruned node verifies every block and transaction just like a full node; it discards most of the old ring signature data after checking it. For a personal node on a VPS, **pruned is the usual choice**. The blockchain keeps growing, so check its current size before you order and leave generous headroom.

**Sizing rule of thumb:** 2 vCPU, 4 GB RAM, NVMe storage. Disk speed matters most for the initial sync; on slow storage it can take days instead of hours.

## 1. Prepare the system

```bash
apt update
apt install -y curl bzip2 gnupg ufw
useradd --system --home-dir /var/lib/monero --create-home --shell /usr/sbin/nologin monero
mkdir -p /etc/monero
```

## 2. Download and verify monerod

Always verify. The release hashes are signed by the Monero maintainer binaryFate.

```bash
cd /tmp
curl -fL -o monero-linux-x64.tar.bz2 https://downloads.getmonero.org/cli/linux64
curl -fLO https://www.getmonero.org/downloads/hashes.txt
curl -fLO https://raw.githubusercontent.com/monero-project/monero/master/utils/gpg_keys/binaryfate.asc

gpg --show-keys binaryfate.asc
```

The fingerprint must be:

```
81AC 591F E9C4 B65C 5806  AFC3 F0AF 4D46 2A0B DF92
```

Then import it and check the signature and the hash:

```bash
gpg --import binaryfate.asc
gpg --verify hashes.txt          # look for "Good signature from binaryFate"

grep "$(sha256sum monero-linux-x64.tar.bz2 | cut -d' ' -f1)" hashes.txt
```

The last command must print the line for `monero-linux-x64-v....tar.bz2`. No output means the file does not match: stop and download again. (A "not certified with a trusted signature" warning from gpg is normal; the fingerprint check above is what matters.)

Install the binaries:

```bash
tar -xjf monero-linux-x64.tar.bz2
install -m 0755 monero-x86_64-linux-gnu-*/monerod /usr/local/bin/
monerod --version
```

## 3. Configuration

`monerod` reads a config file with the same option names as the command line, written as `key=value` without the leading dashes:

```bash
cat > /etc/monero/monerod.conf <<'EOF'
# storage
data-dir=/var/lib/monero
prune-blockchain=1
sync-pruned-blocks=1

# p2p: other nodes connect here
p2p-bind-ip=0.0.0.0
p2p-bind-port=18080
out-peers=32
in-peers=64
no-igd=1
enable-dns-blocklist=1

# full RPC: local only, for admin commands
rpc-bind-ip=127.0.0.1
rpc-bind-port=18081

# restricted RPC: safe subset, for your wallets
rpc-restricted-bind-ip=0.0.0.0
rpc-restricted-bind-port=18089

# not needed for a wallet node
no-zmq=1

# logging
log-file=/var/lib/monero/monerod.log
log-level=0
max-log-file-size=10485760
EOF
```

Notes:

- `prune-blockchain` must be set **before the first sync**. Converting a full node later works but is slow.
- `sync-pruned-blocks` downloads already-pruned data where possible, which saves bandwidth.
- Port **18081** gives full control of the daemon. Keep it on `127.0.0.1`.
- Port **18089** is the restricted RPC: wallets can sync and send through it, but it does not expose admin commands. This is the port you point wallets at.
- To cap bandwidth, add `limit-rate-up=` and `limit-rate-down=` (in kB/s).

## 4. systemd service

```bash
cat > /etc/systemd/system/monerod.service <<'EOF'
[Unit]
Description=Monero daemon
After=network-online.target
Wants=network-online.target

[Service]
User=monero
Group=monero
ExecStart=/usr/local/bin/monerod --config-file=/etc/monero/monerod.conf --non-interactive
Restart=on-failure
RestartSec=30
TimeoutStopSec=120
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full
ProtectHome=true

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now monerod
```

`--non-interactive` stops `monerod` from waiting for console input, which a service has none of. The long `TimeoutStopSec` gives the database time to close cleanly.

## 5. Firewall

```bash
ufw allow 18080/tcp                              # p2p, helps the network
ufw allow from YOUR_HOME_IP to any port 18089 proto tcp
ufw status
```

If your home IP changes often, skip the 18089 rule and use an SSH tunnel instead (below). If you want to run a public node for others, open 18089 to everyone; the restricted RPC is designed for that.

## 6. Watch the sync

```bash
monerod status
journalctl -u monerod -f
tail -f /var/lib/monero/monerod.log
```

`monerod status` talks to the local RPC on 18081 and shows the height, the sync percentage and the peer count. The first sync takes hours to days depending on disk and bandwidth. **Let it finish before you rely on it.**

## 7. Point your wallets at it

**Command-line wallet, through the restricted port:**

```bash
monero-wallet-cli --wallet-file mywallet --daemon-address NODE_IP:18089
```

**Through an SSH tunnel** (no open RPC port at all; works from any network):

```bash
ssh -N -L 18089:127.0.0.1:18089 user@NODE_IP
# then, in another terminal or in your GUI wallet:
monero-wallet-cli --wallet-file mywallet --daemon-address 127.0.0.1:18089
```

In desktop and mobile wallets, look for the node or daemon setting and add a custom node with your server's address and port 18089.

## Maintenance

- **Updates:** when a new release appears, repeat step 2, then `systemctl restart monerod`. Before network upgrades, updating is mandatory, so follow release announcements.
- **Disk:** `df -h /var/lib/monero` once a month.
- **Health check:** `monerod status` should show a recent height and a healthy number of connections.
- **Logs:** with `log-level=0` the log stays small; raise it temporarily only when debugging.

## Troubleshooting

| Problem | Check |
|---|---|
| Very slow sync | Disk speed (`iostat -x 5`), RAM pressure, low peer count |
| Wallet cannot connect | ufw rule for 18089, correct IP, `ss -tlnp \| grep 18089` |
| Service restarts in a loop | `journalctl -u monerod -n 100`; permissions on `/var/lib/monero` |
| Database errors after a hard crash | Stop the service, move `/var/lib/monero/lmdb` aside and resync from scratch |

## Where to run it

I work with PhantomVPS. Our [Monero node VPS page](https://phantomvps.com/monero-node-vps?ref=github-pages) covers plan sizing; full, pruned and remote nodes for Monero, Bitcoin and Litecoin are listed as allowed uses. You can pay with Monero, which is the most private option we offer, or with Bitcoin, Litecoin, USDT, USDC, SOL or TRX. Sign-up needs an email address and a password, no ID documents and no phone number. NVMe VPS plans make the initial sync noticeably faster. The setup above works on any Ubuntu or Debian server.
