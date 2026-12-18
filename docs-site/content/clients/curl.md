---
title: curl
summary: The two requests that prove an endpoint — the catalog without a key, and a completion with one.
updatedAt: 2026-12-11
order: 6
---

Two requests answer "is it wired": the catalog, which needs no key, and a
completion, which does. Plixt adds one system prompt to every completion
request: its tokens are billed as prompt tokens and counted toward the
context.

## The catalog

```bash
curl -s https://api.plixt.ai/v1/models
```

```json
{"object":"list","data":[{"id":"deepseek-v4.1-flash","object":"model",
"owned_by":"plixt","name":"DeepSeek V4.1 Flash","vendor":"DeepSeek",
"weights":"stock","max_context":1048576,"family":"deepseek-v4.1",
"tier":"1m","modalities":["text","image"]}, …]}
```

## A completion

```bash
curl -sN https://api.plixt.ai/v1/chat/completions \
  -H "Authorization: Bearer $PLIXT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4.1-flash",
    "messages": [{"role": "user", "content": "hello"}],
    "stream": true
  }'
```

`-N` is for a streamed answer: it stops curl from buffering the frames. Drop
it for the non-streaming request, and the whole object arrives at once.

## The headers that matter

- `Authorization: Bearer plixt-…` — the key, in the header only.
- `Content-Type: application/json` — required on every POST.
- `x-plixt-request-id` — on the response, the reference to keep.
- `retry_after` — in the body of a `429`, in seconds.

## Reading a failure

```bash
curl -si https://api.plixt.ai/v1/chat/completions \
  -H "Authorization: Bearer $PLIXT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"nope","messages":[]}'
```

```http
HTTP/2 404
x-plixt-request-id: plixt-…
content-type: application/json

{"error":{"type":"not_found_error","message":"there is no such model","request_id":"plixt-…"}}
```

`-i` shows the status and the reference header; the body repeats the
reference, so either one is enough. See [status codes](/errors/status-codes/).
