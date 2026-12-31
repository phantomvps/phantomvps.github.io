---
layout: post
title: "Dedicated CPU cores on a VPS: when they are worth the extra money"
description: "What dedicated cores change on a virtual server, a two-minute test for steal time, and what our dedicated AMD EPYC plans cost."
date: 2026-12-31 18:45:02 +0000
tags: ["linux", "devops", "cloud", "hosting"]
canonical_url: "https://phantomvps.com/products/dedicated-epyc-vps"
---
On most VPS plans the host lets several servers take turns on the same processor cores. That is fine for a website or a small bot, which sits idle most of the day. It gets annoying when your program is busy all the time.

With dedicated cores nobody else is scheduled on them. You still get a virtual server, so there is no waiting for someone to build a machine.

## Look at steal time first

Before you pay for anything, check the server you already have:

```bash
vmstat 1 10
```

The column to watch is `st`, on the right. It is the share of time your server wanted the CPU and had to wait for it. Run it while your program is working hard.

If it stays at 0 or 1, dedicated cores won't do much for you. If you often see 5 or more, you are waiting for other people's work.

`top` shows the same number at the end of the CPU line.

## Jobs that gain from it

- video encoding and other work that keeps every core full for hours
- build servers, where a queue of jobs waits behind the current one
- databases with steady traffic, because one slow moment holds up all the queries behind it
- game servers with players online around the clock

## Jobs that don't

A blog, a VPN for a few people, a chat bot, a test machine. Take a normal plan and keep the difference.

## What it costs with us

Our monthly prices on 30 December 2026, all on AMD EPYC 7B13:

| Cores | Memory | NVMe | Normal | Dedicated cores |
|---|---|---|---|---|
| 4 | 8 GB | 80 GB | $24.99 | $44.99 |
| 6 | 16 GB | 160 GB | $44.99 | $89.99 |
| 12 | 32 GB | 320 GB | $79.99 | $115.99 |
| 24 | 64 GB | 500 GB | $149.99 | $198.99 |

The gap gets smaller as the plan grows. At 12 cores you pay about 45% more, at 6 cores it is double.

You can pick New York (Buffalo), Chicago or London, run Linux or Windows Server, and pay with crypto or card: [EPYC plans with dedicated cores](https://phantomvps.com/products/dedicated-epyc-vps).
