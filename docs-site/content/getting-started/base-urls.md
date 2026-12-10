---
title: Base URLs
summary: Two names carry the API — api.plixt.ai for both wire formats, and the apex for the site. Which path belongs to which surface.
updatedAt: 2026-12-10
order: 3
---

Plixt answers on a small, fixed set of names. Each name serves one surface,
and a request for something the name does not serve is a `404`, not a page.

| Name | Serves | Anything else |
|---|---|---|
| `api.plixt.ai` | `/v1/*`, `/anthropic/*`, `/health` | `404`, plain text |
| `plixt.ai` | the site, the docs, and the same API routes | `/dashboard*`, `/login` → the panel host |
| `dashboard.plixt.ai` | the signed-in panel, sign-in, the CLI flow | `/` → `/dashboard`; `/v1/*` → `api.plixt.ai` |
| `status.plixt.ai` | the status page, `/health` | `/` → `/status` |
| `docs.plixt.ai` | this reference | — |

## The OpenAI surface

```
https://api.plixt.ai/v1
```

A client appends its own path, so `.../v1` plus `/chat/completions` is
`POST https://api.plixt.ai/v1/chat/completions`. The catalog is
`GET https://api.plixt.ai/v1/models`.

## The Anthropic surface

```
https://api.plixt.ai
```

The Anthropic SDK appends `/v1/messages` to its base URL, so the base URL is
the bare host. A client configured with a full path can use
`https://api.plixt.ai/anthropic/v1/messages` instead; both are the same
endpoint, and both are served.

The apex, `https://plixt.ai`, answers the same API routes — the same `/v1/*`
and the same `/anthropic/*` — so a client that cannot be pointed at a second
hostname still works. `api.plixt.ai` is the name to configure, because it is
the one that serves nothing else.

:::callout{tone=info}
The API origin never serves HTML. `api.plixt.ai/docs` is not this reference:
that URL is a `404` on the API host, and the docs live at
`https://docs.plixt.ai`.
:::

## Why the split exists

A cookie set on the site cannot leak into an API call, and a page served on
the API host cannot be cached as an answer. One page has one name: every
marketing page is served from `plixt.ai`, every signed-in page from
`dashboard.plixt.ai`, and every API route from `api.plixt.ai`.
