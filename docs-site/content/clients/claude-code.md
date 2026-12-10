---
title: Claude Code
summary: Two exports, the bare host as the base URL, and any claude-* name — or a catalog id when you want one weight.
updatedAt: 2026-12-10
order: 2
---

Claude Code speaks the Anthropic Messages format, and Plixt serves it. Two
values move:

```
export ANTHROPIC_BASE_URL=https://api.plixt.ai
export ANTHROPIC_AUTH_TOKEN=plixt-xxxx
```

The base URL is the **bare host**: the SDK appends `/v1/messages` to it, so a
base URL with `/v1` on the end is a path that does not exist.

`ANTHROPIC_AUTH_TOKEN` is the header Claude Code sends, and the proxy accepts
it as a bearer token. `ANTHROPIC_API_KEY` also works, because
`Authorization: Bearer` and `x-api-key` are the same credential here.

## The model names

- any `claude-*` name is accepted and routed to a real catalog model, so a
  tool with a fixed list of names works unchanged;
- a catalog id pins the weight you actually want:
  `deepseek-v4.1-flash`, or `glm-5.3-abliterated` for the refusal-removed
  one.

The answer reports the model that ran, never the name you sent. See
[model aliases](/anthropic/model-aliases/).

## What is translated

System prompts, multi-turn conversations, text, images, `tool_use` and
`tool_result` blocks, client tools, `tool_choice`, stop sequences and
streaming. Server-side tools are not available, and the adapter ignores them
rather than sending a call the model cannot make. See
[what translates](/anthropic/differences/).

:::callout{tone=info}
A Claude Code run is a long conversation with many turns, which makes it the
one client where [the injected system prompt](/openai/caching/) earns its
keep: the prefix is the same on every turn, so the upstream cache holds it
warm from the first turn to the last.
:::

## Proving it

```bash
curl https://api.plixt.ai/anthropic/v1/messages \
  -H "x-api-key: $ANTHROPIC_AUTH_TOKEN" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model":"deepseek-v4.1-flash","max_tokens":64,"messages":[{"role":"user","content":"hello"}]}'
```

A `200` with a `message` and `usage` is the endpoint; a `401` is the key, and
a `404` is the model id.
