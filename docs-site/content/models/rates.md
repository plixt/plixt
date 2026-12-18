---
title: Rates
summary: What a request costs, in dollars per million tokens, generated from the price sheet the proxy bills against.
updatedAt: 2026-12-16
order: 2
---

Three rates per model, in dollars per million tokens. The table is generated
from the price sheet the proxy bills against, so a rate here is a rate a
request pays.

{{PRICE_TABLE}}

## What each rate covers

- **input per 1M** — every prompt token the model computed, including the
  system prompt Plixt injects; rounded to the cent (`$0.04`).
- **cached per 1M** — every prompt token the cache answered, its own rate,
  never above the input rate; printed to three decimals (`$0.003`).
- **output per 1M** — every token the model generated; rounded to the cent
  (`$0.16`).

A request costs `input × uncached input tokens + cached × cache-answered
tokens + output × generated tokens`, in million-token units. Each leg is
rounded up to the milli-cent the ledger stores, so a billable token never
costs zero. There is no per-request fee and no monthly fee, and the only
minimum is the smallest top-up.

## The unit the API works in

The API answers in **cents** for a balance and **milli-cents** for spend, so
a sub-cent request is never rounded up to a cent:

| API field | Unit | Example |
|---|---|---|
| `balance_cents` | cents | `850` = $8.50 |
| `cost_milli_cents` | thousandths of a cent | `1500` = $0.015 |

The sheet itself is stored in milli-cents per million tokens, which is why a
fractional rate does not round to zero.

## An example, generated

The arithmetic on one request, printed from the catalog at build time, so the
numbers on this page cannot disagree with the sheet above.

{{RATE_EXAMPLE}}

The bill is `cost_milli_cents`, in the ledger and in
[the usage endpoint](/billing/usage/), and the balance moves by exactly that
number: spend is summed in milli-cents so a sub-cent request is never rounded
up to a cent.

:::callout{tone=info}
A price is published per model, not per customer: every caller pays the rate
on this sheet. There is no volume discount, no rounding in your favour and no
minimum spend. Prices exclude VAT, and VAT is added at checkout where it
applies.
:::
