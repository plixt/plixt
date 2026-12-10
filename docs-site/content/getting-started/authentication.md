---
title: Authentication
summary: One key, sent as a bearer token; the Anthropic surface also takes it as x-api-key. What a 401, a 403 and a 402 mean.
updatedAt: 2026-12-10
order: 2
---

Every request except `GET /v1/models` carries a key. The key is created in
[the dashboard](https://dashboard.plixt.ai/dashboard), is shown once, and starts with
`plixt-`.

## The header

```
Authorization: Bearer plixt-xxxx
```

The Anthropic surface accepts the same key a second way, because the Anthropic
SDKs send it as their own header:

```
x-api-key: plixt-xxxx
```

Both are the same credential against the same balance. A request may send
either; there is no second kind of key.

## The three refusals

| Status | `type` | What happened | What to do |
|---|---|---|---|
| `401` | `authentication_error` | no header, or a key that is not in the account | send the key, or make a new one |
| `403` | `permission_error` | the key is disabled, or the model is outside the key's model list | enable it, or use a key that is allowed that model |
| `402` | `insufficient_balance` | the balance does not cover this request | [top up](/billing/credit/), then send it again |

A `401` never says whether the key exists: the answer is the same for an
unknown key and a missing header. The reference in the body is the one to
quote, not the key.

:::callout{tone=warning}
A key is a bearer token: anyone who reads it can spend the balance. Send it in
the header only — never in a URL, a query string or a committed file. If a key
reached a log or a repository, disable it and make a new one.
:::

## The account and the key are separate

Signing in to the dashboard is an email and a password, or Google, or GitHub.
The key is a second credential, shown in the dashboard, and the API accepts
only the key. A password can be changed, or set for an account created through
Google or GitHub, at [the settings page](https://dashboard.plixt.ai/dashboard/settings).

## What a key can be limited to

Two limits are set per key, and both are documented under
[limits](/limits/rate-limits/): a request rate in requests per minute, and a
cap on requests in flight. A key can also be restricted to a set of models.
