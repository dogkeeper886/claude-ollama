# claude-ollama

Claude Code runs against a local Ollama server once you point its base URL there
and name a model. But Claude Code speaks the Anthropic API, which carries no
context length, so Ollama serves each request at the server's default, often 4096
tokens. Claude Code's system prompt and tool list alone pass that size, so the
server trims the prompt and the model answers from a cut conversation.

**claude-ollama starts Claude Code on a copy of your model with the context length
built in**, and sets every variable Claude Code needs to stay on Ollama.

## Launch Claude Code

claude-ollama copies the model once with its context length set, then starts
`claude` on the copy:

```console
$ claude-ollama -p "reply with OK"
creating gemma4:26b-64k from gemma4:26b with num_ctx 65536
claude -> http://localhost:11434 (gemma4:26b-64k, 65536 tokens)
[claude-code:unrecognized_model] {"model":"gemma4:26b-64k","query_source":"sdk"}
OK
```

It needs `claude`, `curl` and `jq`, and an Ollama server that holds the model.
From the repo, link the script into `~/bin` and create your `config` and `load.conf`:

```bash
make install config
```

`make` lists every target: `install`, `uninstall`, `config` and `check`.

A first argument that does not start with `-` names the model, and the rest go
to `claude`:

```bash
claude-ollama                                  # the model and size in your config
claude-ollama qwen3.8:27b                      # another model
claude-ollama --context-length 32k -p "hi"     # another size, one question
```

claude-ollama stops with a message in nine cases:

- A setting is missing from the command line, the environment and the config file.
- A line in the config file is malformed or names an unknown key.
- `--context-length` has no value, or the context length is not a token count
  like 65536 or 64k.
- `claude`, `curl` or `jq` is missing.
- `load.conf` is missing, or a line in it is malformed or names an unknown feature.
- The server is unreachable.
- The model is missing.
- The model lacks tool support. Claude Code sends tool definitions on every
  request, and Ollama refuses them for such a model, so the message lists the
  server's models that support tools.
- The server fails to create the copy.

## Settings

Each setting comes from the command line, the environment or the config file; the
command line wins over the environment, and the environment over the config file.
claude-ollama has no built-in defaults: it names each setting none of them gives,
and stops.

| Setting | Command line | Environment | Config file | In `config.example.conf` |
|---|---|---|---|---|
| Server URL | — | `CLAUDE_OLLAMA_URL` | `url` | `http://localhost:11434` |
| Model | first argument | `CLAUDE_OLLAMA_MODEL` | `model` | `gemma4:26b` |
| Context length | `--context-length` | `CLAUDE_OLLAMA_CONTEXT_LENGTH` | `context_length` | `64k` |

The config file lives at `~/.config/claude-ollama/config`, or at
`$XDG_CONFIG_HOME/claude-ollama/config` when you set `XDG_CONFIG_HOME`. `make config`
creates it from `config.example.conf`, and `load.conf` beside it from the repo's
`load.conf`. Run it again after a `git pull`: it updates each copy from the repo,
keeps your value for every key you already have, and saves the old copy as `.bak`.

The script reads the file as `key=value` lines with no space around `=`, plus blank
lines and `#` comment lines, and treats every value as text. It stops at an
unknown key or a malformed line and names the line number. `make config` rewrites
an older copy into this shape.

## Context length

A model's own context length wins over the server's default, so the copy carries
its size to any server. The size names the copy: `gemma4:26b-64k` for `64k`
(65536 tokens), and `<model>-ctx50000` for a count like 50000, which falls between
multiples of 1024. claude-ollama creates the copy through the server's
`/api/create` and reuses it on later launches. The copy shares the base model's
weights, so it costs only a few kilobytes of disk.

![claude-ollama creates the copy through /api/create; the copy shares the base model's weights, and its context length wins over the server's default](docs/diagrams/png/context-length.png)

- When you switch sizes, **the server loads the model again**. Pick one size in
  the config file.
- The server caps the size at the model's trained length.
- The copy keeps the weights it started from. After you pull a newer base model,
  run `ollama rm gemma4:26b-64k`, and the next launch builds the copy again.

## Server settings

Claude Code sends small side requests on the session's model, and Ollama keeps one
cache slot per model by default. A side request takes that slot, so the session's
next turn reads its whole prompt again: 15–17K tokens, about 2.5 minutes on a Tesla
K80. The server also unloads a model after 5 idle minutes, so the first turn after
a break loads the model and reads the prompt again.

claude-ollama only talks to the server, so these settings go on the server. For a
systemd user service, put them in a drop-in such as
`~/.config/systemd/user/ollama.service.d/claude-ollama.conf`, then run
`systemctl --user daemon-reload && systemctl --user restart ollama`:

```ini
[Service]
Environment=OLLAMA_NUM_PARALLEL=2
Environment=OLLAMA_MULTIUSER_CACHE=1
Environment=OLLAMA_KEEP_ALIVE=2h
```

| Variable | Effect |
|---|---|
| `OLLAMA_NUM_PARALLEL=2` | Gives each model a second cache slot, for the side requests. |
| `OLLAMA_MULTIUSER_CACHE=1` | Sends a request that extends a slot to that slot, and any other request to the slot used least recently. Without it, a side request takes the slot whose start it shares: the session's. |
| `OLLAMA_KEEP_ALIVE=2h` | Keeps the model loaded through a break. Pick a time longer than your usual gap. |

