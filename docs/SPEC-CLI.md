# MuWeave CLI Specification (v0.8)

> **Status**: Normative (`muweave.cli/v1`)
> **Owner Packages**: `cmd/muweave/main.go`, `internal/cli/**`
> **Parent Index**: [SPEC-INDEX.md](SPEC-INDEX.md)

---

## 1. Design Philosophy & Dual-Track Output Contract

`muweave` is a single static binary (`CGO_ENABLED=0`) operated equally by **human directors in an interactive terminal** and **autonomous coding/director agents** (Claude Code, Codex, AGY, Cursor, OpenClaw, CI pipelines).

Every command MUST obey the **Dual-Track Output Contract**:

| Output Mode | Trigger | Stream Discipline | Intended Consumer |
| --- | --- | --- | --- |
| **Human (default)** | Neither `--json` nor `--agent` | Clean concise summary, aligned tables, actionable next-step hints on `stdout`; errors on `stderr` | Human director in TTY |
| **Structured JSON** | `--json` | Valid single JSON object conforming to `muweave.cli/v1` envelope on `stdout` ONLY. Takes precedence if both `--json` and `--agent` are passed | Scripts, CI, MCP wrappers, agents needing full nested objects |
| **Low-Token Agent KV** | `--agent` | Ultra-compact `key=value` lines on `stdout` (`status=... command=...`, `summary=...`, flat deterministic fields) | Token-sensitive AI agents |
| **Live Event Stream** | `--events` | NDJSON frames from `EventHub`. When combined with `--json` or `--agent`, NDJSON MUST write to `stderr` so `stdout` stays 100% parseable | Streaming orchestrators & observers |

### 1.1 `muweave.cli/v1` JSON Envelope Schema

```json
{
  "spec_version": "muweave.cli/v1",
  "mode": "json",
  "command": "muweave skills list",
  "status": "ok",
  "exit_code": 0,
  "error_code": "",
  "summary": "Found 197 skills (project=1, global=192, builtin=4).",
  "data": {},
  "recovery_hint": "",
  "explain": []
}
```

Normative rules:
- `spec_version` MUST equal `"muweave.cli/v1"`.
- `exit_code` (`int`, `omitempty` or explicit on error) MUST match the OS process exit code returned by `main()`.
- `error_code` (`string`, `omitempty`) MUST carry the canonical machine error code (e.g. `global_skill_read_only`, `skill_not_found`, `version_conflict`, `waiting_permission`, `invalid_request`) whenever `status != "ok"`.
- On error with `--json` enabled, the error envelope MUST be written to `stdout` (or consistently per existing `renderError` behavior: `stdout` for `--json` / `--agent`, `stderr` for human mode) so callers parsing `stdout` never receive empty JSON.
- Every output byte MUST pass `api.RedactText` and `publicdata.Text` scrubbing (**SEC-01**, **SEC-02**).

---

## 2. Canonical Machine Exit Codes (`internal/cli/exitcode.go`)

`cmd/muweave/main.go` MUST NOT collapse all failures to `os.Exit(1)`. It MUST inspect `cli.ExitCodeForError(err)` and return the exact canonical exit code below:

| Code | Constant | Semantics | Example Triggers |
| --- | --- | --- | --- |
| `0` | `ExitOK` | Command completed cleanly | Normal success, clean `--dry-run` preview |
| `1` | `ExitInternal` | Unexpected internal / I/O / database failure | Unclassified runtime errors |
| `2` | `ExitUsage` | Invalid arguments, flag error, schema/path-traversal validation failure (`400`) | Missing required arg, `invalid_request`, `invalid_skill_name`, `invalid_path_traversal`, `invalid_mcp_import`, cyclic DAG |
| `3` | `ExitPermission` | Auth failure, workspace isolation breach, or read-only guard (`401`/`403`) | `global_skill_read_only`, `forbidden_workspace`, missing/invalid bearer token |
| `4` | `ExitNotFound` | Requested entity does not exist (`404`) | `skill_not_found`, `agent_not_found`, `session_not_found`, `mcp_server_not_found`, `asset_not_found`, `job_not_found`, `shot_not_found` |
| `5` | `ExitConflict` | Optimistic version conflict or duplicate state (`409`) | `version_conflict`, `skill_already_exists`, `mcp_server_already_exists`, `job_not_cancellable`, `job_not_retryable`, `plugin_revoked` |
| `6` | `ExitNeedsHuman` | Paused awaiting explicit human action, login/CAPTCHA, or permission approval | `paused_human_action`, `waiting_permission`, `approval_required` |
| `7` | `ExitUpstream` | External provider, ACP child process, or external MCP gateway failure (`502`/`503`) | `mcp_connect_failed`, `mcp_invoke_failed`, `acp_runtime_error` |

