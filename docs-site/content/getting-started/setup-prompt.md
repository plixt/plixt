---
title: The setup prompt
summary: One prompt that points a coding agent at Plixt, proves the move with a real request, and asks before it writes anything.
updatedAt: 2026-12-11
order: 6
---

A coding agent can move a project onto Plixt on its own, if it is told
exactly what to change and how to prove it. Copy this prompt into the agent,
with the key in the environment rather than in the prompt.

```text
Point this project at Plixt, a chat completions and messages API. Plixt adds one system prompt to every request, billed as prompt
tokens and counted toward the context; that addition is Plixt's and is not a
change to this project's code.

Base URL: https://api.plixt.ai/v1
Key: read it from the environment variable PLIXT_API_KEY (it starts with
"plixt-"). Never write the key into a file that is committed.
Model: read the ids from GET https://api.plixt.ai/v1/models and use the one
this project already asks for by name; if it names a model Plixt does not
serve, ask me which to use.

Rules:
1. Change the base URL, the key and the model id only. Do not change the
   request body, the response parsing, the SDK version or the tool loop. Do not try to strip
   Plixt's system prompt: it is added by the endpoint.
2. Grep the project for every place a model id, a base URL or an API key is
   read, and change all of them, not the first one.
3. Do not add a proxy, a shim or a translation layer.
4. Ask me before you write to any file outside the project.

Then prove it:
- send one request with the prompt "hello" and print the `model` and `usage`
  from the answer;
- run the project's test suite and report what passed and what failed;
- if a test fails, report the request, the response status and the
  x-plixt-request-id header, and stop.
```

## Why it is written this way

- **The base URL, key and model id, only.** A prompt that also asks for a new
  SDK produces a rewrite; those three values are the whole change.
- **Every place, not the first.** A project reads its model id in a
  config file, a test fixture and a default constant.
- **A proof, not a claim.** "It should work now" is not a result: one real
  request with the `model` and `usage` is.
- **The reference on a failure.** `x-plixt-request-id` is on every response,
  so a failure can be quoted instead of described. See
  [request ids](/errors/request-ids/).

## For Claude Code

The messages surface takes the bare host, and the same prompt works with this
block replacing the first three lines:

```text
Base URL: https://api.plixt.ai   (the bare host: the client appends /v1/messages)
Auth token: your Plixt key
Model: a catalog id such as deepseek-v4.1-flash
```

See [Claude Code](/clients/claude-code/) for the values.
