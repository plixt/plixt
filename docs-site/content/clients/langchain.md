---
title: LangChain and LlamaIndex
summary: Any framework that wraps an HTTP client works with the base URL, the key and a catalog id.
updatedAt: 2026-12-11
order: 7
---

A framework that wraps an HTTP client reads the same values. The model object
is the framework's, so the request keeps its shape and the answer comes back
in the same format. Plixt adds one system prompt, billed as prompt tokens and
counted toward the context.

## The values

```python
import os

model = "deepseek-v4.1-flash"
base_url = "https://api.plixt.ai/v1"
api_key = os.environ["PLIXT_API_KEY"]
```

Pass them to the framework's compatible chat client. The tool loop is the
framework's, and Plixt only answers the calls.

For a second model, use `glm-5.3-flash` and the same base URL and key.

## What a framework can break

- **A model list it fetches at startup.** `GET /v1/models` is public and
  carries the fields Plixt serves: the id, the name, the vendor, the weights,
  the family, the context window, the tier and the input modalities.
- **A tokenizer it counts locally.** The framework's local tokenizer and the
  service's tokenizer are two implementations; the bill uses the service's
  count. See [the injected prefix](/chat/prefix/).
- **A feature that needs embeddings.** Plixt does not serve them. Use a
  separate embedding service for retrieval. See
  [what is served](/getting-started/what-is-served/).

:::callout{tone=info}
The test of a framework is one call, not its docs. If `GET /v1/models`
answers and a chat completion answers, the framework is wired.
:::