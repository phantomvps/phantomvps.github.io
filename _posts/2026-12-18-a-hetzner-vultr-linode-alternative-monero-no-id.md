---
layout: post
title: "Hetzner, Vultr or Linode alternative with Monero and no ID check"
description: "What Hetzner, Vultr and Linode say about crypto and identity in their own docs, and how to rent a VPS with Monero, without ID, phone number or email."
date: 2026-12-18 00:45:04 +0000
tags: ["privacy", "monero", "vps", "hosting"]
canonical_url: "https://dev.to/phantomvps/hetzner-vultr-or-linode-alternative-with-monero-and-no-id-check-2oef"
---
Hetzner, Vultr and Linode are well-known names. But if you want to pay with Monero and keep your documents to yourself, their own help pages show where it stops. We are PhantomVPS, a host that is built for exactly this, so this is our own service.

## What their own pages say

Checked on 15 December 2026.

| | PhantomVPS | Hetzner | Vultr | Linode (Akamai) |
|---|---|---|---|---|
| Monero | Yes | No | Not listed | Not listed |
| Other crypto | BTC, LTC, USDT, USDC, SOL, TRX | "We do not accept cryptocurrencies" | Some coins through BitPay | Not listed |
| Identity | No ID document or phone number for crypto payments | May ask for a copy of an ID card or passport, or a credit card prepayment | A payment method is required and "helps verify your identity" | Cards, Google Pay or PayPal |
| Sign-up without email | Yes, with an access key | - | Email, Google or GitHub | - |

## How it works with us

1. Create an account with one click. You get an access key. Save it, because it is your login.
2. Choose a US VPS, from $7.99 a month with 1 vCPU, 2 GB RAM and 20 GB NVMe. Windows costs the same as Linux.
3. Pay the invoice in Monero or another coin.
4. About 5 minutes after the payment is confirmed, the IP address, user name and password are on your service page.

Stuck inside the server? Our team helps there too, in the live chat or in a ticket.

## Move a server over

Order the same operating system, then copy your files over SSH:

```
rsync -aHAX --numeric-ids /var/www/ root@NEW-SERVER:/var/www/
rsync -aHAX /etc/nginx/ root@NEW-SERVER:/etc/nginx/
```

Test the new server with your hosts file, then change the DNS record.

## Compare in detail

- [PhantomVPS vs Hetzner](https://phantomvps.com/compare/hetzner?ref=github-pages)
- [PhantomVPS vs Vultr](https://phantomvps.com/compare/vultr?ref=github-pages)
- [PhantomVPS vs Linode](https://phantomvps.com/compare/linode?ref=github-pages)

## Questions and answers

**Can I pay Hetzner with Bitcoin or Monero?**
No. Hetzner's payment page says it does not accept cryptocurrencies.

**Does Vultr accept Monero?**
Monero is not in the list of payment methods in Vultr's documentation.

**Is Monero enough to be private?**
It hides the payment. Your IP address and what you run on the server can still identify you, so use Tor or a VPN if that matters to you.
