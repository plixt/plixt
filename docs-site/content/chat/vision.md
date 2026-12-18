---
title: Vision
summary: Send an image as a data URL in a chat content part, or as a messages image block. Whether a model takes an image is the weights' answer.
updatedAt: 2026-12-11
order: 8
---

An image is a content part, not a separate endpoint. On the chat surface it
is an `image_url` part inside the user message, exactly as the HTTP client
sends it:

```bash
curl https://api.plixt.ai/v1/chat/completions \
  -H "Authorization: Bearer plixt-xxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "glm-5.3-flash",
    "messages": [{
      "role": "user",
      "content": [
        {"type": "text", "text": "what is in this screenshot?"},
        {"type": "image_url", "image_url": {"url": "data:image/png;base64,iVBORw0…"}}
      ]
    }]
  }'
```

## Inline, not uploaded

There is no files endpoint, so an image is sent inline as a `data:` URL in the
content part — no upload, no file id, no second call. A remote `http` URL is
also accepted as the `image_url`, and the model reads it.

## On the messages surface

An `image` block is translated into the same `image_url` part, so a client
sending base64 through a messages client needs no change:

```json
{"type": "image", "source": {"type": "base64", "media_type": "image/jpeg", "data": "…"}}
```

## Whether the model takes it

Image input is a property of the weights, and the catalog declares it:
`modalities` on `GET /v1/models` and in [the catalog](/models/catalog/) lists
`image` for a model that takes one. A model without it refuses the request
with the model's own error. See [status codes](/errors/status-codes/).

:::callout{tone=info}
An image is prompt tokens, priced at the prompt rate. A large screenshot can
be tens of thousands of tokens, so it is the one content part worth sizing
before you send it: `POST /v1/messages/count_tokens` answers the count for
free.
:::
