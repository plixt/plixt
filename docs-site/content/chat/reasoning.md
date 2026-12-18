---
title: Reasoning
summary: A reasoning model's thinking channel arrives as reasoning_content on the message, and it is billed as output tokens like any other token it produced.
updatedAt: 2026-12-11
order: 7
---

Every model in the `frontier_reasoning` category thinks before it answers.
That thinking is not hidden from you: it arrives on the message as
`reasoning_content`, beside `content`.

```json
{
  "choices": [{
    "message": {
      "role": "assistant",
      "reasoning_content": "the question asks for a comparison…",
      "content": "GLM 5.3 Abliterated is the longer-horizon one."
    },
    "finish_reason": "stop"
  }]
}
```

## What it costs

`reasoning_content` is tokens the model produced, so it is billed as output
tokens. A reasoning model that thinks for 900 tokens and answers in 120 costs
the 1,020 it produced, not the 120 you read.

That is why a frontier model is the wrong choice for a loop: the thinking is
the bill. The fast category exists for the loops, where a turn is a tool call
and not a plan.

## What it looks like on a stream

On the chat surface the reasoning arrives as `delta.reasoning_content` on
the chunks before the text, then `delta.content`:

```json
data: {"choices":[{"delta":{"reasoning_content":"the question asks for"}}]}
data: {"choices":[{"delta":{"reasoning_content":" a comparison…"}}]}
data: {"choices":[{"delta":{"content":"GLM 5.3"}}]}
```

A client that only reads `delta.content` gets the answer and skips the
thinking; a client that shows both gets the process.

## What the proxy does not do

- It does not hide the thinking channel, and it does not fabricate one: a
  model that did not reason returns no `reasoning_content`.
- It does not truncate it. `max_tokens` is the budget for thinking and answer
  together, so a small budget can be spent before the answer starts — the
  finish reason is `length` and the answer is empty.
- It does not read `reasoning_effort`. The field is forwarded to the model as
  it arrived, so what a value means is the weight's own behaviour. See
  [parameters](/chat/parameters/).

:::callout{tone=warning}
A `finish_reason: "length"` means the output budget ran out, not that the
prompt was too long; on a reasoning model the thinking usually spent it.
Raise `max_tokens` before you retry: a retry with the same budget spends it
on the same thinking.
:::

## On the messages surface

The adapter returns the answer's text and its tool calls. The reasoning
channel is not translated into a `thinking` block, because the weights did not
produce one in that shape: a client that parses `thinking` finds none, and a
client that reads `content` reads the answer. See
[what translates](/messages/differences/).
