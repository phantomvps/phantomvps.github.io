---
layout: post
title: "Forex VPS with USDT, no ID: MetaTrader 4 and 5 on Windows"
description: "A Windows VPS for MetaTrader 4 and 5 from $7.99 a month, paid in USDT, Bitcoin or Monero. No ID documents. How to size it and set it up."
date: 2026-12-17 00:45:02 +0000
tags: ["forex", "trading", "windows", "vps"]
canonical_url: "https://dev.to/phantomvps/forex-vps-with-usdt-no-id-metatrader-4-and-5-on-windows-3jle"
---
Expert Advisors trade only while the MetaTrader terminal is running. A forex VPS keeps the terminal open day and night, so your EAs keep working when your own computer is off. This guide shows how to pick the size, pay in USDT and set the terminal up. We are PhantomVPS and the plans below are ours. We are not a broker and give no trading advice.

## Which plan for how many terminals?

| Terminals | Plan | vCPU / RAM / NVMe | Per month |
|---|---|---|---|
| 1 or 2 | Instant 1-2 | 1 / 2 GB / 20 GB | $7.99 |
| several terminals and EAs | Instant 2-4 | 2 / 4 GB / 40 GB | $15.99 |
| many charts or a lot of history data | Instant 4-8 | 4 / 8 GB / 60 GB | $31.99 |

Windows is included at no extra cost. Instant 1-2 runs Windows 10 or Windows Server 2012 R2 to 2022. From Instant 2-4 you can also choose Windows 11 and Windows Server 2025.

These plans are in the United States. For a European broker there is VPS Europe in Amsterdam: NVMe 2-4 at $17.60 a month, with Windows Server 2022 (evaluation edition).

## Check the distance to your broker first

What counts is the delay between the VPS and your broker's trade server, not between the VPS and your home. Ask your broker in which city its trade server is. Our [network page](https://phantomvps.com/network?ref=github-pages) has test IP addresses you can ping. After you install MetaTrader, the delay is shown at the bottom right of the terminal. We do not promise a number, because it depends on your broker.

## Order and pay with USDT

1. Choose the plan and a Windows version on the [Forex VPS page](https://phantomvps.com/forex-vps?ref=github-pages).
2. Sign up with one click (you get an access key, no email needed) or with an email address. No ID documents and no phone number.
3. On the invoice, choose USDT and the network: Solana or BNB Smart Chain without an extra fee from us, or TRON with a 3 USD fee.
4. Send exactly the amount shown, on that same network. The rate is locked for 3 hours.
5. About 5 minutes after the payment is confirmed the server is set up. Windows can take a few minutes more. The login details are on your service page.

Bitcoin, Monero, Litecoin, USDC, SOL and TRX work too, and from $20 you can pay by card through MoonPay.

## Set up MetaTrader so it stays on

1. Connect with Remote Desktop as Administrator and change the password.
2. Install the terminal from your broker's website and log in to your trading account.
3. Add your EA, turn on algorithmic trading and check the Experts and Journal tabs for errors.
4. Put a shortcut to the terminal in the startup folder (Win+R, then `shell:startup`).
5. Close the Remote Desktop window with the X. **Do not sign out**: signing out closes your programs, while disconnecting leaves them running.
6. Restart the server once while no trade is open, sign in again and check that the terminal comes back.

The startup folder runs after a user signs in. After an unexpected restart, connect once and check the terminal.

## Keep it safe

- Allow port 3389 only from your own IP address, if it does not change.
- Save your EA files and settings somewhere else. Backups are not included.
- Use a demo account for the first days on the new server.

## Questions and answers

**Can I get a forex VPS without ID verification?**
With us, yes: no ID documents and no phone number. Your broker has its own rules.

**Can I run MT4 and MT5 on the same VPS?**
Yes, they are separate programs. For both together with several charts, take 4 GB RAM or more.

**Does the VPS keep trading when my computer is off?**
Yes, as long as the terminal is running and you disconnected instead of signing out.

**Can I move to a bigger plan later?**
Yes, VPS USA plans can be upgraded from the service page.

More detail is in our [Forex VPS page](https://phantomvps.com/forex-vps?ref=github-pages).
