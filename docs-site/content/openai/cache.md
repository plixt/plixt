---
title: The answer cache
summary: An identical request costs the same the second time, but it is answered from a cache in about a millisecond — and two clients sending it at once cost one generation.
updatedAt: 2026-12-10
order: 6
---

Plixt keeps the answers it has already paid for. A request that is identical
to one already answered is served from that answer, without calling the model,
and two identical requests that arrive at the same moment are collapsed into
one upstream call.

This is the one behaviour that is Plixt's own: it is why a fixed prompt, a
warm system prompt and a fleet of agents that boot together cost what they
cost.

## What counts as the same request

A cache hit needs an exact match on all of:

- the key's own id — one key never reads another key's answer;
- the `model` id;
- the injected system prompt for that model's category;
- the whole request body, byte for byte, minus `stream` and `stream_options`.

So a request that differs in one character of the prompt, in `tools`, in
`response_format`, in `stop`, in `seed` or in `max_tokens` is a different
request and is generated again. The key is a SHA-256 of exactly those parts,
so a match cannot be approximate.

## Where the answer is kept

Three layers, in order:

1. **In the process** — a fast in-memory map, one per model: the first repeat
   is answered without touching the disk.
2. **On disk** — an SQLite table, so a repeat after a restart or a deploy
   still hits; a disk hit is promoted into the process.
3. **Disk only** — a model with no in-memory map still reads the disk layer,
   so nothing is lost when a model is added.

An entry lives for the model's own TTL, which is derived from its context
window — eight milliseconds per token of context, clamped to between 30
minutes and six hours. A popular entry lives longer: an entry served ten
times or more gets four times that TTL. A separate idle window drops an entry
that has not been hit in an hour, even while its TTL has not run out.

## A version bump invalidates the answer

Every entry records the model version it was generated under. Change the
config so a model points at a new version and every entry for that model is
stale: the first request after the change is a full generation and the old
entries are dropped rather than served.

That is deliberate. The alternative is an answer from weights we no longer
serve, quoted back as if it were current.

## What it costs you

A hit is charged, because it is a request that was served: cache-read rate ×
prompt tokens plus output rate × output tokens — for every model today, the
same number as a miss.

The difference is on our side: a hit does not call the upstream, so the
answer that took one generation to produce can be served many times. That is
the whole arbitrage, and it is why a fixed prompt at volume is cheap here and
expensive everywhere else.

:::callout{tone=info}
A hit is a real charge and a real invoice line. What it is not is a second
upstream call — so the receipt line for a hit and a miss look the same, and
the only visible difference is the latency.
:::

## The single flight

Fifty agents that boot at the same second with the same system prompt send
fifty identical requests before anything is cached. Each one would be a
generation and forty-nine of them would be wasted.

Instead, the first request becomes the **leader** and calls the upstream; the
others are **followers** and wait for it. When the leader writes the answer,
every follower reads it from the cache and is billed the cache-read rate.

- A follower waits up to 120 seconds for its leader. Past that it behaves like
  an ordinary miss and calls the upstream, so a hung leader cannot hold a
  herd.
- Only non-streaming requests join a flight: a streaming client cannot wait
  for a whole generation before its first chunk.
- A leader's failure is a failure for its followers too — one upstream call,
  one failure, one answer.

## A retry is a cache hit

Send `Idempotency-Key` on a request and a retry with the same key and the
same body serves the first answer with no upstream call: a network blip, a
client timeout or a redeploy cannot double-charge you.

The same `Idempotency-Key` with a **different** body is a `422`
`idempotency_error`, because a key that names two different requests cannot
answer both. See [retries](/errors/retries/).

## Why a stream is cached too

A streamed answer is assembled as it is produced and written through both
cache layers when it ends, so the next identical request — streamed or not —
is served from it. A hit on a streamed request is delivered as the same
server-sent events the first call produced.
