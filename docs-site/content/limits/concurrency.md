---
title: Concurrency
summary: How many requests a key may have open at once, why a stream holds a slot until it ends, and the 429 that says the pool is full.
updatedAt: 2026-12-14
order: 2
---

A key can be capped at a number of requests **in flight**. In flight is not
per minute: it is open right now — a request that has been accepted and has
not finished.

```json
{"error":{"type":"concurrency_limit_error","message":"this key is over its simultaneous-request limit","request_id":"plixt-…","retry_after":1}}
```

## What holds a slot

- A streamed request holds its slot from the first byte until `[DONE]`, so a
  long stream is a slot for its whole life.
- A non-streamed request holds its slot until its answer is assembled.
- A request holds its slot from the moment it arrives to the moment its
  answer is complete, and a slot is never held by a finished request.

## The default

Four requests in flight per customer key. The cap exists so one leaked key
cannot open unbounded streams on the account's whole capacity. An operator
can set a different cap on a key; `0` removes the cap for an admin-minted
key, and it is not the customer default.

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
