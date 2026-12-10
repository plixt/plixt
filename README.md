# plixt

The reference for [plixt.ai](https://plixt.ai): one base URL and one key for
every model in the catalog, over the OpenAI and Anthropic APIs.

- `https://api.plixt.ai/v1/chat/completions` for the OpenAI SDKs.
- `https://api.plixt.ai/v1/messages` for the Anthropic ones, so Claude Code
  and anything built on the Messages API point at the same base URL.
- Streaming on both, with the same usage numbers a non-streaming answer
  reports.
- One prepaid balance in whole cents. A request is charged when the answer
  finishes, and every charge carries the model, the tokens and the price it
  was billed at.

## Quick start

Take a key from the panel at [plixt.ai](https://plixt.ai), then point any
OpenAI client at the base URL:

```bash
curl https://api.plixt.ai/v1/chat/completions \
  -H "Authorization: Bearer $PLIXT_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"deepseek-v4.1-flash","messages":[{"role":"user","content":"Hello"}]}'
```

```python
from openai import OpenAI

client = OpenAI(base_url="https://api.plixt.ai/v1", api_key="plixt_...")
reply = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "Hello"}],
)
```

The model list is public: `GET https://api.plixt.ai/v1/models`.

## This repository

What is here is the reference's source, the Markdown under `content/`, which
is rendered at [docs.plixt.ai](https://docs.plixt.ai). The gateway that answers
the API is a separate, private repository.

## The API in one page

| Surface | Path |
|---|---|
| OpenAI chat completions, and streaming | `/v1/chat/completions` |
| Anthropic messages, and streaming | `/v1/messages` |
| The public catalog | `/v1/models` |

A request that fails answers the envelope of the API it came from: an OpenAI
error object on `/v1/chat/completions`, an Anthropic one on `/v1/messages`,
with the same request id on both.

## License

Apache-2.0. See [LICENSE](LICENSE).
