---
layout: post
title: "Linux server monitoring on a VPS: htop, btop, glances and Netdata, and how to read them"
description: "What htop, btop, glances, iostat, ss and Netdata actually tell you about a VPS: load vs CPU, steal time, disk waits, and safe dashboards over SSH."
date: 2026-12-12 16:45:01 +0000
tags: ["linux", "monitoring", "devops", "sysadmin"]
canonical_url: "https://dev.to/phantomvps/linux-server-monitoring-on-a-vps-htop-btop-glances-and-netdata-and-how-to-read-them-f6h"
---
"The server is slow" can mean CPU, memory, disk, network, or the host your VPS shares hardware with. Each tool below answers one of those questions well. This guide shows which to reach for, what the numbers mean, and how to run the web dashboards without exposing them to the internet.

Everything here works on Ubuntu 24.04 and Debian 12.

## Install the basics

```bash
sudo apt update
sudo apt install -y htop btop glances sysstat iotop nethogs iftop
```

All of these are in the standard repositories (`universe` on Ubuntu). `sysstat` provides `iostat`, `mpstat` and `sar`.

## First, three numbers everyone misreads

**Load average** (`uptime`, top line of htop) is the number of tasks running *or waiting* (for CPU or for uninterruptible disk I/O), averaged over 1, 5 and 15 minutes. Compare it to the core count:

```bash
nproc
uptime
```

A load of 4 on 4 vCPUs is fully busy; on 1 vCPU it means a queue. High load with low CPU usage almost always means processes stuck waiting for disk.

**Steal time** (`st`) is the share of time your virtual CPU wanted to run but the hypervisor gave the physical core to something else. You see it in `top`, `vmstat` and htop (enable it under F2, Display options, "Detailed CPU time"). A few percent is normal on shared virtual servers; sustained double digits mean you are short of real CPU, and no tuning inside the VM fixes that. A larger plan or a dedicated server does.

**Available memory** is what matters, not "free". Linux uses spare RAM for page cache:

```bash
free -h
#        total   used   free   shared  buff/cache   available
# Mem:   3.8Gi   1.1Gi  210Mi  12Mi    2.5Gi        2.4Gi
```

210 MB "free" here is fine: 2.4 GB is available. Worry when `available` approaches zero and swap usage keeps climbing.

## htop: the everyday view

`htop` shows per-core bars, memory, swap, load and a sortable process list. The keys worth learning:

- `F6` sort (by `PERCENT_CPU`, `PERCENT_MEM`, `IO_RATE`)
- `t` tree view, to see which parent spawned the busy workers
- `F4` filter by name
- `F9` send a signal to the selected process

Colors in the CPU bar: green is user, red is kernel, and with detailed CPU time enabled, light blue is low priority, grey is I/O wait and a separate color shows steal.

## btop: the same, plus disks and network

`btop` adds per-disk throughput and per-interface network graphs on one screen. It is the fastest way to see *which* resource is pegged. Press `m` to cycle layouts, `f` to filter processes, `Esc` for the menu. On a small VPS, raise the update interval in the options to 2000 ms or more to keep its own overhead low.

## glances: everything at once, optionally in a browser

`glances` packs CPU, memory, load, disk I/O, filesystem usage, network, sensors and top processes into one terminal screen, with color-coded warnings.

It also has a web mode. Bind it to localhost and reach it through SSH, never on the public IP:

```bash
glances -w --bind 127.0.0.1
# default port 61208
```

On your laptop:

```bash
ssh -L 61208:127.0.0.1:61208 you@YOUR_SERVER_IP
# open http://127.0.0.1:61208
```

On some distribution versions the web UI needs an extra Python package; if it refuses to start, the error message names the missing module.

## Disk: iostat and iotop

When load is high but CPU is idle, check the disks:

```bash
iostat -xz 2
```

Read these columns per device:

