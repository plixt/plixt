---
title: Questions
summary: Short answers about keys, models, the bill, failures and refunds.
updatedAt: 2026-12-11
order: 7
---

**Do I need a new SDK?**
No. Use an HTTP client or a compatible SDK. Change the base URL and the key.
Plixt adds one system prompt to every request, billed as prompt tokens and
counted toward the context.

**Which base URL?**
`https://api.plixt.ai/v1` for chat completions, and `https://api.plixt.ai`
for messages. See [base URLs](/getting-started/base-urls/).

**Why does a one-line prompt report hundreds of prompt tokens?**
Plixt adds a system prompt in front of your messages and bills it as prompt
tokens. See [the injected prefix](/chat/prefix/).

**Is there a free tier?**
No. There is no free allowance, plan or monthly fee. Add credit and pay per
token. A zero balance answers `402`. See [credit](/billing/credit/).

**What happens when the balance runs out?**
The next request answers `402 insufficient_balance` and no model runs. A
top-up restores service on the next request.

**Can I get an invoice?**
Yes, one invoice per card payment, from the billing profile (company, VAT
number and country). Prices exclude VAT, VAT is added at checkout where it
applies, and the credit is the net amount. See
[VAT and receipts](/billing/vat/).

**Which APIs are served?**
Chat completions and messages; the public library reads (`/v1/cve/*`,
`/v1/kb/*`, `/v1/knowledge/stats`, `/v1/advisories/query`) need no key.
Embeddings, images, audio, files, batches and fine-tuning are not served. See
[what is served](/getting-started/what-is-served/).

**Can I send an image?**
Yes, as a content part on a model that takes image input. See
[vision](/chat/vision/).

**Is my prompt stored?**
No. Neither the prompt nor the answer is stored, and no hash of either: the
request ends with its response. Usage rows record tokens and cost, not the
text. See [data](/account/data/).

**A model refused my request. What now?**
The abliterated weights of the same model refuse less, and a request can
still be refused. See [abliterated weights](/models/abliterated/).

**Why did a request answer 502?**
The model could not answer before the stream started, or the host refused the
request. The request was not charged. Retry with backoff, and quote the
request id if it repeats. See [failures](/models/routing/).

**Why is the same model sometimes slow and sometimes fast?**
Latency is the request's and the model's load: the fast weights are built
for a loop of short calls and the frontier weights for a turn that thinks
before it answers.

**Can I use my own model-host keys?**
No. Plixt manages model access. You use one Plixt key.

**How do I report a failure?**
Quote the `x-plixt-request-id` from the response, with the status and the
time. See [request ids](/errors/request-ids/).