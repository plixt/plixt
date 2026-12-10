---
title: Tool calling
summary: Function definitions, tool_choice, and the tool call that comes back — the OpenAI shape, passed through to the weights.
updatedAt: 2026-12-10
order: 4
---

Plixt does not execute a tool and does not see one: it forwards the
definitions to the weights and returns the call, in the same OpenAI shape a
client already parses.

```
curl https://api.plixt.ai/v1/chat/completions \
  -H "Authorization: Bearer plixt-xxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "glm-5.3-flash",
    "messages": [{"role": "user", "content": "what is the weather in Gothenburg?"}],
    "tools": [{
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "the current weather for a city",
        "parameters": {
          "type": "object",
          "properties": {"city": {"type": "string"}},
          "required": ["city"]
        }
      }
    }]
  }'
```

The answer carries `finish_reason: "tool_calls"` and the arguments on the
message:

```
{
  "choices": [{
    "message": {
      "role": "assistant",
      "tool_calls": [{
        "id": "call_…",
        "type": "function",
        "function": {"name": "get_weather", "arguments": "{\"city\":\"Gothenburg\"}"}
      }]
    },
    "finish_reason": "tool_calls"
  }]
}
```

## The loop is the client's

You run the tool, append its result as a `tool` message with the same
`tool_call_id`, and send the conversation again. Plixt is the same endpoint on
every turn, and the prompt is cached across the turns, which is why a tool loop
is where the cache read rate pays off.

```
{"role": "tool", "tool_call_id": "call_…", "content": "{\"temp\": 4, \"sky\": \"cloud\"}"}
```

## tool_choice

`"auto"` lets the model decide, `"none"` forbids a call, and an object names
the one function the model must call. Whatever the client sends is forwarded
unchanged.

:::callout{tone=warning}
A model that returns prose instead of a tool call has not failed: it chose
`auto` and answered. A tool loop that has to call is `tool_choice` set to the
function, not a retry of the same request.
:::
