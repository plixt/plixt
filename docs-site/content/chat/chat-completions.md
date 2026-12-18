---
title: Chat completions
summary: The request body, the response object and the usage block, in the Chat format, with the same model name the catalog lists.
updatedAt: 2026-12-11
order: 1
---

:::endpoint{method=POST path="/v1/chat/completions" auth}
:::

The Chat Completions format. Send a `model`, a `messages` array and
the parameters you already send; read a `chat.completion` object back. Plixt
adds one system prompt to the request, so a body is the client's plus that
prompt.

```bash
curl https://api.plixt.ai/v1/chat/completions \
  -H "Authorization: Bearer plixt-xxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4.1-flash",
    "messages": [
      {"role": "system", "content": "you answer in one line"},
      {"role": "user", "content": "what is a token?"}
    ]
  }'
```

## The response

```json
{
  "id": "chatcmpl-…",
  "object": "chat.completion",
  "created": 1765344000,
  "model": "deepseek-v4.1-flash",
  "choices": [
    {
      "index": 0,
      "message": {"role": "assistant", "content": "…"},
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 42,
    "completion_tokens": 118,
    "total_tokens": 160
  }
}
```

`model` is the model that actually answered, never an alias. `usage` is the
number the bill was computed from: `prompt_tokens` is every prompt token the
request cost, the injected prompt included, and `completion_tokens` is what
the model generated.

## The system prompt we prepend

Plixt puts one system prompt at the start of every request, the same for
every model in a category and different between categories. When the first
message is a system message, the prompt is prefixed to that message's content;
otherwise a system message is inserted first. It is part of the prompt:

- it is billed as prompt tokens, so a very short prompt reports more prompt
  tokens than you sent;
- it counts toward the context window, so a request sized to the exact limit
  is over it by the prefix;
- it names no model, no customer and no task.

The message is not a filter and not a refusal: a request that the weights
answer is answered. See [the injected prefix](/chat/prefix/) for what it
adds.

## What is charged

The charge is on the balance the moment the answer finishes, and it is
computed from the rates on [the price sheet](/models/rates/): input × the
uncached input tokens, cached × the cache-answered tokens and output × the
completion tokens. A request that fails before an answer is not charged. Each
answered request is billed at those rates; a retry after the first request
ended is a new request and is billed again. See [retries](/errors/retries/).

:::callout{tone=warning}
A `200` with `finish_reason: "length"` is a complete answer that ran out of
output budget, not a failure: it is charged, and the fix is a larger
`max_tokens`, not a retry.
:::
