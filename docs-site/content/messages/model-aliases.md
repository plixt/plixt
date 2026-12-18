---
title: Model aliases
summary: A claude-* name is an alias onto a real catalog model, and the response reports the weight that actually answered.
updatedAt: 2026-12-11
order: 2
---

On the Messages surface, a tool that only offers Claude model names still
works: a `claude-*` name is accepted and resolves to a real catalog model.
Nothing else is different — the same key, the same balance, the same rates.

## What a name resolves to

| What you send | What runs |
|---|---|
| an id from [the catalog](/models/catalog/) | that model, exactly |
| any `claude-*` name | the alias target |

The alias target is `PLIXT_CLAUDE_ALIAS` when that variable names a model in
the catalog. Otherwise it is the cheapest per-token model in the catalog
(`deepseek-v4.1-flash` today). An alias never selects a model outside the
catalog.

## The response names the real model

```json
{"type": "message", "model": "deepseek-v4.1-flash", …}
```

A client that shows `model` shows the weight that answered, never a name we did
not run. If a tool requires a Claude-shaped name back, the name it sent is the
one it configured; the answer's `model` is the truth.

:::callout{tone=info}
To pin exactly one weight, send its catalog id. An alias is a convenience for a
client that cannot be configured with a model id at all: a tool with a fixed
list of names, or a default that must resolve to a valid model.
:::

## What an unknown name is

A name that is neither a catalog id nor a `claude-*` alias is a `404` with
`not_found_error`. The proxy does not guess a model for a name it does not
know, because a guess is a bill the caller did not choose.
