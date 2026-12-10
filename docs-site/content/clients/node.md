---
title: Node and TypeScript
summary: The OpenAI Node SDK with a baseURL, the Anthropic SDK beside it, and the same streaming loop.
updatedAt: 2026-12-10
order: 5
---

The official Node SDKs take a base URL and nothing else.

## OpenAI SDK

```ts
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://api.plixt.ai/v1",
  apiKey: process.env.PLIXT_API_KEY,
});

const response = await client.chat.completions.create({
  model: "deepseek-v4.1-flash",
  messages: [{ role: "user", content: "hello" }],
});

console.log(response.model, response.usage?.prompt_tokens);
```

Streaming is the SDK's own async iterator:

```ts
const stream = await client.chat.completions.create({
  model: "deepseek-v4.1-flash",
  messages: [{ role: "user", content: "hello" }],
  stream: true,
  stream_options: { include_usage: true },
});

for await (const chunk of stream) {
  const text = chunk.choices?.[0]?.delta?.content;
  if (text) process.stdout.write(text);
}
```

## Anthropic SDK

```ts
import Anthropic from "@anthropic-ai/sdk";

const anthropic = new Anthropic({
  baseURL: "https://api.plixt.ai",
  apiKey: process.env.PLIXT_API_KEY,
});

const message = await anthropic.messages.create({
  model: "deepseek-v4.1-flash",
  max_tokens: 256,
  messages: [{ role: "user", content: "hello" }],
});
```

`baseURL` is the bare host on this surface: the SDK appends `/v1/messages`.

## The reference on a failure

The SDK throws an error object with the status and the body. The body carries
`request_id`, and the same value is on the response header, so a failure can
be quoted instead of described:

```ts
try {
  await client.chat.completions.create({ model: "nope", messages: [] });
} catch (e: any) {
  console.error(e.status, e.error?.request_id ?? e.headers?.["x-plixt-request-id"]);
}
```

See [errors](/errors/envelope/).
