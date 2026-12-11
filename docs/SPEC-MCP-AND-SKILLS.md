# MuWeave Native MCP & "Skills in MCP" Specification (v0.8)

> **Status**: Normative (`MCP Protocol 2025-03-26`, JSON-RPC 2.0)
> **Owner Packages**: `internal/mcp/**`, `internal/skills/manager.go`, `internal/api/v08_mcp_surface.go`, `internal/app/**`
> **Parent Index**: [SPEC-INDEX.md](SPEC-INDEX.md)

---

## 1. Problem Statement & Core Goals

At v0.7 (`af8f4be`), MuWeave exposes **63 flat atomic MCP tools** and scans **197+ real multi-scope Skills** (`project`, `~/.agents/skills`, `~/.claude/skills`, `~/.gemini/skills`, `builtin`), yet two critical architectural gaps limit external AI Agents (Claude Code, Codex, Cursor, AGY, OpenClaw, remote HTTP MCP clients):

1. **Tool-Schema Context Bloat**: Advertising 63+ flat JSON Schemas in `tools/list` consumes ~9,000–12,000 prompt tokens on *every single turn* before the user even asks a question.
2. **Skills Siloed on Local Disk**: External or remote MCP clients cannot discover, progressively load, or execute MuWeave & user `SKILL.md` workflows (plus their bundled `references/` and `scripts/` manifests) natively through MCP primitives — `prompts/list` currently only exposes 4 static embedded templates and `resources/list` has zero Skill URIs or Resource Templates.

v0.8 resolves both gaps with two clean, backward-compatible architectures:
- **Dual-Profile Token-Budgeted MCP Surface** (`compact` 14 cohesive tools vs `full` 68 atomic tools, with transparent backward-compatible dispatch).
- **Triple-Surface "Skills in MCP"** (Progressive Discovery Tools + MCP Resource Templates `muweave://skills/...` + Dynamic MCP Prompts `skill:<name>`).

---

## 2. Dual-Profile Token-Budgeted MCP Surface

### 2.1 Profile Selection (`ServerOptions`)

`internal/mcp` MUST support `ServerOptions`:

```go
type ToolProfile string

const (
    ProfileFull    ToolProfile = "full"    // Default for 100% backward compatibility with existing tests/clients
    ProfileCompact ToolProfile = "compact" // 14 cohesive op-enum tools (~75% fewer schema tokens)
)

type ExposeSkillsMode string

const (
    ExposeSkillsEnabled ExposeSkillsMode = "enabled" // Default: project + builtin + workspace-enabled globals
    ExposeSkillsAll     ExposeSkillsMode = "all"     // All discovered skills across all scopes
    ExposeSkillsProject ExposeSkillsMode = "project" // Project + builtin only
    ExposeSkillsNone    ExposeSkillsMode = "none"    // Legacy 4 builtin prompts only
)

type ServerOptions struct {
    Profile      ToolProfile
    ExposeSkills ExposeSkillsMode
}
```

Selection precedence:
1. Per-HTTP-request override (Streamable HTTP `/mcp` only): query parameter `?profile=compact|full` or header `X-MuWeave-MCP-Profile: compact|full` (and `?expose_skills=...` / `X-MuWeave-Expose-Skills`).
2. CLI flag (`muweave mcp serve --profile compact|full --expose-skills ...`).
3. Environment variable (`MUWEAVE_MCP_PROFILE`, `MUWEAVE_MCP_EXPOSE_SKILLS`).
4. Default: `ProfileFull` (guaranteeing 100% zero regression for existing `NewServer(a)` tests) + `ExposeSkillsEnabled`.

> **Studio & Docs Recommendation**: One-click client configs generated for Claude Code, Codex, Cursor, and AGY SHOULD recommend `--profile compact` by default while offering a toggle to `--profile full`.

### 2.2 The 14 Cohesive `compact` Profile Tools (~75% Token Reduction)

When `Profile == ProfileCompact`, `tools/list` MUST advertise **exactly 14 cohesive tools**:

