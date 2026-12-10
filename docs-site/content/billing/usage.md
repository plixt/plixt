---
title: Usage
summary: GET /v1/usage — the balance, the totals, and the cache hit rate your bill was actually paid at. Free, and it runs no model.
updatedAt: 2026-12-10
order: 2
---

:::endpoint{method=GET path="/v1/usage" auth}
:::

One call answers what is left and what this key has spent:

```
curl https://api.plixt.ai/v1/usage \
  -H "Authorization: Bearer plixt-xxxx"
```

```
{
  "balance_cents": 850,
  "usage": {
    "requests": 142,
    "input_tokens": 285000,
    "cache_tokens": 198000,
    "output_tokens": 47000,
    "cost_milli_cents": 1500,
    "cache_hit_rate": 0.41
  }
}
```

## The fields

| Field | Unit | What it is |
|---|---|---|
| `balance_cents` | cents | what is left; `850` is $8.50 |
| `requests` | count | every request this key has been charged for |
| `input_tokens` | tokens | prompt tokens billed at the input rate |
| `cache_tokens` | tokens | prompt tokens billed as a cache read |
| `output_tokens` | tokens | tokens the models generated |
| `cost_milli_cents` | milli-cents | what those requests cost; `1500` is $0.015 |
| `cache_hit_rate` | ratio | the share of prompt tokens served from cache |

`cache_hit_rate` is weighted by tokens, not averaged per request: it is the
rate your bill was paid at, not a per-request mean. It is `null` before any
prompt token has been spent, so it never reads as a misleading `0`.

## What it costs

Nothing. The call runs no model and places no hold on the balance, so it is
safe to poll — a client that checks before a run and pauses at a low balance
is doing the right thing:

```
GET /v1/usage  →  200, balance 40 → the next call may be a 402
```

The endpoint answers `200` even when the balance is zero: a failure is what a
request gets, not what a status page gets.

:::callout{tone=info}
`GET /v1/usage` is the replacement for a credits endpoint: it answers the
balance *and* this key's spend in one call, and like the balance read, it is
free. There is no `/v1/credits` here.
:::

## Where the numbers come from

Every request writes one row when it settles: the model, the provider, the
three token counts and the cost. `usage` is the sum of those rows for this
key, and the balance is the ledger those rows moved. The two are reconciled
against each other, so `cost_milli_cents` and the balance delta agree to the
unit.

See [transactions](/billing/transactions/) for the row-by-row view, and
[VAT](/billing/vat/) for what a payment carries on top.
