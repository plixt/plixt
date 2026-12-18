---
title: Claude Code
summary: Set the bare host as the base URL, add a Plixt key, and use a catalog id.
updatedAt: 2026-12-11
order: 2
---

Claude Code speaks the Messages format, and Plixt serves it. Set three values:

```text
base URL    https://api.plixt.ai
auth token  plixt-xxxx
model       deepseek-v4.1-flash
```

The base URL is the **bare host**: the client appends `/v1/messages` to it.
A base URL ending in `/v1` produces a path that does not exist.

The auth token is the Plixt key. The endpoint also accepts it as
`Authorization: Bearer` or `x-api-key`.

## The model

Use a catalog id such as `deepseek-v4.1-flash`, or
`glm-5.3-abliterated` for the abliterated weights. The answer reports the
model that ran. See [model aliases](/messages/model-aliases/).

## What is translated

System prompts, multi-turn conversations, text, images, `tool_use` and
`tool_result` blocks, client tools, `tool_choice`, stop sequences and
streaming. Server-side tools are not available, and the adapter ignores them
rather than sending a call the model cannot make. See
[what translates](/messages/differences/).

:::callout{tone=info}
A Claude Code run is a long conversation with many turns. The injected system
prompt is the same on every turn, and its tokens count toward the prompt.
:::

## Proving it

```bash
curl https://api.plixt.ai/v1/messages \
  -H "x-api-key: $PLIXT_API_KEY" \
  -H "content-type: application/json" \
  -d '{"model":"deepseek-v4.1-flash","max_tokens":64,"messages":[{"role":"user","content":"hello"}]}'
```

A `200` with a `message` and `usage` is the endpoint. A `401` is the key, and
a `404` is the model id.