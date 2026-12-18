---
title: Usage
summary: GET /v1/usage — the balance, the totals, and the rates those tokens were billed at. Free, and it runs no model.
updatedAt: 2026-12-14
order: 2
---

:::endpoint{method=GET path="/v1/usage" auth}
:::

One call answers what is left and what this key has spent:

```bash
curl https://api.plixt.ai/v1/usage \
  -H "Authorization: Bearer plixt-xxxx"
```

{{USAGE_EXAMPLE}}

## The fields

| Field | Unit | What it is |
|---|---|---|
| `balance_cents` | cents | what is left; `850` is $8.50 |
| `usage.requests` | count | every request this key has been charged for |
| `usage.input_tokens` | tokens | uncached input tokens billed at the input rate |
| `usage.cache_tokens` | tokens | cache-answered tokens billed at the cached rate |
| `usage.output_tokens` | tokens | tokens the models generated |
| `usage.cost_milli_cents` | milli-cents | what those requests cost; `1500` is $0.015 |
| `usage.cache_hit_rate` | ratio | cache-read tokens over all prompt tokens, or `null` before the key has spent any |

## What it costs

Nothing. The call runs no model and places no hold on the balance, so it is
safe to poll: a client that reads it before a run and pauses at a low balance
never pays for a `402`:

```http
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

Every request writes one row when it settles: the model, the token counts
and the cost. `usage` is the sum of those rows for this key, and the balance
is the ledger those rows moved. The two are reconciled against each other, so
`cost_milli_cents` and the balance delta agree to the unit.

A top-up adds exactly the credit of one payment: a doubled click is one
PaymentIntent, so it cannot add the same credit twice.

See [transactions](/billing/transactions/) for the row-by-row view, and
[VAT](/billing/vat/) for what a payment carries on top.
