---
title: Retries
summary: Which failures are worth retrying, which never are, and what the Idempotency-Key changes about a retry.
updatedAt: 2026-12-11
order: 3
---

A retry is worth it only where the same request can succeed unchanged.
Five responses say yes, and everything else says no.

## Worth retrying

| Status | Wait |
|---|---|
| `429 rate_limit_error` | `retry_after` seconds from the body; a capacity `429` names no delay, so back off briefly |
| `429 concurrency_limit_error` | until a request in flight finishes |
| `502 upstream_error` | a short backoff: the model could not answer |
| `503 upstream_unconfigured` | a short backoff: the model may become available |
| `504 upstream_error` | a longer backoff: the model did not answer in time |

None of these was charged: the request never produced an answer, so the
balance did not move. A retry of one of them is a new request, and it is
charged only when a model answers it.

## Never retrying

- **`402 insufficient_balance`** — the same request will fail until a top-up.
- **`400`, `413`, `422`, `401`, `403`, `404`, `405`** — the request is wrong,
  the key is wrong, or the id is wrong; a retry sends the same wrong thing.

A `401` retried is a key that gets locked out of troubleshooting: read the
envelope and fix the header.

## Idempotency-Key

Send `Idempotency-Key` on a request. Nothing is stored, so a retry reaches a
model again and is charged only when a model answers it; the key's job is the
request that is still open:

```http
Idempotency-Key: 5f2b6c1e-...
```

- A streamed retry with the same key, while the first one is still running,
  is `409 idempotency_error`. The same key with a different body is `409` too.
- Once the first one has ended, the retry is a new request: a model answers
  it, and it is charged at the published rates.

Use it for a long generation or a tool loop, where a network retry would
otherwise duplicate the request.

## Backoff

- Start at one second, double it, and cap it — a fleet that retries at the
  same instant is a fleet that keeps hitting the same limit.
- Add jitter: forty-nine agents that boot together should not retry together.
- When a `429` names its own delay, use it instead of your own backoff.

:::callout{tone=info}
A `502` means the model could not answer. Wait before retrying, and quote the
request id if it repeats.
:::

## A retry without the key

A client that re-sends a request after a timeout without an
`Idempotency-Key` can pay twice: the first request may have been served and
charged, and the second is a new one.
