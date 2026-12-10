---
title: Quickstart
summary: Make a key, point one client at the base URL, and send a first request. Three steps, one endpoint, every model.
updatedAt: 2026-12-10
order: 1
---

Plixt is one OpenAI-compatible endpoint in front of {{MODEL_COUNT}} open models,
in stock and abliterated weights. A request that already works against
`api.openai.com` works here once two values change: the base URL and the key.

:::steps
:::step{title="Make an API key"}
Create an account at [plixt.ai/signup](https://dashboard.plixt.ai/signup), then open
[the dashboard](https://dashboard.plixt.ai/dashboard). The key is shown once, and it
starts with `plixt-`. It is the only credential the API accepts.

If you have a key and no account, the key is what matters: the dashboard and
the key are separate, and the key alone is enough for every endpoint.
:::

:::step{title="Point a client at the base URL"}
The base URL is `https://api.plixt.ai/v1` for the OpenAI surface. Two
environment variables move any OpenAI-compatible tool over:

```
export OPENAI_BASE_URL=https://api.plixt.ai/v1
export OPENAI_API_KEY=plixt-xxxx
```

For Claude Code and the Anthropic SDKs the base URL is
`https://api.plixt.ai` — see [Anthropic Messages](/anthropic/messages/).
:::

:::step{title="Send a request"}
```
curl https://api.plixt.ai/v1/chat/completions \
  -H "Authorization: Bearer plixt-xxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4.1-flash",
    "messages": [{"role": "user", "content": "hello"}]
  }'
```

The answer is an OpenAI `chat.completion` object, with `usage` on it:
`prompt_tokens`, `completion_tokens` and `cached_tokens`. The charge for the
call is on the balance the moment it finishes.
:::
:::

## What to read next

- [Authentication](/getting-started/authentication/) — the header, the key,
  and the three refusals.
- [Chat completions](/openai/chat-completions/) — the request body, the
  response, and streaming.
- [Models and rates](/models/catalog/) — what is served and what it costs.
- [Errors](/errors/status-codes/) — one envelope for every failure.

:::callout{tone=info}
A model id is the only thing that selects a weight. There is no routing table
on the client's side and no model group to pick: send the id from
[the catalog](/models/catalog/) and the proxy routes it upstream.
:::