| # | Compact Tool Name | `op` Enum / Underlying Atomic Actions Delegated | Purpose |
| --- | --- | --- | --- |
| 1 | `muweave_discover` | *(query, domain, include_skills, include_external_mcp, limit)* | Progressive meta-tool: searches all 68 atomic actions, enabled Skills, and connected external MCP tools, returning exact parameter hints & compact mapping on demand |
| 2 | `muweave_skills` | `search` · `list` · `load` · `read_asset` · `get` | Full **Skills in MCP** discovery, progressive body loading, and safe `references/`/`scripts/` inspection |
| 3 | `muweave_acp` | `agents_list` · `session_run` · `session_get` · `approve` | Native ACP runtimes, Director Crew profiles, live sessions, and permission gates |
| 4 | `muweave_mcp_hub` | `servers_list` · `external_invoke` · `hub_search` · `hub_call` · `tool_discover` · `tool_import` · `provider_routes` | Universal 4-protocol Hub, 18 providers, 8 slot routes, and External MCP federation |
| 5 | `muweave_drama` | `tree` · `compile_shots` · `import_novel` · `lexicon` · `hover` · `backlinks` · `rename` · `diagnose` · `foreshadow` · `plot_grid` · `search` · `ask` | Drama tree, script authoring, entity dossiers, safe rename, foreshadow ledger, plot grid |
| 6 | `muweave_storyboard` | `shot_create` · `shot_generate` · `shot_reroll_4x` · `shot_decision` · `decision_rubrics` · `decision_evaluate` · `decision_select_take` | Storyboard shots, ×4 candidate reroll, QC decision rubrics & take selection |
| 7 | `muweave_style` | `get` · `lookdev` · `lock` · `diff` · `taste_promote` | Style DNA, Lookdev calibration, immutable `style@vX` lock, Taste Memory |
| 8 | `muweave_pipeline` | `plan` · `run` · `resume` · `graph_get` · `graph_save` · `blast_radius` · `episode_diag` · `episode_recompute` · `episode_assemble` · `timeline_assemble` | Interactive DAG topology, pipeline execution, Blast Radius, timeline & FFmpeg assembly |
| 9 | `muweave_assets` | `list` | Media DAM search & inventory |
| 10 | `muweave_jobs` | `list` | Persistent async production job queue inspection |
| 11 | `muweave_analytics` | `overview` · `attribution` · `trends` · `olap_parity` · `optimizer_analyze` · `optimizer_decide` | Retention analytics, OLAP parity, multi-season optimizer proposals |
| 12 | `muweave_marketplace` | `list` · `install` · `upgrade` · `revoke` · `rollback` | Ed25519 signed plugin marketplace lifecycle |
| 13 | `muweave_credentials` | `list` · `provision` | Write-only Vault metadata & tool credential provisioning |
| 14 | `muweave_workspace` | `backup` · `auctra_status` · `auctra_graph` · `auctra_decide` | Workspace SHA-256 backups & Auctra narrative bridge |

### 2.3 Backward-Compatible Atomic Dispatch (`MUST`)

- In **`full` profile**, `tools/list` exposes all **68 atomic tools**: the 63 existing v0.1–v0.7 tools + 5 new v0.8 tools (`muweave_discover`, `skills_search`, `skills_load`, `skills_read_asset`, `mcp_external_invoke`).
- In **`compact` profile**, `tools/call` MUST STILL accept and dispatch ANY of the 68 atomic tool names directly (in addition to the 14 compact tools)! This ensures an agent that discovers an atomic action via `muweave_discover` — or an existing prompt/script referencing `style_get` — works seamlessly without error.
- Every compact tool takes `op` (`string`, required) + `params` (`object`, optional; top-level extra fields SHOULD also be merged cleanly into `params` so forgiving LLM tool calls never fail unnecessarily) and delegates directly to the canonical atomic handler with zero duplicated business logic.

---

## 3. "Skills in MCP" — Triple-Surface Progressive Architecture

```mermaid
flowchart LR
  Agent["External MCP Client\n(Claude Code / Codex / Cursor / AGY)"]
  subgraph MCP["MuWeave Native MCP Server"]
    T["Surface 1: Progressive Tools\nskills_search -> skills_load -> skills_read_asset"]
    R["Surface 2: MCP Resources & Templates\nmuweave://skills/index\nmuweave://skills/{scope}/{name}\n.../references/{path} | .../scripts/{path}"]
    P["Surface 3: Dynamic MCP Prompts\nprompts/list -> skill:<name>\nprompts/get(goal, episode_id, include_references)"]
  end
  Mgr["internal/skills.Manager\n(project > global_agents > global_claude > global_gemini > builtin)"]
  Guard["Security & Privacy Filter\nLogical Paths Only | 64KiB Cap | Path Traversal Guard | Secret Redaction"]

  Agent -->|"1. Low-token discovery (~40 tok/skill)"| T
  Agent -->|"2. Lazy URI read"| R
  Agent -->|"3. Slash workflow invoke"| P
  T --> Mgr
  R --> Mgr
  P --> Mgr
  Mgr --> Guard --> Agent
```

