---
layout: post
title: "VPS without an email address: sign up with an access key, pay with Monero"
description: "How to rent a VPS with no email, no name and no phone number: one-click access key, payment in Monero, root login on the service page."
date: 2026-12-30 08:45:04 +0000
tags: ["privacy", "monero", "vps", "linux"]
canonical_url: "https://dev.to/phantomvps/vps-without-an-email-address-sign-up-with-an-access-key-pay-with-monero-32kk"
---
Most hosts that advertise "no KYC" still want an email address. You can rent a VPS without one. This guide shows how that works with us (we are PhantomVPS, so this is our own service), what it costs and what you must look after yourself.

## How an account without email works

Open [the sign-up page](https://phantomvps.com/register?ref=github-pages) and create an account with one click. You get an **access key**. That key is your login: no email, no name, no password, no phone number.

- The key is shown **once**. Save it in a password manager and keep a second copy offline.
- Without an email address there is no "forgot password" mail. If the key is lost, we cannot send you a new one.
- Invoices, server details and support tickets are in your account, so look in from time to time. Renewal reminders cannot reach you by mail.

An email address or your own user ID with a password also works, if you prefer that.

## What it costs

| Plan | vCPU | RAM | NVMe | Traffic | Per month |
|---|---|---|---|---|---|
| Instant 1-2 | 1 | 2 GB | 20 GB | 1 TB | $7.99 |
| Instant 2-4 | 2 | 4 GB | 40 GB | 2 TB | $15.99 |
| Instant 4-8 | 4 | 8 GB | 60 GB | 3 TB | $31.99 |

These are VPS USA plans with KVM, root access and an emergency VNC console. Linux and Windows cost the same. VPS Europe in Amsterdam starts at $8.00 a month. All plans are on the [pricing page](https://phantomvps.com/pricing?ref=github-pages).

## Pay with Monero

1. Order a plan and open the invoice.
2. Choose Monero. You get an address made for this invoice, and the rate is locked for 3 hours.
3. Send exactly the amount shown, in one payment.
4. After 10 confirmations, about 20 minutes, the invoice is paid by itself.
5. About 5 minutes later the server is set up, and the IP address, user name and password are on your service page.

Why Monero? It hides the sender, the receiver and the amount. Bitcoin, Litecoin and stablecoins also work, but those payments are public. They are quicker, though: USDT or USDC on Solana confirms in seconds.

## First login

```
ssh root@YOUR-SERVER-IP
passwd
apt update && apt upgrade -y
```

Then add your SSH key, turn off password login and set up a firewall. Our [guide to securing a new VPS](https://phantomvps.com/blog/harden-a-new-vps-one-command?ref=github-pages) has the steps.

## What we still know

A private sign-up does not make you invisible. We still have your account, your orders, your invoices and your tickets, and what you run on the server can identify you. Our [privacy policy](https://phantomvps.com/privacy?ref=github-pages) lists what is kept. The [acceptable use policy](https://phantomvps.com/aup?ref=github-pages) applies to every account.

## Questions and answers

**Can I rent a VPS without an email address?**
Yes. With a one-click access key you can order, pay, manage the server and open tickets.

**What happens if I lose the access key?**
Without an email address we cannot restore it for you. Keep two copies.

**Can I use Tor?**
You can run a Tor relay or bridge on the VPS. Exit nodes are not allowed.

**How do I know you are real before I pay?**
Look at the [status page](https://phantomvps.com/status?ref=github-pages) with its uptime history, our signed canary and the test IP addresses. Then start with one small plan for one month.
