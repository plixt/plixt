---
title: Choosing a model
summary: Which of the two categories fits the job, when the abliterated weights are the point, and when context is the deciding number.
updatedAt: 2026-12-11
order: 3
---

Every model in the catalog falls into one of two categories, and the category
is the useful first choice: what the weights are for.

## The two categories

| Category | Models | What it is for |
|---|---|---|
| frontier reasoning | the full-size weights | hard problems, long horizon, a plan before an answer |
| coding fast | the fast weights | a loop: many short calls, a tool round, an edit and a test |

A fast model in a loop beats a frontier model on one turn, because the loop
has twenty turns. A frontier model on a hard problem beats the fast one,
because the fast one answers before it has thought.

## The three numbers that decide it

1. **Context.** Every model here carries a 1,048,576-token context window,
   so a long file, a long conversation and a large tool result fit without a
   summary. Read the exact number for each model in
   [the catalog](/models/catalog/).
2. **Output budget.** `max_output` is the largest answer in one call — a
   patch, a file or a long reasoning chain has to fit in it.
3. **Latency.** The fast weights are the ones built for a loop of short
   calls, and the frontier weights are the ones built for a turn that thinks
   before it answers.

## When the abliterated weights are the point

The `-abliterated` id is the same model with a refusal direction edited out
of the weights.
It is the model to choose when the stock weights decline a request that is
legitimate for you — a security write-up, a payload analysis, a piece of
fiction, a red-team exercise — and you need the answer, not a lecture.

It is not a different model with better answers: for anything the stock
weights answer, the stock weights are the vendor's own behaviour. The edit
reduces refusals rather than removing them, and a request can still be
refused. Every id has its own row of input, cached and output rates on
[the price sheet](/models/rates/).

## What is not a choice

There is no automatic model substitution: the `model` in a request is the
weight that runs, and [an alias](/messages/model-aliases/) only exists for a
client that cannot send a catalog id. A request that names a model is never
served by another one.
