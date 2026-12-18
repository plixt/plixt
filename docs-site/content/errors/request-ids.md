---
title: Request ids
summary: x-plixt-request-id on every response, the same value in every failure — how it is minted, adopted, and what it resolves to.
updatedAt: 2026-12-11
order: 4
---

Every response carries one header, on success or failure:

```http
x-plixt-request-id: plixt-9f1c8b2a-…
```

Every failure body carries the same value as `request_id`, so a client can
quote either one and a support message resolves to one request.

## What it resolves to

| Where | What it holds |
|---|---|
| the row | the class, the status, the model, the route, the client, one detail line |
| the journal | the same reference on the log line, with the internal detail |
| the answer | the same header on the response, and the same value in the body |

One reference, three places, one request. A refusal before a key is read (no
key, or an unknown key) has no row: it is in the journal line the refusal
writes. That is why a support message can be "the request id" rather than a
screenshot.

## How it is minted

- A client that sends its own `x-plixt-request-id` — 8 to 64 characters of
  ASCII letters, digits, `-` and `_` — has it **adopted**, so a proxy that
  already stamped the request keeps its own trace id.
- Anything else is replaced: a reference is always safe in a header, in a body
  and in a support ticket.

A malformed value is not an error. A `401`, a `404` and a `413` all carry a
reference, because the middleware mints it before the handler runs.

## What to put in it

Use the trace id your own system already has. A request that carries the id
of the trace it belongs to can be found by either side:

```http
x-plixt-request-id: 4bf92f3577b34da6
```

## What not to put in it

Nothing secret, and nothing personal: the value is written to a row, printed
in a journal line, and quoted in a support message. A header that identifies
a user is a header that stores a user.

:::callout{tone=info}
The reference is on the response even when the request was refused before a
model was called: a body over the limit, a path that does not exist, or a
method the path does not answer. A failure with no reference is the defect this header
exists to prevent.
:::
