---
title: Parameters
summary: The request body fields Plixt reads and bills on, and what happens to every other field a client sends.
updatedAt: 2026-12-11
order: 3
---

Chat's body, unchanged in shape. Plixt reads a small set of fields to route
and bill the request, and forwards the rest as it arrived — so a client using
a parameter Plixt has never heard of is not broken by the proxy.

## The fields it reads

| Field | Type | Default | What it does |
|---|---|---|---|
| `model` | string | — | required; the id from [the catalog](/models/catalog/) |
| `messages` | array | — | required; `system`, `user`, `assistant` turns |
| `stream` | bool | `false` | server-sent events instead of one object |
| `max_tokens` | int | the model's own default | the output budget; `max_output` is the cap a larger value is refused against |
| `max_completion_tokens` | int | — | the same output budget under its newer spelling |
| `tools` | array | — | the function definitions, forwarded in one stable order |
| `n`, `best_of` | int | `1` | validated to 1–128; multiply the hold across all generated completions |
| `stream_options` | object | — | rewritten on a stream to ask for the usage chunk |

Those fields are what Plixt reads to route, validate and bill the request, and
`tools` to put its definitions in one order, so the shared prefix is the same
bytes for every request on a model. The alternate output-limit spellings
`max_output_tokens`, `max_new_tokens` and `num_predict` are read only to
raise the hold, never to refuse the request. `temperature`, `top_p`,
`tool_choice` and every other field are forwarded, not interpreted, so their
defaults and ranges are the weights'.

## The fields it forwards

Everything else — `stop`, `presence_penalty`, `frequency_penalty`, `seed`,
`response_format`, `reasoning_effort`, `logit_bias`, `metadata` and any newer
field — is passed to the model unchanged. Two consequences, both on purpose:

- a field Plixt does not know is not stripped, so a newer Chat parameter
  reaches the weights;
- a field the weights reject comes back as a `400 invalid_request_error`
  translated from the host, not as a proxy error about a field Plixt never
  read.

## What selects a model

`model` is the whole selection, and it is the id string from the
catalog. There is no alias table on the client's side, no group and no
default: a request without a `model` is a `400 invalid_request_error`, and an
id the catalog does not list is a `404` with `not_found_error`.

:::callout{tone=info}
An id names one weight set, not an alias that silently moves to another
model. Where the host publishes a versioned id, the catalog pins it. The
prefix is described in [the injected prefix](/chat/prefix/).
:::

## What is billed

`max_tokens` is a budget, not a charge: the bill is the tokens the model
actually produced. A request with a large `max_tokens` that stops early costs
the answer, not the budget.
