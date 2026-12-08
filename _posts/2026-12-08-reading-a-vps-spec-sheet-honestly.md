---
layout: post
title: "How to read a VPS spec sheet: vCPU, RAM, NVMe and bandwidth, and how to measure them in your first hour"
description: "What vCPU, NVMe, port speed and traffic really mean on a VPS plan, plus the exact commands (fio, iperf3, steal time) to check what you got."
date: 2026-12-08 00:45:11 +0000
tags: ["linux", "devops", "performance", "cloud"]
canonical_url: "https://dev.to/phantomvps/how-to-read-a-vps-spec-sheet-vcpu-ram-nvme-and-bandwidth-and-how-to-measure-them-in-your-first-4j5j"
---
Two VPS plans can show the same "2 vCPU, 4 GB RAM, 80 GB NVMe" and behave very differently. A spec sheet is a set of promises written in shorthand. This guide explains what each line actually means and gives you the commands to measure your server in the first hour, while you can still change your mind.

## vCPU: a share of a thread, not a core

A **vCPU** is one virtual processor presented to your VM. On the host it is usually one hardware thread, and with SMT (Hyper-Threading) two threads share one physical core. A plan that says "2 vCPU" typically means two threads' worth of scheduling time on a shared machine.

What matters in practice:

- **Shared vs dedicated.** Shared vCPUs are scheduled alongside other customers' VMs. Dedicated vCPUs are pinned or reserved for you. Shared is fine for most web apps, bots and VPNs; sustained CPU work (compiling, encoding, heavy databases) benefits from dedicated cores or a dedicated server.
- **CPU model and clock.** A modern high-clock core can do far more per vCPU than an old low-clock one. The sheet should name the CPU family; your VM will show it.
- **Steal time.** This is the time your VM wanted the CPU but the host gave it to someone else. It is the most honest single number about a shared host.

Check them:

```bash
lscpu | grep -E 'Model name|^CPU\(s\)|Thread|MHz'
nproc
systemd-detect-virt          # kvm, qemu, lxc, openvz ...
vmstat 1 10                  # last column "st" = steal %
```

In `top`, steal is the `st` value in the `%Cpu(s)` line. Occasional low single digits are normal on shared vCPUs. Sustained high steal while your own load is modest means the host is contended.

## Virtualization: KVM vs containers

`systemd-detect-virt` tells you what you are on. **KVM** gives you a real virtual machine with your own kernel: you can load kernel modules, run WireGuard natively, use Docker without restrictions and install any supported OS. **Container-based** virtualization (LXC, OpenVZ) shares the host kernel, which can limit what you can run. For anything beyond basic hosting, KVM is the safer choice.

## RAM

Check what you got and how it behaves:

```bash
free -h
cat /proc/meminfo | grep -E 'MemTotal|SwapTotal'
```

Leave headroom: the kernel uses free RAM as disk cache, which makes everything faster. A server that runs at 95% "used" with no cache left will feel slow long before it runs out. Plan for your peak, not your idle, and add a small swap file as a safety net against out-of-memory kills.

## Storage: NVMe vs SATA SSD, and why the device name lies

"NVMe" on a VPS describes the host's physical drives. Inside the VM, the disk usually appears as a virtio device (`/dev/vda`) or similar, whatever the backing hardware. Do not judge by the name. Measure.

```bash
lsblk -d -o NAME,SIZE,ROTA,MODEL
df -h /
```

Install fio and run three tests: random reads, random writes and sequential throughput. `--direct=1` bypasses the page cache so you measure the disk, not RAM.

```bash
sudo apt install -y fio
cd ~

# Random 4K reads (databases, package installs)
fio --name=randread --filename=fio.test --size=2G --direct=1 --ioengine=libaio \
    --rw=randread --bs=4k --iodepth=32 --numjobs=1 --runtime=30 --time_based --group_reporting

# Random 4K writes
fio --name=randwrite --filename=fio.test --size=2G --direct=1 --ioengine=libaio \
    --rw=randwrite --bs=4k --iodepth=32 --numjobs=1 --runtime=30 --time_based --group_reporting

# Sequential 1M reads (large files, backups)
fio --name=seqread --filename=fio.test --size=2G --direct=1 --ioengine=libaio \
    --rw=read --bs=1M --iodepth=8 --numjobs=1 --runtime=30 --time_based --group_reporting

rm -f fio.test
```

Read the `IOPS=` and `BW=` values, and the latency percentiles (`clat percentiles`). On a shared VPS you are looking for **consistency** as much as peak numbers: run the random read test a few times at different hours. Low and stable latency matters more for a database than a high sequential number.

Do not run long write benchmarks over and over: they wear the drives and disturb neighbors. One set of 30-second tests tells you what you need.

## Bandwidth: port speed, traffic and "fair use"

Three different things often hide behind one word:

| Term | Meaning |
|---|---|
| **Port speed** | maximum rate of the network link, e.g. 1 Gbit/s |
| **Traffic / transfer** | how much data per month is included, e.g. 2 TB |
| **Unmetered / fair use** | no hard monthly cap, but the terms define what counts as normal use |

Some helpful arithmetic:

- 1 Gbit/s is about 125 MB/s at most.
- 1 TB per month, spread evenly, is only about **3 Mbit/s** average (8 x 10^12 bits / 2.59 x 10^6 seconds).
- So a 1 Gbit/s port with 1 TB of traffic is a burst speed, not a sustained one.

Check whether traffic is counted **inbound + outbound or outbound only**, what happens at the cap (throttling or extra charges), and whether the port is shared.

Measure throughput with iperf3 against a server you control, ideally in the region your users are:

```bash
sudo apt install -y iperf3
# on the other machine: iperf3 -s
iperf3 -c OTHER_HOST -t 20            # upload from this VPS
iperf3 -c OTHER_HOST -t 20 -R         # download to this VPS
iperf3 -c OTHER_HOST -t 20 -P 4       # four parallel streams
```

For a rough public test, `sudo apt install -y speedtest-cli` then `speedtest-cli --secure`. Treat the result as an indication only; it depends heavily on the test server chosen.

## IPv4 and IPv6

Check what the plan includes: one IPv4 address, an IPv6 address or a whole /64, and whether you can set reverse DNS (needed for mail servers). Verify on the server:

```bash
ip -br addr
curl -4 -s https://ifconfig.co; echo
curl -6 -s https://ifconfig.co; echo
```

## Location: latency beats raw speed

For SSH, games, trading bots and VPNs, round-trip time to your users matters more than port speed. Before you buy, ping the provider's test IPs from where your users are, and look at loss as well as average time:

```bash
ping -c 20 TEST_IP
mtr -rwc 50 TEST_IP
```

## A first-hour checklist

Run this right after delivery and save the output:

```bash
lscpu | grep 'Model name'; nproc; free -h; df -h /
systemd-detect-virt
vmstat 1 10
# then the three fio tests and one iperf3 run
```

If something is clearly not what the plan says, raise it immediately, while any guarantee window is still open.

## About the author's side

I work with PhantomVPS. Its plan pages list the specifications, bandwidth and location of every plan before you order, the VPS plans run on KVM with NVMe storage and root access, new VPS orders have a 24-hour guarantee, and public [test IPs](https://phantomvps.com/network?ref=github-pages) let you check latency from your own connection first. If you want to run the commands above on a server paid in crypto, see the [crypto VPS page](https://phantomvps.com/crypto-vps?ref=github-pages).
