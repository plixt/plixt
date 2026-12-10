---
title: Routing and failover
summary: One model id reaches one or more upstream providers. What happens when one is slow, throttled or down, and why a request can be served by a different provider.
updatedAt: 2026-12-10
order: 4
---

A model id is a contract, not a host. Behind each id is one or more upstream
providers, and every request is routed to one of them by what is available at
that moment.

## What a model can be served by

| Model | Providers |
|---|---|
| every model in the catalog | the `providers` list in the proxy's config |

A model with one provider has one route. A model with several is routed by
cost and capacity every time, so the same request on the same model can be
answered by a different provider an hour later. The `model` in the answer is
always your model id, never an upstream's.

## What a request has to pass

Before a provider can serve a request it must be:

1. **Eligible for the context** — the request's estimated prompt plus its
   output budget has to fit what that provider accepts.
2. **Under its quota** — a provider whose remaining quota is spent is not a
   candidate.
3. **Free to take it** — a provider with a concurrency cap that has no free
   slot is skipped rather than queued.

The remaining candidates are ordered by cost, so the cheapest route that can
serve the request is tried first.

## When one is slow

- A provider whose first byte is regularly over two seconds is marked
  **degraded** and pushed to the end of the chain: a slow route stops
  blocking a fast one.
- If the first byte has not arrived after 800 ms and another provider's
  duplicate request would cost nothing (a flat-rate upstream), Plixt **hedges**:
  it starts the second route in parallel and takes whichever answers first.
  A per-token provider is never hedged, because a hedge would double the
  upstream bill on a low-margin model.

## When one fails

A failure **before the first byte** moves the request to the next provider in
the chain. A failure **after** the first byte cannot: the answer has already
started, the head is sent, and the stream reports `stream_interrupted`.

When every provider in the chain has failed, the request answers `502`
`upstream_error` and it is **not charged**. When no provider can take the
request at all — no key, no capacity, no eligible route — the answer is `503`
`upstream_unconfigured` with a sentence that names the actual cause, so a
fresh deployment does not look like a capacity problem.

:::callout{tone=info}
The chain is built per request, not per model, and the reason a request left
its primary route is recorded: a chain that does not start with the model's
primary provider is a swap, and a swap is how an outage upstream shows up in
the numbers instead of in a guess.
:::

## What this means for you

- A `502` is a route problem, not a request problem: retry it.
- The same model can be faster or slower between requests, because the route
  can differ. Throughput on [the catalog](/models/catalog/) is the model's
  own; the route is chosen per request.
- A model with one provider has one point of failure. That is visible in
  [the catalog](/models/catalog/), and it is the reason a second weight in
  the same family is worth having.
