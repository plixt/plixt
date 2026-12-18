---
title: opencode
summary: One config block with the base URL, the key from the environment, and the catalog ids you want in the picker.
updatedAt: 2026-12-11
order: 1
---

opencode takes a compatible endpoint as a block: the adapter, the base URL,
the key and the models you want to see. Plixt adds one system prompt to every
request, billed as prompt tokens and counted toward the context.

Add this entry to opencode's model config:

```jsonc
{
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
        "limit": { "context": 1048576, "output": 384000 }
      },
      "glm-5.3-flash": {
        "name": "GLM 5.3 Flash",
        "limit": { "context": 1048576, "output": 131072 }
      }
    }
  }
}
```

`npm` is the adapter opencode installs for a compatible endpoint; the same
package serves every model under `providers.plixt`.

## The parts that matter

- `{env:PLIXT_API_KEY}` reads the key from the environment, so the file never
  holds it.
- A model has to be listed to appear in the picker. `GET /v1/models` is the
  list to copy from, and `limit.context` is the model's own context window.
- `limit.output` is the model's own answer limit. See
  [the catalog](/models/catalog/).

## The values, without the block

```bash
export PLIXT_BASE_URL=https://api.plixt.ai/v1
export PLIXT_API_KEY=plixt-xxxx
```

## What it costs

A `cost` block in opencode is a local estimate, not the bill. The bill is the
one [`GET /v1/usage` answers](/billing/usage/): the same rates, from the
service that charged them.