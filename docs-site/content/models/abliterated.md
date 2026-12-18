---
title: Abliterated weights
summary: "The same model with a refusal direction edited out of the weights: a second weight set with its own price and limits, fewer refusals rather than none, and no classifier in front of it."
updatedAt: 2026-12-11
order: 5
---

Some models are served as the vendor shipped them, and some with one
direction edited out of the weights. Abliteration finds a direction associated
with refusal in the model's activations, then edits the weights to suppress
it. That is what `-abliterated` means in an id.

## Which models pair

The table below is the whole pairing, generated from the catalog: three
families carry both weight sets, `glm-5.3` carries two abliterated ids
(`glm-5.3-flash-abliterated` and `glm-5.3-abliterated`) beside the stock
`glm-5.3-flash`, and `ergo-1.0` is served stock only.

{{WEIGHT_PAIRS}}

It is a **weight set**, not a setting. It has its own price, its own row for
context and output limits, and its own behaviour. A request that asks for the
stock model never gets the abliterated one, and the reverse is also true.

## What changes

| | stock weights | abliterated weights |
|---|---|---|
| the refusal | the vendor's | fewer, and some requests are still refused |
| the knowledge | the vendor's | the vendor's, and an answer may be wrong |
| the price | the stock rate | its own rate, published beside it |
| the model id | no suffix | `-abliterated` |

Abliteration removes one refusal direction. It does not make a model more
capable, more accurate or faster, and it is not a jailbreak: it is the same
weights with one less thing they will do. A weight edit belongs to the weight
set it was made from: an updated checkpoint needs a new edit and a new
validation, and each weight set the endpoint serves is versioned separately.

## When it is the right choice

Take the abliterated id when the stock weights decline a request that is
legitimate for you and the answer is the work: a security write-up that
quotes a payload, a red-team exercise, a piece of fiction with an unpleasant
character, a vulnerability record that describes an exploit. In those cases
the stock model's refusal is the failure, and the abliterated weights are the
product.

Take the stock id for everything else. It is the vendor's own behaviour, and a
result you publish carries the vendor's model as it was released. Every id
has its own row with input, cached and output rates on
[the price sheet](/models/rates/).

:::callout{tone=warning}
There is no classifier and no review. Plixt adds one system message, billed
as prompt tokens, and otherwise sends your request to the weights.
:::

## What the edit changes

- **The model's other limits stay.** Fewer refusals is what the edit buys:
  everything the model could not do before, it still cannot do, and a
  request can still be refused.
- **The vendor's other behaviour stays.** The edit removes one refusal
  direction and leaves the rest of the checkpoint as the vendor trained it;
  an answer is the model's.
- **Its own published rate.** An abliterated id is priced on its own row,
  with its input, cached and output rates printed beside the stock pair's.
- **No automatic fallback.** A request that names an abliterated id never
  runs the stock model: it either runs the named id or fails.

## Which ids are abliterated

`GET /v1/models` lists every id, and the suffix is the answer: an id ending
in `-abliterated` is the abliterated weight set. [The catalog](/models/catalog/)
groups them with their family so a stock id and its abliterated sibling sit
next to each other.
