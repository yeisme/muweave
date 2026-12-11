# MuWeave backend architecture

## Process and storage boundaries

`cmd/muweave` starts a Cobra command. `app.Open` reads the project configuration, opens the OLTP store (migrating core models, the 6 v0.4 Drama Studio tables, the v0.5 `agent_activity_events` presence table, and the 8 v0.7 ACP/Skills/MCP/Media DAM/Production Jobs/Prompt Presets tables), artifact store, local rollup and analytical engine (plus optional resilient `olap.ClusterEngine`), then constructs `auth.Service`, `cred.DefaultBroker`, `hub.Registry` (registering all 18 mainstream provider manifests), `hub.SlotRouter`, `hub.LiveExecutor` (pure `net/http` external LLM & Image direct client with in-memory secret resolution), `marketplace.Manager` (wired to live-reload `hub.Registry`), `optimizer.Service`, `hub.Invoker`, `drama.Service`, `assistant.Service`, QC services, lookdev service, DAG runner, EventHub, cross-process `AgentActivityRelay`, and the v0.7 services (`acp.Manager`, `skills.Manager`, `mcpclient.Manager`, and persistent `jobs.Queue`). Short-lived commands close the app after stopping background job workers, ACP sessions, and flushing the outbox. Long-lived Studio and MCP processes poll both the outbox and `agent_activity_events` in the background.

