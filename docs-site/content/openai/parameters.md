---
title: Parameters
summary: The request body fields Plixt reads and bills on, and what happens to every other field a client sends.
updatedAt: 2026-12-10
order: 3
---

OpenAI's body, unchanged in shape. Plixt reads a small set of fields to route
and bill the request, and forwards the rest as it arrived — so a client using
a parameter Plixt has never heard of is not broken by the proxy.

## The fields it reads

| Field | Type | Default | What it does |
|---|---|---|---|
| `model` | string | — | required; the id from [the catalog](/models/catalog/) |
| `messages` | array | — | required; `system`, `user`, `assistant` turns |
| `stream` | bool | `false` | server-sent events instead of one object |
| `max_tokens` | int | model's `max_output` | the output budget |
| `temperature` | float | `1.0` | sampling temperature, `0.0`–`2.0` |
| `top_p` | float | `1.0` | nucleus sampling |
| `tools` | array | — | function definitions, see [tool calling](/openai/tool-calling/) |
| `tool_choice` | string or object | `auto` | which tool the model may call |

## The fields it forwards

Everything else — `stop`, `presence_penalty`, `frequency_penalty`, `seed`,
`response_format`, `reasoning_effort`, `logit_bias`, `metadata` and any newer
field — is passed to the model unchanged. Two consequences, both on purpose:

- a field Plixt does not know is not stripped, so a newer OpenAI parameter
  reaches the weights;
- a field the model refuses is the model's refusal, and it comes back in the
  answer, not as a proxy error.

## What selects a model

`model` is the whole routing decision, and it is the id string from the
catalog. There is no alias table on the client's side, no group and no
default: a request without a `model`, or with an id the catalog does not
list, is a `404` with `not_found_error`.

:::callout{tone=info}
An id is pinned to a version. The catalog serves the weights it names, so a
client gets the model it asked for and not "whatever is latest" behind a
floating name. What a version bump means for a cached prefix is in
[caching](/openai/caching/).
:::

## What is billed

`max_tokens` is a budget, not a charge: the bill is the tokens the model
actually produced. A request with a large `max_tokens` that stops early costs
the answer, not the budget.
