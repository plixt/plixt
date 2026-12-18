---
title: Status codes
summary: Every status a client can receive, the type beside it, and whether the same request can be retried as it is.
updatedAt: 2026-12-11
order: 2
---

A status is the coarse answer; `type` is the one to branch on. The table is
the whole contract: a status on a completion request is one of these, and the
two rows at the end are the adapter and the operator surface.

## The table

| Status | `type` | Retry the same request | What it means |
|---|---|---|---|
| `400` | `invalid_request_error` | no | the body, the model's limits or the path is wrong |
| `401` | `authentication_error` | no | no key, or a key that is not in the account |
| `402` | `insufficient_balance` | no | the balance does not cover this request's worst case |
| `403` | `permission_error` | no | the key is disabled or expired, its account has not proved its address, or the model is outside the key's model list |
| `404` | `not_found_error` | no | the model id is not in the catalog |
| `405` | `invalid_request_error` | no | the path exists and this method is not one it answers |
| `413` | `invalid_request_error` | no | the body is over the size limit |
| `409` | `idempotency_error` | after it completes | the same `Idempotency-Key` is already in flight, or was used with a different body |
| `429` | `rate_limit_error` | **yes** | this key is over its rate limit, or the model is at capacity |
| `429` | `concurrency_limit_error` | **yes** | this key has too many requests in flight |
| `502` | `upstream_error` | **yes** | the model could not answer before the stream started |
| `503` | `upstream_unconfigured` | **yes** | the model is not available right now |
| `504` | `upstream_error` | **yes** | the model did not answer in time |
| `502` | `adapter_error` | no | the request could not be translated for this endpoint |
| `500` | `operator_error` | no | the call did not complete; quote the reference |
| `200` | `stream_interrupted` | — | the stream started, then broke — see below |

A `200` in the table is not a typo: a stream that breaks after its first
chunk has already sent its head, so the status cannot change. The stream
ends without a `data: [DONE]` frame; `stream_interrupted` is the class for
that state.

## How a model-host status is translated

The proxy translates a host's status into the two a caller can act on:

| The host said | You get |
|---|---|
| `429` | `429 rate_limit_error`, "the model is at capacity, retry shortly" |
| `400`, `413`, `422` | `400 invalid_request_error`, "the model host rejected this request (most often the context exceeds the model's window)" |
| `401`, `403` | `502 upstream_error`, "the model host rejected the request" — ours to fix |
| `408`, `504` | `504 upstream_error`, "the model host timed out" |
| anything else | `502 upstream_error`, "the model host could not answer" |

The host's own body is never relayed. It can contain internal detail. The
caller gets the Plixt error class and the request id.

## What is not an error

- A `200` with `finish_reason: "length"` — the budget ran out, the answer is
  complete and it is charged.
- A `200` with `finish_reason: "content_filter"` — the model refused, and the
  refusal is the answer.
- A `200` with prose instead of JSON — `response_format` is forwarded, not
  enforced. See [structured output](/chat/structured-output/).

:::callout{tone=warning}
A `404` for an unsupported path carries `invalid_request_error`, not
`not_found_error`: the path is the request's problem, not a model's. A `404`
for a model id carries `not_found_error`, because the id is the model's.
:::
