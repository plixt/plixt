---
title: Any other client
summary: "Two values and one check: a base URL, a key, and a request that proves both. Everything else is the client's own business."
updatedAt: 2026-12-10
order: 8
---

A client that takes a base URL works. There is no SDK of ours to install and
no shim to write.

## The two values

| Value | OpenAI surface | Anthropic surface |
|---|---|---|
| base URL | `https://api.plixt.ai/v1` | `https://api.plixt.ai` |
| key header | `Authorization: Bearer plixt-…` | `x-api-key: plixt-…` |
| key | a `plixt-` key | the same key |

A client that only knows one header still works: the Anthropic surface
accepts `Authorization: Bearer`, and the OpenAI surface accepts `x-api-key`.

## The check

```bash
curl -s https://api.plixt.ai/v1/models > /dev/null && echo "reachable"
curl -s https://api.plixt.ai/v1/chat/completions \
  -H "Authorization: Bearer $PLIXT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4.1-flash","messages":[{"role":"user","content":"hello"}]}' \
  | head -c 120
```

The first line proves the host; the second proves the key and the model. A
failure on the first is a network or a host problem, and a failure on the
second is the key, the model id or the balance — the status says which. See
[status codes](/errors/status-codes/).

## What a client must not need

- **A model list it cannot read.** `GET /v1/models` is public and answers
  the catalog without a key, so a client that fetches it at startup needs no
  workaround.
- **A `/v1/models/{id}` call.** There is no retrieve-one-model path: read the
  list and filter it. See [what is served](/getting-started/what-is-served/).
- **A `/v1/credits` call.** `GET /v1/usage` answers the balance and the
  spend, and it is free.
- **An embeddings endpoint.** Not served, on either surface.

## What is worth reading in the answer

`model` is the model that ran, `usage` is what the bill was computed from,
and `x-plixt-request-id` is the reference to quote on a failure. A client
that shows the three has everything a support message needs.
