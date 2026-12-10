---
title: Cursor
summary: Settings → Models → the OpenAI base URL override and the key. One field each, and the model ids from the catalog.
updatedAt: 2026-12-10
order: 3
---

Cursor can point its OpenAI models at another base URL, and the key is the one
Plixt issues.

:::steps
:::step{title="Open the models settings"}
Settings → Models → OpenAI. Two fields matter: **Override OpenAI Base URL**
and the API key.
:::

:::step{title="Set the two values"}
- Base URL: `https://api.plixt.ai/v1`
- API key: a `plixt-` key

Leave the organisation field empty: it is not used here.
:::

:::step{title="Add the model ids"}
Add the ids you want to use from [the catalog](/models/catalog/), such as
`glm-5.3-flash` or `deepseek-v4.1-flash`. Cursor keeps its own list, so an
id that is not on it is not offered in the picker.
:::
:::

## What works and what does not

- **Chat, edit and agent mode** use the Chat Completions surface, which is
  what Plixt serves.
- **Tool calls** work: they are forwarded, and the model decides when to make
  one. See [tool calling](/openai/tool-calling/).
- **A model that needs an embedding** is a feature Plixt does not serve: the
  codebase index in Cursor is its own, and it does not route through this
  base URL.
- **A Cursor feature that calls the Responses API or an embeddings endpoint**
  is not supported; the base-URL override covers the chat path only.

:::callout{tone=warning}
Cursor's "Verify" button calls the model list on the base URL, so a key that
fails to verify is usually a key that was not saved — not a base URL that is
wrong. Check with `curl https://api.plixt.ai/v1/models` first: it needs no key
at all.
:::

## The check before you configure anything

```bash
curl -s https://api.plixt.ai/v1/models | head -c 200
curl -s https://api.plixt.ai/v1/chat/completions \
  -H "Authorization: Bearer $PLIXT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4.1-flash","messages":[{"role":"user","content":"hello"}]}'
```