| Boundary | Code | Responsibility |
| --- | --- | --- |
| Project definitions | `internal/storage/gitfs.Store`, `internal/domain/pipeline.go` | Atomic YAML/JSON file replacement, segment validation, style bundles, blueprints (with persisted stage `NodePosition{X, Y}` coordinates & Kahn cycle validation), tool manifests, episode files, drama mirror files and integrity checks |
| Mutable state | `internal/storage/oltp.Store` | Entity versions, run checkpoints, stage attempts, shot choices (`sort_key` gap ordering), lineage, audits, retention imports, credential metadata, outbox rows, 6 v0.4 Drama tables (`drama_documents`, `drama_document_bodies`, `voice_profiles`, `assistant_threads`, `assistant_messages`, `timeline_tracks`), and v0.5 `agent_activity_events` (auto-increment `seq`, auto-pruned rolling 250 rows) |
| Drama & Compiler | `internal/drama.Service` | Body-split Drama Tree CRUD, gap sort keys + rebalance, strict anti-cycle validation, novel-to-drama parser (`ImportNovel`), and deterministic script-to-shots compiler (`CompileSceneToShots`) |
| Live External Provider Engine | `internal/hub/live_llm.go` (`hub.LiveExecutor`) | Zero-SDK pure `net/http` execution for OpenAI / DeepSeek / Custom OpenAI (`/chat/completions` SSE + JSON), Anthropic Claude (`/messages` SSE + JSON), Google Gemini (`:generateContent` via `x-goog-api-key`), and OpenAI-compatible Image APIs (`openai`, `flux`, `ideogram`, `seedream`, `custom-openai` -> `/images/generations` `b64_json` / safe URL fetch); strict ephemeral in-memory secret decryption + zeroization + `cred.Redactor` + `publicdata.Text` scrubbing; graceful `builtin_fallback` |
| AI Director Assistant | `internal/assistant.Service` | Context-aware (`CanvasContext`: `dimension`, `stage_mode`, `selected_shot_id`, `selected_doc_id`, `selected_stage_id`, `selected_anchor_id`) streaming SSE co-pilot (`meta`, `delta`, `tool_call`, `tool_result`, `approval_required`, `done`), live external LLM token streaming via `WithLiveExecutor`, 6 cohesive `op`-enum tool families, non-bypassable server-side approval gate on mutations/billable ops, workspace isolation and secret scrubbing |
| Cross-Process Agent Presence | `internal/storage/oltp/repo_v05.go`, `internal/api/v05_presence.go` | Workspace-scoped `GET /api/v1/agents/presence` (active if seen within 90s or `running`/`awaiting_approval`) and `800ms` SQLite `AgentActivityRelay` piping external-PID CLI/MCP activity into `EventHub` SSE |
| Interactive Pipeline DAG & Orchestration | `internal/api/v05_pipeline_graph.go`, `internal/api/v07_orchestration.go` | `GET/PUT /api/v1/pipelines/{id}/graph` (Kahn auto-layout, cycle guard, v0.7 `executor_kind`/`agent_profile_id`/`mounted_skills`/`mounted_mcp_servers` bindings), `POST .../stages/{stageId}/test-run`, `POST .../stages/{stageId}/execute`, and `POST .../orchestrate` |
| Native ACP Runtime & Crew | `internal/acp`, `internal/api/v07_acp.go` | Auto-detection of local `claude`/`codex`/`agy`/`gemini`/`opencode`/`pi` + `builtin-director-acp`, standard ACP JSON-RPC 2.0 (stdio/HTTP) & CLI NDJSON bridge, 5 seeded Director Crew Agents, SSE session streaming, and bidirectional human-in-the-loop permission gates |
| Skills Center & External MCP | `internal/skills/manager.go`, `internal/mcpclient`, `internal/api/v07_{skills,mcp}.go` | Multi-scope Skill scanner (logical paths only, `403 global_skill_read_only`, clone-to-project, prompt injection preview) and External MCP client manager (`stdio`/`sse`/`streamable_http`, `.mcp.json` import with write-only Vault extraction, live `/connect` probe & `/invoke` playground) |
| Media DAM & Async Job Queue | `internal/jobs`, `internal/storage/oltp/*_v07.go`, `internal/api/v07_{assets,jobs,production}.go` | Persistent bounded-concurrency async job worker pool (`production_jobs`, `job.updated` SSE, retry/cancel/clear), unified Media DAM (`media_assets`, upload/star/tag/apply), ×4 reroll, first/last-frame + multi-ref controls, inpaint/lipsync, novel batch split, batch emotional WAV TTS + Timeline `A1` sync, prompt presets, and platform export presets |
| Media & Timeline | `cas.ArtifactStore`, `internal/assembly`, `internal/engine/cinema_svg.go` | SHA-256 CAS (`LocalCAS` / SigV4 `S3Store`), illustrated SVG cinema artwork (and live-generated raster frames with `execution_mode` provenance), multipart upload (25 MiB cap + magic-byte MIME allowlist), 4-track FFmpeg 16:9/9:16 720p/1080p MP4 rendering with platform presets, SubRip SRT and CMX 3600 EDL export |
| Analytics | `olap.AnalyticsEngine`, `olap.ClusterEngine` | Ingest facts, versioned ClickHouse DDL migrations, replica failover + outage disk buffering, cross-tier `CompareParity`, overview, cost, attribution, taste impact and season trends |
| Providers & Marketplace | `internal/hub.SlotRouter`, `internal/marketplace.Manager` | 18-provider quick-connect catalog, atomic `0600` `.muweave/slot-routes.json` across 8 canonical creative slots, Ed25519-signed marketplace plugins and live `Registry.Reload` |
| Retention Optimizer | `internal/optimizer.Service` | Multi-season cohort storage, chronological train/holdout split, ridge regression + empirical-Bayes lift estimators, 95% Student-t uncertainty bounds and explicit director approval gates |
| Auth & Tenancy | `internal/auth.Service` | Zero-config local mode or HMAC-SHA256 `mwk_v1.*` bearer tokens, workspace membership roster, HTTP/SSE/credential/CAS isolation and SHA-256 verified `muweave.backup/v1` ZIP backup/restore |
| Execution | `engine.ToolInvoker`, `engine.ToolResolver` | Resolve stages and invoke providers through the shared hub |
| Surfaces | `internal/api`, `internal/mcp`, `internal/cli`, `web` | REST/SSE (v0.1–v0.7), **53 native MCP JSON-RPC tools**, terminal output (`--json`/`--agent`), and embedded 9-page macOS Dual-Vibrancy Glass Desktop Studio |

## Transactional state

`AllModels` supplies GORM migrations for workspaces, series, style and pipeline versions, episodes, runs, stage executions, shots, lineage, audits, taste rules, registered tools, credential metadata, retention imports and events. The local analytical engine migrates its fact tables separately. SQLite uses a pure-Go driver with foreign keys, a busy timeout and WAL. PostgreSQL uses the GORM PostgreSQL driver and adds GIN indexes for style DNA, shot overrides and outbox JSON payloads.

Repository updates compare the stored row version with the caller’s expected version. A blueprint save validates dependencies and acquires the current blueprint row in a transaction. A stale edit returns HTTP 409 with `current_version`. Episode creation uses globally unique IDs for its project directory so two series can both have an `ep01`. Existing episodes retain their original project directory.

New runs persist their resolved blueprint, style inputs and selection in the run checkpoint. Completed and cached execution rows identify individual stage/shot units and carry their artifact URIs. Resume claims the paused run with its OLTP version, restores those URIs and invokes the outstanding units. Newly incurred costs are added to the existing run. Older paused runs can recover from their version references and persisted execution rows.

