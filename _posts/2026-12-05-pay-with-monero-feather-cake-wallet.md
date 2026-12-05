---
layout: post
title: "Paying an invoice with Monero from Feather or Cake Wallet, step by step (with payment proof)"
description: "Send XMR from Feather or Cake Wallet: address checks, exact amounts, fees, the locked balance, and proving a payment with the tx key."
date: 2026-12-05 16:45:05 +0000
tags: ["monero", "privacy", "cryptocurrency", "tutorial"]
canonical_url: "https://dev.to/phantomvps/paying-an-invoice-with-monero-from-feather-or-cake-wallet-step-by-step-with-payment-proof-hjk"
---
Monero wallets are pleasant to use once you know three things that confuse first-time payers: the **locked
balance**, the different **address types**, and how to **prove** a payment if a merchant asks. This guide walks
through a merchant payment in Feather (desktop) and Cake Wallet (mobile), then shows how to produce a payment proof
from either wallet or from the command line.

## Before you start: get your wallet ready

### Install from the official source and verify

- **Feather** (Linux, macOS, Windows): download only from the project's own site. The download page publishes
  the signing key and signed checksums; follow its verification steps before running the binary. The general
  pattern with GnuPG is:

```bash
gpg --import SIGNING_KEY.asc               # the key published on the official site
gpg --verify SIGNATURE_FILE DOWNLOADED_FILE  # or verify the signed hashes, then run sha256sum
# "Good signature" from the fingerprint shown on the site = genuine file
```

- **Cake Wallet** (Android, iOS): install from the official app store listing or the project's own site. Check the
  developer name before installing; fake wallet apps are a common way to lose funds.

Write down the **seed** on paper: 16 words for a polyseed (Feather's default for new wallets) or 25 words for the
classic Monero seed. The seed is the wallet.

### Fund it early: the 10-block lock

Monero locks newly received outputs for **10 blocks** (about 20 minutes) before you can spend them. Your wallet shows
this as a difference between *balance* and *unlocked balance*. Change from your own previous transaction is locked the
same way.

Practical consequence: **move coins into your wallet before you open the invoice**, not after. If you start a payment
with a short rate lock and only then withdraw from an exchange, part of the time is spent waiting for the unlock.

## Know the address types

| Starts with | Length | Type |
|---|---|---|
| `4` | 95 characters | Standard (primary) address |
| `8` | 95 characters | Subaddress |
| `4` | 106 characters | Integrated address (address plus an 8-byte payment ID) |

Merchants often generate a **subaddress per invoice** so that payments can be matched without payment IDs. All
current wallets, including Feather and Cake Wallet, can send to subaddresses. Some older wallets and some exchange
withdrawal forms reject one type or another with an "invalid address" error. If that happens, check whether the
payment page offers an alternative format rather than editing the address yourself.

Your own wallet uses subaddresses too: Feather's *Receive* tab and Cake Wallet's receive screen can create a new
subaddress for each source of funds, so different payers cannot link your incoming payments to one address.

## Paying from Feather

1. Open the invoice on the merchant's payment page. Keep that tab open; it shows the address, the exact amount and
   the time left.
2. In Feather, open the **Send** tab.
3. **Pay to**: paste the address. Do not type it. Then compare the **first six and last six characters** with the
   payment page. Clipboard-swapping malware replaces copied crypto addresses; this check catches it.
4. **Amount**: paste the exact amount, all decimals. Monero has 12 decimal places; do not round.
5. Optionally add a **description**. It is stored only in your wallet, not on the blockchain, and helps you find the
   payment later.
6. Click **Send**. Feather shows a confirmation dialog with the amount, the destination and the **fee**. Check all
   three, then confirm.

The fee depends on the transaction size and the **priority** you choose; the default priority is normally fine for a
merchant payment. Higher priority only helps when blocks are full.

If you scan a QR code, the wallet may fill in both address and amount from a `monero:` payment URI. Still check
both before you confirm.

## Paying from Cake Wallet

1. Open the Monero wallet and tap **Send**.
2. Paste the address, or tap the scan icon to read the QR code from the payment page on another screen.
3. Check the first and last characters against the payment page.
4. Enter the exact amount in **XMR**, not in your local currency: a fiat-denominated amount is converted at the
   wallet's rate and will not match the invoice exactly.
5. Choose the transaction priority if offered (the default is fine), review the fee and tap **Send**, then confirm.

## After sending: confirmations

The transaction appears in your history immediately as pending. Merchants usually wait for a fixed number of
confirmations; at Monero's 2-minute block target, 10 confirmations take about 20 minutes. You do not need to keep the
wallet open for the payment to confirm; you only need it open to see the status.

## Proving a payment: the transaction key

Monero hides the receiver and the amount from the public, so "look it up on a block explorer" does not work the way it
does for Bitcoin. Instead, the sender can prove a payment with the **transaction key** (tx key), which your wallet
stores when it creates the transaction.

With the transaction ID, the tx key and the destination address, anyone can verify that this transaction sent this
amount to that address, without access to either wallet.

- **Feather**: open the **History** tab, select the transaction and open its details. The transaction ID and the
  transaction key are shown there and can be copied.
- **Cake Wallet**: open the transaction from the wallet's transaction list; the details screen shows the transaction
  ID and, where available, the key.

### From the command line

The official `monero-wallet-cli` offers the same functions, which is useful for scripts or for checking someone
else's proof:

```text
# In your wallet: get the key for a transaction you sent
get_tx_key <txid>

# Anyone with a node connection: verify it
check_tx_key <txid> <txkey> <address>

# Alternative: a signed proof, optionally bound to a message
get_tx_proof <txid> <address> "invoice 1234"
check_tx_proof <txid> <address> "invoice 1234" <signature>
```

`check_tx_key` reports how much the address received in that transaction and how many confirmations it has. Keep
the txid and tx key until the merchant confirms the payment; if a wallet is restored from seed, previously stored tx
keys are not recovered.

## Common mistakes

- **Rounding or retyping the amount.** Paste it.
- **Splitting the payment** into two transfers. Send one transaction for the full amount.
- **Sending from an exchange directly.** It works technically, but the exchange records the withdrawal against your
  account, and many exchanges deduct their fee from the amount, so the invoice arrives underpaid. Withdraw to your
  own wallet first, then pay.
- **Waiting for the unlock after opening the invoice.** Fund the wallet first.
- **Paying an expired invoice.** If the rate lock has run out, start a new payment from the invoice instead.
- **Using an old address.** If each invoice has its own address, an address from a previous invoice belongs to that
  invoice.
- **Losing the tx key** by deleting the wallet file. Copy the txid and tx key into your notes right after sending.

## Where this applies

I work with PhantomVPS, where every plan can be paid in Monero: see the
[Monero VPS page](https://phantomvps.com/monero-vps?ref=github-pages). The price is fixed in US dollars, the XMR amount is locked for
3 hours, each invoice gets its own address, and the invoice turns paid after 10 confirmations (about 20 minutes). If a
wallet rejects the address, the payment page has a button to switch to a standard Monero address; our
[address types guide](https://phantomvps.com/blog/monero-address-types-explained?ref=github-pages) explains why.
