---
title: What translates
summary: What the Messages adapter converts, what it passes through, and what it deliberately drops.
updatedAt: 2026-12-11
order: 4
---

The adapter is a wire-format translation in front of the same billing path. It
converts the shapes the HTTP clients send, forwards the conversation, and
renders the answer back in the Messages shape.

## Converted

| Messages | Becomes |
|---|---|
| `system`, a string or an array of text blocks | one system message, flattened |
| `messages` with text blocks | the same turns, in the Chat shape |
| `image` blocks | the same content, in the model's image form |
| `tool_use` and `tool_result` blocks | the Chat `tool_calls` / `tool` pair |
| `tools` and `tool_choice` | the Chat `tools` / `tool_choice` |
| `stop_sequences` | `stop` |
| `max_tokens` | the output budget |
| `stream: true` | the event order in [streaming](/messages/streaming/) |

Multi-turn conversations, system prompts, images, client tools and streaming
are all translated. A tool loop works the same way it does on the Chat
surface: you run the tool and send its result back.

## Dropped, on purpose

- **Messages server-side tools.** Web search and code execution are not
  available: they are dropped before the request reaches the model, because
  a call the model cannot make is not a call the answer can contain.
- **The thinking channel.** A reasoning model's thinking arrives as
  `reasoning_content` on the chat surface; the messages response carries
  text and tool blocks, so that thinking is not a block in the answer. It is
  still billed as output tokens, like every token the model produced.

## What is not different

The balance, the key, the model catalog and the rates are the same on both
surfaces. A conversation moved from one to the other costs what it costs: the
adapter is not a second product with its own price list.