### 3.1 Progressive Disclosure Levels (Token Discipline)

"Skills in MCP" MUST enforce strict **3-Level Progressive Disclosure** so mounting 200+ skills NEVER floods an agent's context window:

1. **Level 0 — Index / Search (~30–50 tokens per skill)**:
   - Served by `skills_search` tool and `muweave://skills/index` resource.
   - Returns metadata ONLY: `id`, `name`, `description`, `scope`, `logical_path`, `enabled`, `read_only`, `triggers`, `tags`, `resource_uri`, `prompt_name`, `script_count`, `reference_count`, `est_tokens`, `sha256`.
   - NEVER includes `SKILL.md` body bytes at Level 0.
2. **Level 1 — Full Skill Body (`SKILL.md`) on Demand**:
   - Served by `skills_load` tool, `resources/read` on `muweave://skills/{scope}/{name}`, or `prompts/get` on `skill:<name>`.
   - Returns scrubbed `SKILL.md` content, parsed triggers/tags, `suggested_mcp_tools` (heuristic/frontmatter-mapped MuWeave tools relevant to the skill), and relative asset manifest (`references[]`, `scripts[]`) with ready-to-read `muweave://skills/...` URIs.
   - Supports optional `max_chars` truncation with explicit `truncated: true` marker.
3. **Level 2 — Bundled References & Scripts Read-Only Inspection**:
   - Served by `skills_read_asset` tool and `resources/read` on `muweave://skills/{scope}/{name}/references/{path}` or `.../scripts/{path}`.
   - **Security Guard (`MUST`)**:
     - MUST reject any `..`, leading `/`, backslash `\`, null byte, or symlink escaping the skill's root directory with `invalid_path_traversal`.
     - MUST cap returned content to **64 KiB** (65,536 bytes) with `truncated: true` if larger, and reject binary files (`is_binary` detection -> return clean error, never raw binary garbage).
     - Reading a script under `scripts/` MUST strictly be **read-only source inspection** — MCP `resources/read` and `skills_read_asset` MUST NEVER execute skill scripts!
     - Output MUST pass `redactMCPText` + `publicdata.Text` scrubbing (**SEC-01**, **SEC-02**).

### 3.2 Surface 1 — Native "Skills in MCP" Tools

Add three dedicated progressive tools (included in `full` profile and wrapped by `muweave_skills` in `compact` profile; existing `skills_list` & `skills_get` remain 100% backward-compatible and enriched with `resource_uri` & `prompt_name`):

1. **`skills_search`**:
   - Inputs: `q` (`string`), `scope` (`all|project|global_agents|global_claude|global_gemini|builtin`), `tags` (`[]string`), `enabled_only` (`bool`, default `true`), `limit` (`int`, default `20`, max `100`).
   - Behavior: Ranked metadata search matching name (highest weight), triggers, tags, and description. Returns `skills[]` (Level 0 summaries with `resource_uri`, `prompt_name`, `est_tokens`), `total_matched`, `counts_by_scope`.
2. **`skills_load`**:
   - Inputs: `id` (`string`, required — accepts `<scope>:<name>` or bare `<name>` resolved by precedence `project > global_agents > global_claude > global_gemini > builtin`), `include_references` (`bool`, default `false` — when `true`, inlines up to 3 small reference files totaling <= 16 KiB), `max_chars` (`int`, optional, default `32000`).
   - Behavior: Returns Level 1 `SKILL.md` content, `resource_uri`, `prompt_name`, `logical_path`, `references[]` (each `{path, uri}`), `scripts[]` (each `{path, uri}`), `suggested_mcp_tools[]`, `est_tokens`, `truncated`.
3. **`skills_read_asset`**:
   - Inputs: `id` (`string`, required), `kind` (`"reference" | "script"`, required), `path` (`string`, required — relative path inside `references/` or `scripts/`).
   - Behavior: Calls `s.app.Skills.ReadAsset(ctx, wsID, id, kind, relPath)` with strict root-jail + symlink + 64 KiB + binary + secret-redaction checks. Returns `{id, kind, path, uri, mime_type, content, size_bytes, truncated}`.

### 3.3 Surface 2 — MCP Resources & Resource Templates

- **`initialize` capabilities**: Advertise:
  ```json
  {
    "tools": { "listChanged": false },
    "resources": { "subscribe": false, "listChanged": true },
    "prompts": { "listChanged": true }
  }
  ```
- **Static `resources/list` (7 resources)**:
  1. `muweave://project/status` *(existing)*
  2. `muweave://series/active/style-summary` *(existing)*
  3. `muweave://episode/active/health` *(existing)*
  4. `muweave://analytics/retention-top` *(existing)*
  5. `muweave://tools/catalog` *(existing)*
  6. **`muweave://skills/index`** *(new)* — Level 0 JSON index of exposed skills (`counts_by_scope`, `expose_mode`, `skills[]` with `uri`, `prompt_name`, `est_tokens`, `sha256`).
  7. **`muweave://mcp/surface`** *(new)* — Live MCP profile metadata (`active_profile`, `compact_tool_count`, `full_tool_count`, `est_tokens_compact`, `est_tokens_full`, `token_savings_percent`, `resource_template_count`, `prompt_count`, `external_servers_count`).
