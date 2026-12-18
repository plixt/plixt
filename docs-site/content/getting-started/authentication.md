---
title: Authentication
summary: One key, sent as a bearer token or as x-api-key. What a 401, a 403 and a 402 mean.
updatedAt: 2026-12-11
order: 2
---

Every inference and account request carries a key. The key is created in
[the console](https://console.plixt.ai/console), is shown once, and starts with
`plixt-`. `GET /v1/models`, `GET /health` and the public library endpoints
carry no key. Plixt adds one system prompt to every request: its tokens are
billed as prompt tokens and counted toward the context.

## The header

```http
Authorization: Bearer plixt-xxxx
```

The same key is accepted in the messages header that messages clients send:

```http
x-api-key: plixt-xxxx
```

Both headers are the same credential against the same balance, and either is
accepted on both surfaces. There is no second kind of key.

## The three refusals

| Status | `type` | What happened | What to do |
|---|---|---|---|
| `401` | `authentication_error` | no header, or a key that is not in the account | send the key, or make a new one |
| `403` | `permission_error` | the key is disabled or expired, its account has not proved its address, or the model is outside the key's model list | enable it, prove the address, or use a key that is allowed that model |
| `402` | `insufficient_balance` | the balance does not cover this request's worst case | [top up](/billing/credit/), then send it again |

A `401` never says whether the key exists: the answer is the same for an
unknown key and a missing header. The reference in the body is the one to
quote, not the key.

:::callout{tone=warning}
A key is a bearer token: anyone who reads it can spend the balance. Send it in
the header only — never in a URL, a query string or a committed file. If a key
reached a log or a repository, disable it and make a new one.
:::

## The account and the key are separate

Signing in to the console is an email and a password, or Google, or GitHub.
The key is a second credential, shown in the console, and the API accepts
only the key. A password can be changed, or set for an account created through
Google or GitHub, at [the settings page](https://console.plixt.ai/console/settings).

## What a key can be limited to

Three limits are set per key: a request rate in requests per minute and a cap
on requests in flight, both documented under [limits](/limits/rate-limits/),
and the model ids the key may name, under [API keys](/account/api-keys/).
