---
title: Glossary
summary: One line each for the words the reference uses — the surface, the base URL, the cache, the chain and the three rates.
updatedAt: 2026-12-10
order: 8
---

**API key** — the `plixt-` credential a request carries. It is the only
credential the API accepts.

**base URL** — the URL a client appends its own path to:
`https://api.plixt.ai/v1` on the OpenAI surface.

**chat completion** — the OpenAI answer object: `choices`, a `message` and a
`usage` block.

**cache read** — the part of a prompt an upstream served from its own cache;
also the rate a prompt token is billed at. For every model today it equals
the input rate.

**answer cache** — the three layers that keep answers already paid for, keyed
on the whole request. See [the answer cache](/openai/cache/).

**single flight** — one upstream call shared by identical requests that
arrive together. Followers are billed the cache-read rate.

**chain** — the list of upstream providers eligible for a request, ordered by
cost. See [routing](/models/routing/).

**hedge** — a second route started in parallel when the first is slow, on a
provider whose duplicate request costs nothing.

**inflight** — a request that has been accepted and not settled. A key's
concurrency limit caps how many it may have.

**manifest** — the injected system prompt the proxy puts in front of every
request for a model's category.

**milli-cent** — a thousandth of a cent, the unit spend is recorded in. `1500`
is $0.015.

**cache floor** — a balance below the cost of one request, where the request
answers `402` rather than run and overdraw.

**reference** — the `x-plixt-request-id` on every response, and the same
value in every error body. See [request ids](/errors/request-ids/).

**retryable** — a failure where the same request can be sent again as it is:
`429` and `502`, and a `503`.

**surface** — one of the wire formats: OpenAI (`/v1/chat/completions`) or
Anthropic Messages (`/v1/messages`).

**tier** — the context tier a model is served at, `1m` in the current
catalog.

**upstream** — the provider that runs the weights behind a model id.
