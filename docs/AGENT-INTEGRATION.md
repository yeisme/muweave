# Agent integration

> **Canonical v0.8 Specifications**: [SPEC-INDEX.md](SPEC-INDEX.md) · [SPEC-CLI.md](SPEC-CLI.md) · [SPEC-MCP-AND-SKILLS.md](SPEC-MCP-AND-SKILLS.md) · [SPEC-UX-AND-INTERACTION.md](SPEC-UX-AND-INTERACTION.md) · [AGENTS.md](../AGENTS.md)

Start the single binary with the same `--project` for CLI, MCP and Studio. The project determines the selected series, configured storage and starter tools. Record agent activity using `--actor`.

For low-token AI agent sessions (Claude Code, Codex, Cursor, AGY), use `--profile compact` (14 cohesive `op`-enum tools saving ~75% schema tokens, with full backward-compatible atomic tool dispatch) and progressive **Skills in MCP** (`skills_search` / `skills_load` / `skills_read_asset`, `muweave://skills/{scope}/{name}` Resource Templates, and dynamic `skill:<name>` MCP Prompts).

```sh
muweave --project pilot mcp serve --transport stdio --profile compact --expose-skills enabled
muweave --project pilot mcp inspect --profile compact --client codex --json
```

## CLI contracts

| Flag | Behavior |
| --- | --- |
| `--json` | Writes a `muweave.cli/v1` envelope with `mode`, `command`, `status`, `summary` and optional `data`, `recovery_hint` and `explain`. |
| `--agent` | Renders a compact command/status summary followed by command-specific fields or data lines. JSON takes precedence when both output modes are selected. |
| `--events` | Subscribes to the open app’s EventHub. NDJSON goes to stderr with JSON or agent output, preserving stdout for the command result. |
| `--dry-run` | On a pipeline run, builds the stage plan, checks lineage and estimates work. Tool calls inspect bindings and costs. Credential provisioning previews target changes. |
| `--explain` | Includes available command-specific explanation notes in the result. |
| `--auth-enabled` | On `muweave serve` (or via `MUWEAVE_AUTH_ENABLED=1`), enforces multi-workspace HMAC-SHA256 bearer authentication and tenant isolation across HTTP, SSE, credentials and CAS. |

A pipeline preview can create a persisted dry-run record. Only a real invocation produces new shot media. A successful CLI exit and an `ok` tool result have different scopes. Read the run’s status for human action or a budget halt.

```sh
muweave --project pilot --actor agent pipeline run --episode ep01 --dry-run --json
muweave --project pilot drama tree --agent
muweave --project pilot drama compile <doc_id> --dry-run --json
muweave --project pilot search "Lin Mo" --agent
muweave --project pilot ask "把 EP01 剧本拆成分镜并预估成本" --json
muweave --project pilot providers list --agent
muweave --project pilot tool discover --agent
muweave --project pilot plugin list --protocol http --agent
muweave --project pilot plugin install muweave/seedance-pro-http@1.0.0 --json
muweave --project pilot optimize analyze --json
muweave --project pilot analytics parity --agent
muweave --project pilot workspace backup --json
muweave --project pilot mcp serve --transport stdio
```

For a Streamable HTTP client use `mcp serve --transport http`. The default endpoint is http://127.0.0.1:8788/mcp. Discover capabilities using `initialize`, `tools/list`, `resources/list` and `prompts/list`. Tool results expose text content, structured data on success and `isError` on failure, with automatic redaction of secret patterns, `mwk_v1.*` bearer tokens and raw host paths.

## Cross-process CLI / MCP live presence (v0.5)

When an external agent runs `muweave mcp serve` (e.g. Claude Code, Codex, OpenClaw) or executes mutating `muweave` CLI commands against the same `--project`, MuWeave records scrubbed structured rows in SQLite/PostgreSQL table `agent_activity_events` (`source: "mcp" | "cli" | "assistant" | "director"`, `actor_name` captured from MCP `initialize` `clientInfo.name`, `tool_name`, `target_type`, `target_ids`, `blast_radius_ids`, `status`, `summary`, `process_id`; auto-pruned to the latest 250 rows).