Normative rules:
- `CommandError` MUST support `ExitCode int` and `ErrorCode string` fields alongside `Err` and `RecoveryHint`.
- `ExitCodeForError(err)` MUST unwrap `*CommandError` first, then fall back to typed domain sentinel errors (`skills.ErrGlobalSkillReadOnly -> 3`, `skills.ErrSkillNotFound -> 4`, `skills.ErrSkillAlreadyExists -> 5`, `skills.ErrInvalidSkillName / ErrPathTraversal -> 2`, `mcpclient.ErrServerNotFound -> 4`, `mcpclient.ErrServerAlreadyExists -> 5`, `acp.ErrAgentNotFound / ErrSessionNotFound -> 4`, etc.) and Cobra flag/arg errors (`-> 2`).
- When `muweave acp run` finishes in `status == "waiting_permission"`, or `muweave pipeline run` finishes in `status == "paused_human_action"`, the CLI SHOULD exit with code `6` (`ExitNeedsHuman`) while STILL emitting the full structured JSON/agent payload with `recovery_hint` pointing to `muweave acp approve ...` or `muweave pipeline resume ...`! (Wait: to preserve 100% compatibility with existing `pipeline run` tests if any expect `nil` error on dry-run/pause, apply `ExitNeedsHuman` explicitly to `acp run` waiting permission and via typed error only where specified — check existing `internal/cli/cli_test.go` before changing existing `pipeline run` return signature!)

---

## 3. Full v0.8 CLI Command Tree (100% Parity with v0.7–v0.8 Control Plane)

All pre-existing commands (`version`, `init`, `doctor`, `decide`, `tool`, `call`, `cred`, `style`, `taste`, `pipeline`, `episode`, `shot`, `analytics`, `drama`, `auctra`, `search`, `ask`, `providers`, `plugin`, `optimize`, `workspace`, `serve`, `desktop`) MUST remain 100% backward-compatible.

v0.8 adds/upgrades the following five first-class command groups:

### 3.1 `muweave skills` — Unified Multi-Scope Skills Center

Preserves existing `install [skill-names...]` and `verify` verbatim for backward compatibility, and upgrades `list` + adds full lifecycle commands backed by `a.Skills` (`internal/skills/manager.go`):

| Command | Flags & Args | Behavior |
| --- | --- | --- |
| `muweave skills list` | `--scope all\|project\|global_agents\|global_claude\|global_gemini\|builtin`, `--query <q>`, `--enabled-only`, `--builtin-only` | Lists skills across all scopes using **logical paths only**, counts by scope, enabled flag, read-only badge, script/reference counts. (Passing `--builtin-only` reproduces legacy 4-SOP list if needed; default lists unified multi-scope catalog and always includes the 4 builtin SOPs.) |
| `muweave skills show <id>` | `--include-content` (default `true`), `--asset <references/...\|scripts/...>` | Shows full `SkillDetail` metadata, logical path, MCP resource URI `muweave://skills/<scope>/<name>`, MCP prompt name `skill:<name>`, `SKILL.md` content, and relative `references[]` / `scripts[]`. With `--asset`, reads one relative asset safely (64 KiB cap, traversal guard -> exit `2`). |
| `muweave skills create <name>` | `--description <text>`, `--content <md>` or `--file <path>`, `--tags a,b`, `--triggers a,b` | Creates a new editable skill in `project:.muweave/skills/<name>/SKILL.md`. Invalid name -> exit `2`; duplicate -> exit `5`. |
| `muweave skills clone <id>` | `--as <new-name>` (optional, defaults to source name), `--overwrite` | Clones a read-only global/builtin skill into `project:.muweave/skills/<name>` so the director can customize it safely. |
| `muweave skills enable <id>` / `disable <id>` | — | Toggles workspace override (`skill_overrides`) without touching disk files outside the project. Works on global, builtin, and project skills. |
| `muweave skills delete <id>` | — | Deletes a `project` skill. Attempting to delete global/builtin skill MUST fail with exit `3` (`global_skill_read_only`) and recovery hint. |
| `muweave skills preview-prompt <id...>` | `--goal <text>`, `--max-chars <n>` | Compiles the exact merged prompt block injected into ACP sessions or MCP `prompts/get`, with estimated token count. |
| `muweave skills export-mcp` | `--expose-skills enabled\|all\|project\|none` | Prints the exact MCP Resource URIs (`muweave://skills/...`), Resource Templates, and MCP Prompt bindings that `muweave mcp serve` will advertise. |
| `muweave skills install` / `verify` | *(unchanged)* | Preserved 100% backward-compatible embedded SOP installer & SHA-256 verifier. |

