---
name: check-payment
description: Check whether a send21 pay link or payment draft has been paid, and handle a payment that arrived with a different amount (within 10% of the billed amount) by showing it to the owner to accept or decline. Use when the user asks "did they pay?", "has invoice X arrived?", or when a draft.amount_mismatch event arrives.
---

# Check a payment and handle a different amount

## When to use

- "Has the client paid invoice 1042?"
- "What happened with this pay link?"
- A `draft.amount_mismatch` webhook arrived, or a status shows `amountMismatch`.

## Check where it stands

- Pay link: call `get_payment_request` with `paymentRequestId` (the id `create_payment_request` returned). Its `status` is `Open` (waiting for the payer), `Completed` (paid), `Cancelled` or `Expired`. Once the payer picks a currency, `activeDraftId` and `draftStatus` show the draft behind it; check that draft as below.
- Draft: call `get_draft_status` (cheap snapshot) or `get_draft` (full detail).
- The MCP prompt `check_payment` (argument `id`) walks through the same steps and explains the result in plain words.

Draft statuses: `AwaitingPayment`, `Seen` (seen on-chain, not yet confirmed), `Confirmed`, `Expired`, `Cancelled`. Treat only `Confirmed` as paid. Before a payment is marked confirmed, send21 checks the transaction at a second source; a replaced or reorged-out payment sends the draft back to `AwaitingPayment`.

When you show a draft (`get_draft`) or the checkout behind a pay link, include the amount to pay (`amountSats`, which on every on-chain payment ends in a small random tail, `amountTailBaseUnits`) and, where present, `paymentReference` (`value`, `method`, `calldata` on EVM chains, `note`). Say "pay the amount shown", never a rounded amount. A payer or agent that pays itself sends exactly `amountSats`; on EVM chains it sends `paymentReference.calldata` to `tokenAddress`, and on Solana it adds `paymentReference.value` to the transfer. Why: https://send21.io/docs/currencies#why-odd-amount

Poll gently: the limit is 300 requests per minute per key, then 429. A 429 (also when creating payments: at most 100 payments per hour to one receiving address) means "try later": wait and do not retry at once. Prefer webhooks (see the `verify-webhooks` skill) over tight polling.

## A payment with a different amount

A transfer within 10% of the billed amount (over or under) is never confirmed on its own. Transfers more than 10% off are not matched to the draft at all.

On a draft with a `paymentReference` (Solana, and USDC, USDT or EURC on Ethereum, Base, Arbitrum and Polygon), a different amount counts only if the transfer carries the reference. A payer who rounded the amount (50.00 instead of 50.004317) sends a different amount, usually without the reference. send21 cannot tell it from someone else's transfer to the same address, so the receiver cannot accept it (see below). On Bitcoin, Lightning and native ETH there is no reference, so the owner can still accept a different amount by hand.

When it happens:

- The draft keeps its status (`AwaitingPayment`), and `amountMismatch.reviewState` is `pending`. `draft.amount_mismatch` is sent once.
- A pay-link payment of the exact amount that arrives more than 10 minutes after its rate lock ended is treated the same way, with `reviewReason: "rate_lock_expired"`.
- `amountMismatch` also says `carriesReference` (did the transfer carry the payment reference) and `acceptBlocked` (the reason accepting is blocked, when set). The money is already in the receiver's wallet. send21 never holds funds.

What to do:

1. Show the owner what was billed and what arrived, using `get_draft` or the MCP prompt `handle_amount_mismatch` (argument `draftId`). It shows both amounts and how to accept or decline; it never decides.
2. Ask the owner to decide. Do not decide for them.
3. The owner's decision is recorded with the REST API (or in the send21 app):
   - Accept: `POST /api/v1/drafts/{id}/accept-received` with an `acceptReason`. The draft continues as paid and `draft.mismatch_accepted` is sent. On a draft with a `paymentReference`, a different amount without the reference is refused with `409`. Do not retry it. Show `amountMismatch.acceptBlocked` to the owner as the reason and offer decline instead. Never describe a short payment as something that can always be accepted in one click.
   - Decline: `POST /api/v1/drafts/{id}/reject-received` with a `rejectReason` (required). `draft.mismatch_rejected` is sent. This always works.
4. A declined payment is refunded by the receiver, outside send21. send21 cannot send money back. A payer who rounded the amount pays again with the exact amount (`amountSats`), or settles the difference with the receiver directly.

If nobody decides: 2 hours before the draft expires, one `draft.mismatch_reminder` is sent (and an email). At expiry the draft becomes `Expired` with `reviewState: unresolved`, and `draft.mismatch_unresolved` is sent. It can still be accepted afterwards.

If the owner set a `shortfallPolicy`, short payments within that percent are accepted automatically (`acceptReason: "auto: shortfallPolicy"`). That only happens when the short transfer carries the draft's `paymentReference`, so never on Bitcoin or native ETH, which have none. A short payment without the reference waits for the owner. On a draft with a `paymentReference` the owner cannot accept it, only decline it; on Bitcoin, Lightning and native ETH the owner can still accept it. Overpayments always wait for a person.

## Never

- Never mark an order paid from a status you did not verify, and never from the payer's browser.
- Never accept or decline a different amount without the owner's explicit decision.
