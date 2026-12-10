---
title: Rates
summary: What a request costs, in dollars per million tokens, generated from the price sheet the proxy bills against.
updatedAt: 2026-12-10
order: 2
---

Three rates per model, in dollars per million tokens. The table is generated
from the price sheet the proxy bills against, so a rate here is a rate a
request pays.

{{PRICE_TABLE}}

## What each rate covers

- **input / M** — every prompt token, including the system prompt the proxy
  injects and any part of the prefix the upstream served from its cache.
- **cache read / M** — the same prompt tokens, at the rate the upstream
  charges for a cache read. For every model today this equals the input rate:
  a prompt token costs the same whether it was cached or not.
- **output / M** — every token the model generated.

A request costs `input × prompt tokens + output × generated tokens`, in
million-token units. There is no per-request fee, no monthly fee and no
minimum.

## The unit the API works in

The API answers in **cents** for a balance and **milli-cents** for spend, so
a sub-cent request is never rounded up to a cent:

| API field | Unit | Example |
|---|---|---|
| `balance_cents` | cents | `850` = $8.50 |
| `cost_milli_cents` | thousandths of a cent | `1500` = $0.015 |

The sheet itself is stored in milli-cents per million tokens, which is why the
cheapest cache reads — a fraction of a cent per million — do not round to
zero.

## An example, measured

A request on `deepseek-v4.1-flash` ($0.066 in, $0.264 out) with a
40,000-token prompt and a 2,000-token answer:

```
input   40,000 × 6600  milli-cents / 1M  =  264 milli-cents
output   2,000 × 26400 milli-cents / 1M  =   53 milli-cents
                                           ───
                                           317 milli-cents  =  $0.00317
```

The bill is `cost_milli_cents`, in the ledger and in
[the usage endpoint](/billing/usage/), and the balance moves by exactly that
number: spend is summed in milli-cents so a sub-cent request is never rounded
up to a cent.

:::callout{tone=info}
A price is published per model, not per customer: every caller pays the rate
on this sheet. There is no volume discount, no rounding in your favour and no
minimum spend.
:::
