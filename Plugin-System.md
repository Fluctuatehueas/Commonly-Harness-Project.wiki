# Plugin System

The plugin system (v1.1) lets the harness host **language-agnostic peripherals** without touching the core. A plugin is a separate process or HTTP endpoint speaking JSON-RPC 2.0. It can contribute tools, resources, prompts, hooks, UI slots, and integrations. A crash, timeout, or uninstall affects only that peripheral — the chat graph keeps running.

The kernel deliberately does **not** become "everything is a plugin". The main agent graph, context engineering, and sandbox keep their first-class implementations.

## 1. Where plugins fit

| Aspect | Skill | MCP server | Plugin | Subagent |
| :-- | :-- | :-- | :-- | :-- |
| Provides | Prompts and scripts | Tools / resources / prompts | Six capability classes plus UI slots | An independently configured agent |
| Runs in | Sandbox scripts | Host stdio or remote HTTP | Host subprocess / HTTP / one-shot sandbox process | Host process, inside the graph |
| Source of truth | `skills/` on disk | `servers.json` plus runtime state | Disk layout plus PostgreSQL tables | `subagents/` YAML |

Use a **skill** when the capability is prompt-shaped, an **MCP server** when the capability already exists as a service, a **subagent** when you need a separate context and tool policy, and a **plugin** when you need an installable, versioned, UI-bearing extension that is isolated from the core.

## 2. On-disk layout

```text
<HARNESS_HOME>/plugins/
  builtin/{plugin_id}/{version}/          bundled plugins, with .builtin-version
  catalog/catalog.json                    local marketplace catalog
  users/{user_id}/{plugin_id}/
    current.json                          {"version": "x.y.z"}
    versions/{version}/                   installed package
    data/                                 plugin-private data
    logs/stdio.log                        stdio transport log
  users/{user_id}/plugins-disabled/{plugin_id}/{version}/
<project_root>/.commonharness/plugins/{plugin_id}/   project-level plugin
```

Key behaviors:

- **Version pointer.** `current.json` is written with a temp file plus `os.replace`, so the active version never points at a half-written directory.
- **Disable by moving.** Toggling a user plugin moves the package between `versions/` and `plugins-disabled/`; the pointer and `data/` stay in place.
- **Builtin refresh.** Bundled plugins are compared against `.builtin-version` using a `file count : total size : max mtime` signature. On mismatch the package is copied to a temporary directory and swapped in. On failure the old directory is kept and loading falls back to the source tree in `src/plugin_bus/sys_plugins`.
- **Retention.** `HARNESS_PLUGIN_VERSION_KEEP` (default 2) bounds how many versions remain on disk.

## 3. manifest.json

Every package contains `manifest.json`. Validation happens before install and again before start.

| Field | Meaning |
| :-- | :-- |
| `plugin_id` | Directory name and registry key; `^[A-Za-z0-9][A-Za-z0-9_-]{0,63}$` |
| `name`, `description`, `author`, `license`, `tag`, `source` | Marketplace metadata |
| `version` | Package semver |
| `protocolVersion` | `MAJOR.MINOR`; the major version must be `1` |
| `capabilities` | One or more of `tool`, `resource`, `prompt`, `hook`, `ui`, `integration` |
| `runtime` | `kind` = `subprocess` / `remote` / `inprocess`, with `language`, `command`, `args`, `entry` |
| `transport` | `kind` = `stdio` / `http` / `sandbox_stdio` / `inprocess`; `url` is required for `http` |
| `permissions` | Declared host capabilities; undeclared reverse calls are rejected |
| `env` | Environment hints surfaced to the UI |
| `ui.slots` | Console slots the plugin wants to render into |
| `harnessVersion` | `min` / `max`, default `1.1.0` through `1.x` |
| `configSchema` | JSON schema for user configuration |
| `dist` | `url`, `sha256`, `size` for marketplace downloads |
| `like`, `downloadCount`, `changelog` | Marketplace counters and history |

