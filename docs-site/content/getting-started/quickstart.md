---
title: Quickstart
summary: Make an account, create a key, point one client at the base URL and send a first request. Four steps, one endpoint, chat completions and messages.
updatedAt: 2026-12-11
order: 1
---

Plixt is one endpoint in front of {{MODEL_COUNT}} open models, in stock and
abliterated weights. It serves chat completions and messages. A
compatible request works here once three values change: the base URL, the
key and the model id. Plixt adds one system prompt to every request, billed as prompt tokens.

:::steps
:::step{title="Make an account"}
Sign up at [console.plixt.ai/signup](https://console.plixt.ai/signup); the
console at [console.plixt.ai/console](https://console.plixt.ai/console) is
where the balance and the keys live. There is no free tier and no trial
credit: a new account starts at zero, the quick top-ups are $5, $10, $25 and
$50 (a card top-up also takes a custom amount from $0.50 to $10,000), a
top-up credits the net amount, and checkout shows the exact VAT before you
pay.

If you have a key and no account, the key is what matters: the console and
the key are separate, and the key alone is enough for every endpoint.
:::

:::step{title="Make an API key"}
The key is shown once, and it starts with `plixt-`. It is the only
credential the customer API accepts. A lost or exposed key is revoked on the
API keys page in the console, and a new one is generated there.
:::

:::step{title="Point a client at the base URL"}
The base URL is `https://api.plixt.ai/v1` for chat completions. Three values
move a client over:

```bash
export PLIXT_BASE_URL=https://api.plixt.ai/v1
export PLIXT_API_KEY=plixt-xxxx
export PLIXT_MODEL=deepseek-v4.1-flash
```

For messages, the base URL is `https://api.plixt.ai` — see
[Messages](/messages/messages/).
The unsupported APIs — Responses, embeddings, images, audio, files, batches
and fine-tuning — are listed in [what is served](/getting-started/what-is-served/).
:::

:::step{title="Send a request"}
```bash
curl https://api.plixt.ai/v1/chat/completions \
  -H "Authorization: Bearer plixt-xxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4.1-flash",
    "messages": [{"role": "user", "content": "hello"}]
  }'
```

The answer is a `chat.completion` object, with `usage` on it:
`prompt_tokens` and `completion_tokens`. `prompt_tokens` includes the system
prompt Plixt adds. The charge for the call is on the balance the moment it
finishes.
:::
:::

## What to read next

- [Authentication](/getting-started/authentication/) — the header, the key,
  and the three refusals.
- [One command setup](/getting-started/connect/) — write a client's whole
  config from the catalog with one command.
- [Chat completions](/chat/chat-completions/) — the request body, the
  response, and streaming.
- [Models and rates](/models/catalog/) — what is served and what it costs.
- [Errors](/errors/status-codes/) — one envelope for every failure.

:::callout{tone=info}
A model id is the only thing that selects a weight. Send the id from
[the catalog](/models/catalog/) and Plixt serves that weight set.
:::
