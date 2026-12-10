---
title: The library API
summary: The public endpoints behind the record — CVE search, a record and its graph, knowledge search and the source statistics.
updatedAt: 2026-12-10
order: 1
---

The library is the vulnerability record Plixt keeps: CVEs, the weaknesses
they map to, the techniques they enable and the sources each field came from.
The API is public and needs no key — it is the same data the
[library page](https://plixt.ai/library) renders.

## The endpoints

| Path | What it answers |
|---|---|
| `GET /v1/cve/search?q=…&limit=` | records matching a query, up to 50 |
| `GET /v1/cve/{cve_id}` | one record, with the source of every field |
| `GET /v1/cve/{cve_id}/graph` | the record's hops: CVE → weakness → pattern → technique |
| `GET /v1/kb/search?q=…&area=` | knowledge documents matching a query |
| `GET /v1/kb/{doc_id}` | one document, in pages |
| `GET /v1/knowledge/stats` | counts, the latest record and the sources |
| `POST /v1/advisories/query` | advisories for one package in one ecosystem |

`limit` is clamped rather than rejected: `0` becomes `1` and `500` becomes
`50`, so a query never fails on its own page size.

## A record, with its sources

```
curl -s "https://api.plixt.ai/v1/cve/CVE-2024-3094"
```

```
{
  "id": "CVE-2024-3094",
  "…": "…",
  "sources": [{"field": "…", "source": "…", "url": "…"}]
}
```

Every field names where it came from, because a record that cannot be traced
is a record that cannot be quoted. That is the difference between this API
and a search engine.

## A query

```
curl -s "https://api.plixt.ai/v1/cve/search?q=openssl+heap&limit=5"
```

The query is matched against the record text, not only its id. A query that
matches nothing answers an empty list, not a `404`.

## What it is not

- Not authenticated: no key, no balance, no rate limit per key.
- Not a feed: there is no bulk export endpoint and no streaming endpoint. One
  query answers up to fifty records.
- Not a replacement for `/v1/models`: it serves vulnerability records, not
  inference. It is on the same origin because it is the same product.

:::callout{tone=info}
`GET /v1/knowledge/stats` is the cheap check: it answers the counts and the
sources without a query, so a client can prove the library is reachable
before it sends one.
:::
