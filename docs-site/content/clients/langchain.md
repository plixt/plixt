---
title: LangChain and LlamaIndex
summary: Any framework that takes an OpenAI base URL works — the field is the only change, and the schema is the SDK's.
updatedAt: 2026-12-10
order: 7
---

A framework that wraps the OpenAI SDK reads the same two values. The model
object is the SDK's, so the request and the answer are unchanged.

## LangChain

```python
from langchain_openai import ChatOpenAI

model = ChatOpenAI(
    model="deepseek-v4.1-flash",
    base_url="https://api.plixt.ai/v1",
    api_key="plixt-xxxx",
)

print(model.invoke("hello").content)
```

An agent built on it works the same way: the tool loop is the framework's,
and Plixt only answers the calls.

## LlamaIndex

```python
from llama_index.llms.openai_like import OpenAILike

llm = OpenAILike(
    model="glm-5.3-flash",
    api_base="https://api.plixt.ai/v1",
    api_key="plixt-xxxx",
    is_chat_model=True,
    context_window=1048576,
)
```

## What a framework can break

- **A model list it fetches at startup.** `GET /v1/models` is public, so it
  works; a framework that filters that list by a field Plixt does not send is
  a framework bug, not an endpoint one.
- **A tokenizer it counts locally.** The count is the framework's, not the
  proxy's, and the two can differ: the bill is the proxy's count. See
  [the answer cache](/openai/cache/) for why the injected prefix is part of
  it.
- **A feature that needs embeddings.** Not served. A framework that embeds
  for retrieval needs a second provider for that one call. See
  [what is served](/getting-started/what-is-served/).

:::callout{tone=info}
The test of a framework is one call, not its docs: if `GET /v1/models`
answers and a `chat.completions` call answers, the framework is wired. If
only the first works, the failure is the key, not the base URL.
:::