- `r_await` / `w_await`: average milliseconds per read/write. On NVMe, single-digit values are normal; tens or hundreds mean contention.
- `%util`: how often the device was busy. On NVMe it can show near 100% while still having headroom, so trust latency over `%util`.
- `aqu-sz`: average queue length. Persistently above a few means requests pile up.

Then find *who* is doing the I/O:

```bash
sudo iotop -oPa
# -o only active, -P processes not threads, -a accumulated totals
```

## Network: ss, nethogs, iftop

```bash
ss -s                    # connection counts by state
sudo ss -tulpn           # what is listening, and which process owns it
ss -tn state established '( dport = :443 or sport = :443 )' | wc -l
```

Bandwidth per process and per remote host:

```bash
sudo nethogs eth0        # per process
sudo iftop -i eth0 -P    # per connection, with ports
```

Replace `eth0` with your interface (`ip -brief link`). `sudo ss -tulpn` is also the quickest security check there is: anything listening on `0.0.0.0` or `[::]` that you did not expect deserves a look.

## History: sar

The live tools show now. `sar` (from sysstat) records history every 10 minutes once enabled:

```bash
sudo dpkg-reconfigure sysstat      # answer "Yes" (sets ENABLED="true" in /etc/default/sysstat)
sudo systemctl enable --now sysstat
```

Next day you can ask "what happened at 03:00?":

```bash
sar -u -s 02:30:00 -e 03:30:00     # CPU, including %steal
sar -r                             # memory
sar -d -p                          # disks
sar -n DEV                         # network
```

## Netdata: per-second dashboards, kept private

Netdata collects hundreds of metrics per second with almost no configuration and ships with sensible alerts. Install it with the official kickstart script, which sets up Netdata's own package repository:

```bash
wget -O /tmp/netdata-kickstart.sh https://get.netdata.cloud/kickstart.sh
less /tmp/netdata-kickstart.sh
sudo sh /tmp/netdata-kickstart.sh --release-channel stable --disable-telemetry
```

Notes on the flags:

- `--disable-telemetry` opts out of usage statistics.
- No `--claim-token` means the node is not connected to Netdata Cloud. The local dashboard works without it.
- The script enables daily automatic updates by default; `--no-updates` turns that off if you prefer to update through your own process.

By default the dashboard listens on port 19999 on all interfaces. Restrict it to localhost:

```bash
sudo /etc/netdata/edit-config netdata.conf
```

```ini
[web]
    bind to = 127.0.0.1
```

```bash
sudo systemctl restart netdata
sudo ss -tlnp | grep 19999      # should show 127.0.0.1:19999 only
```

Then use an SSH tunnel, as with glances:

```bash
ssh -L 19999:127.0.0.1:19999 you@YOUR_SERVER_IP
# open http://127.0.0.1:19999
```

**Cost:** Netdata is efficient for what it does, but it is not free. Check its footprint after an hour:

```bash
ps -o rss,pcpu,cmd -C netdata
```

On a 1 GB VPS that may be a noticeable share of RAM; there, `sar` plus btop on demand is often the better trade. On 2 GB and up, Netdata is usually worth it.

## A quick triage routine

1. `uptime` and `nproc`: is load above the core count?
2. `vmstat 2 5`: look at `us`, `sy`, `wa` (I/O wait) and `st` (steal).
3. High `wa`: `iostat -xz 2`, then `sudo iotop -oPa`.
4. High `st`: the host is busy; consider more or dedicated cores.
5. `free -h`: is `available` near zero, is swap growing?
6. `sudo ss -tulpn` and `nethogs`: unexpected listeners or traffic?
7. `journalctl -p warning -b`: anything the kernel or services complained about.

## Where this fits

On a fresh server, set up monitoring right after the basic hardening, while you still know what "normal" looks like. I work with PhantomVPS; if you want a step back to the very basics, our guide on [checking CPU, memory and disk on a VPS](https://phantomvps.com/blog/check-cpu-memory-disk-on-a-vps?ref=github-pages) covers the first commands to run on a new server.
