---
title: Messages
summary: "The Anthropic Messages endpoint: two paths, the headers the SDKs send, the request body and the response object."
updatedAt: 2026-12-10
order: 1
---

:::endpoint{method=POST path="/anthropic/v1/messages" auth}
:::

The same models, in the Anthropic Messages format, for Claude Code and the
Anthropic SDKs. One key, one balance, the same prices and the same cache-read
rate: a wire-format adapter in front of the same billing path, so the bill is
identical to the OpenAI surface.

Both paths are served, with the same body:

```
https://api.plixt.ai/anthropic/v1/messages      # the fully-qualified path
https://api.plixt.ai/v1/messages                # what an SDK appends to its base URL
```

## The headers

```
x-api-key: plixt-xxxx
anthropic-version: 2023-06-01
content-type: application/json
```

`Authorization: Bearer plixt-xxxx` is accepted in place of `x-api-key`, so a
client that only knows the bearer form works too.

`anthropic-version` is accepted and not read: the proxy serves one version of
the shape, so a client that sends it (the SDKs do) and a client that omits it
both work. The header is in every example because every SDK sends it, not
because the endpoint refuses a request without it.

## The request

```
curl https://api.plixt.ai/anthropic/v1/messages \
  -H "x-api-key: plixt-xxxx" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "deepseek-v4.1-flash",
    "max_tokens": 1024,
    "system": "you answer in one line",
    "messages": [{"role": "user", "content": "hello"}]
  }'
```

## The response

```
{
  "id": "msg_…",
  "type": "message",
  "role": "assistant",
  "model": "deepseek-v4.1-flash",
  "content": [{"type": "text", "text": "…"}],
  "stop_reason": "end_turn",
  "usage": {"input_tokens": 512, "output_tokens": 6}
}
```

`usage.input_tokens` on the first frame is a tokenizer measurement, and
`usage.output_tokens` on the last is the real count from the upstream: see
[streaming events](/anthropic/streaming/).

:::callout{tone=warning}
`model` in the response is the model that answered, never the name you sent.
A `claude-*` name is an alias onto a real catalog model, so a client reading
`model` sees the weight that produced the answer — see
[model aliases](/anthropic/model-aliases/).
:::

## What is charged

The same path as the OpenAI surface: prompt tokens, cached tokens and output
tokens at the model's three rates. A `max_tokens` of 1024 that stops at 6
output tokens is charged for six.
