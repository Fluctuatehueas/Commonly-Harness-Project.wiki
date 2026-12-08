# Command System

The command system (v1.1) moves three kinds of intent into the composer: **execute an operation**, **bind a resource for this turn**, and **query information**. It exists because clicking through panels is slow, and because "which agent / skill / MCP server / flow should this turn use" should be an explicit constraint rather than a guess the model makes from prose.

It is not a shell, not a command marketplace, not persisted chat content, and it does not replace normal text. A command affects only the next turn; the binding is cleared after send.

## 1. Syntax and parsing

| Rule | Behavior |
| :-- | :-- |
| Prefix | `/`, for example `/mcp slack 帮我总结` |
| Position | Only at the start of a line or after whitespace. `/xxx` in the middle of prose is plain text |
| Case | Command names are case-insensitive and normalized to lower case |
| Arguments | Each command consumes up to its `MAX_ARGS`; extra tokens become the message body |
| Flags | `-x` becomes `true`; `--key=value` is split into key/value |
| Quoting | Double quotes group a token; `\` escapes the next character inside quotes. Single quotes are not special |
| Unknown command | At line start it is an error and the message is not sent (`未知命令：/x（输入 /help 查看可用命令）`); elsewhere it is ignored |
| Bad syntax | The backend `shlex` path returns `COMMAND_BAD_SYNTAX` for unclosed quotes |

The frontend has its own tokenizer because the composer is a `contenteditable` field with atomic chips, not a textarea. The backend parser (`shlex.split`) is used by the agent tool entry point; the HTTP endpoint accepts structured `args` and `flags` instead.

The design says "unknown arguments warn but do not block". In the code they are ignored or fall into the body; there is no warning channel today.

## 2. Command catalog

The registry (`src/commands/registry.py`) is the single source of truth. `GET /commands/catalog` returns only `visible` commands.

| Category | Command | Purpose | Executor | Risk |
| :-- | :-- | :-- | :-- | :-- |
| query | `/help [command]` | Command list or one entry's usage | backend | low |
| query | `/status` | Backend, LLM, sandbox, session usage | backend | low |
| query | `/token` | Token and context occupancy | backend | low |
| query | `/rag` | Knowledge provider connection state | backend | low |
| session | `/new` | New session | frontend | low |
| session | `/rename <title>` | Rename session | frontend | low |
| session | `/delete [-f]` | Delete session (confirm) | frontend | high |
| session | `/clear` | Clear the view (confirm) | frontend | medium |
| session | `/withdraw` | Withdraw the last user message | frontend | medium |
| session | `/retry` | Retry the last answer | frontend | medium |
| session | `/stop` | Stop streaming | frontend | low |
| session | `/pin`, `/unpin`, `/archive` | Pin, unpin, archive | frontend | low / medium |
| basic | `/copy`, `/export [md\|json]`, `/history [n]` | Copy, export, recent history | frontend | low |
| basic | `/think [on\|off]`, `/web [on\|off]` | Thinking mode, web search | frontend | low |
| resource | `/agent [name] [-team] [team]` | Bind an agent or team | frontend | low |
| resource | `/skills [name\|off\|list]` | Bind skills (soft) | frontend | low |
| resource | `/mcp [name\|off\|list\|status]` | Bind MCP servers (hard) | frontend | low |
| resource | `/plugin [name\|off\|list\|status\|get <url>]` | Bind or install a plugin | frontend | low |
| resource | `/taskflow [name\|off\|list]` | Bind a task flow | frontend | low |
| resource | `/binding` | Show this turn's binding | frontend | low |
| install | `/skill get <url> [IsUse]`, `/skill show <name>` | Download or preview a skill | frontend | medium |

Five hidden read-only commands (`/list_agents`, `/list_skills`, `/list_mcp`, `/list_plugins`, `/list_taskflows`, `visible=False`) serve the frontend sub-command suggestions and the agent tool; they are not part of the public catalog.

## 3. Backend execution

| Method | Path | Purpose |
| :-- | :-- | :-- |
| `GET` | `/commands/catalog` | `{"version":1,"commands":[...]}`; visible commands only |
| `POST` | `/commands/execute` | Run a backend command |
| `GET` | `/commands/project-resources` | Project-level skills and plugins for completion, resolved by `thread_id` |

`POST /commands/execute` accepts `command`, `args` (max 16), `flags`, `thread_id`, and `raw`. It returns a uniform result:

```json
{
  "ok": true,
  "command": "status",
  "kind": "table",
  "title": "Runtime status",
  "text": "optional plain text",
  "columns": ["area", "state"],
  "rows": [["backend", "ok"]],
  "warnings": [],
  "meta": {}
}
```

Rules:

- Only `executor = backend` commands run over HTTP. A frontend command returns `COMMAND_EXECUTOR_MISMATCH` (400).
- Unknown command or missing handler returns `COMMAND_NOT_FOUND` (404).
- Execution is bounded by a fixed 5 s timeout (`COMMAND_TIMEOUT`).
- The agent tool `harness_command` reuses the same service; it rejects anything that is not backend-executed (`COMMAND_NOT_ALLOWED`).

Command execution is read-only by design. Anything that mutates a session runs in the frontend, where the user's UI state lives.

## 4. Turn binding

Resource commands do two things: they render a chip in the composer, and they constrain the next turn through `ChatRequest.binding`.

```json
{
  "message": "summarize the contract",
  "binding": {
    "skills": ["contract-review"],
    "mcp_ids": ["crm"],
    "plugin_ids": ["pdf-tools"]
  }
}
```

| Aspect | Behavior |
| :-- | :-- |
| Allowed fields | `skills`, `mcp_ids`, `plugin_ids`; `agent_id`, `group_id`, `flow_id` stay top-level |
| Limits | Deduplicated, at most 8 items per list |
| Validation | A missing or disabled skill / uninstalled MCP or plugin is reported in `problems` and the request fails with 422 |
| Graph cache | The cache key appends an 8-character `binding_hash`; an empty binding does not change the key |
| MCP and plugins | Hard filter: the turn only sees the bound servers and plugins |
| Skills | Soft injection: skill content goes into the system prompt (4,000 chars each, 8,000 total, max 8) |
| Lifetime | One turn; cleared after send |

Because MCP and plugin binding is a hard filter, a turn bound to one server cannot silently call another. This is the main reason to use commands instead of describing resources in prose.

## 5. Task flows are no longer semantically routed

v1.1 removed semantic auto-matching for task flows. `route` returns `miss` whenever `flow_id` is absent; only an explicit `flow_id` — from `/taskflow` binding or the request body — can produce `hit` or `takeover`.

Natural language alone never starts a flow. Once a flow is selected, takeover keywords can still switch into takeover mode, and disabled, draft, or unpublished flows are never executed.

If you are upgrading from v1.0: any flow that relied on "the user's wording sounds like this flow" must now be bound with `/taskflow` or passed as `flow_id`.

## 6. Frontend behavior

- The composer is `contenteditable` with atomic chips: a chip deletes as one unit, arrow keys skip over it, and pasting is plain text.
- The suggestion panel is cursor-aware. It distinguishes the command stage from the argument stage, and only offers suggestions on the current line.
- The catalog is cached for 5 minutes; on failure it falls back to a bundled `FALLBACK_COMMANDS` list.
- Resource commands are also translated into a natural-language hint attached to the message. The chip is display-only; the hard constraint is still `binding`.
- Commands run in order; `/stop` and `/continue` decide whether the rest of the queue runs.
- Results render in a holographic terminal in the lower right. Only the latest result is kept, and it renders as a block without a typewriter effect.

## 7. Known limitations

- Flags (`-f`, `-team`) are not offered by completion; they must be typed.
- The terminal keeps only the latest result; it is gone after refresh or close.
- Management commands and `/project`, `/trace`, `/model` are not implemented.
- `/skill get ... IsUse=true` relies on polling a job and can take about 70 s.
- Command results are not written into backend history.
- The documented 8 s `/rag` timeout does not exist; all backend commands share the 5 s timeout.
- `COMMAND_AMBIGUOUS_TARGET` is documented but not defined in the error schema.

## Next

- [[Plugin-System]] for what `/plugin` binds
- [[Scheduling-and-Task-Flows]] for flow definitions
- [[Frontend]] for the composer implementation
