---
title: How a model is named
summary: The id a request sends, the name a page prints, and the id the proxy resolves behind them, so one model reached by another provider's spelling is still one model.
updatedAt: 2026-12-10
order: 2
---

One model has more than one name, and each one is for a different reader. A
request sends the **model id**. A page prints the **display name**. Behind
both, the proxy resolves the id it routes with, which is ours and not
something a customer types. They are the same model, and this page says
which one belongs where.

Take `deepseek-v4.1-flash`:

| Name | Example | Who reads it |
| --- | --- | --- |
| model id | `deepseek-v4.1-flash` | the `model` field of a request, a key's model list, an export |
| display name | `DeepSeek V4.1 Flash` | a page, a card, a table cell, a chart legend |
| routing id | ours, and not published | the proxy, when it calls a provider |

## The model id

`deepseek-v4.1-flash` is the exact string a request puts in `model`. It is
lowercase, hyphenated, and it never changes: a model that is renamed gets a
new id and the old one stays as an alias, so a request written last year is
still answered this year.

The id is what a key's model list holds, what an export of your usage holds,
and what an error names in its detail. It is the machine name, and it is
stable on purpose.

## The display name

`DeepSeek V4.1 Flash` is the label on a page: the catalog table, a price
card, the usage chart, the row of your bill. It is the weights' name as its
maker writes it, without the provider's `Vendor: ` prefix: the vendor is its
own field, and the dashboard groups your usage by vendor while the price
sheet prints it beside the name, so a name that repeated the prefix would
print it twice.

The name carries no version either. A version is a field on the model, and a
page that printed `DeepSeek V4.1 Flash 1017` would rename the model every
time its weights were bumped.

## The routing id

The id the proxy calls is ours: it is pinned to a version, so the weights
behind your model do not move without us saying so, and it is not published.

You never type it. Where a client arrives with another provider's spelling
of a model, the request is accepted and folded onto the model id it
resolves to, so a client migrated from another provider does not have to
rename anything.

## The other words

- **family** — `deepseek-v4.1`. The weights one or more ids belong to; two
  ids in one family are two versions or two weight sets of one model.
- **weights** — `stock` or `abliterated`. Which set is served. It is a field,
  and the id's `-abliterated` suffix mirrors it, so `deepseek-v4.1-flash` is
  flag-free usage.
- **tier** — `1m`. The bucket the model is sold in, not its limit: the table
  prints the number the provider declares (`1,048,568`), because the bucket
  is shorter than the window it names.

## Why it matters to a bill

The proxy resolves every spelling before it does anything: the price row, the
cache key and the usage aggregate all key on the model id. One model reached
by two spellings is one model on your bill, not two rows — and an id that is
in no catalog is a `404` `not_found_error` rather than a guess, because a
guess is a bill you did not choose.
