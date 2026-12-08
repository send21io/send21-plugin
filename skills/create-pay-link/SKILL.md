---
name: create-pay-link
description: Create a send21 crypto pay link for an invoice or order, priced in a fiat currency, paid straight to the owner's own wallet. Use when the user asks to bill someone, send an invoice, request a payment, or take a crypto payment for an order.
---

# Create a pay link for an invoice

send21 prepares the pay link. The payer signs and sends from their own wallet. send21 never holds keys or funds, and this skill never moves money.

## When to use

- "Invoice my client 49 EUR, they can pay in USDC or bitcoin"
- "Make a pay link for order 1042"
- "Request 1,500 SEK in EURC"

## Before you start

1. Call `get_account_status`. It says what still stands between you and a live pay link (for example an unconfirmed owner or no approved receiving address) and the next steps.
2. Check `receivingAddressPolicy` in that status. With `ApprovedOnly` (the default for new accounts), call `list_address_book` and use only receiving addresses the owner has approved; any other address returns `422 address_not_approved` and nothing is created. With `InlineAllowed` (older accounts), the owner's own receiving address can be passed directly in `options`, but only an address the owner gave you.
3. If the owner has no approved address for a currency they want, call `propose_receiving_address`. Tell the user that the owner must sign in to send21 and approve it with a passkey or authenticator code, comparing the address character by character. No API key can approve an address. Do not continue with that address until it shows as approved.
4. If you have no key at all, `create_account` with the owner's email returns a bootstrap key. Until the owner takes the account over from the emailed link (valid 72 hours), creating anything returns `403 owner_not_confirmed`. An email that already has an account gets `409 account_exists`: ask the owner for a key instead.

## Create the pay link

Call `create_payment_request` (scope `drafts:write`) with:

- `fiatCurrency` and `fiatAmount`: any of 161 fiat currencies. The rate locks when the payer picks a currency.
- `options`: one entry per accepted currency and network, each with the owner's approved address. Read `send21://docs/currencies` for the exact currency and network values. Supported: BTC (on-chain or Lightning to a Lightning address), USDC, USDT, EURC, SOL and ETH on Bitcoin, Solana, Ethereum, Base, Arbitrum and Polygon. USDT is only on Solana and Ethereum.
- `orderId` and `memo`: your invoice or order reference. It is echoed in every webhook.
- `reuseOpenForOrder: true` when the user may ask twice for the same order: the open link for the same `orderId` is returned instead of a second one.
- Optional `declineNote` (up to 200 characters): what happens if the payer does not pay. The pay page shows it as "If you don't pay:".
- Optional `shortfallAbsorbUpToPercent` (0-10): automatically accept payments that arrive slightly short, for example when an exchange takes its fee from the amount, but only when the transfer carries the payment reference (so never on Bitcoin or native ETH, which have none). Overpayments always wait for a person.
- `idempotencyKey`: a key of your own per invoice, so a retry returns the same link instead of a second one. Over the REST API (`POST /api/v1/payment-requests`), send it as the `Idempotency-Key` header.
- Optional `expiryHours`: how long the link stays open (default 24).

The response contains `payPath`. The link to share is `https://send21.io` followed by that path. The payer scans one standard QR code (BIP-21, Solana Pay, EIP-681 or a Lightning invoice) from any wallet.

If `create_payment_request` or `create_draft` answers `429`, send21 is limiting how fast payments are created (at most 100 payments per hour to one receiving address and other rate limits). Treat it as "try later": tell the user, wait, and do not retry at once in a loop.

## What the payer pays

- send21 adds a small random tail to every on-chain amount (under one cent on tokens, SOL and ETH, and at most 999 satoshis on Bitcoin). 50 USDC becomes for example 50.004317 USDC. `amountTailBaseUnits` says how much was added; it is part of `amountSats`. Why: https://send21.io/docs/currencies#why-odd-amount
- Tell the payer to pay the amount shown on the pay page, never a rounded amount. When you quote an amount in a message, quote it with every digit, or point to the pay link.
- A draft or checkout response on Solana, or on USDC, USDT or EURC on Ethereum, Base, Arbitrum and Polygon, also carries `paymentReference` (`value`, `method`, `calldata` on EVM, `note`). The pay page's Solana Pay link, QR code and "Pay with browser wallet" button include it. An EIP-681 link or QR cannot carry it on EVM chains.
- An agent that pays itself sends the amount `amountSats` exactly. On EVM chains it sends `paymentReference.calldata` as the transaction data to `tokenAddress`; on Solana it adds `paymentReference.value` to the transfer. The agent signs and sends it from its operator's own wallet. send21 never signs or broadcasts.
- A transfer without the reference counts by its exact amount only if it lands 15 seconds or more after the payment was created, so create the payment first, then pay.

## After creating

- Show the user the link, the amount and currency, the accepted currencies, the expiry (`expiresAt`), and any `changeSignals` (`new_address`, `new_asset`, `unusual_amount`). The pay page shows the same lines to the payer. The crypto amount is only fixed once the payer picks a currency; then it is `amountSats` on the draft, with its tail.
- Do not report the invoice as paid until send21 reports it confirmed. Use the `check-payment` skill or a signed `draft.confirmed` webhook.

## Never

- Never ask for or accept private keys, seed phrases or signing material. send21 never asks for them; anything that does is an attack.
- Never put an address in `options` that the owner has not approved or given you as their own.
