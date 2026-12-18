# plixt

Cheap open-models. Stock and abliterated weights, one key, one prepaid
balance. Pay per token. No plan or seat fee.

[plixt.ai](https://plixt.ai) · [docs](https://docs.plixt.ai) · [console](https://console.plixt.ai/console)

![The console overview: spend, tokens, requests and cached share over 30
days](docs/PUBLIC-CONSOLE.png)

The console overview after 30 days of DeepSeek V4.1 Flash usage.

Plixt runs an OpenAI and Anthropic compatible API for open models. One base
URL and one key reach every model in the catalog, and a request draws on a
prepaid balance at the model's published rates.

## Quick start

Take a key from the [console](https://console.plixt.ai/console), then point
an OpenAI client at the base URL:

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

## One command setup

The [integrations page](https://plixt.ai/integrations) lists the thirteen
clients, each with a block to paste. The same setup is one command: it
reads the catalog and merges the client's own config file, keeping the
entries that are already there and naming every model in the catalog.

```bash
curl -fsSL https://plixt.ai/connect/opencode | sh -s -- plixt-xxxx
```

Replace `plixt-xxxx` with a key and `opencode` with a slug from the
integrations page: `claude-code`, `codex`, `opencode`, `cursor`,
`openclaw`, `cline`, `copilot`, `deepseek-harness`, `hermes`, `kilo-code`,
`pi`, `zed`, `droid`. A key is `plixt-` and letters, digits and hyphens;
anything else is refused before a file is written. `sh -s -- --version`
prints the version of the script the host served.

The slugs, the file each script writes and the catalog it reads are in the
reference at <https://docs.plixt.ai/getting-started/connect/>.

## DeepSeek V4.1 Flash

DeepSeek V4.1 Flash is one model in two weight sets. The stock weights are
the vendor's as published. The abliterated weights suppress one refusal
direction: they refuse fewer, and a request can still be refused. One key
and one balance serve both, and the model id picks the weight set.

| | stock | abliterated |
|---|---|---|
| model id | `deepseek-v4.1-flash` | `deepseek-v4.1-flash-abliterated` |
| input per 1M | $0.04 | $0.14 |
| cached input per 1M | $0.003 | $0.03 |
| output per 1M | $0.16 | $0.60 |
| context window | 1,048,568 tokens | 1,048,576 tokens |
| max answer | 384,000 tokens | 1,000,000 tokens |
| input | text, image | text, image |
| refusals | as published | fewer |

The stock input and output legs are the declared promo. Their list rates are
$0.08 and $0.28. `GET /v1/pricing` is the sheet a request is billed at.

A 40,000-token prompt and a 1,200-token answer cost $0.0018 on the stock
weights. Each leg rounds up to the milli-cent:

```text
input   40,000 x  4000 milli-cents / 1M = 160 milli-cents
output   1,200 x 16000 milli-cents / 1M =  20 milli-cents
                                  total = 180 milli-cents
```

The same run on the abliterated weights cost $0.00632, 632 milli-cents.

## Endpoints

| Surface | Path |
|---|---|
| OpenAI chat completions, streaming | `/v1/chat/completions` |
| Anthropic messages, streaming | `/v1/messages` |
| The public catalog | `/v1/models` |
| The price sheet, with a key | `/v1/pricing` |

A failure answers the envelope of the API it came from, an OpenAI error
object on `/v1/chat/completions` and an Anthropic one on `/v1/messages`,
with the same request id on both.

## Docs

- [Quickstart](https://docs.plixt.ai/getting-started/quickstart/)
- [Model catalog](https://docs.plixt.ai/models/catalog/)
- [Rates](https://docs.plixt.ai/models/rates/)
- [Abliterated weights](https://docs.plixt.ai/models/abliterated/)
- [Client setup](https://docs.plixt.ai/clients/)
- [One command setup](https://docs.plixt.ai/getting-started/connect/)
- [Errors](https://docs.plixt.ai/errors/status-codes/)

The reference's Markdown lives in `docs-site/content/` in this repository,
and [docs.plixt.ai](https://docs.plixt.ai) renders it. The gateway that
answers the API is a separate, private repository.

## License

Apache-2.0. See [LICENSE](LICENSE).
