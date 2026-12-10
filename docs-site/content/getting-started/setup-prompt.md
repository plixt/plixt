---
title: The setup prompt
summary: One prompt that points a coding agent at Plixt, proves the move with a real request, and asks before it writes anything.
updatedAt: 2026-12-10
order: 6
---

A coding agent can move a project onto Plixt on its own, if it is told
exactly what to change and how to prove it. Copy this prompt into the agent,
with the key in the environment rather than in the prompt.

```text
Point this project at Plixt, an OpenAI-compatible inference API.

Base URL: https://api.plixt.ai/v1
Key: read it from the environment variable PLIXT_API_KEY (it starts with
"plixt-"). Never write the key into a file that is committed.
Model: read the ids from GET https://api.plixt.ai/v1/models and use the one
this project already asks for by name; if it names a model Plixt does not
serve, ask me which to use.

Rules:
1. Change the base URL and the key only. Do not change the request body, the
   response parsing, the SDK version or the tool loop.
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

- **The base URL and the key, only.** A prompt that also asks for a new SDK
  produces a rewrite; the two values are the whole change.
- **Every place, not the first.** A project usually reads its model id in a
  config file, a test fixture and a default constant.
- **A proof, not a claim.** "It should work now" is not a result: one real
  request with the `model` and `usage` is.
- **The reference on a failure.** `x-plixt-request-id` is on every response,
  so a failure can be quoted instead of described. See
  [request ids](/errors/request-ids/).

## For Claude Code

The Anthropic surface takes its own two variables, and the same prompt works
with this block replacing the first three lines:

```text
Base URL: https://api.plixt.ai   (the bare host: the SDK appends /v1/messages)
Key: ANTHROPIC_AUTH_TOKEN from the environment
Model: any claude-* name, or a catalog id
```

See [Claude Code](/clients/claude-code/) for the two exports.
