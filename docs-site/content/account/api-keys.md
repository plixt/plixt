---
title: API keys
summary: One key per account, shown once, rotated from the settings page, and limited per key by rate, concurrency and model.
updatedAt: 2026-12-10
order: 2
---

A key is the only credential the API accepts. It starts with `plixt-`, it is
shown once, and it is what every request carries.

## Making a key

Sign up, then open [the dashboard](https://dashboard.plixt.ai/dashboard). The key is on
the panel the first time, and it is shown once: it is not a value that can be
read again, because the store keeps only a hash of it.

Copy it somewhere safe at that moment. If it is lost, it is rotated rather
than recovered.

## Rotating a key

The settings page rotates the key: a new raw key is shown once, and it
replaces the old one. Between the rotation and the next request, nothing else
changes — the balance, the usage and the limits are the account's, not the
key's.

A key that reached a log, a screenshot, a shared shell history or a
repository is rotated, not deleted: rotation cuts the old value off without
losing the spend history.

## Limiting a key

Three limits are set per key, and each one is the operator's, not the
customer's:

| Limit | What it caps | Documented on |
|---|---|---|
| requests per minute | the rate a key may call at | [rate limits](/limits/rate-limits/) |
| requests in flight | the streams a key may have open | [concurrency](/limits/concurrency/) |
| allowed models | the ids a key may name | [models](/models/catalog/) |

The defaults are the same for every key: 60 requests a minute, and no
in-flight cap. A key restricted to a set of models answers `403`
`permission_error` for an id outside that set — the id exists and this key
may not call it — where an id in no catalog at all is `404`
`not_found_error`.

:::callout{tone=warning}
A key is a bearer token, so it is a password: anyone who reads it can spend
the balance. Send it in the header only, and never from a browser bundle, a
mobile app's strings or a committed file. The proxy accepts no key in a query
string.
:::

## Reading a key's limits over the API

`GET /v1/keys/me/transactions` and `GET /v1/keys/me/usage-by-model` answer for
the calling key, so a client can read its own spend without a second
credential. See [transactions](/billing/transactions/).

## What the operator's API is

An operator token — not a `plixt-` key — provisions keys, moves balances and
reads reconciliation. It is a separate credential with a separate store, and a
customer key can never reach it. See [security](/account/security/).
