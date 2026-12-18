---
title: Any other client
summary: A base URL, a key and a model id, plus one request that proves all three.
updatedAt: 2026-12-11
order: 8
---

A client that speaks chat completions or messages works. There is no SDK of
ours to install and no shim to write. Plixt adds one system prompt to every
request: its tokens are billed as prompt tokens and counted toward the
context.

## The three values

| Value | chat completions | messages |
|---|---|---|
| base URL | `https://api.plixt.ai/v1` | `https://api.plixt.ai` |
| key header | `Authorization: Bearer plixt-…` | `x-api-key: plixt-…` |
| model id | a catalog id | the same catalog id |

A client that only knows one header still works: the messages endpoint
accepts `Authorization: Bearer`, and the chat endpoint accepts `x-api-key`.

## The check

```bash
curl -s https://api.plixt.ai/v1/models > /dev/null && echo "reachable"
curl -s https://api.plixt.ai/v1/chat/completions \
  -H "Authorization: Bearer $PLIXT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4.1-flash","messages":[{"role":"user","content":"hello"}]}' \
  | head -c 120
```

The first line proves the host. The second proves the key and the model. A
failure on the first is a network or host problem. A failure on the second is
the key, the model id or the balance. See
[status codes](/errors/status-codes/).

## One command

To write the client's config from the catalog instead of pasting the values,
run the setup command with the client's slug and key:

```bash
curl -fsSL https://plixt.ai/connect/opencode | sh -s -- plixt-xxxx
```

The thirteen slugs, the files each script merges and the catalog it reads
are on [one command setup](/getting-started/connect/).

## What a client must not need

- **A model list it cannot read.** `GET /v1/models` is public and answers
  the catalog without a key.
- **A `/v1/models/{id}` call.** There is no retrieve-one-model path. Read the
  list and filter it. See [what is served](/getting-started/what-is-served/).
- **A `/v1/credits` call.** `GET /v1/usage` answers the balance and the
  spend, and it is free.
- **An embeddings endpoint.** Not served, on either surface.

## What is worth reading in the answer

`model` is the model that ran, `usage` is what the bill was computed from,
and `x-plixt-request-id` is the reference to quote on a failure.