---
title: Retries
summary: Which failures are worth retrying, the two that never are, and the header that makes a retry free.
updatedAt: 2026-12-10
order: 3
---

A retry is worth it only where the same request can succeed unchanged.
Four classes say yes, and everything else says no.

## Worth retrying

| Status | Wait |
|---|---|
| `429 rate_limit_error` | `retry_after` seconds from the body |
| `429 concurrency_limit_error` | until a request in flight finishes |
| `502 upstream_error` | a short backoff: the route already changed |
| `503 upstream_unconfigured` | a short backoff: a route may come back |
| `504 upstream_error` | a longer backoff: the upstream timed out |

None of these was charged: the request never produced an answer, so the
balance did not move. Retrying one is not paying twice.

## Never retrying

- **`402 insufficient_balance`** — the same request will fail until a top-up.
- **`400`, `413`, `422`, `401`, `403`, `404`, `405`** — the request is wrong,
  the key is wrong, or the id is wrong; a retry sends the same wrong thing.

A `401` retried is a key that gets locked out of troubleshooting: read the
envelope and fix the header.

## The retry that costs nothing

Send `Idempotency-Key` on a request, and a retry with the same key and the
same body serves the first answer from the cache with no upstream call:

```
Idempotency-Key: 5f2b6c1e-...
```

- The same key with the **same** body is a cache hit: no upstream call, no
  second charge.
- The same key with a **different** body is `422 idempotency_error`: a key
  that names two requests cannot answer both.

That is the retry to use for a request that matters — a long generation, a
tool loop, anything a network blip would otherwise duplicate.

## Backoff

- Start at one second, double it, and cap it — a fleet that retries at the
  same instant is a fleet that keeps hitting the same limit.
- Add jitter: forty-nine agents that boot together should not retry together.
- A `429` names its own delay; use it instead of your own backoff.

:::callout{tone=info}
A `502` is already a failover: the request was moved to every eligible route
before it answered. Retrying it immediately is a third attempt at nothing —
wait for the route to change.
:::

## The retry that is not a retry

A client that re-sends a request after a timeout without an
`Idempotency-Key` pays twice: the first request may have been served and
charged, and the second is a new one. The key is what makes the second a hit.
