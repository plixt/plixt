---
title: The error envelope
summary: One JSON object on every failure, with a stable type, a sentence, and the request id you can quote. The messages surface wraps the same fields.
updatedAt: 2026-12-11
order: 1
---

Every failure on the API surfaces is one object:

```json
{
  "error": {
    "type": "insufficient_balance",
    "message": "the balance does not cover this request's worst case",
    "request_id": "plixt-9f1c…"
  }
}
```

A `429` that names a delay adds the hint:

```json
{
  "error": {
    "type": "rate_limit_error",
    "message": "this key is over its rate limit",
    "request_id": "plixt-9f1c…",
    "retry_after": 12
  }
}
```

## The four fields

| Field | What it is | Stable |
|---|---|---|
| `type` | the kind of failure | yes — the value is a fixed string |
| `message` | one sentence: what happened | yes — the class's sentence, or a more specific one that names a field |
| `request_id` | the reference, also on `x-plixt-request-id` | yes |
| `retry_after` | seconds to wait, on a `429` that names one | yes, when the class names one |

`type` is the field to branch on. A client that parses `message` is parsing
prose that exists to be read, not to be matched.

## The same object on the messages surface

A messages client parses `{"type":"error","error":{…}}`, so the adapter
answers exactly that, with the same `type`, the same sentence and the same
reference:

```json
{"type":"error","error":{"type":"insufficient_balance","message":"…","request_id":"plixt-…"}}
```

One failure, one state, one reference — two envelopes because two SDKs parse
two shapes.

## What is never in it

- Internal detail. A transport error or an internal query is written to the
  journal and the failure row, never to an answer.
- A model host's own error body. It becomes a Plixt error class and a request
  id, never a relayed response.
- The key. No envelope echoes the credential, not even a prefix of it.

## A failure is also a row

Every failure that names a key writes one row with the same reference: the
class, the status, the model, the route, the client and one detail line. A
refusal before a key is read (no key, or an unknown key) writes no row and
lives in the journal line only. That is what makes the reference worth
quoting — it resolves to the row, the journal line and the request, in that
order. See [request ids](/errors/request-ids/).
