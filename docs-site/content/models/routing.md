---
title: Model selection and failures
summary: The model id selects the weight set. A request is never moved to a different model, and a request that gets no answer is not charged.
updatedAt: 2026-12-11
order: 4
---

The `model` field is the whole selection. Plixt serves the weight set named by
that id and does not substitute another model.

## When a request fails

| Status | What it means | Retry the same request |
|---|---|---|
| `429 rate_limit_error` | the key is over its rate limit, or the model is at capacity | yes, after the named delay |
| `502 upstream_error` | the model could not answer before the stream started | yes, with backoff |
| `503 upstream_unconfigured` | no model host can serve this model right now | yes, with backoff |
| `504 upstream_error` | the model did not answer in time | yes, with backoff |

A request that produces no answer is not charged. A retry is a new request and
is charged only when a model answers it.

`400`, `401`, `402`, `403` and `404` need a change to the request, the key or
the balance. Retrying them unchanged repeats the failure. `409` means the
Idempotency-Key is still in flight or was reused with a different body; send
the retry once the first response completes.

## After a stream starts

A stream that breaks after its first chunk cannot change the `200` status:
the head has already been sent. The stream ends without a `data: [DONE]`
frame. Tokens already received are billed.

## Limits

Context and output limits are properties of the served weight set. Read the
exact numbers in [the catalog](/models/catalog/).