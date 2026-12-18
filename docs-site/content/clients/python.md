---
title: Python
summary: Use requests with the base URL, the key and a catalog id. No SDK is required.
updatedAt: 2026-12-11
order: 4
---

Any HTTP client works. These examples use `requests`. Plixt adds one system
prompt to every request: its tokens are billed as prompt tokens and counted
toward the context.

## Chat completions

```python
import os
import requests

response = requests.post(
    "https://api.plixt.ai/v1/chat/completions",
    headers={"Authorization": f"Bearer {os.environ['PLIXT_API_KEY']}"},
    json={
        "model": "deepseek-v4.1-flash",
        "messages": [{"role": "user", "content": "hello"}],
    },
)
body = response.json()
print(body["model"], body["usage"]["prompt_tokens"])
```

## Messages

```python
response = requests.post(
    "https://api.plixt.ai/v1/messages",
    headers={"x-api-key": os.environ["PLIXT_API_KEY"]},
    json={
        "model": "deepseek-v4.1-flash",
        "max_tokens": 256,
        "messages": [{"role": "user", "content": "hello"}],
    },
)
body = response.json()
print(body["model"], body["usage"]["input_tokens"])
```

## What to read from the answer

- `model` — the model that ran, never an alias.
- `usage.prompt_tokens`, `usage.completion_tokens` — the counts the bill is
  computed from on chat completions.
- `usage.input_tokens`, `usage.output_tokens` — the same counts on messages.
- the `x-plixt-request-id` header — the reference to quote on a failure. See
  [request ids](/errors/request-ids/).

:::callout{tone=info}
`max_tokens` is the budget for thinking and answer together on a reasoning
model, so a small value can be spent before the answer starts. Set it to what
the answer needs.
:::