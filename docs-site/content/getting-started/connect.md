---
title: One command setup
summary: Write a client's whole config from the catalog with one command, instead of pasting the block by hand.
updatedAt: 2026-12-18
order: 9
---

The [integrations page](https://plixt.ai/integrations) prints a block to
paste for each client. The same setup is one command: it fetches the
client's script, reads the catalog and merges the client's own config file,
keeping the entries that are already there and naming every model in the
catalog.

```bash
curl -fsSL https://plixt.ai/connect/opencode | sh -s -- plixt-xxxx
```

The key is the last argument, or `PLIXT_API_KEY` in the environment. It
has to be `plixt-` and letters, digits and hyphens; anything else, a quote
or a space included, is refused before a file is touched. The script needs
`python3` to merge the config file; a machine without it is told so and
writes nothing. Every file it writes is printed as `plixt connect: wrote
<path>`, a file that carries the key is written readable by its owner
alone, and a file it replaced is kept beside it as `<file>.plixt.bak`. The
lines it prints after `next:` are the commands or settings the client
reads next.

The script's second line names the version it was served from, and
`--version` prints the same line and exits before reading a key:

```bash
curl -fsSL https://plixt.ai/connect/opencode | sh -s -- --version
```

## The clients

| Slug | What the script writes |
|---|---|
| `claude-code` | `~/.claude/settings.json`, the `env` values `ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_MODEL` and `CLAUDE_CODE_MAX_CONTEXT_TOKENS` |
| `codex` | the `model_providers.plixt` table in `~/.codex/config.toml` and `~/.codex/plixt.config.toml`; the key stays in `PLIXT_API_KEY` |
| `opencode` | the `providers.plixt` block in its config, the key in `auth.json`, and `~/.config/opencode/plugins/plixt.js` |
| `cursor` | the base URL, the key and the model list to paste in Settings, then Models |
| `openclaw` | the `providers.plixt` entry in `~/.openclaw/openclaw.json` |
| `cline` | the `openai-compatible` entry in `~/.cline/data/settings/providers.json` |
| `copilot` | the `Plixt` entry in VS Code's `chatLanguageModels.json` |
| `deepseek-harness` | the `plixt` patch in `~/.dsh/plixt.patch.yml` |
| `hermes` | the `providers.plixt` config and the default model, through `hermes config set` |
| `kilo-code` | the `providers.plixt` entry in `~/.config/kilo/kilo.json` |
| `pi` | the `providers.plixt` entry in `~/.pi/agent/models.json` |
| `zed` | the `providers.plixt` entry in `~/.config/zed/settings.json`; the key stays in `PLIXT_API_KEY` |
| `droid` | the `Plixt` custom models in `~/.factory/settings.json` |

A client the script does not name has three values and one block on
[any other client](/clients/other/).

## The catalog the scripts read

`GET /connect/models.json` is the catalog list the setup scripts and the
opencode plugin read: the same rows as `GET /v1/models`, with each model's
`max_context`, `max_output` and input `modalities`. A model added to the
catalog is named the next time a script or the plugin runs.

The opencode plugin, `~/.config/opencode/plugins/plixt.js`, fetches
`https://plixt.ai/connect/models.json` on every start, so a model added to
the catalog appears in its picker without running the command again.

## Checking the command

```bash
curl -fsSL https://plixt.ai/connect/opencode | head -3
```

The first line is `#!/bin/sh` and the comment names the client. A client
slug that is not in the table answers `404`.
