---
title: Questions
summary: Short answers to the questions a move raises — keys, models, the bill, the cache, the failures.
updatedAt: 2026-12-10
order: 7
---

**Do I need a new SDK?**
No. The surface is the OpenAI one, and the Anthropic surface is served for
the Anthropic SDKs. Change the base URL and the key.

**Which base URL?**
`https://api.plixt.ai/v1` for the OpenAI surface, `https://api.plixt.ai` for
the Anthropic surface. See [base URLs](/getting-started/base-urls/).

**Why does a one-line prompt report hundreds of prompt tokens?**
The proxy injects a system prompt in front of your messages, and it is billed
as prompt tokens. See [prompt caching](/openai/caching/).

**Does a cached answer cost less?**
No. A hit is charged at the cache-read rate, which for every model today is
the same as the input rate. What a hit saves is latency, not money. See
[the answer cache](/openai/cache/).

**Is there a free tier?**
No. There is no free allowance, no plan and no monthly fee: you add credit and
pay per token. A balance of zero is a `402`. See
[billing](/billing/credit/).

**What happens when the balance runs out?**
The next request answers `402 insufficient_balance`, and the request is not
sent upstream. A top-up resumes service on the next request.

**Can I get an invoice?**
Yes: the billing profile keeps the company, the VAT number and the country,
and the receipt for a payment is what the tax office wants. See
[VAT and receipts](/billing/vat/).

**Do you serve the OpenAI Responses API?**
No. Nor embeddings, images, audio, files, batches or fine-tuning. See
[what is served](/getting-started/what-is-served/).

**Can I send an image?**
Yes, as a content part on a model that takes image input. See
[vision](/openai/vision/).

**Is my prompt stored?**
Not as a prompt. The answer is cached so an identical request can be served
again, and the usage rows record tokens and cost — not the text. See
[data](/account/data/).

**A model refused my request. What now?**
The stock weights refuse; the abliterated weights of the same model do not.
See [abliterated weights](/models/abliterated/).

**Why did a request answer 502?**
Every upstream route failed before the first byte. It was not charged. Retry.
See [routing](/models/routing/).

**Why is the same model sometimes slow and sometimes fast?**
A model can be served by more than one upstream, and the route is chosen per
request. See [routing](/models/routing/).

**Can I use my own provider keys?**
No. Plixt routes to its own upstream contracts, and there is no BYOK.

**How do I report a failure?**
Quote the `x-plixt-request-id` from the response, with the status and the
time. See [request ids](/errors/request-ids/).
