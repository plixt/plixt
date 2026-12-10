---
title: The catalog
summary: Every model Plixt serves, with its family, its context window and its tier — generated from the config the proxy loads at boot.
updatedAt: 2026-12-10
order: 1
---

{{MODEL_COUNT}} models, in stock and abliterated weights, on one endpoint. The
table is generated from the proxy's own configuration when these docs are
built, so a model listed here is a model the endpoint answers.

{{CATALOG_TABLE}}

## What the columns are

Each column is one term, and [how a model is named](/models/naming/) is the
whole convention: the id a request sends, the name a page prints, and the
provider's own id behind them.

- **model id** — the exact string a request sends in `model`. It is stable:
  a renamed model gets a new id and the old one stays as an alias.
- **display name** — the label a page prints. It is the weights' name
  without the vendor, which is its own column, and without the version,
  which is a field on the model.
- **vendor** — the organisation that made the weights. The dashboard groups a
  customer's usage by it, so the table, the price sheet and the dashboard
  name one vendor for one model.
- **weights** — `stock` or `abliterated`, the two sets the model is served
  in. It is a field in the catalog, and the id's `-abliterated` suffix
  mirrors it: a page reads the field, never the suffix and never the name.
- **family** — the weights the id belongs to. Two ids in one family are two
  versions or two weight sets of the same model.
- **context** — the maximum prompt plus answer the model accepts, in tokens,
  printed as the number itself. Not "1M" and not "262K": an abbreviation is
  short by the tokens it drops, and a client sizes a request against the
  number.
- **max output** — the largest answer the model produces in one call.
- **tier** — the context tier the model is served at.

## By category

{{CATALOG_BY_CATEGORY}}

## The two weight sets

A model id ending in `-abliterated` is the model with the refusal
direction removed: it answers what the stock weights decline. It is a
different weight set with its own price, not a flag on the stock model, and
[which ids pair](/models/abliterated/#which-models-pair) is generated from the
catalog.

Stock weights are the model as its vendor shipped it. A client that needs the
vendor's own behaviour — a refusal included — sends the id without the suffix.

:::callout{tone=info}
The catalog is read-only and needs no key: `GET /v1/models` answers the id,
the name, the family, the context window and the tier. It carries no prices,
so it is safe to call from a client at startup. The price sheet is
`GET /v1/pricing`, which needs a key.
:::

## Accepted spellings

An upstream's own id is accepted and folded onto the catalog id, so a client
migrated from the provider behind Plixt does not have to rename anything: the
namespaced id the upstream uses (`vendor/model-version`) resolves to the
catalog id that serves it, and the response names the catalog id.

Everything else keys on the catalog id — the price row, the cache key and the
usage aggregate — so one model reached by two spellings is one model in the
bill.

An id that is in no catalog and in no upstream's list is a `404`
`not_found_error`. The proxy does not guess a model for a name it does not
know, because a guess is a bill the caller did not choose.

## Reading the live list

```
curl https://api.plixt.ai/v1/models
```

```
{
  "object": "list",
  "data": [
    {
      "id": "deepseek-v4.1-flash",
      "object": "model",
      "created": 1765344000,
      "owned_by": "plixt",
      "name": "DeepSeek V4.1 Flash",
      "max_context": 1048568,
      "family": "deepseek-v4.1",
      "tier": "1m"
    },
    …
  ]
}
```
