---
title: Streaming events
summary: The Anthropic event order — message_start, the blocks, message_delta with the real output count, message_stop.
updatedAt: 2026-12-10
order: 3
---

Set `"stream": true` and the answer is a sequence of named events, in the
order the Anthropic protocol fixes:

```
message_start
  content_block_start        (index 0)
    content_block_delta …    (one per text delta)
  content_block_stop
message_delta                (stop_reason + final usage)
message_stop
```

- `message_start` carries the message envelope and a tokenizer measurement of
  `input_tokens`, which is the same count `count_tokens` answers.
- `content_block_delta` carries the text as it is produced.
- `message_delta` carries the `stop_reason` and the final `output_tokens`, the
  number the bill is computed from.
- `message_stop` closes the stream.

## The same transport as the OpenAI surface

`text/event-stream`, nothing buffered, and a keep-alive comment every 15
seconds while the model is silent. A client that hangs up mid-stream is billed
for what it read; a partial answer is never cached.

## Counting before sending

`POST /v1/messages/count_tokens` answers `{"input_tokens": n}` for a request
without running the model, and it is not charged. The count includes the
injected system prompt, so it is the number the model will actually read:

```
curl https://api.plixt.ai/v1/messages/count_tokens \
  -H "x-api-key: plixt-xxxx" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model": "deepseek-v4.1-flash", "messages": [{"role": "user", "content": "hello"}]}'
```

The path is also served as `/anthropic/v1/messages/count_tokens`.

:::callout{tone=warning}
`input_tokens` on `message_start` is a measurement, not an invoice: the real
input count is settled when the stream ends, and a request that fails before
the first event is not charged at all.
:::