A manifest that fails validation is rejected; it is never "partially loaded".

## 4. Lifecycle

```text
installed → verified → enabled → running → unhealthy → disabled → uninstalled
```

Install (`HARNESS_PLUGIN_SANDBOX_VERIFY` controls the expensive step):

1. Quota checks: package size, per-user storage, plugin count.
2. Safe extraction — path traversal and symlink escapes are rejected.
3. Manifest validation.
4. Static scan. Dangerous calls are recorded with a risk level; they are reported, not silently allowed.
5. Optional sandbox dry run: `initialize → describe → health` inside OpenSandbox.
6. Copy into `versions/{version}`, write `current.json`, register in PostgreSQL, write the audit log.
7. Optionally start immediately.

Start:

1. Build the transport from `manifest.runtime` / `manifest.transport`.
2. `plugin.initialize` (15 s timeout), then `plugin.describe` (15 s timeout).
3. Compare the described capabilities with the manifest.
4. Register capabilities. Tools are exposed as `plugin__{plugin_id}__{name}`.
5. State becomes `running`.

Health and failure:

- A health check runs every 30 s with exponential backoff capped at 60 s.
- After `HARNESS_PLUGIN_AUTO_DISABLE_AFTER_FAILURES` consecutive failures (default 5) the plugin is disabled automatically.
- An idle process is reclaimed after `HARNESS_PLUGIN_IDLE_TTL_SECONDS` (default 300 s) and restarted on demand.

## 5. Protocol

JSON-RPC 2.0, `PROTOCOL_VERSION = 1.0`.

| Direction | Methods |
| :-- | :-- |
| Harness → plugin | `plugin.initialize`, `plugin.describe`, `plugin.health`, `plugin.shutdown`, `tool.call`, `resource.list`, `resource.read`, `prompt.get`, `hook.invoke`, `event.notify` |
| Plugin → harness | `host.storage.*`, `host.secret.get`, `host.log`, `host.progress` |

Reverse calls are limited to the declared `permissions`. Unknown methods and undeclared reverse calls return a JSON-RPC error and are logged.

Transports are `stdio`, `http`, `sandbox_stdio`, and `inprocess`. `sandbox_stdio` and `http` do **not** support reverse `host.*` calls today.

## 6. C# SDK status

The C# SDK is **documented but not implemented** in the runtime.

- `sdk/csharp/.protoes/*.proto` describes the C# client's gRPC contract (`Agent`, `Harness`, `File`, `Session`, `Trajectory`, `BaseRule`).
- It is **not** the plugin bus transport. The Python bus has no gRPC transport.
- The Python side of the "form B" conversation endpoint does not exist yet.

Treat the SDK docs as a design contract for future work, not as a shipped integration path.

## 7. Project-level plugins

A package under `<project_root>/.commonharness/plugins/{plugin_id}/` runs as a **one-shot process**:

- No state is kept between invocations.
- It does not participate in version update or rollback.
- Prefer user-level plugins unless the capability is scoped to a single project.

## 8. Configuration

The full list is in `.env.example`; the ones that change behavior most:

| Variable | Default | Meaning |
| :-- | :-- | :-- |
| `HARNESS_PLUGINS_ENABLED` | `true` | Master switch |
| `HARNESS_PLUGIN_ROOT` | `<HARNESS_HOME>/plugins` | Plugin install root |
| `PLUGIN_MARKET_PATH` | `<repo>/plugins_market` | Local publish output |
| `HARNESS_PLUGIN_MARKET_ENABLED` | `true` | Marketplace on/off |
| `HARNESS_PLUGIN_SANDBOX_VERIFY` | `true` | Dry-run install in the sandbox; set `false` when no sandbox is available |
| `HARNESS_PLUGIN_MAX_PROCESSES` | `8` | Concurrent plugin processes |
| `HARNESS_PLUGIN_IDLE_TTL_SECONDS` | `300` | Idle reclaim |
| `HARNESS_PLUGIN_START_TIMEOUT_SECONDS` | `15` | `initialize` / `describe` timeout |
| `HARNESS_PLUGIN_CALL_TIMEOUT_SECONDS` | `60` | `tool.call` timeout |
| `HARNESS_PLUGIN_MAX_PACKAGE_MB` | `32` | Per-package size limit |
| `HARNESS_PLUGIN_USER_QUOTA_MB` | `1024` | Per-user storage quota |
| `HARNESS_PLUGIN_USER_MAX_PLUGINS` | `50` | Per-user plugin count |
| `HARNESS_PLUGIN_AUTO_DISABLE_AFTER_FAILURES` | `5` | Failure threshold |
| `HARNESS_PLUGIN_VERSION_KEEP` | `2` | Versions retained |

