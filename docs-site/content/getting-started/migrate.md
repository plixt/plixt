---
title: Moving a client over
summary: The base URL, the key and the model id change. The request body and response shape stay the same.
updatedAt: 2026-12-11
order: 5
---

A move to Plixt is three values: the base URL, the key and the model id. The client, the
request body and the response shape stay the same. Plixt adds one system
prompt to every request, billed as prompt tokens and counted toward the
context.

## The diff

```diff
- base_url = "https://your-current-endpoint/v1"
- api_key = "your-current-key"
- model_id = "your-current-model"
+ base_url = "https://api.plixt.ai/v1"
+ api_key = os.environ["PLIXT_API_KEY"]
+ model_id = "deepseek-v4.1-flash"
```

| What | Changes |
|---|---|
| base URL | `https://api.plixt.ai/v1` for chat completions, `https://api.plixt.ai` for messages |
| key | a `plixt-` key |
| model id | an id from [the catalog](/models/catalog/) |
| request body | nothing you send; Plixt adds one system prompt |
| response shape | nothing |

## Endpoints that are not served

Plixt serves chat completions and messages. It does not serve embeddings,
images, audio, files, batches, fine-tuning or a moderation endpoint. See
[what is served](/getting-started/what-is-served/).

## From a gateway

Plixt serves two completion formats and one catalog on one base URL. Policy,
guardrails and traces belong in the client in front of it.

## The checklist

```md
1. Set the base URL to https://api.plixt.ai/v1, or the bare host for messages.
2. Replace the key with a plixt- key.
3. Map every model id you send to an id in GET /v1/models.
4. Remove calls to endpoints that are not served.
5. Send one request, then read model and usage from the answer.
6. Run the project's own tests.
```

:::callout{tone=warning}
A model id in a config file is the one thing a base-URL change does not fix.
An unknown id is a `404 not_found_error`, not a fallback to another model.
:::