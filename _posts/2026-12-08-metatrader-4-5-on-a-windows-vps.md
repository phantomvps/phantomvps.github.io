---
layout: post
title: "Run MetaTrader 4 or 5 on a Windows VPS 24/7: sizing, portable mode, autostart and latency"
description: "Keep MT4/MT5 and your Expert Advisors running around the clock on a Windows VPS: RAM sizing, /portable, autostart, updates, ping and logs."
date: 2026-12-08 16:45:07 +0000
tags: ["trading", "windows", "metatrader", "tutorial"]
canonical_url: "https://dev.to/phantomvps/run-metatrader-4-or-5-on-a-windows-vps-247-sizing-portable-mode-autostart-and-latency-3ima"
---
An Expert Advisor (EA) only trades while its terminal is running and connected. On a laptop that sleeps, reboots for updates or loses Wi-Fi, that is a matter of luck. A Windows VPS keeps MetaTrader 4 or 5 running around the clock, close to your broker's trade server. This guide covers the setup details that decide whether it keeps running: sizing, installation, autostart, updates, latency and logs.

*Not financial advice. Nothing here says anything about whether a strategy makes money; it is about keeping software running reliably.*

## 1. Sizing the VPS

MetaTrader is light on CPU but memory use grows with charts, history and indicators.

- **RAM**: plan roughly 300-500 MB per terminal with a handful of charts, plus about 2 GB for Windows Server itself. One or two terminals fit in 4 GB; more terminals or heavy indicators need 8 GB.
- **CPU**: 2 vCPU is comfortable for a few terminals. Strategy Tester optimization is different: it uses every core you give it, so do heavy optimization on your own PC, not on the live VPS.
- **Disk**: tick history and logs grow over time. NVMe storage keeps terminal start-up and chart loading quick.
- **Location**: pick the location closest to your broker's trade server (see section 5).

Reduce memory use per terminal under **Tools > Options > Charts > Max bars in chart**; a lower value (for example 50,000 instead of unlimited) cuts RAM noticeably without affecting most EAs. Close charts you do not need.

## 2. Install the terminal from your broker

Download MT4 or MT5 from **your broker's website or client area**. The broker's build comes preconfigured with its trade servers. Avoid installers from random download sites.

Connect to the VPS over Remote Desktop and secure the server first: a strong unique password, Windows Update, and RDP limited by firewall scope where possible. Then run the installer.

### Use portable mode

By default, MetaTrader stores its data (EAs, settings, logs) under your user profile in `%APPDATA%\MetaQuotes\Terminal\<long-hash>`. That is hard to find and hard to back up. Portable mode keeps everything in the installation folder instead.

1. Install to a short path, for example `C:\MT5-Broker1\`.
2. Create a shortcut to the terminal with `/portable` added after the quotes:

```
"C:\MT5-Broker1\terminal64.exe" /portable
```

For MT4 the executable is `terminal.exe`. Always start that terminal with the same flag; starting it once without `/portable` creates a second, separate data folder.

Running several terminals (different accounts or brokers)? Install each into its own folder, each with its own portable shortcut. They run side by side without sharing settings.

Copy your EAs into `MQL5\Experts` (MT5) or `MQL4\Experts` (MT4) inside that folder, then refresh the Navigator panel.

## 3. Allow algorithmic trading

- **Tools > Options > Expert Advisors**: tick **Allow algorithmic trading** (MT5) or **Allow automated trading** (MT4). Leave DLL imports off unless your EA needs them and you trust its author.
- Turn on the toolbar button (**Algo Trading** in MT5, **AutoTrading** in MT4). It must be green.
- On each chart with an EA, check the smiley or hat icon in the top-right corner shows that the EA is active.

## 4. Keep it running

### Disconnect, do not sign out

When you are done with an RDP session, **close the Remote Desktop window** (the X) or use Disconnect. Your session, and the terminal inside it, keeps running. **Sign out** ends the session and closes MetaTrader.

### Start terminals automatically

After a reboot (Windows updates, maintenance), the terminals should come back without you.

**Simple option: the Startup folder.** Press Win+R, type `shell:startup`, and put your `/portable` shortcuts there. They start when your user logs in.

**More control: Task Scheduler.** Create a task with trigger **At log on** for your user and action "Start a program" pointing to `terminal64.exe` with argument `/portable` and "Start in" set to the install folder. Add a delay of 30-60 seconds so the network is up first. Keep "Run only when user is logged on" selected: MetaTrader is a desktop application and needs an interactive session.

Both options need a user to log in after a reboot. Automatic logon (for example with the Sysinternals Autologon tool, which stores the password encrypted rather than in plain text in the registry) closes that gap, but it also means anyone who restarts the server gets a logged-in desktop. Use it only on a well-secured server, and never with the built-in Administrator account.

After any reboot, connect once and check that each terminal is logged in and its EAs are active.

### Control Windows Update

Updates matter for security, but an unplanned restart during market hours stops your EAs. In **Settings > Windows Update > Advanced options**, set **Active hours** to cover your trading session, then install updates and reboot at a time you choose, for example on the weekend when most markets are closed. Check after every reboot that the terminals came back.

## 5. Latency to the broker

The terminal shows its connection in the bottom-right corner of the status bar. In MT5, clicking it opens the list of the broker's access servers with a ping time for each; choose **Rescan servers** to pick the fastest. MT4 offers a similar server list from the same status-bar menu.

Rules of thumb:

- Single-digit milliseconds means the VPS is in the same region as the trade server.
- Tens of milliseconds is fine for most EAs that do not scalp.
- Compare ping from the VPS with ping from your home connection: the difference is what the VPS is buying you.

You can also measure from a command prompt with `ping` if you know the trade server's address, but note that some servers do not answer ICMP; the terminal's own figure is more reliable.

## 6. Logs: your first stop when something looks wrong

- **Toolbox > Journal**: connection, login and terminal events.
- **Toolbox > Experts**: messages printed by your EAs, including errors such as rejected orders or invalid stops.
- On disk (portable mode): `Logs\` for the terminal and `MQL5\Logs\` or `MQL4\Logs\` for EAs, one file per day.

A short routine helps: once a day, glance at the Experts tab for errors and at the connection indicator. An EA whose terminal reconnected but whose chart was closed does nothing, and only the logs tell you.

## 7. Security basics specific to trading

- Use the **investor (read-only) password** wherever you only need to watch the account, for example on your phone. Keep the master password on the VPS only.
- Never install unknown "EA packs" or cracked indicators: they run with your account's permissions.
- Back up the portable folders (`MQL5`/`MQL4`, `config`, `profiles`) after any change, and keep a copy off the server.
- Log out of the broker's web cabinet on shared machines and turn on its two-factor login if offered; the terminal password and the cabinet password are often different.

## Where to run it

I work with PhantomVPS, which offers a [Windows VPS](https://phantomvps.com/forex-vps?ref=github-pages) that can be paid with Monero, Bitcoin, USDT, USDC, SOL or TRX, with sign-up needing no ID documents and no phone number. Whichever host you use, ping its test IPs from your broker's region before you order, and choose the location with the lowest latency to your trade server.

## Checklist

- [ ] Enough RAM for every terminal plus Windows, max bars reduced
- [ ] Terminal from the broker, installed per account in its own folder
- [ ] `/portable` on every shortcut
- [ ] Algorithmic trading allowed, toolbar button green, EA active on chart
- [ ] Autostart via `shell:startup` or Task Scheduler
- [ ] Disconnect, never sign out
- [ ] Active hours set, reboots planned
- [ ] Fastest access server selected, logs checked daily
