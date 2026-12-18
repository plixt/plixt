---
title: Transactions
summary: The ledger row by row, and the per-model breakdown — what each request cost, and where the balance stood after.
updatedAt: 2026-12-14
order: 3
---

:::endpoint{method=GET path="/v1/keys/me/transactions" auth}
:::

Every request that moved the balance leaves one row. The endpoint returns the
most recent 100 of them for the account's wallet (every key on the account
reads the same ledger):

```bash
curl https://api.plixt.ai/v1/keys/me/transactions \
  -H "Authorization: Bearer plixt-xxxx"
```

{{TRANSACTION_EXAMPLE}}

## The fields that answer a question

| Field | Answers |
|---|---|
| `id` | the row's own id |
| `key_id` | the key the row was written for |
| `kind` | `usage` (a request), `topup`, `grant`/`grant_star`, `refund`, `dispute` or `dispute_won` |
| `amount_milli_cents` | how much, signed: a request is negative, credit is positive |
| `model` | which model was run |
| `input_tokens`, `cache_tokens`, `output_tokens` | the token counts the charge was computed from |
| `balance_after_cents` | the balance the row left behind |
| `timestamp` | Unix seconds |

`amount_milli_cents` is signed on purpose: a row that was charged and a row
that added credit are the same shape, and the sign is the difference. The
internal host column is not in the response.

A top-up is one row per payment. The click and its immediate retry carry one
Stripe idempotency key, so a doubled click is one PaymentIntent and one row,
never two credits.

## The per-model view

:::endpoint{method=GET path="/v1/keys/me/usage-by-model" auth}
:::

`GET /v1/keys/me/usage-by-model` groups the calling key's usage rows by model
and orders them by cost:

{{USAGE_BY_MODEL_EXAMPLE}}

That is the answer to "which model is the bill", and it is the one number
worth reading before a change of model.

## Where else to read it

- `GET /v1/usage` — the totals and the balance, one call, free.
- The console — the same rows as a table, with the top-ups between them.
- `GET /console/export` — the account data export, as one file: the
  account, the sign-in identities, the key ids, the usage, the transactions,
  the orders and the support tickets.
