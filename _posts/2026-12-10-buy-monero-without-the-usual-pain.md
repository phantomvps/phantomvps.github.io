---
layout: post
title: "How to get Monero (XMR) when your exchange doesn't list it: swaps, P2P and atomic swaps"
description: "Practical ways to get XMR into your own wallet: in-wallet swaps, P2P markets, BTC-XMR atomic swaps. Costs, safety checks and scams to avoid."
date: 2026-12-10 16:45:03 +0000
tags: ["monero", "crypto", "privacy", "beginners"]
canonical_url: "https://dev.to/phantomvps/how-to-get-monero-xmr-when-your-exchange-doesnt-list-it-swaps-p2p-and-atomic-swaps-428l"
---
You want to pay for something with Monero, open your exchange account, and XMR is not there. Several large exchanges have delisted Monero or restricted it in some regions in recent years, usually citing regulatory pressure. That leaves many people with Bitcoin, Litecoin or stablecoins and no obvious path to XMR.

This article walks through the realistic options, what each one costs in fees and effort, and the mistakes that lose people money. It is not financial advice and it does not recommend buying any coin as an investment; it is about getting a small working amount of XMR into a wallet you control.

## Step 0: have your own wallet first

Every route below ends with XMR arriving at an address *you* control. Set that up before anything else:

- **Desktop:** Feather Wallet (light, fast) or the official Monero GUI wallet.
- **Mobile:** Cake Wallet, Monerujo (Android) or Stack Wallet.

Download only from the project's official website or the official app store listing, and check that the publisher name matches. Fake wallet apps that steal seeds are one of the most common Monero scams. Write the 25-word (or 16-word, depending on the wallet) seed on paper, and never type it into a website.

Generate a fresh receiving address (a subaddress, starting with `8`) for each source of funds. Subaddresses cost nothing and keep incoming payments separate.

## Option 1: swap from another coin inside the wallet

Some wallets have a built-in exchange. You send BTC, LTC or USDT to an address the swap service shows, and XMR arrives in your wallet a few minutes to an hour later. Separate swap websites work the same way: you pick the pair, give your XMR address, and send the input coin.

**Good for:** small amounts, people who already hold another coin.

**Watch out for:**

- **The spread.** The rate you get is usually worse than the market rate. Compare the amount of XMR you will *receive* across two or three quotes, not the advertised rate.
- **Fixed vs floating rate.** A floating rate can move while your input coin confirms. A fixed rate costs a little more but tells you exactly what you get.
- **Holds.** Swap services can pause a transaction and ask questions when an input looks risky to their screening. Start small so a delay doesn't hurt.
- **The deposit address.** Copy it from the service, then check the first and last six characters after pasting. Clipboard-swapping malware exists.

## Option 2: peer-to-peer markets

On a P2P market you trade directly with another person, often paying with a bank transfer or another coin.

The widely known decentralized option is **Haveno**, an open-source P2P exchange built for Monero. Trades run over Tor, both sides lock a security deposit, and funds sit in a 2-of-3 multisig until the trade completes, with an arbitrator only stepping in on disputes. Haveno is software; several independent networks run it, so check which network you are joining and read its fee schedule and rules.

**Good for:** buying with fiat when no exchange near you lists XMR.

**Watch out for:**

- **You need some XMR (or the network's deposit coin) for the security deposit.** Some networks offer deposit-free offers for small first trades; read the terms.
- **Payment reversals.** Avoid payment methods that the sender can charge back. Follow the market's rules on which methods are allowed.
- **Trading off-platform.** Anyone who asks you to finish the trade outside the software (a direct transfer, a chat app) is removing the protection that makes P2P safe.

## Option 3: BTC to XMR atomic swaps

An atomic swap exchanges Bitcoin for Monero without a custodian: cryptography makes sure either both sides receive their coins or both get refunds. Open-source tools such as **eigenwallet** (formerly UnstoppableSwap) let you swap BTC for XMR with market makers this way.

**Good for:** people who hold BTC, value self-custody, and can wait for confirmations.

**Watch out for:**

- **Time.** The swap waits for Bitcoin confirmations, so plan for something like an hour. Keep the app open until it finishes.
- **Bitcoin fees.** On a busy Bitcoin day, the network fee can be large relative to a small swap.
- **Refund windows.** If something stalls, the software refunds after a timeout. Do not delete the app's data while a swap is in progress.

## Option 4: an exchange that still lists XMR in your country

Some exchanges still list XMR in some regions. If that's you, buy there, then **withdraw to your own wallet** right away. Don't pay merchants directly from an exchange account:

- Some exchanges block or delay withdrawals to certain addresses or add manual reviews.
- Exchange withdrawal fees are often charged by subtracting them from the amount you type, so a merchant may receive less than the invoice asks.
- An exchange balance is the exchange's coins, not yours.

## Costs, side by side

| Route | Typical cost | Speed | Needs |
|---|---|---|---|
| In-wallet or website swap | Spread plus input network fee | Minutes to an hour | Another coin |
| P2P (Haveno-style) | Trade fee plus deposit (returned) | Depends on payment method | Some time, a deposit |
| Atomic swap BTC to XMR | Market maker spread plus BTC fees | About an hour | BTC |
| Exchange that lists XMR | Trading fee plus withdrawal fee | Fast | An account there |

For a small payment, the fixed costs (network fees, minimum swap amounts) matter more than the percentage. Combining two small needs into one purchase is often cheaper.

## Safety checklist

1. **Test with a small amount first** on any new route.
2. **Confirm the receiving address** on your wallet's screen, not just in the clipboard.
3. **Wait for confirmations** before you consider the coins yours. Monero outputs can be spent after 10 confirmations, about 20 minutes.
4. **Ignore "support" accounts that contact you first.** Real support never asks for your seed, and nobody legitimate needs it.
5. **Keep records** of what you paid and received. In many countries crypto swaps have tax consequences; rules differ, so check yours.

## You may not need XMR at all

If your goal is to pay for a service and Monero is hard to get where you live, check what else the merchant accepts. Monero is the private option, because transfers do not reveal sender, receiver or amount on a public chain. Other coins work too; they are simply recorded on public blockchains.

I work with [PhantomVPS](https://phantomvps.com/monero-vps?ref=github-pages), where Monero is the most private way to pay for a VPS or dedicated server, but invoices can also be paid with Bitcoin, Litecoin, USDT, USDC, SOL or TRX. Its guide on [how to buy crypto to pay for a server](https://phantomvps.com/buy-crypto?ref=github-pages) covers the non-Monero routes, including USDT or USDC on Solana, which confirm in seconds.
