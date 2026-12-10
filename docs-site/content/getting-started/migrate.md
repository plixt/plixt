---
title: Moving a client over
summary: The exact diff from OpenAI, OpenRouter, Anthropic and Refuseless — what changes, what stays, and what a client loses in the move.
updatedAt: 2026-12-10
order: 5
---

A move to Plixt is two values: the base URL and the key. Everything else —
the SDK, the request body, the response shape, the tool loop — is the same
code, because the surface is the OpenAI one.

## From OpenAI

```diff
- client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])
+ client = OpenAI(
+     base_url="https://api.plixt.ai/v1",
+     api_key=os.environ["PLIXT_API_KEY"],
+ )
```

| What | Changes |
|---|---|
| base URL | `https://api.openai.com/v1` → `https://api.plixt.ai/v1` |
| key | an `sk-…` key → a `plixt-…` key |
| model id | an OpenAI id → an id from [the catalog](/models/catalog/) |
| request body | nothing |
| response shape | nothing |

What you lose, and it matters: the OpenAI endpoints Plixt does not serve —
`/v1/responses`, `/v1/embeddings`, `/v1/images/*`, `/v1/audio/*`, `/v1/files`,
`/v1/batches`, `/v1/fine_tuning/*`. See
[what is served](/getting-started/what-is-served/).

## From OpenRouter

The base URL and the key change, and so do the ids: an OpenRouter id is
namespaced (`vendor/model`), and a Plixt id is short (`glm-5.3-flash`).
Read the list from `GET /v1/models` and map the ids you use — there is no
alias table that guesses one from the other.

The two OpenRouter attribution headers are ignored: Plixt does not read them
and does not forward headers upstream.

```diff
- OPENROUTER_API_KEY=sk-or-v1-…
- OPENROUTER_BASE_URL=https://openrouter.ai/api/v1
+ PLIXT_API_KEY=plixt-…
+ OPENAI_BASE_URL=https://api.plixt.ai/v1
```

## From the Anthropic SDK or Claude Code

```diff
- export ANTHROPIC_API_KEY=sk-ant-…
+ export ANTHROPIC_BASE_URL=https://api.plixt.ai
+ export ANTHROPIC_AUTH_TOKEN=plixt-…
```

`ANTHROPIC_BASE_URL` is the bare host: the SDK appends `/v1/messages`. A
`claude-*` model name is aliased onto a catalog model, and
[the response reports the model that answered](/anthropic/model-aliases/).

## From Refuseless

The surface is the same shape, so the move is the base URL, the key and the
ids. Four of their endpoints have no route here:

| Their call | Here |
|---|---|
| `POST /v1/responses` | not served — use `POST /v1/chat/completions` |
| `POST /v1/completions` | not served — use `POST /v1/chat/completions` |
| `POST /v1/embeddings` | not served |
| `GET /v1/credits` | `GET /v1/usage` — the balance and this key's spend, free |
| `POST /v1/top-ups` | no crypto rail — top up in [the dashboard](/billing/credit/) |

Their `credits` call is worth replacing by hand: `GET /v1/usage` answers
`balance_cents` and the key's own usage, it costs nothing and runs no model,
so a pre-flight check against `402` is the same check.

## From a gateway

A gateway that does routing, BYOK, guardrails, traces or Gemini is a different
product. Plixt serves one surface, routes a model to its own upstreams, and
has no plugin layer: a client that needs a Gemini endpoint, a trace export or
its own provider keys keeps that gateway in front of this one.

## The checklist

```md
1. Set the base URL to https://api.plixt.ai/v1 (or the bare host for Anthropic).
2. Replace the key with a plixt- key.
3. Map every model id you send to an id in GET /v1/models.
4. Remove the calls to the endpoints that are not served.
5. Send one request, then read model and usage from the answer.
6. Run the project's own tests.
```

:::callout{tone=warning}
A model id that a client keeps in a config file is the one thing a base-URL
change does not fix. Step 3 is where a move fails silently: an unknown id is
a `404` `not_found_error`, not a fallback to another model.
:::
