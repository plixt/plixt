---
title: Glossary
summary: One line each for the words the reference uses — the request, the rates and the bill.
updatedAt: 2026-12-11
order: 8
---

**API key** — the `plixt-` credential a request carries. The customer API
accepts no other credential.

**base URL** — the URL a client appends its path to:
`https://api.plixt.ai/v1` for chat completions, `https://api.plixt.ai` for
messages.

**chat completion** — the response object with `choices`, a `message` and a
`usage` block.

**messages** — the second request and response shape Plixt serves, at
`/v1/messages`.

**inflight** — a request that has been accepted and not settled. A key's
concurrency limit caps how many it may have.

**injected prefix** — the system prompt Plixt adds to every request for a
model's category.

**milli-cent** — a thousandth of a cent, the unit spend is recorded in.
`1500` is $0.015.

**model id** — the stable string a request sends in `model`. See
[how a model is named](/models/naming/).

**display name** — the label a page prints for a model id.

**reference** — the `x-plixt-request-id` on every response, and the same
value in every error body. See [request ids](/errors/request-ids/).

**retryable** — a failure where the same request can be sent again:
`429`, `502`, `503` and `504`.

**tier** — the context tier a model is served at, `1m` in the current
catalog.

**weights** — `stock` or `abliterated`. The id's `-abliterated` suffix mirrors
the field.