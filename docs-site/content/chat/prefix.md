---
title: The injected prefix
summary: Every request carries one system message you did not write, and it is why a short request reports more prompt tokens than you sent.
updatedAt: 2026-12-11
order: 5
aliases: ["/chat/caching/"]
---

Every request carries a prefix you did not write. Plixt puts one system
message in front of your messages: if the first message is a system message,
the prompt is prefixed to its content instead. There is one per model
category, the same bytes for every request in that category.

## What the prefix is

- It is the same for every request on a category and different between
  categories, so one category's answer never reaches another category's
  request.
- It is content-neutral: it does not name a model, a customer or a task.
- It is part of the prompt. It is billed as prompt tokens.

## Why a short prompt reports more tokens

`usage.prompt_tokens` is every prompt token the request cost, the prefix
included. A one-line question that reports a few hundred prompt tokens is not
a miscount: it is the prefix plus your line.

```json
{"role": "user", "content": "hi"}   ->  prompt_tokens: ~500, not ~2
```

## What it costs you

The prefix is part of the prompt and is billed at the model's input rate.

## A partial answer

A partial answer is not a completed answer. A client that hangs up mid-stream
pays for what it read, and the next request starts a new answer. See
[streaming](/chat/streaming/).
