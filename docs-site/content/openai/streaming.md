---
title: Streaming
summary: "Set stream true and read server-sent events: one chunk per delta, the usage on the last chunk, then DONE. Nothing is buffered."
updatedAt: 2026-12-10
order: 2
---

Set `"stream": true` and the answer arrives as server-sent events:

```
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

Every frame is one `data:` line carrying a JSON object, and the object is an
OpenAI `chat.completion.chunk`:

```
data: {"object":"chat.completion.chunk","choices":[{"delta":{"content":"he"}}], …}

data: {"object":"chat.completion.chunk","choices":[{"delta":{"content":"llo"}}], …}

data: {"object":"chat.completion.chunk","choices":[{"delta":{},"finish_reason":"stop"}],"usage":{…}}

data: [DONE]
```

- `delta.content` carries the text as it is produced.
- the chunk with `finish_reason` is the last one, and it carries `usage`.
- `data: [DONE]` closes the stream.

## What the connection does

- `Content-Type: text/event-stream`, and no buffering anywhere on the path: a
  chunk leaves the moment the upstream produced it.
- A comment line is sent every 15 seconds while the model is silent, so a
  proxy or a load balancer does not close an idle connection under a slow
  first token.
- A client that hangs up mid-stream is billed for what it read, not for the
  whole answer: the hold on the balance is settled at the tokens received
  before the hang-up. A partial answer is never cached, so the next call
  pays for the prefix again.

:::callout{tone=warning}
A stream that breaks after the first chunk answers `200` with
`stream_interrupted` in the frame, not a `5xx`: the head was already sent, so
the status cannot change. The usage on that path is the tokens produced
before the break, and it is what the balance is charged.
:::

## When not to stream

A client that buffers the whole body before reading it gets nothing from
streaming, and a streamed request is not resumable. For a batch job, send
`stream: false` and read the one object.
