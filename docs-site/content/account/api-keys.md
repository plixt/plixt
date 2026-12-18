---
title: API keys
summary: Up to five active keys per account, each shown once, and limited by rate, concurrency and model.
updatedAt: 2026-12-14
order: 2
---

A key is the only credential the customer API accepts. It starts with
`plixt-`, it is shown once, and it is what every request carries. An account
may hold five active keys at once; a sixth is refused until one is revoked.

## Making a key

Sign up, then open [the console](https://console.plixt.ai/console). The first
key is shown once when the account is opened, and every key is shown once
when it is minted on the API keys page: it is not a value that can be read
again, because the store keeps only a hash of it.

Copy it somewhere safe at that moment. If it is lost, revoke it on the API
keys page and generate another; it cannot be recovered.

## Rotating a key

The API keys page mints another key, sets a key's name and expiry, and
revokes a key. A key that reached a log, a screenshot, a shared shell history
or a repository is revoked there, not merely left unused.

The terminal client's browser hand-off replaces the account's key: it shows a
new raw key once to the client, and the old key stops working. The balance,
the usage history and the limits carry over to the replacement key.

## Limiting a key

Three limits are set per key, and each one is the operator's, not the
customer's:

| Limit | What it caps | Documented on |
|---|---|---|
| requests per minute | the rate a key may call at | [rate limits](/limits/rate-limits/) |
| requests in flight | the streams a key may have open | [concurrency](/limits/concurrency/) |
| allowed models | the ids a key may name | [models](/models/catalog/) |

The defaults are the same for every customer key: 60 requests a minute and
four requests in flight. A key restricted to a set of models answers `403`
`permission_error` for an id outside that set — the id exists and this key
may not call it — where an id in no catalog at all is `404`
`not_found_error`.

:::callout{tone=warning}
A key is a bearer token, so it is a password: anyone who reads it can spend
the balance. Send it in the header only, and never from a browser bundle, a
mobile app's strings or a committed file. The proxy accepts no key in a query
string.
:::

## Reading a key's usage over the API

`GET /v1/keys/me/transactions` answers the account's ledger for the wallet
every key spends, and `GET /v1/keys/me/usage-by-model` answers the calling
key's usage, so a client can read its own spend without a second credential.
See [transactions](/billing/transactions/).

## What the operator's API is

An operator token — not a `plixt-` key — provisions keys, moves balances and
reads reconciliation. It is a separate credential with a separate store, and a
customer key can never reach it. See [security](/account/security/).
