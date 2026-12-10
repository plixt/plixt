---
title: Chat completions
summary: The request body, the response object and the usage block, in the OpenAI format, with the same model name the catalog lists.
updatedAt: 2026-12-10
order: 1
---

:::endpoint{method=POST path="/v1/chat/completions" auth}
:::

The OpenAI format, unchanged. Send a `model`, a `messages` array and the
parameters you already send; read a `chat.completion` object back.

```
curl https://api.plixt.ai/v1/chat/completions \
  -H "Authorization: Bearer plixt-xxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4.1-flash",
    "messages": [
      {"role": "system", "content": "you answer in one line"},
      {"role": "user", "content": "what is a cache read?"}
    ]
  }'
```

## The response

```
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
    "total_tokens": 160,
    "prompt_tokens_details": {"cached_tokens": 0}
  }
}
```

`model` is the model that actually answered, never an alias. `usage` is the
number the bill was computed from: `prompt_tokens` is every prompt token the
request cost, `completion_tokens` is what the model generated, and
`prompt_tokens_details.cached_tokens` is the part of the prompt the upstream
reported as a cache read.

## The system prompt we prepend

Plixt prepends one system message of its own to every request, the same for
every client on that model. It is part of the prompt:

- it is billed as prompt tokens, so a very short prompt reports more prompt
  tokens than you sent;
- it is the part of the prefix the upstream cache keeps warm, which is what
  makes a cache read possible at all;
- it is why the same short request is cheap on the second call and not the
  first.

The message is not a filter and not a refusal: a request that the weights
answer is answered. See [prompt caching](/openai/caching/) for what that means
for the bill.

## What is charged

The charge is on the balance the moment the answer finishes, and it is
computed from the rates on [the price sheet](/models/rates/): input × prompt
tokens, cache read × cached tokens, output × completion tokens. A request that
fails before an answer is not charged; a `502` where every upstream failed is
not charged either. See [retries](/errors/retries/).

:::callout{tone=warning}
A `200` with `finish_reason: "length"` is a complete answer that ran out of
output budget, not a failure: it is charged, and the fix is a larger
`max_tokens`, not a retry.
:::
