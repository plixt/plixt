---
title: Node and TypeScript
summary: Use fetch with the base URL, the key and a catalog id. No SDK is required.
updatedAt: 2026-12-11
order: 5
---

Node 18 and later has `fetch`. Plixt adds one system prompt to every request:
its tokens are billed as prompt tokens and counted toward the context.

## Chat completions

```ts
const response = await fetch("https://api.plixt.ai/v1/chat/completions", {
  method: "POST",
  headers: {
    "Authorization": `Bearer ${process.env.PLIXT_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "deepseek-v4.1-flash",
    messages: [{ role: "user", content: "hello" }],
  }),
});

const body = await response.json();
console.log(body.model, body.usage.prompt_tokens);
```

## Messages

```ts
const response = await fetch("https://api.plixt.ai/v1/messages", {
  method: "POST",
  headers: {
    "x-api-key": process.env.PLIXT_API_KEY!,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "deepseek-v4.1-flash",
    max_tokens: 256,
    messages: [{ role: "user", content: "hello" }],
  }),
});

const body = await response.json();
console.log(body.model, body.usage.input_tokens);
```

## Streaming

Set `stream: true` and read the response body as a stream. The event order is
in [streaming](/chat/streaming/).

## The reference on a failure

The body carries `request_id`, and the same value is on the response header:

```ts
const response = await fetch("https://api.plixt.ai/v1/chat/completions", {
  method: "POST",
  headers: {
    "Authorization": `Bearer ${process.env.PLIXT_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({ model: "nope", messages: [] }),
});

const body = await response.json();
console.error(response.status, body.error?.request_id);
```

See [errors](/errors/envelope/).