- **Dynamic `resources/templates/list` (3 URI Templates — RFC 6570)**:
  1. `muweave://skills/{scope}/{name}` (`name: "MuWeave Skill Document"`, `mimeType: "text/markdown"`)
  2. `muweave://skills/{scope}/{name}/references/{path}` (`name: "MuWeave Skill Reference File"`, `mimeType: "text/markdown"`)
  3. `muweave://skills/{scope}/{name}/scripts/{path}` (`name: "MuWeave Skill Script Source (Read-Only)"`, `mimeType: "text/plain"`)
- **`resources/read`**: Must parse and resolve all 7 static URIs AND all 3 `muweave://skills/...` template patterns using `s.app.Skills` (`scope` validated against the 5 canonical scopes; `path` verified through `ReadAsset` traversal jail).

### 3.4 Surface 3 — Dynamic MCP Prompts (`prompts/list` & `prompts/get`)

- **`prompts/list`**:
  - Always includes the 4 backward-compatible bare builtin SOP prompt names (`muweave-style-lookdev`, `muweave-pipeline-forge`, `muweave-tool-onboarding`, `muweave-boutique-qc`) so existing tests & clients NEVER break.
  - When `ExposeSkills != ExposeSkillsNone` and `s.app.Skills != nil`, dynamically appends every exposed skill as `skill:<name>` (or `skill:<scope>/<name>` only on name collision after precedence deduplication), prioritized `project > builtin > enabled globals`, each advertising standard arguments:
    - `goal` (optional): Director objective or task context
    - `episode_id` (optional): Target episode ID for context binding
    - `include_references` (optional, `"true"|"false"`): Inline bounded reference files
- **`prompts/get`**:
  - Resolves both bare builtin names (`muweave-style-lookdev`, etc.) and `skill:<name>` / `skill:<scope>/<name>` via `s.app.Skills.Get(...)`.
  - Returns a structured `PromptMessage` containing:
    1. Skill logical header (`Skill`, `Scope`, `Logical Path`, `SHA-256`, `Resource URI`) — ZERO raw host paths.
    2. Full scrubbed `SKILL.md` body.
    3. Optional bounded `references/` excerpts if `include_references == "true"`.
    4. Active MuWeave MCP tool hint block (e.g. `Use muweave_discover or muweave_skills to inspect bundled assets`).
    5. Optional `## Director Objective` (`goal`) and `episode_id` scope footer.

---

## 4. External MCP Federation (`mcp_external_invoke`)

- Add atomic tool `mcp_external_invoke` (also exposed via `muweave_mcp_hub` `op="external_invoke"` in `compact` profile):
  - Inputs: `server_id` (`string`, required), `tool_name` (`string`, required), `arguments` (`object`, optional), `timeout_sec` (`integer`, optional, default `30`, max `120`).
  - Delegates directly to `s.app.MCPClient.InvokeTool(ctx, wsID, serverID, toolName, args, timeout)` with Vault `cred://` resolution and mandatory `redactMCPText` + `publicdata.Text` egress scrubbing.
  - Records a scrubbed cross-process `agent_activity_events` row (`tool_name: "mcp_external:<server_id>/<tool_name>"`) so the Studio Agent Command Dock lights up live!

---

## 5. Studio Control Plane HTTP Contract (`GET /api/v1/mcp/self/surface`)

> **Go Package Architecture Constraint (`MUST`)**: Because `internal/mcp` imports `internal/api`, `internal/api` **MUST NOT** import `internal/mcp`. Instead, `internal/app.App` MUST define lightweight callback fields (`SelfMCPSurfaceFn`, `SelfMCPReadResourceFn`, `SelfMCPGetPromptFn`) wired by `mcp.AttachToApp(a)` during `muweave serve` startup, with a clean in-package fallback in `internal/api/v08_mcp_surface.go` when hooks are unset in isolated `api` unit tests.

