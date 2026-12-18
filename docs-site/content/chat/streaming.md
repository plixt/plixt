---
title: Streaming
summary: "Set stream true and read server-sent events: one chunk per delta, the usage on the last chunk, then DONE. Nothing is buffered."
updatedAt: 2026-12-11
order: 2
---

Set `"stream": true` and the answer arrives as server-sent events:

```bash
curl -N https://api.plixt.ai/v1/chat/completions \
  -H "Authorization: Bearer plixt-xxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4.1-flash",
    "messages": [{"role": "user", "content": "hello"}],
    "stream": true
  }'
```

## The frames

Every frame is one `data:` line carrying a JSON object, and the object is a
`chat.completion.chunk`:

```json
data: {"object":"chat.completion.chunk","choices":[{"delta":{"content":"he"}}], …}

data: {"object":"chat.completion.chunk","choices":[{"delta":{"content":"llo"}}], …}

data: {"object":"chat.completion.chunk","choices":[{"delta":{},"finish_reason":"stop"}],"usage":{…}}

data: [DONE]
```

- `delta.content` carries the text as it is produced.
- the chunk with `finish_reason` ends the text.
- one more chunk follows it with an empty `choices` array and the `usage`
  object, so a client reads the counts from a frame and not from prose.
- `data: [DONE]` closes the stream.

## What the connection does

- `Content-Type: text/event-stream`, and no buffering anywhere on the path: a
  chunk leaves as soon as the model produces it.
- A comment line is sent every 15 seconds while the model is silent, so a
  proxy or a load balancer does not close an idle connection under a slow
  first token.
- A client that hangs up mid-stream is billed for what it read, not for the
  whole answer: the hold on the balance is settled at the tokens received
  before the hang-up. A partial answer is not reused, so the next call is billed as a new request.

:::callout{tone=warning}
A stream that breaks after the first chunk cannot change the `200` status:
the head was already sent. The stream ends without a `data: [DONE]` frame.
The usage on that path is the tokens produced before the break, and it is
what the balance is charged.
:::

## When not to stream

A client that buffers the whole body before reading it gets nothing from
streaming, and a streamed request is not resumable. For a batch job, send
`stream: false` and read the one object.
