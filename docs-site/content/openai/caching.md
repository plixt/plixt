---
title: Prompt caching
summary: What the proxy puts in front of your prompt, why a short request reports more prompt tokens than you sent, and what a cache read does to the bill.
updatedAt: 2026-12-10
order: 5
---

Every request carries a prefix you did not write. Plixt injects one system
message in front of your messages — one per category, the same bytes for every
request in that category — and it is what makes the upstream cache work at all.

## What the injected message is

- It is the same for every client on a category and different between
  categories, so one category's answer can never be served to another's
  request.
- It is content-neutral: it does not name a model, a customer or a task.
- It is part of the prompt. It is billed as prompt tokens, and it is the part
  of the prefix the upstream keeps warm.

## Why a short prompt reports more tokens

`usage.prompt_tokens` is every prompt token the request cost, the injected
prefix included. A one-line question that reports a few hundred prompt tokens
is not a miscount: it is the prefix plus your line.

```
{"role": "user", "content": "hi"}   →  prompt_tokens: ~500, not ~2
```

## What a cache read is

The upstream tells the proxy how much of the prompt it served from its own
cache. That number comes back as `usage.prompt_tokens_details.cached_tokens`,
and it is the line the price sheet calls `cache read`.

## What it costs you

One rate per prompt token. The sheet quotes an `input` rate and a
`cache read` rate, and for every model in the catalog today **they are the
same number**: a prompt token costs the same whether the upstream served it
from cache or computed it. The two columns exist because the upstream prices
them differently — that difference is our cost, not your price.

So caching changes what a short request costs to serve, not what it costs you.
The number it does change is `cache_hit_rate` on
[your usage](/billing/usage/), which is the share of your prompt tokens that
came back from the cache.

:::callout{tone=info}
A cache is keyed on the exact prefix, so a version bump — a config edit that
changes a model's weights — starts a new prefix and the first request after it
is a full read. That is also why an edited system message at the front of a
conversation costs more on the next turn than the same edit made at the end.
:::

## What is never cached

A partial answer is never cached: a client that hangs up mid-stream pays for
what it read, and the next request starts the answer again. See
[streaming](/openai/streaming/).
