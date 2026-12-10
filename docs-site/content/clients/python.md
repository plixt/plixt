---
title: Python
summary: The official OpenAI SDK with a base URL, and the Anthropic SDK beside it — the same code, two surfaces.
updatedAt: 2026-12-10
order: 4
---

The official SDK works as it is: the only change is `base_url`.

## OpenAI SDK

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.plixt.ai/v1",
    api_key="plixt-xxxx",
)

response = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "hello"}],
)

print(response.model)                      # the model that answered
print(response.usage.prompt_tokens)        # what it cost in prompt tokens
print(response.usage.completion_tokens)
```

Streaming is the SDK's own loop, and the usage arrives on the last chunk:

```python
stream = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "hello"}],
    stream=True,
    stream_options={"include_usage": True},
)
for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
```

## Anthropic SDK

```python
import anthropic

client = anthropic.Anthropic(
    base_url="https://api.plixt.ai",
    api_key="plixt-xxxx",
)

message = client.messages.create(
    model="deepseek-v4.1-flash",
    max_tokens=256,
    messages=[{"role": "user", "content": "hello"}],
)
print(message.model, message.usage.input_tokens)
```

`base_url` is the bare host here: the SDK appends `/v1/messages`.

## What to read from the answer

- `response.model` — the model that ran, never an alias.
- `usage.prompt_tokens`, `usage.completion_tokens` — the counts the bill is
  computed from.
- `usage.prompt_tokens_details.cached_tokens` — the part of the prompt the
  upstream served from its cache.
- the `x-plixt-request-id` header — the reference to quote on a failure. See
  [request ids](/errors/request-ids/).

:::callout{tone=info}
`max_tokens` is the budget for thinking and answer together on a reasoning
model, so a small value can be spent before the answer starts. Set it to what
the answer needs, not to what a fast model needed.
:::
