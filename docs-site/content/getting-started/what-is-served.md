---
title: What is served
summary: The chat completions and messages paths Plixt answers, the APIs it does not serve, and the exact answer an unsupported path gets.
updatedAt: 2026-12-11
order: 4
aliases: ["/getting-started/compatibility/"]
---

Plixt serves two inference surfaces, not a whole platform: **Chat
Completions** and **Messages**. A client that only sends messages and reads
choices works with its own base URL and key; a client that needs an
embedding, an image or a file does not find it here. The public library API
is served on the same origin with no key; its endpoints are on
[the library API](/knowledge/endpoints/). Plixt also adds one system prompt to
every inference request, billed as prompt tokens and counted toward the
context.

## The paths

| Path | Method | Key | What it is |
|---|---|---|---|
| `/v1/chat/completions` | `POST` | yes | a completion, streamed or not |
| `/v1/models` | `GET` | no | the catalog, without prices |
| `/v1/pricing` | `GET` | yes | the catalog, with prices |
| `/v1/usage` | `GET` | yes | the balance and the spend |
| `/v1/keys/me/transactions` | `GET` | yes | recent transactions |
| `/v1/keys/me/usage-by-model` | `GET` | yes | spend per model |
| `/v1/messages` | `POST` | yes | Messages |
| `/v1/messages/count_tokens` | `POST` | yes | the tokenizer, no charge |
| `/anthropic/v1/messages` | `POST` | yes | Messages, under the fully-qualified adapter path |
| `/anthropic/v1/messages/count_tokens` | `POST` | yes | the tokenizer, under the adapter path |
| `/health` | `GET` | no | liveness |

## The paths that are not served

There is no `/v1/embeddings`, no `/v1/responses`, no `/v1/images/*`, no
`/v1/audio/*`, no `/v1/files`, no `/v1/batches`, no `/v1/fine_tuning/*`, and
no moderation endpoint. Plixt serves those two completion formats; anything
else is a different product.

A request for one of them is not a proxy error and not a page: it is a `404`
with the API's own envelope, because the path matched no route.

```bash
$ curl -s https://api.plixt.ai/v1/embeddings -H "Authorization: Bearer plixt-xxxx"
{"error":{"type":"invalid_request_error","message":"there is no route at this path","request_id":"plixt-…"}}
```

:::callout{tone=info}
A `404` for an unsupported path carries `invalid_request_error` and a `404`
status, which is the one place a class and a status differ on purpose: the
class is the request's, the status is the path's. See
[status codes](/errors/status-codes/).
:::

## What passes through untouched

Every parameter Plixt does not read is forwarded to the model as it arrived,
so a client using a newer Chat parameter is not broken by a proxy that does
not know it yet. The one content Plixt adds is its own system prompt; it also
puts the tool definitions in one stable order and asks a stream for the usage
chunk. The parameters Plixt does read are listed in
[parameters](/chat/parameters/).
