---
title: Structured output
summary: response_format is forwarded to the weights, not enforced by the proxy — so JSON mode is as reliable as the model behind it.
updatedAt: 2026-12-10
order: 9
---

`response_format` is one of the fields the proxy forwards unchanged. That is
the whole story, and it is worth stating plainly because the two possible
readings are very different:

- the shape you ask for reaches the weights, and the weight's own JSON mode
  produces it;
- the proxy does not parse the answer, does not validate the schema and does
  not retry when the model ignores it.

```
{
  "model": "deepseek-v4.1-flash",
  "messages": [{"role": "user", "content": "return {\"city\":\"Gothenburg\",\"temp\":4}"}],
  "response_format": {"type": "json_object"}
}
```

`{"type": "json_schema", "json_schema": {…}}` is forwarded the same way. A
model that honours the schema produces it; a model that does not produces
prose, and the prose is the answer you are billed for.

## What to do about it

- Validate on your side, in the client. One `JSON.parse` that throws is a
  cheap check against a bill you already paid.
- Put the schema in the prompt as well as in `response_format`: a weight that
  reads the instruction and the schema is far more likely to honour it than
  one that reads only a field it may ignore.
- Retry with a lower temperature before you retry the same request — the
  answer cache only helps an identical body, and a retry at `temperature: 0`
  is a different body.

:::callout{tone=warning}
A model that answers prose instead of JSON has not failed. The request was
served and it is charged: `finish_reason` is `stop`, and the content is what
the weight produced. A `400` is the only shape the proxy refuses.
:::

## The fields that are not enforced

The same rule applies to every field the proxy does not read: `stop`,
`seed`, `presence_penalty`, `frequency_penalty`, `logit_bias`, `metadata` and
`reasoning_effort`. They reach the weight as they arrived, and what they mean
is the weight's own behaviour. See [parameters](/openai/parameters/).
