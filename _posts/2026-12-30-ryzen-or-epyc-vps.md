---
layout: post
title: "Ryzen or EPYC for a VPS? How to choose, with prices"
description: "What the processor name on a VPS plan tells you, which jobs like fast cores and which like many cores, and how to check it yourself in two minutes."
date: 2026-12-30 18:45:03 +0000
tags: ["linux", "devops", "cloud", "hosting"]
canonical_url: "https://phantomvps.com/ryzen-vps"
---
Most VPS plans list cores, memory and disk, and say little about the processor. It is worth a look, because two plans with the same numbers can feel very different.

We run both AMD Ryzen and AMD EPYC servers, so here is the short version we give customers.

## Take Ryzen when one thing has to be quick

Some programs do most of their work on one core. More cores won't help them much, a faster core will. Common cases:

- a Minecraft server, where the main game loop runs on one thread
- a trading terminal such as MetaTrader, where each Expert Advisor runs in its own single thread
- PHP pages, where every request is handled by one process from start to end

## Take EPYC when many things run at once

EPYC is AMD's server family. Plans built on it usually give you more cores for the same money. That suits:

- a Docker host with ten or twenty containers
- PostgreSQL or MySQL with many connections
- build and test jobs that run in parallel

## The same money, two ways

These are our own monthly prices on 30 December 2026:

| Plan | Cores | Memory | NVMe | Price |
|---|---|---|---|---|
| Ryzen 2-8 | 2 | 8 GB DDR5 | 80 GB | $27.99 |
| Epyc 4-8 | 4 | 8 GB DDR4 | 80 GB | $24.99 |
| Ryzen 4-16 | 4 | 16 GB DDR5 | 160 GB | $54.99 |
| Epyc 6-16 | 6 | 16 GB DDR4 | 160 GB | $44.99 |

Same memory and disk. You choose between quicker cores and more of them.

## Check it on your own server

See which processor you got:

```bash
lscpu | grep -E "Model name|^CPU\(s\)"
```

Some hosts hide the exact model behind a general name. A quick test tells you more than the name does:

```bash
sudo apt install -y sysbench
sysbench cpu --threads=1 --time=10 run | grep "events per second"
sysbench cpu --threads=$(nproc) --time=10 run | grep "events per second"
```

The first number is one core, the second is all of them together. Run it on your current server too and compare the two results. If your program is slow while one core sits at 100% in `htop`, look at the first number. If all cores are busy, look at the second.

## And pick the city first

A fast processor can't make up for distance. If your users or your broker are in London, a server in London will usually feel quicker than a stronger one across the ocean.

Our Ryzen and EPYC plans are in New York (Buffalo), Chicago and London, from $15.95 a month, and you can pay with crypto or card: [Ryzen and EPYC VPS plans](https://phantomvps.com/ryzen-vps).
