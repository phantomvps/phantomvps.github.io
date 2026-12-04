---
layout: post
title: "Paying small invoices on-chain without Lightning: why Litecoin works well"
description: "How on-chain fees are calculated, why Litecoin suits small payments, address types, confirmations and the mistakes that cost money."
date: 2026-12-04 16:45:05 +0000
tags: ["cryptocurrency", "litecoin", "bitcoin", "beginners"]
canonical_url: "https://dev.to/phantomvps/paying-small-invoices-on-chain-without-lightning-why-litecoin-works-well-4eok"
---
Paying a 10-dollar invoice on-chain with Bitcoin can be awkward: when blocks are busy, the network fee can be a
noticeable share of the payment, and the wait for a confirmation is unpredictable. The usual answer is the Lightning
Network. Lightning is excellent when both sides support it, but it needs a wallet with channels and inbound/outbound
liquidity, and the merchant has to issue Lightning invoices. Many merchants and many wallets still do not.

For small invoices there is a simpler option that works with any ordinary wallet: plain on-chain Litecoin. This
article explains why, using the arithmetic of fees rather than marketing, and covers the mistakes that actually cost
people money.

## How an on-chain fee is calculated

Bitcoin and Litecoin use the same transaction model. The fee does not depend on the amount you send; it depends on
the **size** of the transaction in virtual bytes (vB) and the **fee rate** you choose:

```text
fee = transaction size (vB) x fee rate (per vB)
```

A typical payment with one input and two outputs (the merchant plus your change), from a native SegWit address, is
about **141 vB**. Spending several small coins at once adds roughly 68 vB per extra SegWit input, which is why a
wallet full of tiny deposits pays more to spend them.

On Litecoin the unit is the **litoshi** (1 LTC = 100,000,000 litoshis). A worked example, using a round fee rate:

```text
141 vB x 10 litoshi/vB = 1,410 litoshis = 0.0000141 LTC
```

Multiply by today's LTC price to get the cost in dollars. Do the same with Bitcoin's current fee rate in sat/vB and
the BTC price, and compare. Current fee rates for each network are shown on their public mempool explorers; check
them yourself rather than trusting any article's number, including this one.

The structural reasons Litecoin usually comes out cheaper and faster:

- **2.5-minute target block time** (Bitcoin: 10 minutes), so there is four times as much block space per hour.
- **Lower demand for that space**, so the fee market is rarely congested.

Because the fee is independent of the amount, the cheaper the fee, the better on-chain payment works for small sums.

## Confirmations and timing

A merchant decides how many confirmations it waits for. Six confirmations is a common choice for Litecoin; at a
2.5-minute target, that is about 15 minutes on average. Block times vary, so sometimes it is 8 minutes and sometimes
25. If you pay with a fee rate well below what the network currently needs, the first confirmation can be delayed,
which matters if the invoice has a time limit.

## Address types: what you will see

| Prefix | Type | Notes |
|---|---|---|
| `ltc1q...` | Native SegWit (bech32) | Smallest transactions, lowest fees. Use this for your own wallet. |
| `M...` | P2SH (wrapped SegWit or multisig) | Widely supported. |
| `L...` | Legacy (P2PKH) | Works, but makes larger transactions. |
| `3...` | Old P2SH format | Older wallets; many now show `M` instead. |
| `ltcmweb1...` | MWEB | Litecoin's optional privacy extension, see below. |

Any modern wallet can send to all of the first three types. If a wallet rejects an address, update the wallet before
you assume the address is wrong.

## MWEB: send from your regular balance

Litecoin's MimbleWimble Extension Blocks (MWEB) let wallets that support it hold a separate, confidential balance.
Moving coins out of MWEB to a normal address is a "peg-out", which works differently from a normal transfer. To keep
a merchant payment simple and predictable, **pay from your regular (non-MWEB) balance** to the address the invoice
shows, unless the merchant explicitly supports MWEB addresses. MWEB does not make the rest of Litecoin private: a
regular Litecoin payment is visible on the public blockchain like a Bitcoin payment.

## The exchange withdrawal fee is often the real cost

The network fee for a small Litecoin payment is tiny. The fee that surprises people is the **exchange's withdrawal
fee**, a fixed amount per withdrawal that can be many times the network fee. Two consequences:

1. Withdrawing from an exchange straight to a merchant invoice often delivers **less** than you typed, because many
   exchanges deduct the withdrawal fee from the amount. The invoice is then underpaid.
2. It is usually cheaper to withdraw a larger amount once to your own wallet, then pay several invoices from there at
   network cost.

## Paying from the command line

If you run Litecoin Core, paying an invoice is one command. Check your fee estimate first:

```bash
litecoin-cli estimatesmartfee 6
```

Then send the exact amount, choosing the fee rate explicitly (in litoshis per vB):

```bash
litecoin-cli -named sendtoaddress \
  address="ltc1q..." \
  amount=0.12345678 \
  fee_rate=10
```

The command returns the transaction ID. Keep it: it is your proof of payment.

```bash
litecoin-cli gettransaction <txid>
```

`confirmations` in the output tells you how far along it is.

## Mistakes that cost money

- **Rounding the amount.** Invoices are matched by amount; send the exact figure, to the last digit.
- **Splitting the payment.** Two transfers that add up to the total may not be matched automatically. Send one
  transaction.
- **Paying after the rate lock expires.** Crypto invoices priced in dollars lock the coin amount for a limited time.
  Start the payment when you are ready to send.
- **Wrong network or wrong coin.** LTC sent to a Bitcoin address, or a "Litecoin" token on another chain, is not a
  Litecoin payment.
- **Reusing an old invoice address.** If the merchant generates a fresh address per invoice, an old address belongs
  to an old invoice.
- **A fee rate far below the current minimum** for fast inclusion. The transaction may sit unconfirmed for a long time.

## When to choose something else

Litecoin is a good fit for quick, cheap, small on-chain payments. It is not a privacy tool: anyone who knows an address
can follow the coins on a block explorer, and a fresh address per invoice does not change that. If you want the payment
itself to be private, Monero is the coin designed for that. If you want a fixed dollar value with no exchange rate,
a stablecoin is the simpler choice.

## Where to pay a hosting bill this way

I work with PhantomVPS, which accepts Litecoin for every plan: see our
[Litecoin VPS page](https://phantomvps.com/litecoin-vps?ref=github-pages). The price is fixed in US dollars, the Litecoin amount is
locked for 3 hours, each invoice gets its own fresh address, and the invoice turns paid after 6 confirmations. For a
private payment, there is the [Monero option](https://phantomvps.com/monero-vps?ref=github-pages).
