---
title: How a model is named
summary: The id a request sends, the name a page prints, and the aliases that resolve to the same catalog row.
updatedAt: 2026-12-11
order: 2
---

One model has two public names. A request sends the **model id**. A page
prints the **display name**.

| Name | Example | Who reads it |
|---|---|---|
| model id | `deepseek-v4.1-flash` | the `model` field, a key's model list, an export |
| display name | `DeepSeek V4.1 Flash` | a page, a table, a chart legend |

## The model id

`deepseek-v4.1-flash` is the exact string a request puts in `model`. It is
lowercase, hyphenated and stable. A renamed model gets a new id and the old
one stays as an alias.

The id is what a key's model list holds, what an export of your usage holds,
and what an error names. It is the machine name.

## The display name

`DeepSeek V4.1 Flash` is the label on a page. It is the weights' name as its
maker writes it, without a version. A version is a field on the model, so a
weight update does not rename the row.

## Aliases

An accepted alias resolves to one catalog id before pricing, usage and the
response are written. A client that already sends another spelling does not
have to rename anything. A string that is neither a catalog id nor an alias
answers `404 not_found_error`.

## The other words

- **family** — `deepseek-v4.1`. The weights one or more ids belong to.
- **weights** — `stock` or `abliterated`. The id's `-abliterated` suffix
  mirrors the field.
- **tier** — `1m`. The bucket the model is sold in, not its exact limit. The
  catalog prints the window itself.

## Why it matters to a bill

The price row and the usage aggregate key on the catalog id. One model reached by two spellings is one model on your bill.