### 5.1 `GET /api/v1/mcp/self/surface`

Query parameters: `profile=compact|full` (default `compact`), `expose_skills=enabled|all|project|none` (default `enabled`).

**Response (`200 OK`)** — Frozen JSON Contract (`snake_case`, non-null arrays):

```json
{
  "protocol_version": "2025-03-26",
  "active_profile": "compact",
  "expose_skills": "enabled",
  "profiles": {
    "compact": {
      "tool_count": 14,
      "est_schema_tokens": 2350,
      "tools": [
        {
          "name": "muweave_discover",
          "description": "Search MuWeave atomic actions, skills, and external MCP tools on demand.",
          "ops": [],
          "input_schema": {}
        }
      ]
    },
    "full": {
      "tool_count": 68,
      "est_schema_tokens": 10800,
      "tools": []
    }
  },
  "token_savings_percent": 78,
  "resources": [
    {
      "uri": "muweave://skills/index",
      "name": "Skills Catalog Index",
      "mime_type": "application/json",
      "description": "Low-token Level 0 index of enabled skills."
    }
  ],
  "resource_templates": [
    {
      "uri_template": "muweave://skills/{scope}/{name}",
      "name": "MuWeave Skill Document",
      "mime_type": "text/markdown",
      "description": "Progressive read of one skill SKILL.md document."
    }
  ],
  "skill_projections": [
    {
      "skill_id": "builtin:muweave-style-lookdev",
      "name": "muweave-style-lookdev",
      "scope": "builtin",
      "logical_path": "builtin:templates/muweave-style-lookdev",
      "enabled": true,
      "resource_uri": "muweave://skills/builtin/muweave-style-lookdev",
      "prompt_name": "skill:muweave-style-lookdev",
      "reference_count": 0,
      "script_count": 0,
      "est_tokens": 420
    }
  ],
  "client_configs": {
    "claude_code_stdio": {
      "label": "Claude Code (stdio · Compact)",
      "command": "claude mcp add muweave -- muweave mcp serve --transport stdio --profile compact",
      "json_snippet": "{ ... }"
    },
    "codex_stdio": {
      "label": "OpenAI Codex (stdio · Compact)",
      "command": "codex mcp add muweave -- muweave mcp serve --transport stdio --profile compact",
      "json_snippet": "{ ... }"
    },
    "cursor_mcp_json": {
      "label": "Cursor / Generic .mcp.json (stdio · Compact)",
      "command": "muweave mcp serve --transport stdio --profile compact",
      "json_snippet": "{ ... }"
    },
    "streamable_http": {
      "label": "Streamable HTTP (Remote / AGY · Compact)",
      "command": "muweave mcp serve --transport http --addr 127.0.0.1:8788 --profile compact",
      "json_snippet": "{ ... }"
    }
  }
}
```

### 5.2 `GET /api/v1/skills/{id}/mcp-preview`

Returns a live Skills-in-MCP preview payload for the selected skill in Studio `/agents` (Skills Tab):

```json
{
  "skill_id": "builtin:muweave-style-lookdev",
  "resource_uri": "muweave://skills/builtin/muweave-style-lookdev",
  "prompt_name": "skill:muweave-style-lookdev",
  "est_tokens": 420,
  "suggested_mcp_tools": ["style_get", "style_lookdev", "style_lock"],
  "reference_uris": [],
  "script_uris": [],
  "sample_mcp_read_request": {
    "jsonrpc": "2.0",
    "id": 1,
    "method": "resources/read",
    "params": { "uri": "muweave://skills/builtin/muweave-style-lookdev" }
  },
  "sample_mcp_prompt_request": {
    "jsonrpc": "2.0",
    "id": 2,
    "method": "prompts/get",
    "params": {
      "name": "skill:muweave-style-lookdev",
      "arguments": { "goal": "Calibrate and lock style@v1.0" }
    }
  }
}
```

### 5.3 `GET /api/v1/skills/{id}/assets`

Query parameters: `kind=reference|script` (required), `path=<relpath>` (required).
Safely reads one relative `references/` or `scripts/` file via `s.app.Skills.ReadAsset(...)`, enforcing `invalid_path_traversal` (`400`), `skill_not_found` (`404`), 64 KiB cap, and zero-secret / zero-host-path scrubbing.
