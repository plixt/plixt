---
title: opencode
summary: One provider block in opencode.jsonc, with the base URL, the key from the environment, and the catalog ids you want in the picker.
updatedAt: 2026-12-10
order: 1
---

opencode takes an OpenAI-compatible provider as a block, and the block is the
same shape it uses for any other one: an npm adapter, the base URL, the key,
and the models you want to see.

```jsonc
{
  "provider": {
    "plixt": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Plixt",
      "options": {
        "baseURL": "https://api.plixt.ai/v1",
        "apiKey": "{env:PLIXT_API_KEY}"
      },
      "models": {
        "deepseek-v4.1-flash": {
          "name": "DeepSeek V4.1 Flash",
          "limit": { "context": 1048568, "output": 131072 }
        },
        "glm-5.3-flash": {
          "name": "GLM 5.3 Flash",
          "limit": { "context": 1048576, "output": 131072 }
        }
      }
    }
  }
}
```

## The parts that matter

- `{env:PLIXT_API_KEY}` reads the key from the environment, so the file
  never holds it. A prompt that hardcodes the key is a key in a repository.
- a model has to be listed to appear in the picker. `GET /v1/models` is the
  list to copy from, and `limit.context` is the model's own context window —
  see [the catalog](/models/catalog/).
- `npm` is the adapter opencode loads; the OpenAI-compatible one speaks the
  surface Plixt serves, so no other package is needed.

## The two values, without the block

If you would rather move every tool at once, the environment does it:

```
export OPENAI_BASE_URL=https://api.plixt.ai/v1
export OPENAI_API_KEY=plixt-xxxx
```

That is what a first run should use: it proves the endpoint before a config
file is edited.

## What it costs

A model listed with a `cost` block shows a price in the picker, and the price
is a local estimate, not the bill. The bill is the one
[`GET /v1/usage` answers](/billing/usage/): the same rates, from the proxy
that charged them.