- A running `muweave serve` daemon polls `agent_activity_events` every `800ms` for rows written by **other OS processes** (`process_id != currentPID`) and relays them onto `EventHub` SSE (`/api/v1/events/stream`) as `agent.activity` frames, lighting up the Studio's bottom **Agent Command Dock** and highlighting affected shots/stages in real time.
- Query `GET /api/v1/agents/presence` (workspace-scoped, zero secrets/host paths) to fetch `active_agents` (seen within 90s or `running`/`awaiting_approval`) and `recent_activities`.

## Advertised MCP surface (53 native tools)

| Purpose | Tools |
| --- | --- |
| ACP Crew, Skills & External MCP (v0.7) | `acp_agents_list`, `acp_session_run`, `skills_list`, `skills_get`, `mcp_servers_list` |
| Media DAM, Async Jobs & Reroll (v0.7) | `assets_list`, `jobs_list`, `shot_reroll_4x` |
| Drama authoring & storyboard | `drama_tree`, `drama_compile_shots`, `drama_import_novel`, `shot_create`, `shot_generate`, `timeline_assemble`, `global_search`, `director_ask` |
| Providers, tools & credentials | `provider_routes`, `hub_search`, `hub_call`, `tool_discover`, `tool_import`, `cred_list`, `cred_provision` |
| Signed plugin marketplace | `plugin_list`, `plugin_install`, `plugin_upgrade`, `plugin_revoke`, `plugin_rollback` |
| Style, taste & decision rubrics | `style_get`, `style_lookdev`, `style_lock`, `style_diff`, `taste_promote`, `decision_rubrics_list`, `decision_evaluate`, `decision_select_take` |
| Pipeline DAG, graph & episodes | `pipeline_plan`, `pipeline_run`, `pipeline_resume`, `pipeline_graph_get`, `pipeline_graph_save`, `upstream_blast_radius`, `episode_diag`, `episode_recompute`, `episode_assemble`, `shot_decision` |
| Analytics and retention optimizer | `analytics_overview`, `analytics_attribution`, `analytics_trends`, `olap_parity`, `optimizer_analyze`, `optimizer_decide` |
| Workspace backup | `workspace_backup` |

`pipeline_graph_get` fetches the interactive DAG topology (Kahn auto-layout or persisted `(x, y)` coordinates, live `SlotRoute` bindings, QC gates, edges, and stage statuses); `pipeline_graph_save` enforces Kahn cycle detection (`400 cyclic_pipeline_graph`), persists node positions/bindings/edges to GitFS and OLTP, and returns downstream `blast_radius_stage_ids`.

The five read-only resources are `muweave://project/status`, `muweave://series/active/style-summary`, `muweave://episode/active/health`, `muweave://analytics/retention-top` and `muweave://tools/catalog`. For a delivery ZIP, use the episode export URL or CLI. For secret entry, use the hidden CLI prompt, stdin or the write-only credential endpoint.

## Embedded SOPs

The binary embeds four Markdown SOPs. `skills list` enumerates them, `skills install` writes `<skill-name>/SKILL.md`, and `skills verify` checks installed contents against the embedded SHA-256 digest.

| SOP | Director task |
| --- | --- |
| `muweave-style-lookdev` | Extract a style, calibrate representative shots, review evidence and lock a passing version. |
| `muweave-pipeline-forge` | Bind capability slots, validate dependencies, preview work and run a blueprint. |
| `muweave-tool-onboarding` | Register and inspect a provider, supply broker references and exercise a trial call. |
| `muweave-boutique-qc` | Inspect style drift and retention signals, record taste and recompute affected shots. |

Claude Code and Codex have `--target claude` and `--target codex` presets. The shared `--target agents` preset writes to the project’s `.agents/skills` directory. For AGY, Cursor or Pi, use the host’s configured skill directory with `--dir`, or read the SOPs as Markdown and register the stdio MCP command with that host. Native skill discovery depends on the host configuration. [v0.2 wire contract](v0.2-api-contract.md) · [v0.3 wire contract](v0.3-api-contract.md) · [v0.4 wire contract](v0.4-api-contract.md) · [v0.5 wire contract](v0.5-api-contract.md) · [v0.7 wire contract](v0.7-api-contract.md)
