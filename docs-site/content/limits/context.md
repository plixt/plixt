---
title: Context and output
summary: What a model accepts, how the injected prompt counts against it, and the 400 that names the real limit before anything is charged.
updatedAt: 2026-12-11
order: 4
---

Two numbers per model: the **context** it accepts and the **output** it can
produce in one call. Both are on [the catalog](/models/catalog/), and both are
enforced before a request is sent.

## The context

The context is the prompt plus the answer: everything the model reads and
everything it writes has to fit. Every model in the catalog carries a
1,048,576-token context window, so a long file, a long conversation and a
large tool result fit without a summary.

The injected system prompt is part of the prompt, so it is part of the
context. A request sized to the exact number is a request that is over it by
the size of that prompt — see [the injected prefix](/chat/prefix/).

## The output

`max_tokens` is the answer's budget. Two checks happen before the request is
sent:

| Condition | Answer |
|---|---|
| `max_tokens` over 1,000,000 | `400`, "max_tokens exceeds maximum (1M)" |
| `max_tokens` over the model's `max_output` | `400`, "max_tokens N exceeds this model's output limit of M" |

The same checks run on `max_completion_tokens` when that spelling is sent.
Both are `invalid_request_error`, both name the real limit in the sentence,
and neither is charged: no model was called.

## What a context over the window looks like

A prompt that does not fit is refused by the model host, and Plixt returns
the error a caller can act on:

```json
{"error":{"type":"invalid_request_error","message":"the model host rejected this request (most often the context exceeds the model's window)","request_id":"plixt-…"}}
```

The fix is a smaller context: fewer messages, a shorter file, or a model with
a larger window. `POST /v1/messages/count_tokens` measures a request before
you send it, and it is free.

## Sizing a request

:::steps
:::step{title="Count it"}
`POST /v1/messages/count_tokens` with the same body answers `input_tokens`,
the injected prompt included. It runs no model and costs nothing.
:::

:::step{title="Leave room for the answer"}
The context is prompt plus answer, so a prompt that fills the window has no
room left. Budget `max_tokens` for the answer and keep the prompt under the
rest.
:::

:::step{title="Watch the finish reason"}
`finish_reason: "length"` means the output budget ran out, not that the prompt
was too long. On a reasoning model the thinking usually spent it. Raise
`max_tokens` before you retry.
:::
:::
