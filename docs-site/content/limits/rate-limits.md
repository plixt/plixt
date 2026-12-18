---
title: Rate limits
summary: Sixty requests a minute per key by default, counted in a fixed minute, in the process that serves the request — and what a 429 tells you.
updatedAt: 2026-12-11
order: 1
---

A key may call at 60 requests a minute by default. Over the limit, the
request answers `429` and no model is called.

```json
{"error":{"type":"rate_limit_error","message":"this key is over its rate limit","request_id":"plixt-…","retry_after":37}}
```

`retry_after` is the number of seconds until the window rolls over: use it
instead of your own backoff. A `429` for model capacity names no delay; back
off in that case.

## How the window works

- The window is a **fixed minute** — the integer minute of the clock, not a
  rolling sixty seconds. A key that spends its limit at `:59` gets a fresh
  one at `:00`.
- The count is per key and it lives in the process that serves the request:
  a restart begins a fresh minute, and each instance counts its own.
- A key with a limit of `0` has no per-minute cap. That is an operator
  setting, not a plan.

## The two 429s are different

| `type` | What it means | What to do |
|---|---|---|
| `rate_limit_error` | this key is over its requests per minute | wait `retry_after` |
| `concurrency_limit_error` | this key has too many requests open | wait for one in flight to end |

`rate_limit_error` can also mean the model is at capacity: the message says
"the model is at capacity, retry shortly". The two are
the same status and different sentences, and both are worth retrying. See
[concurrency](/limits/concurrency/).

## What is not rate limited

`GET /v1/models` and `GET /health` carry no key, so they are not counted
against one. The public library reads carry no key either; the CVE record
and CVE search reads apply their own per-address budget of 60 a minute.

`GET /v1/usage` is authenticated and is counted like any other request, so a
client that polls it should budget for it. It and `GET /v1/pricing` still
answer at a zero balance: the balance wall is on inference, not on the reads
that tell you the balance and the rates.

:::callout{tone=warning}
A retry storm is the failure this limit exists to prevent: a fleet that
retries at the same instant keeps hitting the same minute. Jitter the retry,
and let a `429` name the delay.
:::
