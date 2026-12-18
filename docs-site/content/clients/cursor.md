---
title: Cursor
summary: Settings → Models → the base URL, the key, and the model ids from the catalog.
updatedAt: 2026-12-11
order: 3
---

Cursor can point its chat models at another base URL. Plixt adds one system
prompt to every request: its tokens are billed as prompt tokens and counted
toward the context.

:::steps
:::step{title="Open the models settings"}
Settings → Models. Two fields matter: the base URL override and the API key.
:::

:::step{title="Set the base URL and the key"}
- Base URL: `https://api.plixt.ai/v1`
- API key: a `plixt-` key

Leave the organisation field empty: it is not used here.
:::

:::step{title="Add the model ids"}
Add the ids you want from [the catalog](/models/catalog/), such as
`glm-5.3-flash` or `deepseek-v4.1-flash`. Cursor keeps its own list, so an id
that is not on it is not offered in the picker.
:::
:::

## What works and what does not

- **Chat, edit and agent mode** use the chat completion path Plixt serves.
- **Tool calls** work: they are forwarded, and the model decides when to make
  one. See [tool calling](/chat/tool-calling/).
- **A feature that needs embeddings** is not served. The codebase index is
  Cursor's own and does not route through this base URL.
- **A feature that calls a different API** is not supported. The base-URL
  override covers the chat path only.

:::callout{tone=warning}
Cursor's verify button calls the model list on the base URL. A key that fails
to verify is a key that was not saved. Check with
`curl https://api.plixt.ai/v1/models` first: it needs no key.
:::

## The check before you configure anything

```bash
curl -s https://api.plixt.ai/v1/models | head -c 200
curl -s https://api.plixt.ai/v1/chat/completions \
  -H "Authorization: Bearer $PLIXT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4.1-flash","messages":[{"role":"user","content":"hello"}]}'
```