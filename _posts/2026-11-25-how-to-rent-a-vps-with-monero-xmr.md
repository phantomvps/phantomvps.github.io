---
layout: post
title: "How to rent a VPS with Monero (XMR), step by step"
description: "Pay for a VPS with Monero, get your login, and lock the server down in the first hour."
date: 2026-11-25 16:45:05 +0000
tags: ["monero", "privacy", "selfhosted", "security"]
canonical_url: "https://dev.to/phantomvps/how-to-rent-a-vps-with-monero-xmr-step-by-step-15ak"
---
If you pay a hosting company in Bitcoin, the payment is a permanent public record: anyone who knows your address or
the transaction can follow where the coins came from and where they went. Monero (XMR) hides the sender, the receiver
and the amount by default, so your server bill does not become a public link between your wallet and your server.

This guide walks through renting a VPS with Monero from start to first SSH login, and what to do in the first hour.

## 1. Get the coins ready

- A small VPS costs a few dollars a month, so you only need a few dollars' worth of XMR plus a tiny network fee.
- For the most privacy, send from a wallet you control (Feather, Cake Wallet, the official GUI/CLI wallet),
  not directly from an exchange.

## 2. Pick a provider that takes XMR directly

Check three things:

1. **Direct Monero payment**, ideally on the provider's own payment page, not through a card processor.
2. **No ID documents** required to sign up.
3. **The price is fixed in dollars** and the XMR amount is locked for a while, so the rate does not move mid-payment.

(I work with [PhantomVPS](https://phantomvps.com), which does all three: one-click sign-up with an anonymous access
key, a user ID or an email; XMR amount locked for 3 hours; plans from $7.99 a month.)

## 3. Pay the invoice

1. Choose the plan and the operating system, then Monero at checkout.
2. Copy the address and the **exact** amount (or scan the QR code) and send it in **one** transaction.
3. Wait for confirmations. Monero needs about 10 blocks, roughly 20 minutes.

If your wallet says "invalid address", it may not support the address type the page shows; good payment pages offer
a standard address as an alternative.

## 4. First login

You receive the IP address, the user (`root` on Linux, `Administrator` on Windows) and the password.

```bash
ssh root@YOUR_SERVER_IP
```

Change the password right away (`passwd`), or better, install an SSH key.

## 5. The first hour: lock it down

Fresh servers get SSH brute-force attempts within minutes. Minimum steps:

- install security updates and turn on automatic updates,
- a firewall that allows only SSH and the ports you need,
- fail2ban for SSH,
- SSH keys instead of passwords.

There is a short open-source script that does exactly this, without locking you out:
[vps-first-steps](https://github.com/phantomvps/vps-first-steps).

```bash
curl -fsSLO https://raw.githubusercontent.com/phantomvps/vps-first-steps/main/vps-first-steps.sh
less vps-first-steps.sh
sudo bash vps-first-steps.sh --user deploy --allow 80,443
```

## What Monero does and does not protect

Monero protects the **payment**. Your email address, what you run on the server, and where you bought your coins
(an exchange may keep records) are still up to you.
