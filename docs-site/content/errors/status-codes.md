---
title: Status codes
summary: Every status a client can receive, the type beside it, and whether the same request can be retried as it is.
updatedAt: 2026-12-10
order: 2
---

A status is the coarse answer; `type` is the one to branch on. The table is
the whole contract — a status that is not here is not one the proxy answers.

## The table

| Status | `type` | Retry the same request | What it means |
|---|---|---|---|
| `400` | `invalid_request_error` | no | the body, the model's limits or the path is wrong |
| `401` | `authentication_error` | no | no key, or a key that is not in the account |
| `402` | `insufficient_balance` | no | the balance does not cover this request |
| `403` | `permission_error` | no | the key exists and is disabled |
| `404` | `not_found_error` | no | the model id is not in the catalog |
| `405` | `invalid_request_error` | no | the path exists and this method is not one it answers |
| `413` | `invalid_request_error` | no | the body is over the size limit |
| `422` | `idempotency_error` | no | the same `Idempotency-Key` named a different body |
| `429` | `rate_limit_error` | **yes** | this key is over its rate limit, or the upstream is at capacity |
| `429` | `concurrency_limit_error` | **yes** | this key has too many requests in flight |
| `502` | `upstream_error` | **yes** | every route failed before the first byte |
| `503` | `upstream_unconfigured` | **yes** | no route can take the request at all |
| `504` | `upstream_error` | **yes** | the upstream did not answer in time |
| `200` | `stream_interrupted` | — | the stream started, then broke — see below |

A `200` in the table is not a typo: a stream that breaks after its first
chunk has already sent its head, so the status cannot change. The failure
arrives as a `stream_interrupted` event inside it.

## The statuses that come from the upstream

The proxy translates an upstream's status into the two a caller can act on:

| Upstream said | You get |
|---|---|
| `429` | `429 rate_limit_error`, "upstream model is at capacity, retry shortly" |
| `400`, `413`, `422` | `400 invalid_request_error`, most often a context over the model's window |
| `401`, `403` | `502 upstream_error`, "upstream provider rejected our credentials" — ours to fix |
| `408`, `504` | `504 upstream_error`, a timeout |
| anything else | `502 upstream_error` |

The upstream's own body is never relayed: it can echo our credential and our
cost structure. Its text is the `detail` that goes to the journal.

## What is not an error

- A `200` with `finish_reason: "length"` — the budget ran out, the answer is
  complete and it is charged.
- A `200` with `finish_reason: "content_filter"` — the model refused, and the
  refusal is the answer.
- A `200` with prose instead of JSON — `response_format` is forwarded, not
  enforced. See [structured output](/openai/structured-output/).

:::callout{tone=warning}
A `404` for an unsupported path carries `invalid_request_error`, not
`not_found_error`: the path is the request's problem, not a model's. A `404`
for a model id carries `not_found_error`, because the id is the model's.
:::
