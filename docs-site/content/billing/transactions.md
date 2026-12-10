---
title: Transactions
summary: The ledger row by row, and the per-model breakdown — what each request cost, which provider served it, and where the balance stood after.
updatedAt: 2026-12-10
order: 3
---

:::endpoint{method=GET path="/v1/keys/me/transactions" auth}
:::

Every request that moved the balance leaves one row. The endpoint returns the
most recent 100 of them for the calling key:

```
curl https://api.plixt.ai/v1/keys/me/transactions \
  -H "Authorization: Bearer plixt-xxxx"
```

```
{"transactions": [
  {
    "id": 4821,
    "key_id": "plixt-…",
    "kind": "usage",
    "amount_milli_cents": -317,
    "model": "deepseek-v4.1-flash",
    "provider": "…",
    "input_tokens": 42000,
    "cache_tokens": 0,
    "output_tokens": 2100,
    "balance_after_cents": 850,
    "timestamp": "2026-12-10T09:41:02Z"
  }
]}
```

## The fields that answer a question

| Field | Answers |
|---|---|
| `kind` | what moved the balance: a request, a top-up, an adjustment |
| `amount_milli_cents` | how much, signed: a request is negative, credit is positive |
| `model` | which model was run |
| `provider` | which upstream served it — the route, not the model |
| `input_tokens`, `cache_tokens`, `output_tokens` | the three counts the charge was computed from |
| `balance_after_cents` | the balance the row left behind |

`amount_milli_cents` is signed on purpose: a row that was charged and a row
that added credit are the same shape, and the sign is the difference.

## The per-model view

:::endpoint{method=GET path="/v1/keys/me/usage-by-model" auth}
:::

`GET /v1/keys/me/usage-by-model` groups the same rows by model and orders
them by cost:

```
{"usage_by_model": [
  {"model": "deepseek-v4.1-flash", "requests": 96, "input_tokens": 210000,
   "cache_tokens": 190000, "output_tokens": 31000, "cost_milli_cents": 1410}
]}
```

That is the answer to "which model is the bill", and it is the one number
worth reading before a change of model.

## The provider column is the margin

A row names the provider that served it, so a model answered by a route it
did not start on is visible in the ledger rather than only in the answer. The
reason for a route change — a degraded provider, a hedge, a failure — is on
[the routing page](/models/routing/); the row is where it becomes money.

:::callout{tone=info}
A cached answer is a row like any other: it is charged, and it names the
provider of the answer it replayed. The difference is that no upstream call
was made for it, which is why the row and the upstream bill disagree.
:::

## Where else to read it

- `GET /v1/usage` — the totals and the balance, one call, free.
- The dashboard — the same rows as a table, with the top-ups between them.
- `GET /dashboard/export` — everything the account holds, as one file.