### 3.2 `muweave mcp` — Native MCP Server, Surface Inspector & External MCP Client Hub

| Command | Flags & Args | Behavior |
| --- | --- | --- |
| `muweave mcp serve` | `--transport stdio\|http`, `--addr 127.0.0.1:8788`, **`--profile compact\|full`** (default `full`, env `MUWEAVE_MCP_PROFILE`), **`--expose-skills enabled\|all\|project\|none`** (default `enabled`, env `MUWEAVE_MCP_EXPOSE_SKILLS`) | Launches MuWeave's native MCP JSON-RPC 2.0 server with the chosen tool profile and Skills-in-MCP projection policy. |
| `muweave mcp inspect` | `--profile compact\|full`, `--expose-skills enabled\|all\|project\|none`, `--client claude\|codex\|cursor\|agy\|generic` | Prints the live MCP surface summary: active tool count, estimated schema token budget & compact savings %, resource & template URIs, exposed skill prompt count, and ready-to-paste client registration snippet (zero host secrets). |
| `muweave mcp tools` | `--profile compact\|full`, `--query <q>` | Lists advertised MCP tools (compact 14 or full 68) with descriptions and required inputs. |
| `muweave mcp resources` | `--expose-skills enabled\|all\|project\|none` | Lists static MCP resources + `resources/templates/list` URI templates. |
| `muweave mcp prompts` | `--expose-skills enabled\|all\|project\|none` | Lists dynamically projected MCP prompts (`skill:<name>` + builtin SOP aliases). |
| `muweave mcp client list` | — | Lists built-in MuWeave MCP + all workspace external MCP servers (status, transport, cached tool count, zero plaintext secrets). |
| `muweave mcp client import <file>` | `--overwrite` | Imports `claude_desktop_config.json` / `.mcp.json` (or reads from stdin with `-`), extracting plaintext secrets write-only into the `0600` Vault as `cred://mcp.<id>/<key>`. |
| `muweave mcp client connect <id>` | — | Probes an external MCP server (`initialize` + `tools/list` + `resources/list`) and updates its cached catalog. Upstream failure -> exit `7`. |
| `muweave mcp client tools <id>` | — | Lists cached/discovered tools for an external MCP server. |
| `muweave mcp client call <id> <tool>` | `--input-json <json>` (or `@file` / `-`), `--timeout <sec>` | Invokes a tool on an external MCP server with Vault credential resolution and full secret/path redaction. |
| `muweave mcp client remove <id>` | — | Removes an external MCP server config from the active workspace. |

### 3.3 `muweave acp` — Native ACP Runtimes, Director Crew & Permission Gates

