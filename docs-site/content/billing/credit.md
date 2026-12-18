---
title: Credit and top-ups
summary: Prepaid credit, four top-up amounts, an automatic top-up, and the 402 that stops a request before it runs.
updatedAt: 2026-12-16
order: 1
---

Plixt is prepaid. There is no plan, no subscription and no monthly fee: you
add credit, and every request draws it down at the model's rates. A balance
that does not cover a request is the one failure that stops the request
before any model runs.

## The balance

`GET /v1/usage` answers `balance_cents`:

```json
{{BALANCE_SPEND}}
```

`850` is $8.50. Spend is recorded in **milli-cents**, so a sub-cent request is
never rounded up to a cent: `3124` is $0.03124.

## Adding credit

Four quick-pick amounts, in the console: **$5, $10, $25 and $50**. On the
card rail there is also a custom amount field that takes any whole-cent
amount from **$0.50 to $10,000**; a transfer rail takes the four buttons
alone. The card rail is a Stripe payment — a card, or Apple Pay on a phone —
and the credit lands on the balance as soon as Stripe confirms the payment.

Prices exclude VAT. VAT is added at checkout where it applies, and the credit
is the net amount: a $10 top-up from Sweden costs $12.50 and credits $10, and
a $10 top-up under reverse charge or export costs $10 and credits $10. See
[VAT and receipts](/billing/vat/).

The first paid top-up adds **20% bonus credit, capped at $100**: a $10 first
top-up credits $12. Cumulative paid top-ups reach four tiers: **Bronze** at
**$1,000** earns **10%**, **Silver** at **$2,500** earns **15%**, **Gold** at
**$5,000** earns **20%**, and **Platinum** at **$10,000** earns **25%** bonus
credit. The percentage is a share of the amount added on that top-up, not of
the cumulative total: a $1,000 top-up that reaches the $10,000 threshold
earns Platinum's 25% of $1,000 = $250. The first-deposit bonus and a tier
bonus never stack: the larger is paid once. A refund or dispute claws the
bonus back with the credit, and promo, admin and grant credit never counts
toward the tier total.

## The automatic top-up

A key can carry one automatic top-up: a **threshold** and an **amount**.

- When the balance falls below the threshold, the amount is added.
- The threshold is clamped to **$1–$10,000** and the amount to **$5–$500**.
- It is set per key in the console, and it can be turned off again.

Both numbers are clamped rather than rejected, so a form that posts `0` gets
the minimum instead of a silent no-op.

:::callout{tone=warning}
An automatic top-up is a payment that runs without you. A card that expires
turns it into a failure at the worst moment: the threshold is reached, the
charge is declined, and the next request is a `402`. Check the card before
you rely on it.
:::

## When the balance runs out

A request that the balance cannot cover answers `402 insufficient_balance`,
with the reference in the body, and no model runs:

```json
{"error":{"type":"insufficient_balance","message":"the balance does not cover this request's worst case","request_id":"plixt-…"}}
```

That is deliberate: a request that would overdraw is refused rather than run
and billed into the negative.

- The check runs before the model, so nothing is generated and nothing is
  charged.
- `GET /v1/usage` is the same check for a client that polls ahead of a run:
  it costs nothing.
- A top-up resumes service on the next request — there is no delay and no
  re-activation step.

## What a request costs

The model's input rate × the uncached input tokens, its cached rate × the
cache-answered tokens, and its output rate × the tokens it generated. There
is no per-request fee.

See [rates](/models/rates/) for the numbers and
[usage](/billing/usage/) for how a month is read.
