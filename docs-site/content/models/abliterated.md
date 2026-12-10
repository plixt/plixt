---
title: Abliterated weights
summary: The same model with the refusal direction removed — a second weight set with its own price, not a flag on the stock model, and no moderation layer in front of it.
updatedAt: 2026-12-10
order: 5
---

Some models are served as the vendor shipped them, and some with one
direction removed from their activations: the one the refusal is written
along. That is what `-abliterated` means in an id.

## Which models pair

Most of the abliterated ids pair with a stock id, and a few do not: one
model is served only abliterated, and one only stock. The table is
generated from the catalog, so the pairs are the pairs the endpoint serves.

{{WEIGHT_PAIRS}}

It is a **weight set**, not a setting. It has its own price, its own
context, and its own behaviour — a request that asks for the stock model
never gets the abliterated one, and the reverse is also true.

## What changes

| | stock weights | abliterated weights |
|---|---|---|
| the vendor's refusal | answers it | does not |
| the vendor's other behaviour | unchanged | unchanged |
| the price | the stock rate | its own rate, published beside it |
| the model id | no suffix | `-abliterated` |

Abliteration removes one refusal direction. It does not make a model more
capable, more accurate or faster, and it is not a jailbreak: it is the same
weights with one less thing they will do.

## When it is the right choice

Take the abliterated id when the stock weights decline a request that is
legitimate for you and the answer is the work: a security write-up that
quotes a payload, a red-team exercise, a piece of fiction with an unpleasant
character, a vulnerability record that describes an exploit. In those cases
the stock model's refusal is the failure, and the abliterated weights are the
product.

Take the stock id for everything else. It is cheaper, it is the vendor's own
behaviour, and a result you publish carries the vendor's model as it was
released.

:::callout{tone=warning}
The abliterated weights are not moderated by us. There is no classifier, no
prompt filter and no review between your request and the model — you are
talking to the weights. That is the offer, and it is also the responsibility:
what you ask for and what you do with the answer is yours.
:::

## The honest limits

- **No safety net.** A refusal the stock weights would have made is the only
  thing removed. Everything the model cannot do, it still cannot do.
- **No support matrix.** We do not claim the abliterated weights are free of
  the vendor's other behaviours, and we do not audit what they will answer.
- **No price discount.** An abliterated id is priced on its own line, and it
  is not always cheaper than the stock model it came from.
- **No automatic fallback.** A request that names an abliterated id never
  quietly runs the stock model when the abliterated route is down: the answer
  is a `502`, not a different model.

## Which ids are abliterated

`GET /v1/models` lists every id, and the suffix is the answer: an id ending
in `-abliterated` is the abliterated weight set. [The catalog](/models/catalog/)
groups them with their family so a stock id and its abliterated sibling sit
next to each other.
