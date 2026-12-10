---
title: Concurrency
summary: How many requests a key may have open at once, why a stream holds a slot until it ends, and the 429 that says the pool is full.
updatedAt: 2026-12-10
order: 2
---

A key can be capped at a number of requests **in flight**. In flight is not
per minute: it is open right now — a request that has been accepted and has
not finished.

```
{"error":{"type":"concurrency_limit_error","message":"this key has too many requests in flight","request_id":"plixt-…"}}
```

## What holds a slot

- A streamed request holds its slot from the first byte until `[DONE]`, so a
  long stream is a slot for its whole life.
- A non-streamed request holds its slot until its answer is assembled.
- A request that answers from [the answer cache](/openai/cache/) holds a slot
  for the fraction of a second it takes to serve.

## The default

No cap: a key may have as many requests in flight as it can open, up to the
rate limit. The cap is an operator setting per key, and it exists so one
leaked key cannot open unbounded streams on the account's whole capacity.

## Why the two limits are separate

A rate limit is a budget of requests over a minute; a concurrency limit is a
budget of requests at an instant. A fleet that opens fifty streams at once is
inside a 60-a-minute rate limit and outside a 10-in-flight cap: the first
limit would never see it.

## What to do with a `429` here

- Do not queue more than the cap: a client that opens fifty when ten is the
  cap gets forty `429`s and no answers.
- Wait for one to finish, not for the clock: the window does not roll over.
- A fan-out that must run many requests should cap its own parallelism to the
  key's limit — which is what the limit is telling you.
