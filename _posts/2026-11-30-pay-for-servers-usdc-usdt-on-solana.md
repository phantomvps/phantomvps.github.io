---
layout: post
title: "Paying with USDC or USDT on Solana: fees, finality and the mistakes that cost money"
description: "What a Solana stablecoin transfer really costs, when it is final, how to verify the token mint, and the common errors when paying an invoice."
date: 2026-11-30 16:45:04 +0000
tags: ["solana", "crypto", "blockchain", "beginners"]
canonical_url: "https://dev.to/phantomvps/paying-with-usdc-or-usdt-on-solana-fees-finality-and-the-mistakes-that-cost-money-30da"
---
Stablecoins on Solana have become a practical way to pay for online services, servers included: the amount is in dollars, a transfer costs a fraction of a cent, and it is final in seconds. The flip side is that the payment is irreversible, so a small mistake (wrong network, wrong token, wrong amount) can turn into a support ticket or lost money.

This is a practical guide to what happens under the hood and how to get it right the first time, whether you pay from a phone wallet, an exchange or the command line.

## How a Solana token transfer works (60-second version)

- **SOL** is the native coin. It pays the network fees.
- **USDC** and **USDT** are SPL tokens. Each token is identified by its **mint address**, not by its name or logo. The real ones are:

  | Token | Mint address |
  |---|---|
  | USDC | `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` |
  | USDT | `Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB` |

  Both use 6 decimals, so `7.990137` is a valid, exact amount.

- Tokens are not held by your wallet address directly but by a **token account** derived from your wallet and the mint (the "associated token account"). Wallets hide this, but it explains one of the fees below.

## What it costs

| Item | Cost | Who pays |
|---|---|---|
| Base fee | 5,000 lamports (0.000005 SOL) per signature; a normal transfer has one | Sender |
| Priority fee | Optional; wallets add a small one when the network is busy | Sender |
| Creating the recipient's token account | About 0.002 SOL rent deposit, only if the recipient has never held that token | Sender |

A merchant that accepts USDC or USDT on Solana already has the token accounts, so in practice you pay the base fee plus a small priority fee: well under one cent. The one thing you *must* have is **a little SOL in the sending wallet**. A wallet holding only USDC cannot send it. Keep around 0.01 SOL and you will never be stuck.

If you withdraw from an exchange, the exchange pays the network fee and charges you its own withdrawal fee instead. That fee is often much larger than the network fee, and many exchanges **deduct it from the amount you type**. More on that below.

## When is a payment "done"?

Solana has three commitment levels:

| Level | Meaning |
|---|---|
| `processed` | Included in a block by the current leader. Can still be dropped. |
| `confirmed` | Voted on by a supermajority of the cluster. Very unlikely to be rolled back. |
| `finalized` | Enough blocks have been built on top that it is considered permanent. Usually 10 to 20 seconds after sending. |

Careful merchants credit at **finalized**. So if your wallet says "sent" and the merchant's page still shows "waiting", give it a few more seconds before you worry.

## Paying from the command line

If you use the Solana CLI tools, a token payment looks like this:

```bash
# check what you have
solana balance
spl-token balance EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v

# send exactly 7.990137 USDC to the recipient's wallet address
spl-token transfer --fund-recipient \
  EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v \
  7.990137 \
  RECIPIENT_WALLET_ADDRESS
```

The command prints a transaction signature. Check its status:

```bash
solana confirm -v SIGNATURE
```

`--fund-recipient` creates the recipient's token account if it does not exist yet (that is the 0.002 SOL rent). If the account already exists, the flag costs nothing.

## Solana Pay QR codes

Many payment pages show a **Solana Pay** QR code. It is a URL like:

```
solana:RECIPIENT_WALLET_ADDRESS?amount=7.990137&spl-token=EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v
```

A compatible wallet that scans it fills in the recipient, the token **and** the exact amount. That removes the two most common typing mistakes. Before you confirm, still compare the address and amount with the payment page.

## The mistakes that cost money

**1. Wrong network.** USDT exists on several blockchains. Exchanges show a "Network" field in the withdrawal form; it must say **Solana** (sometimes "SOL" or "SPL"). The same USDT sent on another network does not arrive on Solana.

**2. Wrong token.** A USDT invoice is paid in USDT, a USDC invoice in USDC. They look the same in a wallet; they are different mints.

**3. Fake look-alike tokens.** Anyone can create a token called "USDC" with the right logo. If someone sends you a token you did not buy, ignore it. When adding a token manually, check the mint address against the table above.

**4. The exchange ate part of the amount.** You type `7.990137`, the exchange deducts a `1.00` withdrawal fee, and `6.990137` arrives. Look for "amount received" in the form and make *that* equal to the invoice amount.

**5. Rounding.** Payment systems that use one address for many customers often identify your payment by a **unique amount**. `7.99` is not `7.990137`. Copy the amount, do not retype it.

**6. Split payments.** Send the full amount in **one** transfer. Two transfers that add up to the right total usually do not match automatically.

**7. Paying after the timer.** Quotes have a payment window. If it has expired, start a new payment instead of sending to the old one.

**8. Address poisoning.** Attackers send tiny transfers from addresses that start and end like ones you have used, hoping you copy the wrong one from your history later. Always copy the recipient from the payment page, never from your transaction list.

**9. Sending again after a mistake.** If something went wrong, do not "fix" it with a second transfer. Contact the merchant with the transaction signature first.

## A safe routine

1. Keep about 0.01 SOL in the sending wallet.
2. Scan the Solana Pay QR code, or copy address **and** amount from the page.
3. Check: network = Solana, token = what the invoice says, amount = exact, to the last digit.
4. Send once. Save the signature.
5. If it does not show as paid within a minute or two, look the signature up in a Solana explorer and contact support with it.

## How this works at PhantomVPS

I work with PhantomVPS, so here is how our own checkout handles Solana, as described on our [Solana payments page](https://phantomvps.com/solana-vps?ref=github-pages) and the [USDC page](https://phantomvps.com/usdc-vps?ref=github-pages):

- You can pay any plan with USDT, USDC or SOL on Solana. USDT and USDC count one to one against the US dollar price; for SOL the rate is locked for 30 minutes.
- The payment page shows one Solana address, the exact amount for your invoice and a timer: 3 hours for USDT and USDC.
- The QR code is a Solana Pay request with the address and the amount.
- We add no transfer fee of our own on Solana; the sender pays the network fee.
- The invoice turns paid automatically once the transfer is finalized, and a Fast VPS is then delivered automatically, usually within minutes.
- If the network or amount was wrong, do not send again: open a ticket with the invoice number and the transaction ID.

Sign-up needs an email address and a password, no ID documents and no phone number. Solana is a public blockchain, so the transfer is visible in an explorer; if privacy matters more to you than speed, Monero is the private option.
