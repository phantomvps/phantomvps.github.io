---
layout: post
title: "Paying for hosting with crypto: which coin and network to pick"
description: "Which coin and network to use when you pay for hosting: fees, confirmation times and common mistakes."
date: 2026-12-19 00:45:03 +0000
tags: ["crypto", "solana", "monero", "webdev"]
canonical_url: "https://phantomvps.com/blog/which-crypto-network-to-pay-for-a-vps"
---
*Disclosure: I run PhantomVPS; the fees and timings below are the ones we use, so check your own host's payment page. Original: [phantomvps.com](https://phantomvps.com/blog/which-crypto-network-to-pay-for-a-vps).*

The same coin name can live on several networks (USDT exists on TRON, Solana, BNB Smart Chain and more), and sending on the wrong one is the most common reason a hosting payment gets stuck. Here is how to choose.

## The options side by side

| Network | Coins | Typical extra fee from the host | Price | Typical confirmation |
|---|---|---|---|---|
| Monero | XMR | none | rate locked | 10 confirmations, about 20 min |
| Bitcoin | BTC | none | rate locked | 2 confirmations, about 20 min |
| Litecoin | LTC | none | rate locked | 6 confirmations, about 15 min |
| Solana | USDT, USDC, SOL | none | stablecoins 1:1 with USD | seconds |
| BNB Smart Chain | USDT, USDC | none | 1:1 with USD | about a minute |
| TRON | USDT (TRC-20), TRX | often a flat fee on USDT | 1:1 / locked | about a minute |

Every network also charges its own network fee, and exchanges charge for withdrawals.

## How to choose

- **You already hold a coin:** pay on the network where it already is, and pick that same network on the invoice.
- **You want the dollar amount fixed:** USDT or USDC count one to one against the USD price.
- **You want the fastest start:** USDT or USDC on Solana confirm in seconds.
- **Privacy matters:** Monero. The other networks are public; a transfer can be seen in an explorer.
- **You hold BNB:** on BNB Smart Chain you usually pay in USDT/USDC; BNB only covers gas.

## Right network, exact amount

- Send on the network named on the payment page, in the coin you selected.
- Hosts that use one address per network match payments by a **unique amount**: it has to arrive exactly, to the last digit, in one transfer.
- Exchanges usually deduct their withdrawal fee from what you type. Check the **received** amount equals the invoice.
- "Rate locked" means the conversion holds for a set time; send before the timer ends.

## If something went wrong

Do not send again. Open a ticket with the invoice number and the transaction ID (TXID); a wrong network or a short payment is usually fixable by hand.

---

*Originally published at [phantomvps.com](https://phantomvps.com/blog/which-crypto-network-to-pay-for-a-vps). PhantomVPS accepts all of the above for VPS from $7.99 a month, ready in about 5 minutes: [Instant VPS](https://phantomvps.com/instant-vps).*
