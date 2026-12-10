---
title: Credit and top-ups
summary: Prepaid credit, four top-up amounts, an automatic top-up, and the 402 that stops a request before it runs.
updatedAt: 2026-12-10
order: 1
---

Plixt is prepaid. There is no plan, no subscription and no monthly fee: you
add credit, and every request draws it down at the model's rates. A balance
that does not cover a request is the one failure that stops the request
before any model runs.

## The balance

`GET /v1/usage` answers `balance_cents`:

```
{"balance_cents": 850, "usage": {"requests": 142, "cost_milli_cents": 1500, …}}
```

`850` is $8.50. Spend is recorded in **milli-cents**, so a sub-cent request is
never rounded up to a cent: `1500` is $0.015.

## Adding credit

Four amounts, in the dashboard: **$5, $10, $25 and $50**. Each one is a
Stripe payment — a card, or Apple Pay on a phone — and the credit lands on
the balance as soon as Stripe confirms the payment.

The buttons you see are the amounts this instance can actually take. A box
with one payment rail shows the amounts that rail can serve, so a button
never promises a payment that would fail.

## The automatic top-up

A key can carry one automatic top-up: a **threshold** and an **amount**.

- When the balance falls below the threshold, the amount is added.
- The threshold is clamped to **$1–$10,000** and the amount to **$5–$500**.
- It is set per key in the dashboard, and it can be turned off again.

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
with the reference in the body, and it is **not** sent upstream:

```
{"error":{"type":"insufficient_balance","message":"the balance does not cover this request","request_id":"plixt-…"}}
```

That is deliberate: a request that would overdraw is refused rather than run
and billed into the negative.

- The check runs before the model, so nothing is generated and nothing is
  charged.
- The header is the same check for a client that polls ahead of a run:
  `GET /v1/usage` costs nothing.
- A top-up resumes service on the next request — there is no delay and no
  re-activation step.

## What a request costs

The model's input rate × prompt tokens, plus its output rate × generated
tokens. There is no per-request fee. An answer cache hit is charged at the
cache-read rate, which is [the same rate as input](/openai/caching/) for
every model today.

See [rates](/models/rates/) for the numbers and
[usage](/billing/usage/) for how a month is read.