`HARNESS_VERSION` (currently `1.1.0`) feeds the `harnessVersion` compatibility check.

## 9. HTTP API

Prefix `/plugins` (`src/api/plugins.py`, registered from `src/api/chat.py`).

| Method | Path | Purpose |
| :-- | :-- | :-- |
| `GET` | `/plugins` | List installed plugins |
| `GET` | `/plugins/{id}` | Detail |
| `GET` | `/plugins/{id}/capabilities` | Registered capabilities |
| `GET` | `/plugins/{id}/health` | Health state |
| `GET` / `PUT` | `/plugins/{id}/config` | Read / write user config |
| `POST` | `/plugins/{id}/toggle` | Enable / disable |
| `POST` | `/plugins/{id}/restart` | Restart process |
| `POST` | `/plugins/{id}/update` | Update to a newer version |
| `DELETE` | `/plugins/{id}` | Uninstall |
| `GET` | `/plugins/{id}/ui/{path}` | Plugin UI assets, with CSP and path checks |
| `GET` | `/plugins/market/catalog` | Marketplace catalog |
| `GET` | `/plugins/market/{id}` | Marketplace detail |
| `GET` | `/plugins/updates` | Available updates |
| `POST` | `/plugins/install` | Install from the marketplace |
| `POST` | `/plugins/install/upload` | Install an uploaded package |
| `GET` | `/plugins/jobs` | Install jobs |
| `GET` | `/plugins/audit` | Audit records |
| `POST` | `/plugins/publish` | Publish to the local market |
| `POST` | `/plugins/dsh/import` | Import a DSH community entry as a skill |

Never treat a plugin UI asset route as a general static file server: the route enforces a per-plugin root and a CSP.

## 10. Marketplace

Catalog sources are merged in this order:

1. Remote public catalog via `HARNESS_PLUGIN_CATALOG_URL`, otherwise the local `<PLUGIN_ROOT>/catalog/catalog.json`.
2. Private registry via `HARNESS_PLUGIN_REGISTRY_URL` (wins on conflicts with the public catalog).
3. DSH community entries searched against the npm mirror (`registry.npmmirror.com`) with fallback to `registry.npmjs.org`.

Catalog responses are cached for `HARNESS_PLUGIN_CATALOG_CACHE_SECONDS`; a stale cache is served when the network fails. `HARNESS_PLUGIN_REGISTRY_WHITELIST`, when non-empty, shows and installs only listed `plugin_id`s.

Install resolution prefers a marketplace path inside the market repository, then falls back to `dist.url` + `sha256`. DSH entries are marked `installable = false` and can only be translated into skills.

## 11. Known limitations

- Project-level plugins are stateless one-shot processes with no update or rollback.
- Remote and sandbox transports have no reverse `host.*` calls.
- The sandbox dry run has not been validated end-to-end against a real OpenSandbox deployment.
- The C# SDK and the `/plugin` command binding are incomplete (see [[Command-System]]).
- The process registry is in-memory; running multiple Uvicorn workers would break it.

## Next

- [[Tools-and-MCP]] for the MCP comparison
- [[Command-System]] for `/plugin` usage
- [[Development-Guide]] for packaging and publishing