| Command | Flags & Args | Behavior |
| --- | --- | --- |
| `muweave acp runtimes` | `--rescan` | Detects local ACP/CLI runtimes (`claude`, `codex`, `agy`, `gemini`, `opencode`, `pi`, `builtin-director-acp`) returning **basename-only** commands. |
| `muweave acp agents list` | — | Lists workspace Director Crew Agent Profiles with runtime, protocol, mounted skills, mounted MCP servers, and permission policy. |
| `muweave acp agents show <id>` | — | Shows full profile details for one Agent. Missing -> exit `4`. |
| `muweave acp agents create` | `--name`, `--role`, `--runtime`, `--skills a,b`, `--mcp a,b`, `--policy ask_mutating\|allow_all\|deny_mutating`, `--system-prompt` | Creates a custom Agent Profile in the active workspace. |
| `muweave acp agents delete <id>` | — | Deletes a custom Agent Profile. |
| `muweave acp run` | `--agent <id>` (required), `--prompt <text>` (required or `-` stdin), `--series <id>`, `--episode <id>`, `--stage <id>`, `--policy ask_mutating\|allow_all\|deny_mutating`, `--wait` (default `true`), `--timeout <sec>` | Creates and executes an ACP session with mounted Skills & MCP servers. If session enters `waiting_permission`, prints the pending `request_id` + impact summary + recovery command (`muweave acp approve ...`) and exits with code **`6` (`ExitNeedsHuman`)**. |
| `muweave acp sessions list` | `--agent <id>`, `--status <status>`, `--limit <n>` | Lists recent ACP sessions. |
| `muweave acp sessions show <id>` | — | Displays session status, injected skills, pending permission requests, and event trace. |
| `muweave acp approve <session_id>` | `--request <req_id>`, `--decision allow_once\|allow_session\|deny`, `--note <text>` | Resolves a pending ACP human-in-the-loop permission request and resumes/denies execution. |

### 3.4 `muweave assets` — Media DAM CLI

| Command | Flags & Args | Behavior |
| --- | --- | --- |
| `muweave assets list` | `--type all\|image\|video\|audio\|reference`, `--source all\|generated\|uploaded\|acp_agent\|mcp_tool`, `--episode <id>`, `--shot <id>`, `--starred`, `--query <q>`, `--limit <n>` | Lists workspace Media DAM assets with SHA-256 CAS URIs, tags, MIME types, and starred status. |
| `muweave assets upload <file>` | `--type image\|video\|audio\|reference`, `--title <text>`, `--tags a,b`, `--episode <id>`, `--shot <id>` | Validates magic-byte MIME allowlist & 25 MiB cap, stores bytes in CAS, and registers a `media_assets` record. |
| `muweave assets star <id>` | `--unstar` | Toggles starred state on a Media DAM asset. |
| `muweave assets apply <id>` | `--target-type shot\|anchor\|voice`, `--target-id <id>` | Applies an asset to a storyboard shot, character anchor, or voice profile. |

### 3.5 `muweave jobs` — Persistent Async Production Job Queue CLI

| Command | Flags & Args | Behavior |
| --- | --- | --- |
| `muweave jobs list` | `--status all\|active\|queued\|running\|waiting_permission\|completed\|failed\|cancelled`, `--type <job_type>`, `--episode <id>`, `--limit <n>` | Lists production jobs and workspace cost/status counts. |
| `muweave jobs show <id>` | — | Shows full job detail, progress %, cost, input/result summary, and error message. |
| `muweave jobs retry <id>` | — | Retries a failed/cancelled job. Non-retryable state -> exit `5`. |
| `muweave jobs cancel <id>` | — | Cancels a queued/running job. Non-cancellable state -> exit `5`. |
| `muweave jobs clear-completed` | — | Prunes completed/cancelled jobs from the queue history. |

---

## 4. Secret & Interactive Safety Rules

1. **Zero Secrets in CLI Arguments (`MUST NOT`)**: Secrets MUST be supplied via `--secret-stdin`, hidden TTY prompt, or encrypted Vault import (`muweave mcp client import`), NEVER via plaintext `--api-key` flags persisted in shell history.
2. **Idempotent `--dry-run` (`MUST`)**: Mutating commands supporting `--dry-run` MUST NOT alter external systems or incur provider costs while still returning full structured preview payloads.
3. **Cross-Process Presence (`SHOULD`)**: Mutating CLI commands SHOULD continue emitting scrubbed `agent_activity_events` rows when run with `--actor agent` so an active `muweave serve` Studio window lights up the bottom Agent Command Dock in real time.
