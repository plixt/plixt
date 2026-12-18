---
title: Messages
summary: "The Messages endpoint: the headers, the request body and the response object."
updatedAt: 2026-12-11
order: 1
---

:::endpoint{method=POST path="/v1/messages" auth}
:::

The same models, in the Messages format, for Claude Code and the
HTTP clients. One key, one balance and the same prices: a format adapter in
front of the same billing path, so the bill is identical to the chat surface.
Plixt adds one system prompt to every request on both surfaces: its tokens
are billed as prompt tokens and counted toward the context.

The endpoint is `POST https://api.plixt.ai/v1/messages`. A messages client
appends `/v1/messages` to the bare host `https://api.plixt.ai`.

## The headers

```http
x-api-key: plixt-xxxx
anthropic-version: 2023-06-01
content-type: application/json
```

`Authorization: Bearer plixt-xxxx` is accepted in place of `x-api-key`, so a
client that only knows the bearer form works too.

`anthropic-version` is accepted and not read: the proxy serves one version of
the shape, so a client that sends it (the SDKs do) and a client that omits it
both work.

## The request

```bash
curl https://api.plixt.ai/v1/messages \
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

```json
{
  "id": "msg_plixt_…",
  "type": "message",
  "role": "assistant",
  "model": "deepseek-v4.1-flash",
  "content": [{"type": "text", "text": "…"}],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {"input_tokens": 512, "cache_read_input_tokens": 0, "output_tokens": 6}
}
```

`usage.input_tokens` on the first frame is a tokenizer measurement, and
`usage.output_tokens` on the last is the count the model reported: see
[streaming events](/messages/streaming/).

:::callout{tone=warning}
`model` in the response is the model that answered, never the name you sent.
A `claude-*` name is an alias onto a real catalog model, so a client reading
`model` sees the weight that produced the answer — see
[model aliases](/messages/model-aliases/).
:::

## What is charged

The same path as the chat surface: prompt tokens and output tokens at the
model's rates. A `max_tokens` of 1024 that stops at 6 output tokens is charged
for six.