A 15–17K-token prompt, a side request, then the next turn, on ollama37 2.3.5 and a
Tesla K80:

| | `gemma4:26b-64k` | `ornith-1.5:35b-64k` |
|---|---|---|
| Next turn reads, one slot | 17,383 tokens, 2m32s | 15,836 tokens, 2m43s |
| Next turn reads, two slots | 18 tokens, 0.9s | 1,244 tokens, 16s |
| First read of the prompt, one slot → two | 2m29s → 2m38s | 2m42s → 2m53s |
| GPU memory, one slot → two | 27.7 → 42.1 GB | 28.9 → 36.6 GB |

- **Two side requests in a row still take the session's slot**, and its next turn
  reads the whole prompt again.
- **A second slot doubles the KV cache**, so `gemma4:26b-64k` spreads over four
  dies instead of three. Each die holds its own 2.4 GiB compute buffer, and a full
  read slows by about 6 %.
- The server applies these settings to every model it loads.

## A session starts out of the box

Claude Code reads your user setup in every session: the plugins, skills, MCP
servers and settings under `~/.claude`. A local model pays for each in context,
and your Anthropic sessions would share their history with Ollama ones.
claude-ollama gives each session its own Claude Code config folder,
`~/.config/claude-ollama/claude`, so it starts from Claude Code's out-of-the-box
setup. `load.conf` then turns each built-in item on or off, through a session-only
`claude --settings` that writes nothing to disk:

| Line in `load.conf` | `off` sets |
|---|---|
| `skill.<name>` | `skillOverrides: {"<name>": "off"}` |
| `plugin.<name>@builtin` | `enabledPlugins: {"<name>@builtin": false}` |
| `tool.<name>` | `--disallowed-tools <name>`, a flag beside `--settings` |
| `feature.auto-memory` | `autoMemoryEnabled: false` (`on` sets `true`) |
| `feature.auto-mode` | `permissions: {"disableAutoMode": "disable"}` |
| any other `feature.<name>` | its variable, in the next section |

- The working folder's own `.claude/`, `CLAUDE.md` and `.mcp.json` still load.
- The first launch in a folder asks the trust question again.
- Preferences such as the permission mode start empty: set them with `/config`.
- Turning a built-in skill off saves little, since part of its text moves into the
  tool descriptions. Check a change with `claude-ollama -p /context`.
- `tool.Workflow=off` drops the Workflow tool, which fans work out to many
  subagents at once, and saves 1.9k tokens.
- `feature.auto-mode=off` drops auto mode from the permission modes, so Claude
  Code asks you before each command. Auto mode asks the model instead, with a
  check prompt past 30k tokens, and waits 60 seconds for the answer. A Tesla K80
  needs 4–5 minutes to read that prompt, so every check times out and the
  command never runs.
- After a Claude Code update, `/gen-load-conf` regenerates `load.conf`.

## What it sets for Claude Code

Claude Code also reaches for Anthropic: its settings can name another provider,
its subagents ask for Claude model names, and some features call Anthropic's
servers. Each of these requests fails against Ollama. And for a model ID it
doesn't recognize, Claude Code assumes a window of 1M tokens and compacts to fit
it. Before it starts `claude`, claude-ollama sets the variables that upstream
Ollama's `ollama launch claude` sets, plus the window and the config folder:

| Variables | Effect |
|---|---|
| `ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN=ollama`, `ANTHROPIC_API_KEY` set empty | Send every request to the server. An API key in the environment would win over the URL. |
| `ANTHROPIC_MODEL`, `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`, `ANTHROPIC_DEFAULT_HAIKU_MODEL`, `CLAUDE_CODE_SUBAGENT_MODEL` | Run every model tier and every subagent on the copy. |
| `CLAUDE_CODE_MAX_CONTEXT_TOKENS`, the copy's context length | Size Claude Code's window, and the compaction that fits it, to the copy. |
| `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST=1`, each `CLAUDE_CODE_USE_*` set empty | Keep the session on Ollama when Claude Code settings name another provider. |
| `CLAUDE_CONFIG_DIR=~/.config/claude-ollama/claude`, unless already set | Start the session from Claude Code's out-of-the-box setup. |

Each `feature.<name>=off` in `load.conf` sets one more variable; the `FEATURE_OFF`
table at the top of `claude-ollama.sh` names it.

| Feature | `off` |
|---|---|
| `claude-ai-connectors`, `attribution-header`, `total-tokens-reminder`, `error-reporting`, `feedback`, `auto-update` | Turns off what needs Anthropic's servers. |
| `auto-mode-server` | Uses Claude Code's own auto-mode classifier: Ollama lacks the server-side check. |
| `auto-compact` | Frees the 33k compaction buffer, and lets the server trim instead. |
| `claude-md` | Skips every `CLAUDE.md`. |
| `tool-search` | Loads every deferred tool in full: 13.9k more tokens. |

Last tested: Claude Code 2.1.332 against ollama37 2.3.4, a fork of Ollama for the
Tesla K80.
