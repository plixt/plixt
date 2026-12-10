---
title: What translates
summary: What the Anthropic adapter converts, what it passes through, and what it deliberately drops.
updatedAt: 2026-12-10
order: 4
---

The adapter is a wire-format translation in front of the same billing path. It
converts the shapes the Anthropic SDKs send, forwards the conversation, and
renders the answer back in the Anthropic shape.

## Converted

| Anthropic | Becomes |
|---|---|
| `system`, a string or an array of text blocks | one system message, flattened |
| `messages` with text blocks | the same turns, in the OpenAI shape |
| `image` blocks | the same content, in the model's image form |
| `tool_use` and `tool_result` blocks | the OpenAI `tool_calls` / `tool` pair |
| `tools` and `tool_choice` | the OpenAI `tools` / `tool_choice` |
| `stop_sequences` | `stop` |
| `max_tokens` | the output budget |
| `stream: true` | the event order in [streaming](/anthropic/streaming/) |

Multi-turn conversations, system prompts, images, client tools and streaming
are all translated. A tool loop works the same way it does on the OpenAI
surface: you run the tool and send its result back.

## Dropped, on purpose

- **Anthropic server-side tools.** Web search and code execution are not
  available: they are ignored rather than silently sent upstream, because a
  call the model cannot make is not a call the answer can contain.

## Nothing to mark for caching

`cache_control` is not needed on this surface. The injected system prompt is
the warm prefix, and [the rate is one rate per prompt token](/openai/caching/)
whether the upstream served it from cache or not. A client that marks blocks
anyway is not charged differently.

## What is not different

The balance, the key, the model catalog and the rates are the same on both
surfaces. A conversation moved from one to the other costs what it costs: the
adapter is not a second product with its own price list.
