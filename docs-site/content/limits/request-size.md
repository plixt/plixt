---
title: Request size
summary: A body over 10 MB is a 413 with a reference, refused before a model runs and before anything is charged.
updatedAt: 2026-12-10
order: 3
---

The request body is capped at **10 MB**. A larger body is refused before a
model runs, before a route is chosen and before anything is charged:

```
HTTP/2 413
x-plixt-request-id: plixt-…

{"error":{"type":"invalid_request_error","message":"That request is too large","request_id":"plixt-…"}}
```

`413` carries `invalid_request_error`, not a class of its own: the body is the
request's problem.

## Why 10 MB

The largest context is a million tokens, which is roughly four megabytes of
text. Ten is that with room for a long conversation, a tool schema and an
inline image — and it is a ceiling that turns a runaway payload into a `413`
instead of a process that has to allocate it.

## What counts toward it

The whole body, as it goes on the wire: the messages, the tool definitions,
the image data URLs and the encoding. An image sent inline is part of the
body, so a large screenshot is the one content part that can reach the limit
on its own. See [vision](/openai/vision/).

:::callout{tone=info}
A `413` is the same answer at the edge and in the app: the proxy in front of
the service enforces the same limit, so a body over it never reaches the
service at all. Either way the answer is the same envelope, with the same
reference.
:::

## What is not capped

- The answer. `max_output` on the model is the output ceiling, and the
  context is the model's own. See [context](/limits/context/).
- The number of messages. There is a size limit, not a count limit.
