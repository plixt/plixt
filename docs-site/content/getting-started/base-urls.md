---
title: Base URLs
summary: Two base URLs carry the API, and the apex carries the site. Which path belongs to which format.
updatedAt: 2026-12-11
order: 3
---

Plixt answers on a small, fixed set of names. Each name serves one surface:
a path outside that surface redirects to the name that serves it, and the API
host answers `404` with JSON. Plixt adds one system prompt to every request
on both surfaces: its tokens are billed as prompt tokens and counted toward
the context.

| Name | Serves | Anything else |
|---|---|---|
| `api.plixt.ai` | `/v1/*`, `/anthropic/*`, `/health` | `404`, JSON |
| `plixt.ai` | the site and the same API routes | `/docs` → `docs.plixt.ai`; `/console*`, `/login`, `/signup`, `/forgot`, `/reset*`, `/verify`, `/auth/*`, `/cli/*` → the console host; `/status` → the status host |
| `console.plixt.ai` | the signed-in console, sign-in, sign-up, the CLI flow | `/` → `/console`; `/v1/*`, `/anthropic/*` → `api.plixt.ai`; anything else → `plixt.ai` |
| `status.plixt.ai` | the status page, `/health` | `/` → `/status` |
| `docs.plixt.ai` | this reference | — |

## Chat completions

```text
https://api.plixt.ai/v1
```

A client appends its own path, so `.../v1` plus `/chat/completions` is
`POST https://api.plixt.ai/v1/chat/completions`. The catalog is
`GET https://api.plixt.ai/v1/models`.

## Messages

```text
https://api.plixt.ai
```

A Messages client appends `/v1/messages` to its base URL, so the base URL is
the bare host. The endpoint is `POST https://api.plixt.ai/v1/messages`.

The apex, `https://plixt.ai`, answers the same `/v1/*` API routes, so a client
that cannot be pointed at a second hostname still works. `api.plixt.ai` is the name to configure, because it is
the one that serves nothing else.

:::callout{tone=info}
The API origin never serves HTML. `api.plixt.ai/docs` is not this reference:
that URL is a `404` on the API host, and the docs live at
`https://docs.plixt.ai`.
:::

## Why the split exists

A cookie set on the site cannot leak into an API call. One page has one name:
every marketing page is served from `plixt.ai`, this reference from
`docs.plixt.ai`, every sign-in and signed-in page from `console.plixt.ai`, and
the API from `api.plixt.ai`. The apex answers the same `/v1/*` routes so a
client that cannot move hosts still works.