## Content-addressed artifacts

`LocalCAS` hashes the uploaded bytes and stores content under `sha256/<first-two-hex>/<digest>`, with a metadata sidecar. Returned `sha256://` references survive moves between project directories. The S3 store uses the same key layout below an optional prefix.

```yaml
storage:
  cas:
    backend: s3
    endpoint: https://objects.example.org
    region: us-east-1
    bucket: production-art
    key_prefix: muweave
    force_path_style: true
```

The application reads `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` from its environment and includes `AWS_SESSION_TOKEN` when using temporary credentials. `SigV4Client` signs GET, PUT, HEAD and DELETE, including the canonical encoded path, host, UTC date and payload digest. Set `force_path_style` for endpoints that route the bucket in the path. Virtual-host addressing prefixes the endpoint hostname with the bucket. Set the service’s signing region explicitly, for example `auto` for R2. An HTTP 404 maps to `cas.ErrNotFound`.

## Multi-workspace auth, tenant isolation and backups

`auth.Service` defaults to `Enabled: false` for zero-config single-user local operation (injecting `ws_local_default` / `dir_local_default` / `owner`). Passing `--auth-enabled` to `muweave serve` or setting `MUWEAVE_AUTH_ENABLED=1` activates strict multi-seat isolation:

- `auth.Service.HTTPMiddleware` wraps `/api/v1/*` (leaving static SPA routes and `GET /api/v1/healthz` public). Requests require `Authorization: Bearer mwk_v1.<payload_b64>.<sig_b64>`; `?token=...` query parameters are accepted **only** on `GET /api/v1/events/stream` for browser `EventSource` compatibility and rejected with `401` everywhere else.
- Signing keys are auto-generated with mode `0600` at `.muweave/auth.key` when not supplied externally (`MUWEAVE_AUTH_SECRET`). Workspace rosters persist atomically with mode `0600` at `.muweave/auth-workspaces.json`.
- Reads, writes, credentials, optimizer proposals, OLAP parity queries and CAS object downloads (`/api/v1/artifacts/{sha256}`) enforce workspace ownership and return `403 forbidden_workspace` across tenant boundaries.
- SSE replay and live subscriber fan-out filter every frame through `auth.FilterEventForScope(r.Context(), ev)`, suppressing events with missing or foreign `workspace_id`.
- `auth.BackupWorkspace` and `auth.RestoreWorkspace` (`POST /api/v1/workspace/backup`, `GET /api/v1/workspace/backup/download`, `muweave workspace backup|restore`) emit and verify `muweave.backup/v1` ZIP archives containing per-entry SHA-256 digests, workspace-scoped GitFS manifests and workspace-filtered 15-table OLTP snapshots while rejecting zip-slip paths, digest tampering, foreign-workspace rows, `.muweave/`, keyfiles and plaintext secrets.

## Events and public data

`EventHub` publishes to filtered subscribers and maintains bounded replay history. The outbox poller reads pending rows and dispatches them to the hub. Important mutations write their event using the same GORM transaction as the state change. The app tracks recently published event IDs and registers one event-to-fact listener. Retention imports write their analytical facts directly. Event replay and in-process deduplication have bounded history.

Studio uses SSE at `/api/v1/events/stream`. Events include `run.progress`, `assembly.completed`, `marketplace.plugin_changed`, `optimizer.decision_recorded`, `workspace.backup_created`, `drama.document_changed`, `shot.generated`, `timeline.updated`, `hub.routes_updated`, `pipeline.graph_updated`, `stage.completed` and cross-process relayed `agent.activity`. Streaming downloads use `http.ServeContent` for range handling, and `POST /api/v1/assistant/messages` (with backward-compatible alias `POST /api/v1/assistant/chat`) streams context-aware AI Director turns over `text/event-stream` (`meta`, `delta`, `tool_call`, `tool_result`, `approval_required`, `done`).

Secrets belong in the broker and are decrypted strictly in-memory for outbound provider headers only. HTTP responses, error envelopes, SSE frames, `fallback_reason` strings, `agent_activity_events` and MCP responses scrub secret patterns, `mwk_v1.*` bearer tokens, forbidden metadata keys and raw host filesystem paths before bytes leave the process. The Studio server defaults to loopback and enforces cross-origin request protection. [Tool and marketplace details](SPEC-TOOL-HUB.md) · [v0.3 wire contract](v0.3-api-contract.md) · [v0.4 wire contract](v0.4-api-contract.md) · [v0.5 wire contract](v0.5-api-contract.md)
