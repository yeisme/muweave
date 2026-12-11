# MuWeave v1.0 Generative Agent Studio Specification (`docs/SPEC-GENERATIVE-AGENT-STUDIO.md`)

> **Status**: Normative target for **MuWeave v1.0 — "Director's Generative Studio"**. Frozen when `docs/v10-generative-agent-studio-spec` merges to `main`.
> **Baseline**: every statement about current behavior cites commit `05072d8` (v0.9 fully merged).
> **Owner Packages**: `internal/acp/**`, `internal/api/v10_*.go`, `internal/cli/cmd_v10_*.go`, `internal/mcp/v10_*.go` + `internal/mcp/catalog/**`, `internal/storage/oltp/*_v10_*.go`, `internal/drama/storyboard_commit*.go`, `packages/agent-ui/**`, `web/src/views/agents/**`, `web/src/components/spatial/AgentCommandDock.tsx`, `web/src/adapters/agent/**`, `web/src/components/quick-actions/**`.
> **Parent Index**: [SPEC-INDEX.md](SPEC-INDEX.md) · **Foundational RFCs**: [RFC-AIGC-CREATIVE-PRODUCTION-OS.md](RFC-AIGC-CREATIVE-PRODUCTION-OS.md), [RFC-PROJECT-GRAPH.md](RFC-PROJECT-GRAPH.md), [RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md) · **Related**: [SPEC-STYLE-OS.md](SPEC-STYLE-OS.md), [SPEC-CLI.md](SPEC-CLI.md), [SPEC-MCP-AND-SKILLS.md](SPEC-MCP-AND-SKILLS.md)
> **Note**: Historical UI implementation documents were intentionally retired; visual design & plugin UI slots are open to fresh design under the Open Creative Production OS RFCs.

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119.

---

## 0. Reading Guide

| Prefix | Domain | Section |
| --- | --- | --- |
| `GEN-xx` | Generative UI v2 dual-channel protocol, closure bus, streaming guards | §3 |
| `MMD-xx` | `MermaidBlock` (full `mermaid@^11`) | §4 |
| `TUNE-xx` | `TuneFormBlock` (interactive parameter tuning) | §5 |
| `SBT-xx` | `StoryboardTableBlock` (editable storyboard table) | §6 |
| `MDR-xx` | Publication-grade `MarkdownBlock` reader | §7 |
| `BOT-xx` / `SES-xx` | Bot profiles × live Session instances, lifecycle FSM, telemetry | §8 |
| `MSC-xx` | Mission Control — 1-Up / 2-Up / 4-Up parallel split workspace | §9 |
| `ZPA-xx` / `ZP-xx` | Zero-PUA Law, Action Contract & Custom Quick Action Buttons Studio | §10 |
| `REV-xx` | Progress-aware Review workflow | §11 |
| `OMNI-xx` | Floating Omnibar & multi-agent context broadcast | §12 |
| `WIRE-xx` | HTTP / SSE wire contracts | §13 |
| `DB-xx` | OLTP schema (SQLite / PostgreSQL, CGO-free) | §14 |
| `CLI-xx` / `MCP-xx` | CLI and MCP parity | §15, §16 |
| `GSEC-xx` | v1.0 security & privacy hardening (on top of `SEC-01`..`SEC-05`) | §17 |
| `PERF-xx` | Performance & reliability budgets | §18 |

### 0.1 Compatibility Promise (applies to every section)

1. v1.0 is **strictly additive** on the wire. Every v0.1–v0.9 HTTP route, CLI command/flag, MCP tool name and SSE event type keeps working unchanged (**SEC-05**).
2. The legacy ACP session `status` field keeps exactly its six values (`idle`, `running`, `waiting_permission`, `completed`, `failed`, `cancelled`). The nine-state machine lives in the **new** `lifecycle` field (§8.3).
3. The `compact` MCP profile stays at **15** tools; new capabilities arrive as new `op` values (§16).
4. Existing test anchors MUST survive: `agent-hub-page`, `acp-live-console`, `acp-inline-console-surface`, `acp-permission-card`, `acp-agent-card-<id>`, `agent-command-dock`, `mcp-tool-playground`, `mcp-builtin-card`.
5. `@muweave/agent-ui` keeps its zero-domain-coupling boundary (`SPEC-AGENT-UI-KIT.md §1`). Film-specific vocabulary (shot codes, ASL targets, `/storyboard` write-back) lives in `web/src/adapters/agent/**`, never in `packages/agent-ui/**`.

---

## 1. Why v1.0 — Diagnosis & Product Thesis

Director feedback on v0.9: *"这个产品设计不行，太土了，虽然什么都有，但是使用起来根本不想创作工作。"* The audit below converts that sentence into engineering facts.

### 1.1 v0.9 Evidence Audit (baseline `05072d8`)

| # | What the director feels | Evidence in code | Consequence |
| --- | --- | --- | --- |
| D1 | The Agent Hub is a settings console, not a workspace | `web/src/views/agents/AgentHubPageView.tsx` (3,061 lines) stacks a runtime strip → crew card grid → **one** `AgentInlineConsole`; other sessions hide behind a `<select>` | One conversation at a time; parallel work is impossible; outputs vanish |
| D2 | A Bot and a run are the same thing | `acp.CreateSessionRequest` binds `agent_id`; the model exists only on `AgentProfile.Model` (`internal/acp/types.go`) | Cannot A/B two models on one brief, cannot fork, profile edits leak into later runs |
| D3 | There is no "done → judge" moment | `SessionStatus` has no progress, no review states; `Session` carries only `cost_usd`, `duration_ms`, `event_count` | Quality control happens in the director's head; no structured accept / reject |
| D4 | Buttons feel like a demo | `AgentCommandDock.tsx` hard-codes `重拍` → "…强化 3200K 边缘光", `查漂移`, `查波及`, `拆镜` | One person's taste is baked in; users cannot edit, reorder or remove buttons |
| D5 | Agent output is a wall of text | `MarkdownBlock` = headings / lists / tables / quotes / code only; Mermaid via a 3-diagram mini engine (`renderOfflineMermaidSvg`); storyboards arrive as inert GFM tables | The director re-types tables into `/storyboard`; most Mermaid types fall back to source |
| D6 | The Dock talks to one target with one chip | `contextChip` is a single label derived from `selection.kind ∈ {shot, stage, anchor, doc}` | Cannot hand three shots + a style + an asset to two Bots at once |
| D7 | Telemetry blind spots | No tokens, no time-to-first-token, no step, no progress on `acp.Session` | Bots cannot be compared on cost or speed; any progress bar would be fiction |
| D8 | Visual drift ("ERP / 土") | 94% of explicit font sizes ≤ 12px; terracotta `--accent` vs Amber `--aui-accent`; light `ink-muted` at 3.62:1 — historical UI audit (retired; see [RFC-RESEARCH-BRIEF.md](RFC-RESEARCH-BRIEF.md)) | Dense, tiring, sub-AA reading surfaces |

### 1.2 Product Thesis — "Output Is an Instrument"

Agent output stops being prose to scroll past. Every output MUST resolve into one of four instrument classes, and each class owns a closure path back to the canvas:

| Class | Renderer | Director verb | Closure (write-back) |
| --- | --- | --- | --- |
| **Read** | `MarkdownBlock` (publication-grade) | read · annotate · quote | quote → composer · insert → `/script` · tick tasks → session notes |
| **See** | `MermaidBlock` | inspect structure · fix structure | export SVG/PNG · insert → `/script` · click-to-fix |
| **Tune** | `TuneFormBlock` | adjust parameters | Apply to Canvas · Rerun Agent · Save Preset |
| **Commit** | `StoryboardTableBlock` | edit · lock the cut | write back → `/storyboard` · dispatch to visual Bots · export |

### 1.3 Six Principles (normative tie-breakers)

When two requirements conflict, the lower-numbered principle wins.

1. **P1 Director sovereignty** — AI never approves its own work by default; mutations stay human-in-the-loop (`REV-12`, `GSEC-05`).
2. **P2 Truthful telemetry** — progress, cost and tokens are measured or shown as unknown; never fabricated (`SES-09`, `ZP-03`).
3. **P3 Zero-PUA** — no nagging, no fake urgency, no magic buttons; every button states verb + object + scope (§10).
4. **P4 Closure over chatter** — an interactive block without a declared closure is a defect (`GEN-08`).
5. **P5 Parallel by default, focused by choice** — run N Bots; the UI never forces N panes on the director (§9).
6. **P6 One protocol, every surface** — Dock, Sidebar, Floating, Inline, Mission panes, CLI and MCP share one wire (`GEN-01`).

### 1.4 Scope & Non-Goals

- **In scope**: generative renderers v2, Bots × Sessions, Mission Control, Zero-PUA + Quick Actions Studio, Review workflow, Omnibar broadcast, wire / DB / CLI / MCP parity, design system v2 (via the design bible).
- **Out of scope for v1.0**: multi-user real-time co-editing of one block; server-side Mermaid rendering; autonomous agent-to-agent negotiation without the director; marketplace distribution of quick-action packs (file export/import only); **enforcing** a page-level CSP (v1.0 ships it as Report-Only, `MMD-14`).

---

## 2. System Architecture

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#0B0D11","primaryColor":"#1A1D24","primaryTextColor":"#F0F2F5","primaryBorderColor":"#4A505C","lineColor":"#8A919E","secondaryColor":"#1F2A24","tertiaryColor":"#2A2018","clusterBkg":"#14171C","clusterBorder":"#2E333D","edgeLabelBackground":"#121419","fontFamily":"Inter, PingFang SC, sans-serif"}}}%%
flowchart LR
  subgraph Surfaces["Studio surfaces · web + @muweave/agent-ui"]
    Omni["Omnibar<br/>AgentFloatingDock multi-target"]
    MC["Mission Control<br/>/agents · SessionPane × 1·2·4"]
    Other["Sidebar · Floating · Inline"]
  end
  subgraph Runtime["AgentRuntimeProvider · shared state"]
    Store["targets · context chips · drafts · turns"]
    Reducer["streamReducer + FenceUpgraderRegistry"]
    Dispatch["BlockDispatcher"]
    R2["v2 renderers<br/>Markdown · Mermaid · TuneForm · StoryboardTable · ReviewReport"]
  end
  subgraph Closure["Closure Bus · web/src/adapters/agent"]
    Harvest["Context Harvesters × 10 pages"]
    Write["shots PATCH · storyboard commit · styles · presets · script insert"]
  end
  subgraph Server["muweave serve · CGO_ENABLED=0"]
    ACP["internal/acp<br/>lifecycle FSM · broadcast · review · quick-action expander · multiplex SSE"]
    API["internal/api v10 handlers"]
    DB[("OLTP · SQLite / PostgreSQL")]
    Hub["EventHub /api/v1/events/stream"]
    CLI["internal/cli v10"]
    MCP["internal/mcp v10"]
  end
  Omni --> Store
  MC --> Store
  Other --> Store
  Store --> Reducer --> Dispatch --> R2
  R2 -->|"onWidgetAction"| Write
  Harvest --> Omni
  Omni -->|"POST /acp/sessions/broadcast"| API
  MC -->|"GET /acp/streams (multiplex SSE)"| API
  Write --> API
  API --> ACP --> DB
  ACP --> Hub
  CLI --> ACP
  MCP --> ACP
```

### 2.1 Ownership Map

| Layer | Package / path | v1.0 responsibility |
| --- | --- | --- |
| Session engine | `internal/acp` | Lifecycle FSM (`lifecycle.go`), broadcast fan-out (`broadcast.go`), review orchestration (`review.go`), quick-action template expansion (`template.go`, `quickactions.go`), multiplexed subscriptions (`multiplex.go`) |
| Storyboard closure | `internal/drama/storyboard_commit.go` | Atomic dry-run / apply / revert of storyboard rows through the existing shot domain logic (zero duplicated business rules) |
| Persistence | `internal/storage/oltp/models_v10_studio.go`, `repo_v10_studio.go` | Additive `acp_sessions` columns + 8 new tables (§14) |
| HTTP / SSE | `internal/api/v10_studio.go`, `v10_storyboard_commit.go` | §13 contracts; `internal/api` MUST NOT import `internal/mcp` (AGENTS.md invariant 2) |
| CLI | `internal/cli/cmd_v10_acp.go`, `cmd_v10_storyboard.go` | §15 parity |
| MCP | `internal/mcp/v10_studio.go`, `internal/mcp/catalog/**` | §16 parity |
| Agent UI kit | `packages/agent-ui/src/**` | Generic renderers, fence registry, `SessionPane`, `AgentSplitMatrix`, `ReviewBar`, multi-target `AgentFloatingDock` (`SPEC-AGENT-UI-KIT.md` `AUI-09`–`AUI-12`) |
| Studio adapters | `web/src/adapters/agent/**` | Film vocabulary, context harvesters, closure executors, ACP multiplex transport |
| Studio views | `web/src/views/agents/**`, `web/src/components/spatial/AgentCommandDock.tsx`, `web/src/components/quick-actions/**` | Mission Control, Bot library, Omnibar, Quick Actions Studio |

---

## 3. Generative UI v2 — Dual-Channel Protocol (`GEN`)

### 3.1 One Envelope, Two Channels

- **GEN-01 (`MUST`)**: Structured blocks and fenced Markdown blocks normalize into the same `UIBlockSpec` v2 before rendering, on every surface. The structured channel arrives as:
  1. ACP `SessionEvent{type: "ui_block", ui_block: {...}}` (`internal/acp/types.go`, existing).
  2. Assistant SSE chunk `ui_block` (`assistant.ChunkUIBlock`, existing).
  3. `AgentEvent{type: 'ui_block'}` inside `@muweave/agent-ui` (existing).
- **GEN-02 (`MUST`)**: v1.0 adds four built-in kinds to the nine v0.1 kinds: `mermaid`, `tune_form`, `storyboard_table`, `review_report`. Unknown kinds keep falling back to `spec_card` (`AUI-06`).
- **GEN-03 (`MUST`)**: `ui_block.id` is stable. Re-emitting a block with the same `id` upserts it and increments `rev`. Renderers keep up to 10 prior revisions in memory for the diff view.
- **GEN-04 (`MUST`)**: The server passes every `ui_block` through `acp.SanitizeMap` (already applied by `cloneEvent`) and rejects blocks larger than **256 KiB** serialized with an `error` event (`code: "ui_block_too_large"`); the client renders the recovery state from §3.6.

Structured channel example (ACP stream frame):

```json
{
  "id": "acpev_9c1d",
  "session_id": "acps_7f3a9c",
  "seq": 42,
  "type": "ui_block",
  "ui_block": {
    "id": "blk_scene2_board",
    "kind": "storyboard_table",
    "schema_version": "muweave.gui/v2",
    "title": "第二场 · 雨巷追逐",
    "rev": 1,
    "stream": { "state": "closed" },
    "read_only": false,
    "provenance": { "session_id": "acps_7f3a9c", "agent_id": "agent_storyboard_director", "turn_id": "turn_7", "model": "claude-sonnet-5-5" },
    "closures": ["storyboard_commit", "dispatch_bots", "export"],
    "data": { "spec_version": "muweave.storyboard/v1", "fps": 24, "rows": [] }
  },
  "timestamp": "2026-12-10T08:00:00Z"
}
```

### 3.2 Channel B — Markdown Fenced-Block Auto-Upgrade

| Fence | Upgrades to | Body format | Example opening line |
| --- | --- | --- | --- |
| ```` ```mermaid ```` | `mermaid` → `MermaidBlock` (replaces the v0.1 L3 route) | Mermaid source | ```` ```mermaid title="EP03 节拍流" id=beats ```` |
| ```` ```tune-form ```` | `tune_form` → `TuneFormBlock` | JSON `muweave.tune-form/v1` | ```` ```tune-form target=shot:S07 title="S07 运镜调谐" ```` |
| ```` ```storyboard ```` | `storyboard_table` → `StoryboardTableBlock` | GFM pipe table **or** JSON `muweave.storyboard/v1` | ```` ```storyboard episode=ep03 asl=2.8 fps=24 ```` |
| ```` ```review-report ```` | `review_report` → `ReviewReportBlock` | JSON `muweave.review/v1` | ```` ```review-report ```` |
| ```` ```a2ui ````, ```` ```diff ````, ```` ```html ````, ```` ```svg ```` | unchanged (`SPEC-AGENT-UI-KIT.md §3.2`) | — | — |

- **GEN-05 (`MUST`)**: Fence info strings follow this grammar (ABNF):

  ```text
  open-fence  = 3*"`" lang *( 1*SP attr ) LF
  lang        = "mermaid" / "tune-form" / "storyboard" / "review-report" / legacy-lang
  attr        = key "=" ( DQUOTE *qchar DQUOTE / 1*bare-char ) / 1*bare-char
  key         = "id" / "title" / "target" / "episode" / "asl" / "fps" / "mode" / "actions" / "viewport"
  qchar       = %x20-21 / %x23-7E / UTF8-non-ascii   ; anything but DQUOTE
  bare-char   = %x21 / %x23-7E / UTF8-non-ascii      ; no space, no quote
  ```

  A trailing bare token keeps its v0.1 meaning (title for `html`/`svg`/`mermaid`, filename for `diff`). Unknown keys MUST be ignored, never errors.
- **GEN-06 (`MUST`)**: Fence upgrades go through a registry: `registerFenceUpgrader(lang, upgrader)`. Built-in upgraders MUST NOT be replaceable at runtime, except the `mermaid` route switch `mermaidRenderer: 'v2' | 'legacy-artifact'` (default `'v2'`) kept for one release as a rollback lever.
- **GEN-07 (`MUST`)**: Backward compatibility — `artifact_upsert{artifact.kind: 'mermaid'}` and ACP `artifact` events with `mime_type: "text/vnd.mermaid"` route to `MermaidBlock`. `ArtifactPreviewHost` keeps `renderOfflineMermaidSvg` only as the fallback engine (`MMD-01`).
- **GEN-14 (`MUST`)**: Fence matching follows CommonMark: a closing fence MUST be at least as long as its opening fence, so an LLM that nests ```` ```` ```` around ```` ``` ```` never truncates a block early.

### 3.3 Envelope v2 — Wire ↔ TypeScript Mapping

The wire is `snake_case` (`WIRE-01`); `packages/agent-ui` types stay `camelCase`. `web/src/adapters/agent/acpTransport.ts` (and the director transport) MUST normalize every field below; unknown fields pass through `data` untouched.

| Wire (`ui_block.*`) | TS (`UIBlockSpec`) | Type | Rule |
| --- | --- | --- | --- |
| `id` | `id` | string | Stable identity (`GEN-03`) |
| `kind` | `kind` | `UIBlockKind` | 13 built-ins + registry kinds |
| `schema_version` | `schemaVersion` | `'muweave.gui/v2'` | Absent ⇒ treat as v1 block |
| `title`, `subtitle` | `title`, `subtitle` | string | Plain text only |
| `rev` | `rev` | integer ≥ 1 | Increments on re-emission |
| `stream.state` | `stream.state` | `'open' \| 'closed' \| 'aborted'` | Drives `GEN-09`–`GEN-12` |
| `read_only` | `readOnly` | boolean | Forces view-only rendering |
| `provenance` | `provenance` | `{sessionId, agentId, turnId, model}` | Needed for Rerun and Review routing |
| `closures` | `closures` | `ClosureKind[]` | Declares write-back paths (`GEN-08`) |
| `data` | `data` | object | Kind-specific payload (§4–§7, §11) |
| `actions` | `actions` | `UIBlockAction[]` | v0.1 action pills, unchanged |

### 3.4 Streaming Unclosed-Block Guards

| Kind | While `stream.state = 'open'` | On `aborted` | Hard caps |
| --- | --- | --- | --- |
| `mermaid` | Typed skeleton (“图表生成中 · N 行”) + last 6 source lines; **no** `mermaid.render` (`GEN-10`) | Show source + `以当前内容继续` / `重新生成此块` | 64 KiB · 2,000 lines · 1,500 edges |
| `tune_form` | Control-track skeletons; fields MAY appear as soon as each array element is a complete JSON object | Render parsed fields read-only + regenerate CTA | 40 fields · 12 presets |
| `storyboard_table` | Rows render as each line completes (`GEN-11`); trailing partial row is a ghost row; totals update live; pacing alerts marked “暂定” | Keep committed rows, mark block “未完成” | 500 rows |
| `review_report` | Verdict skeleton | Narrative-only report | 200 findings |
| `markdown` | Live text with caret; TOC builds incrementally | Static text + “生成被中断” stamp | 200 headings in TOC |

- **GEN-09 (`MUST`)**: While a block is `open`, every editing and closure control is locked and labelled `生成中，完成后可编辑`. User edits and incoming chunks never race.
- **GEN-10 (`MUST`)**: Mermaid rendering starts only when the fence closes or the run finishes. A renderer MAY show a preview after `mermaid.parse` succeeds **and** no delta arrived for 600 ms; parse errors during streaming MUST stay silent.
- **GEN-11 (`MUST`)**: Storyboard tables commit rows line-by-line; the header row binds column mapping once and never re-maps mid-stream.
- **GEN-12 (`MUST`)**: `run_error`, cancel, or `interrupt` closes every open fence as `aborted`. Recovery actions: `以当前内容继续` (sends a follow-up prompt quoting the partial block, same `id`) and `重新生成此块`.
- **GEN-13 (`MUST`)**: Exceeding a cap degrades to a source view with `内容过大，已截断显示` — never a frozen tab.

### 3.5 Closure Bus (Write-Back Contract)

- **GEN-08 (`MUST`)**: Every interactive v2 block declares at least one closure in `closures`. Read-only blocks declare `export` (or set `read_only: true`).

| `ClosureKind` | Widget `actionId`s | Executor (web adapter) | Server contract |
| --- | --- | --- | --- |
| `canvas_patch` | `tune_form.apply` | `executeCanvasPatch` | `PATCH /api/v1/shots/{id}`, `PATCH /api/v1/shots/{id}/controls`, `PUT /api/v1/styles/packs/{handle}/mappings` |
| `agent_rerun` | `tune_form.rerun`, `mermaid.ask_fix`, `block.regenerate` | `executeRerun` | `POST /api/v1/acp/sessions/{id}/prompt` (or assistant messages for Copilot) |
| `preset_save` | `tune_form.save_preset` | `executePresetSave` | `POST /api/v1/presets/tune` |
| `storyboard_commit` | `storyboard.commit_preview`, `storyboard.commit_apply`, `storyboard.commit_revert` | `executeStoryboardCommit` | `POST /api/v1/episodes/{id}/storyboard/commit` (+ `/revert`) |
| `dispatch_bots` | `storyboard.dispatch` | `executeDispatch` | `POST /api/v1/acp/sessions/broadcast` (`mode: "partition"`) |
| `insert_script` | `mermaid.insert_script`, `markdown.insert_script`, `diff.adopt` | `executeScriptInsert` | `GET` then `PUT /api/v1/drama/documents/{id}` (existing; carries the document version for optimistic concurrency) |
| `quote_to_composer` | `markdown.quote`, `review.findings_to_composer` | client-only | — |
| `export` | `mermaid.export_svg`, `mermaid.export_png`, `storyboard.export_csv`, `storyboard.export_md`, `storyboard.export_json` | client-only | — |

- Every action dispatches `{ blockId, blockKind, actionId, payload }` through `onWidgetAction` (unchanged `AUI-06` signature).
- **GEN-15 (`MUST`)** Confirmation matrix for **human-initiated** closures:

| Closure shape | Confirmation | Undo |
| --- | --- | --- |
| Non-billable, one entity (e.g. apply 3 tuned fields to S07) | Optimistic apply, no dialog | 8-second `撤销` stamp issuing the inverse patch |
| Non-billable, many entities (storyboard commit) | Inline **Commit Preview** (dry-run diff) + explicit `确认写回` | Server-side revert (`/revert`) |
| Billable (dispatch to Bots, generation) | Inline cost preview + explicit confirm when over threshold (`OMNI-07`) | Cancel spawned sessions |

  Confirmation MUST be inline inside the block (no modal-for-modal's-sake). AI-initiated mutations keep the ACP permission gate (`SEC-04`).
- **GEN-16 (`MUST`)**: A successful closure stamps the block (`已写回 · 12:03 · 撤销`) and records an annotation (`kind: "closure_result"`, §14) so every pane showing the same session sees the stamp.

### 3.6 Error Recovery Matrix

| Failure | Detection | UI | Recovery CTAs |
| --- | --- | --- | --- |
| Malformed JSON (`tune-form`, `review-report`) | `JSON.parse` on close | Source view with the failing line highlighted | `请 Agent 修复` (follow-up prompt quoting the error, same `id`) · `复制源码` |
| Mermaid syntax error | `mermaid.parse` | `MMD-09` click-to-fix panel | `自动修复` · `请 Agent 修复` · `编辑源码` |
| Unknown storyboard columns | Header alias miss | Column shown with `仅参考` badge | None needed (not committed) |
| Bound target missing (shot deleted) | 404 on baseline fetch | Block switches to read-only | `重新绑定目标` (target picker) |
| `409 version_conflict` on apply | HTTP | Inline 3-way merge strip | `保留我的` · `采用最新` · `逐项选择` |
| Stream dropped | SSE `error` / heartbeat timeout | Block keeps state; `重连中` pill | Auto-resume with `since_seq` / multiplex cursor |
| Oversize block | `GEN-04` / `GEN-13` | Truncated source view | `复制源码` · `导出` |
| Sanitizer removed content | Sanitizer report | Quiet note `已移除不安全内容` | — |

---

## 4. `MermaidBlock` (`MMD`)

### 4.1 Engine, Loading & Configuration

- **MMD-01 (`MUST`)**: The engine is **`mermaid@^11`**, loaded lazily through an injected loader. `@muweave/agent-ui` declares `mermaid` as an **optional** `peerDependency` (`peerDependenciesMeta.mermaid.optional = true`) and never imports it statically. `web/` adds `mermaid@^11` as a direct dependency, emitted by Vite into its own chunk (`build.rollupOptions.output.manualChunks`) and served from the embedded `web/dist` — **zero CDN**. When no loader is provided or loading fails, `MermaidBlock` falls back to `renderOfflineMermaidSvg` and shows `精简渲染模式`.
- **MMD-02 (`MUST`)**: Loader contract:

  ```ts
  export interface MermaidLike {
    initialize(config: Record<string, unknown>): void;
    parse(text: string, options?: { suppressErrors?: boolean }): Promise<unknown>;
    render(id: string, text: string): Promise<{ svg: string }>;
  }
  export type MermaidEngineLoader = () => Promise<{ default: MermaidLike }>;

  // web/src/main.tsx (MuWeave host)
  <AgentRuntimeProvider mermaidLoader={() => import('mermaid')} /* … */ />
  ```

- **MMD-03 (`MUST`)**: Load trigger — the first `MermaidBlock` entering the viewport (`IntersectionObserver`, `rootMargin: 200px`) or an explicit expand. Hosts SHOULD warm the chunk during idle time (`requestIdleCallback`) after the first closed ```` ```mermaid ```` fence of a session.
- **MMD-04 (`MUST`)**: Frozen `initialize` configuration (theme variables per `MMD-07`):

  ```ts
  mermaid.initialize({
    startOnLoad: false,
    securityLevel: 'strict',          // encodes HTML in labels, disables click callbacks
    theme: 'base',
    themeVariables: loomThemeVariables(mode),
    htmlLabels: false,                // SVG <text> only, zero <foreignObject>
    flowchart: { htmlLabels: false, curve: 'basis' },
    fontFamily: resolvedTokenFont,    // local fonts only
    deterministicIds: true,
    deterministicIDSeed: blockId,     // no DOM id collisions across panes
    maxTextSize: 65536,
    maxEdges: 1500,
    suppressErrorRendering: true,     // never inject mermaid's own error SVG
    logLevel: 'fatal',
    secure: ['secure', 'securityLevel', 'startOnLoad', 'maxTextSize', 'maxEdges',
             'suppressErrorRendering', 'theme', 'themeVariables', 'themeCSS',
             'fontFamily', 'htmlLabels', 'darkMode'],
  });
  ```

- **MMD-05 (`MUST`)**: Directive hygiene — `%%{init: …}%%` and YAML front-matter `config:` MAY only touch layout keys (`flowchart.curve`, `flowchart.nodeSpacing`, `flowchart.rankSpacing`, `sequence.mirrorActors`, `sequence.showSequenceNumbers`, `gantt.barHeight`, `gantt.topPadding`). All other keys are stripped before render; theme, font and security keys are additionally protected by the `secure` list.

### 4.2 Render Pipeline

- **MMD-06 (`MUST`)**: Each render runs these steps in order:
  1. `await document.fonts.ready` (text measurement correctness).
  2. `mermaid.parse(source)` — failure ⇒ `MMD-09`.
  3. `mermaid.render(deterministicId, source)` with the cached config for the active mode.
  4. `sanitizeSvgMarkup(svg)` — MuWeave allowlist sanitizer (table below), applied **in addition to** Mermaid's DOMPurify.
  5. `recolorBannedChroma(svgDoc)` — `MMD-08`.
  6. Mount via `DOMParser` + `document.importNode` into a host-owned container. `dangerouslySetInnerHTML` is **forbidden**.
  7. Measure, fit to width, restore the previous zoom/pan for this block id.
- Results are cached by `(sha256(source), mode)`; theme switches re-render from cache misses only (debounced 150 ms).

| Sanitizer rule | Allowed | Stripped / rewritten |
| --- | --- | --- |
| Elements | `svg g path rect circle ellipse line polyline polygon text tspan defs marker style title desc linearGradient radialGradient stop clipPath mask pattern symbol use` | `script foreignObject iframe a` (children unwrapped) `animate animateTransform animateMotion set image` (except `MMD-13` data images) |
| Attributes | geometry & presentation attributes, `id class transform viewBox role aria-* data-mw-*`, `marker-*` | every `on*`; `href`/`xlink:href` not starting with `#` |
| Inline `style` / `<style>` | rules scoped under the diagram root id; `url(#…)` | `@import`, `url(` to anything but `#…`, `expression(`, `behavior:` |

### 4.3 Loom Theme & the Banned Chroma Band

- **MMD-07 (`MUST`)**: `loomThemeVariables(mode)` resolves tokens to **hex** at render time (Mermaid derives colors with `khroma`; CSS variables are not accepted) and sets **every** palette-bearing variable explicitly — `cScale0`–`cScale11`, `pie1`–`pie12`, `git0`–`git7`, `fillType0`–`fillType7` included — so Mermaid never derives hues by rotation (the `base` theme's default derivation lands in the purple band).

| Variable | Obsidian Darkroom | Frosted Alabaster |
| --- | --- | --- |
| `background` | `#121419` | `#F5F6F8` |
| `primaryColor` / `mainBkg` | `#1A1D24` | `#FFFFFF` |
| `primaryTextColor` / `textColor` | `#F0F2F5` / `#E6E8EC` | `#14161A` / `#2A2E35` |
| `primaryBorderColor` / `nodeBorder` | `#4A505C` | `#C9CDD5` |
| `lineColor` | `#8A919E` | `#5B6270` |
| `secondaryColor` | `#1F2A24` | `#ECF5F0` |
| `tertiaryColor` | `#2A2018` | `#FBF3E4` |
| `clusterBkg` / `clusterBorder` | `#14171C` / `#2E333D` | `#F0F1F4` / `#D5D9E0` |
| `edgeLabelBackground` | `#121419` | `#F5F6F8` |
| `noteBkgColor` / `noteTextColor` / `noteBorderColor` | `#2A2418` / `#F3E3C3` / `#D99B26` | `#FBF3E4` / `#5A3A0A` / `#B45309` |
| `actorBkg` / `actorBorder` / `actorTextColor` | `#1A1D24` / `#D99B26` / `#F0F2F5` | `#FFFFFF` / `#B45309` / `#14161A` |
| `signalColor` / `signalTextColor` | `#C9CED6` / `#E6E8EC` | `#3F4550` / `#2A2E35` |
| `activationBkgColor` / `activationBorderColor` | `#2A2418` / `#D99B26` | `#FBF3E4` / `#B45309` |
| `errorBkgColor` / `errorTextColor` | `#3A1820` / `#F2667A` | `#FDECEF` / `#BE123C` |
| Categorical `cScale0..11` = `pie1..12` = `git0..7` (first 8) = `fillType0..7` (first 8) | Cinema-12 dark (below) | Cinema-12 light (below) |

**Cinema-12 categorical palette** (shared with charts; verified outside the banned band):

| # | Name | Dark | Light |
| --- | --- | --- | --- |
| 0 | Amber | `#D99B26` | `#B45309` |
| 1 | Emerald | `#10B981` | `#047857` |
| 2 | Rose | `#F43F5E` | `#BE123C` |
| 3 | Sand | `#C8B08A` | `#8A6F45` |
| 4 | Copper | `#C2763D` | `#9A4F1C` |
| 5 | Sage | `#7FA38E` | `#4D7360` |
| 6 | Slate | `#8A94A6` | `#556070` |
| 7 | Gold | `#E8C26A` | `#A16207` |
| 8 | Jade | `#2F8F6B` | `#1F6F52` |
| 9 | Clay | `#C0705E` | `#9C4A38` |
| 10 | Graphite | `#5B6270` | `#3F4550` |
| 11 | Bone | `#E6DFD3` | `#7A7266` |

- **MMD-08 (`MUST`)**: **Banned Chroma Band (BCB)** — a color is banned when its HSL hue `H ∈ [228°, 335°]` **and** saturation `S ≥ 0.18` **and** lightness `0.06 ≤ L ≤ 0.97`. This catches indigo, violet, purple, fuchsia, magenta/pink and Mermaid's default lavender (`#ECECFF`, `#9370DB`) while passing Rose (`#F43F5E`, H ≈ 350°), slate neutrals and every Cinema-12 color. Enforcement is threefold:
  1. **Runtime guard**: `recolorBannedChroma` rewrites any BCB `fill`, `stroke`, `stop-color`, `color` or `<style>` value to the nearest Cinema-12 entry by lightness and records a `palette_violation` debug counter.
  2. **Unit test**: every golden diagram (Appendix A) MUST pass `assertNoBannedChroma(svg)` in both modes.
  3. **Static gate**: `check:ux` replaces its three hard-coded hexes with the BCB predicate for every hex / `rgb()` / `hsl()` literal in `web/src/**` and `packages/agent-ui/src/**` (`UX-11`).

### 4.4 Interaction

- **MMD-09 (`MUST`) Click-to-fix syntax**: On parse failure the block shows the error message, line/column (from `error.hash.loc` / `error.hash.line` when present), a 5-line source excerpt with the failing line in `--state-fail`, and three actions:
  1. `自动修复` — deterministic fixers, previewed as a diff before applying:

     | ID | Typical LLM mistake | Fix |
     | --- | --- | --- |
     | F1 | Full-width arrows `—>`, `–>`, `→` | `-->` |
     | F2 | Unquoted labels containing `( ) : ; ,` or full-width punctuation | wrap in `"…"` |
     | F3 | `graph` / `flowchart` without direction | add `TD` |
     | F4 | Reserved word `end` as a node id | rename to `end_` |
     | F5 | Smart quotes `“ ” ‘ ’` | ASCII quotes |
     | F6 | `<br>` | `<br/>` |
     | F7 | Trailing `;` after `subgraph` / `end` | remove |
     | F8 | Wrapped in a nested fence or leading prose | strip to the first diagram keyword |

  2. `请 Agent 修复` — sends a follow-up prompt to the originating session with the source, the error and the instruction to re-emit the same `id`.
  3. `编辑源码` — inline editor (monospace, line numbers) with 300 ms debounced re-parse and live error underline.
- **MMD-10 (`MUST`) Zoom & pan**: `⌘`/`Ctrl` + wheel and trackpad pinch zoom around the pointer; drag pans with pointer capture; `+` / `-` / `0` (fit) / `1` (100%) when the diagram has focus; double-click resets to fit; range 25%–400%. Transforms apply to an inner wrapper via `transform: translate3d(x, y, 0) scale(s)`; entrance animation on that wrapper MUST be opacity-only (`UX-02`).
- **MMD-11 (`MUST`) View toggle**: `图 | 源码 | 对比`. `对比` shows a unified diff between the current and previous `rev` (after `GEN-03` re-emission or `MMD-09` fixes) using the `code_diff` renderer.
- **MMD-12 (`MUST`) Export**: `导出 SVG` (sanitized markup with resolved hex theme, embedded `<title>`), `导出 PNG` (2× device pixel ratio via `<img>` → `<canvas>`; options `透明背景` / `主题背景`), `复制源码`, `插入到剧本` (`insert_script` closure as a fenced block). PNG export MUST NOT taint the canvas, which `htmlLabels: false` guarantees.
- **MMD-15 (`SHOULD`) Semantic node links**: after render, labels containing shot codes (`S07`) or `@style` handles gain `data-mw-ref` attributes and behave like `MDR-06` chips (hover card, click to focus). Linked nodes are reachable by keyboard (Tab into the diagram, arrow keys between linked nodes, `Enter` activates).
- **MMD-16 (`MUST`) Accessibility**: the diagram container has `role="img"` and an `aria-label` built from the title plus a generated summary (`流程图 · 12 个节点 · 3 个分支`); the source is always one toggle away; reduced motion disables animated zoom.

### 4.5 Diagram Types, Assets & Strict CSP

- **MMD-13 (`MUST`)**: The **Director Core 8** types MUST render and pass golden tests: `flowchart`, `sequenceDiagram`, `stateDiagram-v2`, `timeline`, `gantt`, `journey`, `mindmap`, `quadrantChart`. Every other type shipped by the pinned `mermaid@^11` release SHOULD render. Icon packs (`architecture-beta`) MAY be registered only from bundled local JSON; remote `registerIconPacks` loaders are forbidden. The ELK layout MAY be registered from a bundled local chunk. Node images MAY only be `data:image/(png|jpeg|webp)` ≤ 256 KiB.
- **MMD-14 (`MUST`) Strict CSP contract**: `MermaidBlock` MUST work with zero network requests (no CDN, remote fonts, icon fetches or `<image href="http…">`), without `eval`/`new Function`, and with inline style confined to Mermaid's id-scoped `<style>`. The Studio SPA SHALL send this policy as **`Content-Security-Policy-Report-Only`** in v1.0, and Phase 4 QA MUST record **zero** violations originating from generative blocks:

  ```text
  default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline';
  img-src 'self' data: blob:; font-src 'self'; connect-src 'self';
  frame-src 'self' about: blob:; object-src 'none'; base-uri 'none';
  form-action 'self'; frame-ancestors 'none'
  ```

  Enforcement is deferred to v1.1, after the L3 `ArtifactPreviewHost` sandbox moves to a dedicated sandbox document (its `srcDoc` inline scripts would otherwise inherit the page policy).

---

## 5. `TuneFormBlock` (`TUNE`)

### 5.1 Purpose & Schema

- **TUNE-01**: The Agent proposes parameters as a tunable instrument. The director adjusts and then chooses one of three closures: **Apply to Canvas**, **Rerun Agent**, **Save Preset**.
- **TUNE-02 (`MUST`)**: Payload `muweave.tune-form/v1`:

```json
{
  "spec_version": "muweave.tune-form/v1",
  "title": "S07 运镜调谐",
  "target": { "kind": "shot", "id": "shot_8b21", "code": "S07", "expected_version": 12 },
  "fields": [
    { "id": "motion", "type": "slider", "label": "运动强度", "bind": "controls.motion_strength", "min": 0, "max": 1, "step": 0.05, "value": 0.35, "detents": [0, 0.25, 0.5, 0.75, 1] },
    { "id": "kelvin", "type": "kelvin", "label": "色温", "bind": "style_modifiers.kelvin", "min": 2700, "max": 8000, "step": 100, "value": 3200 },
    { "id": "lens", "type": "lens", "label": "焦段", "bind": "lens", "options": [24, 35, 50, 85, 135], "value": 50 },
    { "id": "size", "type": "shot_size", "label": "景别", "bind": "camera_label", "value": "MCU" },
    { "id": "move", "type": "camera_move", "label": "运镜", "bind": "camera_motion", "value": { "move": "dolly", "direction": "in", "intensity": 0.4 } },
    { "id": "dur", "type": "duration", "label": "时长", "bind": "duration_sec", "value": 2.5, "fps": 24, "min": 0.5, "max": 12, "asl_target": 2.8 },
    { "id": "style", "type": "style_blend", "label": "风格", "bind": "style_expression", "value": [ { "handle": "ink-cyber-noir", "version": "v1.2", "weight": 0.75 }, { "handle": "film-grain", "weight": 0.25 } ] }
  ],
  "groups": [ { "id": "camera", "label": "摄影机", "field_ids": ["lens", "size", "move"] } ],
  "presets": [ { "id": "noir_slow", "label": "慢推 · 夜雨", "values": { "motion": 0.25, "kelvin": 3200 } } ],
  "closures": ["canvas_patch", "agent_rerun", "preset_save"]
}
```

### 5.2 Seven Cinema Controls + Base Controls

- **TUNE-03 (`MUST`)**:

| `type` | Value shape | Control (visual spec: DESIGN-CINEMA-UI-V10 §3.6) | Keyboard | ARIA |
| --- | --- | --- | --- | --- |
| `slider` | number | Track with detent ticks, snap within 2% of a detent | `←/→` step · `⇧` ×10 · `⌥` ×0.1 · `Home/End` | `role="slider"`, `aria-valuetext` with unit |
| `kelvin` | integer K | Warm → neutral gradient track (amber → bone; no blue-violet end) + readout `3200K 暖` | as `slider`, step 100K | `aria-valuetext="3200 开尔文，暖调"` |
| `lens` | mm (number) | Detent strip 14 / 24 / 35 / 50 / 85 / 135 mm + horizontal FOV hint | `←/→` between detents | `role="radiogroup"` |
| `shot_size` | `EWS \| WS \| FS \| MS \| MCU \| CU \| ECU` | Segmented frame-glyph control (大远景 … 大特写) | `←/→` | `role="radiogroup"` |
| `camera_move` | `{move, direction, intensity}` | Move chips (static, pan, tilt, dolly, truck, crane, orbit, handheld) + direction pad + intensity bar | `←/→/↑/↓` on pad · `[`/`]` intensity | group with labelled parts |
| `duration` | seconds (number) | Frame-accurate scrubber with timecode `00:02.5`, ASL target tick | `←/→` one frame · `⇧` one second | `aria-valuetext="2.5 秒，60 帧"` |
| `style_blend` | `[{handle, version?, weight}]` (≤ 4) | `@风格` chips with weight bars; weights normalize to 1.0; live expression `@a*0.75 + @b*0.25` | `@` adds · `⌫` removes · `←/→` weight | listbox of chips |

  Base controls inherited from `action_form`: `text`, `textarea`, `select`, `number` (with `variant: "seed"` = lock toggle + reroll die), `toggle`, `color` (hex rejected when inside the BCB, `MMD-08`).

### 5.3 Binding, Baseline & Dirty Diff

- **TUNE-04 (`MUST`) Bind allowlist** — the server is authoritative; fields with unknown binds render read-only with `仅参考` and are excluded from Apply.

| `target.kind` | `bind` | Endpoint |
| --- | --- | --- |
| `shot` | `prompt`, `duration_sec`, `camera_label`, `camera_motion`, `lens`, `dialogue_line`, `speaker`, `sfx_cue`, `seed`, `ref_weight`, `aspect_ratio` | `PATCH /api/v1/shots/{id}` (`version` = `expected_version`) |
| `shot` | `controls.motion_strength`, `controls.seed`, `controls.negative_prompt`, `controls.camera_label`, `controls.camera_motion`, `controls.lens` | `PATCH /api/v1/shots/{id}/controls` |
| `shot` | `style_expression`, `style_modifiers.kelvin` | Applied as the Style OS **L3 inline mention** in `prompt` (`SPEC-STYLE-OS.md §3`): replace a leading `@…` expression or prepend one; Kelvin becomes the taste modifier `+色温{value}K`. If Phase 1 adds an additive `style_expression` field to `ShotPatchRequest`, Apply MUST prefer it. |
| `style_pack` | `mappings.<dialect>.<provider_id>.<key>` | `PUT /api/v1/styles/packs/{handle}/mappings` |
| `gacha_batch` | `controls.*` | Rerun only (creates a new batch through `muweave_gacha`) |
| `none` | — | Apply hidden; Rerun and Save Preset only |

- **TUNE-05 (`MUST`) Two references per field**: `canvas` (live value fetched at mount) and `proposal` (the Agent's `value`).
  - **Changed** dot (amber) when `value ≠ canvas`, with a ghost tick at the canvas value on tracks.
  - **Hand-tuned** mark (`已手调`) when `value ≠ proposal`.
  - Header summary `3 项将修改画布` opens a diff popover `字段 · 画布 → 将应用`.
  - Per-field menu: `还原为提议` / `还原为画布值`; form-level `全部还原`.
- **TUNE-06 (`MUST`) Presets**: a pill row lists Agent presets (from `presets`) and workspace presets (`GET /api/v1/presets/tune?form_kind=<target.kind>`). Applying a preset only changes values (and therefore dirty marks); it never auto-applies to the canvas.

### 5.4 Three-Way Closure

- **TUNE-07 (`MUST`)**:
  1. **`应用到画布`** (`tune_form.apply`, primary when any field is Changed): builds the minimal patch from Changed fields, sends it with `version`, stamps `已应用 · 撤销` for 8 seconds (undo issues the inverse patch with the new version).
  2. **`带参数重跑`** (`tune_form.rerun`): sends a follow-up prompt to `provenance.session_id` (or the Copilot thread) with a `tune_params` context item `{form_id, values, changed_fields}`; the Agent re-emits the block with the same `id` (`rev + 1`).
  3. **`存为预设`** (`tune_form.save_preset`): `POST /api/v1/presets/tune {form_kind, name, values}`; name defaults to the title plus date and is editable inline.
- **TUNE-08 (`MUST`) Conflicts**: `409 version_conflict` opens an inline 3-way strip per conflicting field — `保留我的` · `采用最新` · `逐项选择` — then retries with `server_version`.

### 5.5 Keyboard & States

- **TUNE-09 (`MUST`)** (scoped to focus inside the block):

| Keys | Action |
| --- | --- |
| `Tab` / `⇧Tab` | Move between controls (groups are fieldsets) |
| arrows, `⇧`, `⌥`, `Home`, `End`, `PageUp`, `PageDown` | Adjust the focused control (`TUNE-03`) |
| `⌘↵` | Apply to Canvas |
| `⌘⇧↵` | Rerun Agent |
| `⌘S` | Save Preset (intercepted only while focus is inside the form) |
| `⌘Z` / `⌘⇧Z` | Form-local undo / redo (50 steps) |
| `Esc` | Cancel the in-progress edit, then blur the form |

- **TUNE-10 (`MUST`)** States: `streaming` · `ready` · `dirty` · `applying` · `applied` (undo window) · `conflict` · `error` · `read_only` (no target / locked target) · `stale` (target changed after mount → banner `画布已变化 · 刷新基线`).
- **TUNE-11 (`MUST`)**: Client validation (min / max / step / options) mirrors the server; the server re-validates every patch and returns `400 invalid_request` with `field` on violation.

---

## 6. `StoryboardTableBlock` (`SBT`)

### 6.1 Generic Kit, Film Adapter

- **SBT-01 (`MUST`)**: `packages/agent-ui` ships `StoryboardTableBlock` as a **generic timed-sequence grid** (schema-driven columns, a duration column, pacing policy and closures supplied by props or `spec.data`). MuWeave-specific behavior — column vocabulary, shot-code pattern `S\d{2,3}`, `@风格` autocomplete (`GET /api/v1/styles/mentions`), ASL targets from Style OS, `/storyboard` write-back — lives in `web/src/adapters/agent/storyboardAdapter.ts`.

### 6.2 Data Model

- **SBT-02 (`MUST`)**: Payload `muweave.storyboard/v1`:

```json
{
  "spec_version": "muweave.storyboard/v1",
  "title": "第二场 · 雨巷追逐",
  "episode_id": "ep_03",
  "fps": 24,
  "pacing": { "asl_target_sec": 2.8, "hook_window_sec": 3.0, "cps_max": 7, "long_take_factor": 2.5, "micro_cut_sec": 0.6 },
  "rows": [
    { "row_id": "r1", "shot_code": "S01", "duration_sec": 1.8, "shot_size": "ECU", "camera_motion": "static", "lens": "85mm", "visual": "雨滴砸在霓虹招牌上，倒影碎裂", "dialogue_line": "", "speaker": "", "sfx_cue": "雨声渐强", "style_ref": "@ink-cyber-noir@v1.2", "notes": "" }
  ]
}
```

GFM tables map headers (case-insensitive, trimmed) through this alias table:

| Canonical key | Header aliases | Commit mapping (`ShotCreateRequest` / `ShotPatchRequest`) |
| --- | --- | --- |
| `shot_code` | 镜号 · 镜头号 · Shot · Shot # · # | match key for `merge_by_code`; final code assigned by server |
| `duration_sec` | 时长 · 秒 · 时长(秒) · Duration · Dur | `duration_sec` |
| `shot_size` | 景别 · Size · Shot Size | composed into `camera_label` (`"MCU · 50mm"`) |
| `lens` | 焦段 · 镜头 · Lens | `lens` and `camera_label` suffix |
| `camera_motion` | 运镜 · 镜头运动 · Camera · Move | `camera_motion` |
| `visual` | 画面 · 画面描述 · 内容 · Visual · Action · Description | `prompt` |
| `dialogue_line` | 台词 · 对白 · Dialogue · Line | `dialogue_line` |
| `speaker` | 角色 · 说话人 · Speaker · Character | `speaker` |
| `sfx_cue` | 音效 · 声音 · SFX · Sound | `sfx_cue` |
| `style_ref` | 风格 · Style | L3 inline mention in `prompt` (`TUNE-04` rule) |
| `notes` | 备注 · Notes | not committed (display only) |

  Unknown headers stay visible as `extra.<header>` columns marked `仅参考`. Duration cells accept `2.5`, `2.5s`, `2.5秒`, `00:02.5`, `01:02:03.250` and frames (`60f`, `60帧`, converted with `fps`).
- **SBT-03 (`MUST`) Streaming**: per `GEN-11`; a row is committed when its line ends with `|` and a newline; separator rows are skipped; cumulative timecodes recompute per committed row.

### 6.3 Spreadsheet Interaction

- **SBT-04 (`MUST`)** Keyboard map (grid focus, not editing):

| Keys | Action |
| --- | --- |
| arrows | Move cell focus |
| `Enter` / `F2` | Edit cell (`Enter` again commits and moves down) |
| `Esc` | Cancel edit; second `Esc` leaves the grid |
| `Tab` / `⇧Tab` | Next / previous cell (wraps rows) |
| `⌘↑` / `⌘↓` | First / last row |
| `Space` (row-number cell) | Toggle row selection · `⇧↑/↓` extends · `⌘A` selects all rows |
| `⌥↑` / `⌥↓` | Move the focused row up / down |
| `⌘↵` | Insert row below |
| `⌘⌫` | Delete selected rows (undo toast) |
| `⌘C` / `⌘V` | Copy / paste TSV (Feishu Sheets / Excel interop; multi-row paste appends rows) |
| `⌘Z` / `⌘⇧Z` | Block-local undo / redo (100 steps) |

- **SBT-05 (`MUST`) Inline editors**: text (single line), long text (auto-grow ≤ 6 lines), duration (parser from `SBT-02` with `±` frame steppers), enum selects for `shot_size` and `camera_motion`, `@风格` mention autocomplete, numeric lens with `mm`.
- **SBT-06 (`MUST`) Drag reorder**: a grip per row (pointer capture, auto-scroll near edges, 2px amber drop line) plus `⌥↑/↓`; reordering recomputes cumulative timecodes and alerts immediately.
- **SBT-12 (`MUST`) Draft durability**: block edits persist as an annotation (`kind: "block_draft"`, keyed by `block_id` + `rev`) after 1 second idle, so reloads, pane swaps and surface morphs never lose edits.

### 6.4 Live Duration, ASL & Pacing Alerts

- **SBT-07 (`MUST`)**: The footer shows total duration (`01:42.5`), shot count, ASL (`total / count`), target ASL, and a **rhythm strip** (one bar per row, width ∝ duration, colored by alert severity). Alerts are computed by a pure function `computePacingAlerts(rows, policy)` (≤ 8 ms for 500 rows):

| ID | Rule (defaults from `pacing`) | Severity | Copy |
| --- | --- | --- | --- |
| P1 Hook window | No cut inside the first `hook_window_sec` (first row ≥ 3.0 s) | warn | `开场 3 秒内无切换` |
| P2 ASL drift | \|ASL − target\| / target > 25% (warn) or > 50% (fail) | warn / fail | `平均镜长 3.9s，高于目标 2.8s` |
| P3 Long take | Row > `long_take_factor` × target | warn | `长镜 7.2s，注意拖沓` |
| P4 Micro cut | Row < `micro_cut_sec`, unless `notes` contains `闪切` | warn | `0.4s 过短，可能看不清` |
| P5 Dialogue density | `chars(dialogue_line) / duration_sec > cps_max` | warn | `台词需要至少 2.9s` |
| P6 Flat rhythm | ≥ 5 consecutive rows with \|Δduration\| < 0.3 s | info | `节奏平直` |

  Pacing targets resolve in order: block `pacing` → Style OS `video.target_asl_sec` / `script.pacing_target_asl_sec` for the episode cascade → workspace default 3.0 s. Alerts are advice: they never block commit.

### 6.5 Write-Back, Dispatch & Export

- **SBT-08 (`MUST`) Write back to `/storyboard`** — `写回分镜 (N 镜)` opens an inline Commit Preview:
  1. Mode: `追加到末尾` (`append`) · `插入到 …之后` (`insert_after`) · `按镜号合并` (`merge_by_code`).
  2. Dry-run `POST /api/v1/episodes/{id}/storyboard/commit {dry_run: true}` returns a plan (`create` / `update` / `unchanged` / `conflict` per row), duration delta and `retention_diag_before/after`.
  3. `确认写回` re-sends with the returned `plan_token`; the server applies the plan in **one transaction** through the existing shot service, writes a `storyboard.committed` outbox event and returns `commit_id` plus `row_id → shot_id / final_code`.
  4. The block stamps `已写回 12 镜 · 在分镜台查看 · 撤销`. `在分镜台查看` navigates to `/storyboard` and highlights created shots (`setHighlightedTargets`); `撤销` calls `/revert` (`409 commit_not_revertible` if those shots changed since).
  5. A changed plan between dry-run and apply returns `409 storyboard_commit_conflict` with a fresh plan; the preview re-renders.
- **SBT-09 (`MUST`) Batch dispatch to visual Bots** — `派发给视觉 Bot` on selected rows opens a target picker filtered by Bot capability (`keyframe`, `storyboard`, `video`), a distribution mode (`每镜一个会话` / `平均分配` / `全部交给一个`) and a cost estimate, then calls broadcast with `mode: "partition"` (`OMNI-08`) and `storyboard_row` context items. Mission Control opens the spawned group (`OMNI-10`).
- **SBT-10 (`MUST`) Export**: CSV (UTF-8 **with BOM** for Excel CJK), Markdown (GFM), TSV to clipboard, JSON (`muweave.storyboard/v1`).
- **SBT-11 (`MUST`) Scale**: windowed rendering above 60 rows; 500-row cap (`GEN-13`); keyboard navigation stays ≤ 16 ms per move (`PERF-04`).

---

## 7. Publication-Grade `MarkdownBlock` (`MDR`)

- **MDR-01 (`MUST`)**: The zero-dependency, zero-`dangerouslySetInnerHTML` parser remains (`AUI-05`). v1.0 extends the grammar with GFM task lists, GFM alerts (callouts), strikethrough, safe autolinks (`https?://` only), heading anchors and footnote references (`SHOULD`).
- **MDR-02 (`MUST`) Auto TOC**: when a message has ≥ 3 headings (`h1`–`h4`), a collapsible outline appears (sticky mini-outline inside the block; left rail in Reader Mode) with scroll-spy highlighting. It builds incrementally while streaming and caps at 200 entries.
- **MDR-03 (`MUST`) Section folding**: every `h2`/`h3` has a fold chevron; a folded section shows `已折叠 · 4 段 · 860 字`; `全部折叠 / 全部展开` live in the block menu; fold state persists per message for the browser session.
- **MDR-04 (`MUST`) Hover paragraph micro-toolbar**: hovering or keyboard-focusing a paragraph, list item, table or quote reveals a right-aligned toolbar (opacity-only, 120 ms) with at most four actions plus overflow:

| Action | Closure |
| --- | --- |
| `复制` (as Markdown) | `export` |
| `引用追问` | `quote_to_composer` (adds a `quote` context chip) |
| `发到…` | opens the Omnibar target picker with the paragraph as a chip (`OMNI-04`) |
| `写入剧本` | `insert_script` at the `/script` cursor or end of the focused document |

  The toolbar MUST NOT shift layout and MUST NOT appear while text is being selected by drag.
- **MDR-05 (`MUST`) Reader keyboard mode**: `Tab` focuses the article (`tabindex="0"`); `↑/↓` move a roving paragraph focus ring; `Enter` or `⌘.` opens the micro-toolbar as a menu; `⌘⇧O` opens an outline jump palette; `⌘⌥[` / `⌘⌥]` fold / unfold the current section; `Esc` leaves.
- **MDR-06 (`MUST`) Semantic chips** via a pluggable `ChipGrammarRegistry` (generic in the kit; MuWeave registers resolvers). Chips are never recognized inside code spans, code fences or link text.

| Chip | Grammar | Hover card | Click / menu |
| --- | --- | --- | --- |
| `@风格` | Style OS grammar (`SPEC-STYLE-OS.md §3.1`): `@handle`, `@handle@v1.2`, blends `@a*0.75 + @b*0.25`, `@[名称](muweave://style/handle@v1.2)` | 3 palette dots · version · locked badge · bound asset count (`GET /api/v1/styles/mentions`) | Focus the style in `/styles` · `设为当前镜头风格` · `插入到输入框` |
| Timecode | `\[(?:(\d{1,2}):)?(\d{1,2}):(\d{2})(?:\.(\d{1,3}))?\]` e.g. `[00:12.5]` | Shot at that time (from cumulative durations) | Seek the `/timeline` playhead or PiP monitor |
| Shot code | `\b(?:EP(\d{2,3})[·.\-_ ]?)?S(\d{2,3})\b` (uppercase `S`; `S01E02` does not match) | Thumbnail · duration · status | Focus the shot in `/storyboard` (`setSelection`) |

  Unresolvable chips render as plain text with a dotted underline and the tooltip `未找到`.
- **MDR-07 (`MUST`) Task checklists**: `- [ ]` / `- [x]` render as checkboxes; toggling never rewrites the Agent's message — the state is stored as an annotation (`kind: "task_check"`) and shared across panes; list heads show `3/7 已完成`.
- **MDR-08 (`MUST`) Callouts**: `> [!NOTE]` → info · `[!TIP]` → pass · `[!IMPORTANT]` → **amber** accent (GitHub renders it purple; MuWeave MUST NOT) · `[!WARNING]` → warn · `[!CAUTION]` → fail · MuWeave extensions `[!DIRECTOR]` (导演批注, accent with clapperboard icon) and `[!CONTINUITY]` (连贯性, info).
- **MDR-09 (`SHOULD`) Prose diffs**: ```` ```diff ```` blocks of prose show word-level intra-line highlights; when the info string carries `target=script:<doc_id>`, an `采纳为剧本修订` closure applies the change through `insert_script`.
- **MDR-10 (`MUST`) Smart scroll pinning**: during streaming the thread follows the bottom only while the reader is within 48 px of it; any user scroll up (wheel, touch, keys) unpins and shows `↓ 跳到最新 · 3 条新内容`; scrolling back down re-pins. When content above the viewport changes height (a diagram renders), the topmost visible paragraph keeps its screen position (`overflow-anchor: auto` plus `ResizeObserver` delta correction where unsupported).
- **MDR-11 (`SHOULD`) Reader Mode**: toggled with `R` while a message is focused: measure 64–72 Latin characters / ~40 CJK characters per line, optional local serif stack (`"Songti SC", "Noto Serif SC", Georgia, serif`), word count and reading time (CJK 400 字/分钟, Latin 230 wpm), and a `继续阅读` bookmark per message.
- **MDR-12 (`MUST`)**: Messages over 20,000 characters render in chunks with `content-visibility: auto`; parsing a 20,000-character message stays ≤ 30 ms (`PERF-05`).

---

## 8. Bots × Sessions (`BOT`, `SES`)

### 8.1 Decoupling Model

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#0B0D11","primaryColor":"#1A1D24","primaryTextColor":"#F0F2F5","primaryBorderColor":"#4A505C","lineColor":"#8A919E","secondaryColor":"#1F2A24","tertiaryColor":"#2A2018","clusterBkg":"#14171C","clusterBorder":"#2E333D","edgeLabelBackground":"#121419","fontFamily":"Inter, PingFang SC, sans-serif"}}}%%
flowchart LR
  P["AgentProfile = Bot<br/>persona · runtime · default model · skills · MCP · policy · version"]
  P -->|"spawn: snapshot profile_version"| S1["Session A<br/>model override: claude-sonnet-5-5"]
  P -->|"spawn"| S2["Session B<br/>model override: gpt-6.2-sol"]
  S1 -->|"fork at seq 128"| S3["Session A′<br/>parent_session_id = A"]
  S1 -.->|"group_id · compare"| S2
```

- **BOT-01 (`MUST`)**: An `AgentProfile` is a **template** ("Bot"); a `Session` is a **live instance**. Creating a session snapshots `profile_version`; later profile edits MUST NOT change running or finished sessions.
- **BOT-02 (`MUST`)**: Additive profile fields (wire): `avatar` (`{monogram, tone}`; tone ∈ Cinema-12 names), `model_options` (`[]string`, models offered for A/B), `capabilities` (`[]string`, e.g. `script`, `storyboard`, `keyframe`, `video`, `voice`, `review`), `default_review_lenses` (`[]string`), `budget_usd_default` (`number|null`), `version` (existing OLTP column, now on the wire).
- **BOT-03 (`MUST`)**: `CreateSessionRequest` gains `model`, `runtime_id`, `title`, `labels`, `budget_usd`, `group_id`, `compare_slot`; overrides apply to the session only. The five seeded crew Bots (`agent_screenwriter`, `agent_art_director`, `agent_storyboard_director`, `agent_voice_sound`, `agent_qc_editor`) stay read-only for deletion (`builtin_agent_read_only`, CLI exit `3`) and are customized by cloning.
- **BOT-04 (`SHOULD`)**: `GET /api/v1/acp/runtimes` adds `models[]` per runtime (`{id, label, context_window?, usd_per_mtok_in?, usd_per_mtok_out?}`) declared by configuration; no network discovery is required.
- **BOT-05 (`SHOULD`)**: Bot packs `muweave.bot/v1` export / import with the same hygiene as `ZPA-09` (basename-only `command`, scrubbed `args` and `endpoint_url`, zero secrets).

### 8.2 Session v1.0 Fields (additive)

| JSON field | Type | Semantics |
| --- | --- | --- |
| `lifecycle` | `LifecycleState` | Nine-state machine (§8.3) |
| `prev_lifecycle` | string, optional | Restored by `unarchive` |
| `stop_reason` | `completed \| cancelled \| interrupted \| error \| timeout \| budget_exceeded`, optional | Why the last run stopped |
| `kind` | `work \| review \| dispatch` | Review sessions are children (`REV-06`) |
| `model`, `profile_version` | string, int | Spawn snapshot |
| `progress_pct` | `int \| null` | `null` = unknown; never fabricated (`SES-09`) |
| `current_step`, `step_index`, `step_total` | string, int, int | From `progress` events |
| `review_status` | `none \| requested \| running \| report_ready \| approved \| changes_requested` | Latest review state |
| `latest_review_id`, `output_rev` | string, int | `output_rev` increments per completed turn |
| `pinned`, `archived_at`, `labels` | bool, timestamp, `[]string` | Organization |
| `parent_session_id`, `fork_point_seq` | string, int | Fork lineage |
| `group_id`, `compare_slot`, `adopted` | string, `A\|B\|C\|D`, bool | Broadcast / compare groups |
| `review_of_session_id` | string | Set on review children |
| `tokens_in`, `tokens_out` | `int \| null` | From runtime usage reports |
| `budget_usd` | `number \| null` | Per-session cap (`SES-12`) |
| `started_at`, `first_token_at`, `last_activity_at`, `active_ms` | timestamps, int | Telemetry; `active_ms` excludes `waiting_permission` |
| `queued_prompts` | int | Prompts waiting behind the current turn (`SES-10`) |

### 8.3 Lifecycle State Machine

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#0B0D11","primaryColor":"#1A1D24","primaryTextColor":"#F0F2F5","primaryBorderColor":"#4A505C","lineColor":"#8A919E","secondaryColor":"#1F2A24","tertiaryColor":"#2A2018","edgeLabelBackground":"#121419","fontFamily":"Inter, PingFang SC, sans-serif"}}}%%
stateDiagram-v2
  [*] --> idle : create
  idle --> running : prompt
  running --> waiting_permission : permission_request
  waiting_permission --> running : permission_resolved
  running --> ready_for_review : turn_completed
  running --> failed : turn_failed
  running --> idle : cancel
  waiting_permission --> idle : cancel
  ready_for_review --> running : prompt
  ready_for_review --> reviewing : review_requested
  reviewing --> ready_for_review : review_failed / review_cancelled
  reviewing --> approved : verdict approve
  reviewing --> changes_requested : verdict request_changes
  ready_for_review --> approved : verdict approve
  ready_for_review --> changes_requested : verdict request_changes
  changes_requested --> running : dispatch revision / prompt
  approved --> running : prompt (re-opens)
  failed --> running : retry / prompt
  idle --> archived : archive
  ready_for_review --> archived : archive
  approved --> archived : archive
  changes_requested --> archived : archive
  failed --> archived : archive
  note right of archived : unarchive restores prev_lifecycle
```

- **SES-01 (`MUST`) Transition table** — the server owns every transition; illegal commands return `409 invalid_lifecycle_transition` with `{from, command}`.

| # | Command / event | From | To | Side effects |
| --- | --- | --- | --- | --- |
| T1 | `create` | — | `idle` | `create` with `prompt` immediately applies T2 |
| T2 | `prompt` | `idle`, `ready_for_review`, `approved`, `changes_requested`, `failed` | `running` | clears `stop_reason`; from `approved` resets `review_status` to `none` (approval covers the previous `output_rev`) |
| T3 | `prompt` while busy | `running`, `waiting_permission` | unchanged | `delivery: "queue"` → `queued_prompts + 1` (max 5, else `409 prompt_queue_full`); `delivery: "interrupt"` → T7 with `stop_reason: interrupted`, then T2 |
| T4 | `permission_request` | `running` | `waiting_permission` | Dock badge (`MSC-10`) |
| T5 | `permission_resolved` | `waiting_permission` | `running` | — |
| T6 | `turn_completed` | `running` | `ready_for_review` | `output_rev + 1`; if a prompt is queued, T2 fires immediately |
| T7 | `cancel` | `running`, `waiting_permission` | `idle` | `stop_reason: cancelled`; pending permissions cancelled |
| T8 | `turn_failed` | `running` | `failed` | `stop_reason ∈ {error, timeout}` |
| T9 | `review_requested` | `ready_for_review` | `reviewing` | spawns review children (`REV-06`); `review_status: requested → running` |
| T10 | `review_report_ready` | `reviewing` | `reviewing` | `review_status: report_ready` |
| T11 | `review_failed` / `review_cancelled` | `reviewing` | `ready_for_review` | `review_status: none`; the review record keeps `failed` / `cancelled` |
| T12 | `verdict approve` | `ready_for_review`, `reviewing` (`report_ready`) | `approved` | `review_status: approved`; records `approved_rev` |
| T13 | `verdict request_changes` | `ready_for_review`, `reviewing` (`report_ready`) | `changes_requested` | with `dispatch_revision: true` → T2 at once |
| T14 | `archive` | `idle`, `ready_for_review`, `approved`, `changes_requested`, `failed` | `archived` | stores `prev_lifecycle`; `pinned: false`; running sessions MUST be cancelled first (UI offers `停止并归档`) |
| T15 | `unarchive` | `archived` | `prev_lifecycle` | — |
| T16 | `fork` | any | new session `idle` (or `running` with `prompt`) | source unchanged (`SES-11`) |

- **SES-02 (`MUST`) Legacy `status` derivation** (frozen; computed on every read and write):

| `lifecycle` | Legacy `status` |
| --- | --- |
| `idle` | `idle`, or `cancelled` when `stop_reason ∈ {cancelled, interrupted}` |
| `running` | `running` |
| `waiting_permission` | `waiting_permission` |
| `ready_for_review`, `reviewing`, `approved`, `changes_requested` | `completed` |
| `failed` | `failed` |
| `archived` | the legacy status of `prev_lifecycle` |

- **SES-03 (`MUST`) Zero-downtime backfill**: rows with an empty `lifecycle` are normalized on read by `NormalizeLifecycle(status, lifecycle)` (`completed` → `ready_for_review`; `cancelled` → `idle` + `stop_reason: cancelled`; otherwise identical) and persisted on the next write. No blocking migration step.
- **SES-04 (`MUST`)**: Review children (`kind: "review"`) never enter `reviewing` themselves; requesting a review of a review session returns `409 review_not_allowed`.

### 8.4 Progress & Telemetry Truthfulness

- **SES-09 (`MUST`)**: `progress_pct` comes only from these sources, in priority order:
  1. Explicit `progress` events from the runtime (the built-in director engine MUST emit them per plan step).
  2. A live `plan_checklist` block: checked / total.
  3. Otherwise `null` — the UI shows an indeterminate track plus the elapsed timer. Time-based or fabricated percentages are forbidden (`ZP-03`).
- **SES-06 (`MUST`)**: New ACP `EventType` values (additive): `progress` (`progress_pct`, `current_step`, `step_index`, `step_total`), `checkpoint` (`title`, `summary` — a natural milestone with partial deliverables), `usage` (`tokens_in`, `tokens_out`, `cost_usd`), `lifecycle_changed` (`lifecycle`, `review_status`), `prompt_queued` (`queue_position`), `review_started`, `review_report` (`review_id`).
- **SES-07 (`SHOULD`)**: CLI-bridge runtimes (`claude`, `codex`, `agy`, …) parse usage from their NDJSON result frames when present; otherwise tokens stay `null` (`—` in UI).
- **SES-08 (`MUST`)**: Telemetry renders with tabular numerals: elapsed (`2:41`), time to first token, tokens (`12.4k ↑ · 3.1k ↓`), cost (`$0.42`). Unknown values show `—`, never `0`.

### 8.5 Delivery, Fork, Archive & Budget

- **SES-10 (`MUST`)**: `PromptRequest` gains `delivery: "queue" | "interrupt"` (default `queue`). Queued prompts are visible in the pane composer as `排队 1` and can be removed before delivery.
- **SES-11 (`MUST`)**: `POST /api/v1/acp/sessions/{id}/fork {at_seq?, agent_id?, model?, title?, prompt?}` creates a child with `parent_session_id` and `fork_point_seq` (default: latest seq). The runtime receives a scrubbed transcript compiled up to `at_seq`, capped at 24 KiB (oldest turns truncated first with a marker). The UI renders inherited turns dimmed above a divider `继承自 <父会话> · seq 128`.
- **SES-12 (`MUST`) Budget as a permission gate**: at 80% of `budget_usd` the pane shows a copper budget pill; at 100% the session pauses in `waiting_permission` with a synthetic permission request `action_kind: "budget_extension"` (`预算已用完 $2.00 · 追加 $1.00？`). `allow_once` extends by the increment, `allow_session` lifts the cap, `deny` stops with `stop_reason: budget_exceeded`. No new lifecycle state is introduced.

---

## 9. Mission Control — Parallel Split Workspace (`MSC`)

Visual design is open to fresh Studio/Plugin UI design (see [RFC-AIGC-CREATIVE-PRODUCTION-OS.md](RFC-AIGC-CREATIVE-PRODUCTION-OS.md)).

- **MSC-01 (`MUST`) Information architecture**: `/agents` sub-tabs become `missions` (任务舱, default) · `bots` (Bot 与动作: Bot library, Quick Action buttons, Review templates) · `skills` · `mcp`. `AgentHubSubTab` adds `'missions' | 'bots'`; the legacy `'acp'` value and the `muweave:open-acp-console` window event route to `missions` with the target session focused. All `§0.1` test anchors remain on the focused pane.
- **MSC-02 (`MUST`) Layout matrix**:

| Layout | Grid | Requirement | Degrades to |
| --- | --- | --- | --- |
| 1-Up | 1 × 1 | always | — |
| 2-Up | 1 × 2 (split 50/50, resizable 30–70%) | center canvas ≥ 860 px wide | stacked 2 × 1 when ≥ 620 px tall, else 1-Up |
| 4-Up | 2 × 2 | center canvas ≥ 860 × 620 px; every pane ≥ 420 × 300 px | 2-Up |

  Below 768 px the matrix is 1-Up with a segmented pane switcher (`MSC-12`). Layout changes animate grid tracks (280 ms) and MUST keep pane content mounted.
- **MSC-03 (`MUST`) Pane anatomy** (top → bottom): header (≤ 40 px: grip, monogram, title, model chip, lifecycle pill, progress, telemetry, `⋯` menu) → thread (`AgentThread` with v2 renderers and `MDR-10` pinning) → `ReviewBar` (`REV-01`) → **always-present inline composer** (`REV-10`).
- **MSC-04 (`MUST`) Session rail** (page left capsule), groups in order: `需要你` (`waiting_permission`, `ready_for_review`, `changes_requested`; oldest first) · `运行中` · `已固定` · `最近` · `已归档` (collapsed). Each row: monogram, one-line title, lifecycle dot + label, progress or elapsed, cost. Rows are draggable into pane slots.
- **MSC-05 (`MUST`) Placement**: new sessions (broadcast, fork, dispatch) fill empty slots first, then replace the least-recently-focused **unpinned** pane. If every pane is pinned, the session appears in the rail with a `新` badge and a non-modal toast `已在后台运行`. Spawning MUST NOT move keyboard focus (`ZP-04`).
- **MSC-06 (`MUST`) Swap & pin**: dragging a pane header onto another pane swaps them (drop target highlight; `Esc` cancels); the pane menu offers `固定到此格`, `与窗格 N 交换`, `最大化 (1-Up)`, `在悬浮窗打开`, `分叉`, `对比…`, `归档`.
- **MSC-07 (`MUST`) Zero-loss moves**: swapping, re-laying-out or maximizing never aborts a stream, never remounts the transport, and preserves per-session composer drafts and block drafts (`AUI-02`, `SBT-12`).
- **MSC-08 (`MUST`) Connection discipline**: a Studio tab holds at most **two** `EventSource` connections — the global `/api/v1/events/stream` and one multiplexed ACP stream `GET /api/v1/acp/streams?session_ids=…` (`WIRE-07`). Rail rows update from global `acp.session.updated` events (throttled ≤ 2/s per session). HTTP/1.1's six-connection budget per origin otherwise starves API calls when four panes stream.
- **MSC-09 (`MUST`) A/B compare & adopt winner**: two panes from one `compare` group show a compare ribbon (elapsed, tokens, cost, block counts, storyboard ASL, review scores) with a `同步滚动` toggle (aligns by turn index). `采纳 A` / `采纳 B` calls `POST /api/v1/acp/groups/{id}/adopt {winner_session_id, archive_others}`; adoption marks `adopted: true` and MUST NOT trigger any closure automatically — the director still clicks the winner's `写回分镜`.
- **MSC-10 (`MUST`) Aggregated HITL**: the Dock `待审批 (N)` badge counts every `waiting_permission` session in the workspace, including background and external-client sessions (existing polling → `acp.session.updated`). Clicking focuses that session in a pane; the pane header shows its approval pill.
- **MSC-11 (`MUST`) Keyboard** (page-scoped to `/agents`, matched on `KeyboardEvent.code`):

| Keys | Action |
| --- | --- |
| `⌘\` | Cycle layout 1-Up → 2-Up → 4-Up |
| `⌘⇧1` – `⌘⇧4` | Focus pane N |
| `⌘⇧F` | Maximize / restore the focused pane |
| `⌘.` | Open the focused pane menu |
| `⌘⇧K` | Focus the session rail filter |

- **MSC-12 (`MUST`) Mobile (`< 768px`)**: 1-Up only; pane switcher as a segmented control under the page header; the rail becomes the left slide-over drawer (`UX-01`); the composer sits above the Omnibar safe zone.
- **MSC-13 (`SHOULD`)**: `AgentHubPageView.tsx` splits into `web/src/views/agents/{missions,bots,skills,mcp}/**`; the original file remains a thin composer that keeps exporting `AgentHubPageView`, `useAgentHubPageSlots` and `AgentHubSubTab`.

---

## 10. Zero-PUA Law & Custom Quick Action Buttons Studio (`ZPA`)

### 10.1 Definition

**PUA** (中文网络语境：操控、施压、画饼、情绪绑架) buttons are UI elements that pressure, flatter, guilt or trick the director instead of offering a concrete, predictable action. MuWeave ships **zero** of them, and the rules below are machine-checkable.

- **ZPA-01 (`MUST NOT`)** Banned patterns:

| ID | Pattern | Example (banned) | Required alternative |
| --- | --- | --- | --- |
| ZP-01 | Confirmshaming | `不了，我不在乎画面质量` | Neutral `取消` |
| ZP-02 | Fake urgency / scarcity | `仅剩 3 次`, `马上就好！`, countdowns without a real deadline | Real numbers only (`预计 $0.36`) |
| ZP-03 | Fabricated progress | Time-based %, 99% stalls | `SES-09` truthful progress or indeterminate |
| ZP-04 | Attention theft | Auto-opening panels, focus jumps, unsolicited modals, toasts that must be dismissed | Passive rail badge / non-modal toast |
| ZP-05 | Gamification & flattery nags | Streaks, `你今天还没创作哦`, confetti on routine actions | None |
| ZP-06 | Magic buttons | `一键变好`, `AI 魔法`, `让它更惊艳`, `更高级` | Verb + object + scope (`ZPA-02`) |
| ZP-07 | Emotional manipulation | `Agent 很努力了`, `别放弃`, `求好评` | None |
| ZP-08 | Hidden cost | A billable action without a visible estimate | Cost on button or inline confirm |
| ZP-09 | Pre-selected escalation | Broadcast pre-selecting all Bots; default max fan-out; `allow_all` as default | Explicit opt-in, single default target |
| ZP-10 | Embedded promotion | Marketplace or upsell cards inside work canvases | Marketplace stays in its own page |
| ZP-11 | Gambling copy | `再抽一次必出好图`, `欧皇` on reroll / gacha | `重新生成 4 张 · 预计 $0.48` |
| ZP-12 | Empty follow-up chips | `继续` / `再来一个` / `更多` without an object | ≤ 3 concrete, context-derived suggestions, permanently dismissible per surface |

### 10.2 Action Contract

- **ZPA-02 (`MUST`)**: Every button — built-in or user-made — states **verb + object + scope** in its label or `aria-label` (`拆为分镜表 · 当前选中文本`), discloses its **effect** in the tooltip, shows **cost** when billable, marks **irreversible** actions, and shows its shortcut on hover/focus. A button missing any applicable element fails review.
- **ZPA-03 (`MUST`)**: Each visual zone has at most **one** primary CTA (`data-cta="primary"` inside `[data-zone]`; asserted in Phase 4 QA). Destructive actions are never primary-styled.

### 10.3 Built-in Director Action Set (v1.0 defaults)

- **ZPA-04 (`MUST`)**: The hard-coded Dock buttons in `AgentCommandDock.tsx` are removed. These defaults are seeded as read-only presets (`builtin: true`) that users can hide, reorder, or clone-and-edit:

| Label | Scope | Template (abridged) | Expected output | Billable |
| --- | --- | --- | --- | --- |
| 拆为分镜表 | `/script` selection or doc | 把 {{selection}} 拆为分镜表，目标平均镜长 {{style.asl_target}} 秒，风格 {{style}}，用 ```storyboard 输出 | `storyboard_table` | no |
| 生成节拍流程图 | `/script`, `/storyboard` | 用 ```mermaid flowchart 画出 {{episode}} 的节拍与转折 | `mermaid` | no |
| 诊断前 3 秒钩子 | episode | 诊断 {{episode}} 前 3 秒钩子与留存风险，给出可执行修改 | `markdown` | no |
| 调谐当前镜头 | shot selection | 为 {{selection}} 给出运镜/焦段/时长调谐表单，用 ```tune-form 输出 | `tune_form` | no |
| 检查风格漂移 | shot / episode | 对照 {{style}} 检查 {{selection}} 的风格漂移，按严重度列出 | `markdown` | no |
| 补全运镜与景别 | shot selection | 为 {{selection}} 补全景别、运镜、焦段，保持角色锚点 | `tune_form` | no |
| 生成 4 张候选帧 | shot selection | 为 {{selection}} 生成 4 张关键帧候选 | `any` | **yes** |
| 预演波及范围 | `/loom` node | 预演 {{selection}} 改动的下游 Blast Radius | `markdown` | no |
| 按风格归类素材 | `/assets` selection | 按 {{style}} 对 {{selection}} 归类并标出不一致项 | `markdown` | no |
| 反推风格包 | `/assets` 1–6 images | 从 {{selection}} 反推一个风格包草案 | `tune_form` | no |
| 复盘上一版输出 | any session | 复盘 {{last_output}}，列出 3 个最大问题与修改建议 | `markdown` | no |

### 10.4 `QuickActionPreset` Schema

- **ZPA-05 (`MUST`)**:

```json
{
  "id": "qact_4d2e",
  "workspace_id": "ws_local_default",
  "label": "拆为分镜表",
  "icon": "table-2",
  "prompt_template": "把 {{selection}} 拆为分镜表，目标平均镜长 {{style.asl_target}} 秒，风格 {{style}}，用 ```storyboard 输出。",
  "scope": { "pages": ["script", "storyboard"], "selection_kinds": ["doc", "script_block", "shot"], "requires_selection": true },
  "targets": { "mode": "active", "agent_ids": [], "session_ids": [] },
  "expected_output": "storyboard_table",
  "hotkey": "Alt+1",
  "order": 10,
  "visibility": "pinned",
  "billable": false,
  "confirm": "if_billable",
  "builtin": false,
  "enabled": true,
  "version": 3,
  "created_at": "2026-12-10T08:00:00Z",
  "updated_at": "2026-12-10T08:05:00Z"
}
```

| Field | Rule |
| --- | --- |
| `label` | 1–16 graphemes; passes copy lint (`ZPA-10`); unique per workspace |
| `icon` | from a bundled lucide allowlist; unknown names fall back to `square-terminal` |
| `prompt_template` | ≤ 4,000 chars; only known variables (`ZPA-06`); zero secrets / host paths |
| `scope.pages` | subset of the 10 `AppPageId`s; empty = everywhere |
| `scope.selection_kinds` | context chip kinds (`OMNI-03`) |
| `targets.mode` | `active` (Omnibar's current targets) · `fixed` (`agent_ids` / `session_ids`) · `ask` (opens picker) |
| `expected_output` | `markdown \| mermaid \| tune_form \| storyboard_table \| any` — appended as an output hint |
| `hotkey` | `Alt+1` … `Alt+9` or `null`; unique per workspace (`409 hotkey_conflict`) |
| `visibility` | `pinned` (visible row) · `overflow` (`⋯` menu) · `hidden` |
| `confirm` | `never` · `always` · `if_billable` |
| Limits | ≤ 60 presets per workspace (built-ins included) |

### 10.5 Template Language

- **ZPA-06 (`MUST`)**: Grammar `{{ name(.field)? ( | filter )* }}` with filters `truncate:N` and `default:"text"`.

| Variable | Renders as | Fields |
| --- | --- | --- |
| `{{series}}` | `《雨夜》` | `.id`, `.title` |
| `{{episode}}` | `EP03 · 雨巷` | `.id`, `.code`, `.title`, `.shot_count`, `.duration_sec` |
| `{{style}}` | Effective Style OS expression for the current scope (`@ink-cyber-noir@v1.2`) via `POST /api/v1/styles/resolve` | `.handle`, `.version`, `.expression`, `.asl_target` |
| `{{selection}}` | Canonical text of the current context chips (shot summaries, selected text, rows as a GFM table, asset references) | `.kind`, `.ids`, `.code`, `.text` |
| `{{last_output}}` | The latest assistant output **of each target session** (Markdown, default `truncate:4000`) | `.text`, `.rev` |
| `{{page}}` | Current page label (`分镜`) | `.id` |

- **ZPA-07 (`MUST`) Resolution rules**:
  1. **Server-authoritative**: `POST /api/v1/acp/quick-actions/{id}/preview` and `/run` expand templates on the server from references (IDs, ranges), never from client-rendered text — the same expansion serves CLI and MCP.
  2. `{{last_output}}` resolves **per target**; new sessions get the `default` filter value or an empty string.
  3. Unknown variables fail at save time (`400 template_variable_unknown`) with the offending token highlighted in the editor.
  4. Missing context: with `requires_selection: true` the button is disabled with the tooltip `需先选中镜头或文本`; otherwise the variable renders `（无选中）` visibly.
  5. Caps: each variable ≤ 8 KiB after expansion, the full prompt ≤ 32 KiB; values pass `cred.Redactor` + `publicdata.Text`; cross-workspace references return `403 forbidden_workspace`.

### 10.6 Hotkeys `⌥1` – `⌥9`

- **ZPA-08 (`MUST`)**: Hotkeys match `KeyboardEvent.code === 'Digit1'…'Digit9'` with `altKey && !metaKey && !ctrlKey && !shiftKey`. Matching on `KeyboardEvent.key` is forbidden: macOS Option produces `¡ ™ £ ¢ ∞ § ¶ • ª`. Scope precedence (first match wins):

| # | Focus context | `⌥1`–`⌥9` behavior |
| --- | --- | --- |
| 1 | Editable field other than the Omnibar / pane composer (script editor, table cell editor, form inputs) | Not intercepted (Option characters keep working) |
| 2 | `/script` with focus inside the Script workbench | `⌥1`–`⌥6` keep switching authoring views (existing behavior, backward compatible); `⌥7`–`⌥9` run quick actions |
| 3 | Omnibar or a pane composer | Run quick action N against that composer's targets; no character is inserted |
| 4 | Anything else (no editable focus) | Run quick action N against the Omnibar's active targets |

  The existing `/script` handler (`ScriptPageView.tsx`, `DIGIT_TO_AUTHORING_VIEW[e.key]`) MUST migrate to `e.code` in the same change — on macOS it currently never matches under Option. The `?` cheat-sheet gains a dynamic `我的快捷动作` section listing assigned hotkeys.

### 10.7 Quick Actions Studio

- **ZPA-09 (`MUST`)** Behaviors (UI: DESIGN-CINEMA-UI-V10 §4.5), reachable from the Omnibar overflow (`管理按钮…`) and `/agents → bots → 动作按钮`:
  - List with drag reorder (`PUT /api/v1/acp/quick-actions/order`), enable and visibility toggles, built-in badge with `复制为我的按钮`, `恢复内置默认`.
  - Editor: label, icon picker, template editor with a clickable variable palette, live preview resolved against the current context (`/preview`), scope, target mode, expected output, hotkey picker with conflict detection, billable / confirm flags.
  - `试运行（干跑）` shows the expanded prompt and the resolved target list without sending.
  - Import / export of `muweave.quick-actions/v1` packs:

```json
{
  "spec_version": "muweave.quick-actions/v1",
  "exported_at": "2026-12-10T08:00:00Z",
  "generator": "muweave 1.0.0",
  "actions": [
    { "label": "拆为分镜表", "icon": "table-2", "prompt_template": "…", "scope": { "pages": ["script"], "selection_kinds": ["script_block"], "requires_selection": true }, "targets": { "mode": "active" }, "expected_output": "storyboard_table", "hotkey": "Alt+1", "order": 10, "visibility": "pinned", "billable": false, "confirm": "if_billable" }
  ]
}
```

  Export strips `id`, `workspace_id`, timestamps, `builtin` and — unless `include_targets` — `targets.agent_ids` / `targets.session_ids`. Import (`mode: merge | replace`, `dry_run`) validates the schema, ≤ 50 actions, ≤ 256 KiB, known variables, icon allowlist, copy lint, and rejects secrets (`400 secret_detected`), host paths (`400 host_path_detected`) and banned copy (`400 banned_copy_detected`) with a per-action violation list. Duplicate labels gain ` (2)`; conflicting hotkeys are dropped with a warning.
- **ZPA-10 (`MUST`) Copy lint**: one banned-phrase list (`web/scripts/ux-copy-rules.json`, Phase 3) drives both `check:ux` (UI string literals in `web/src/**` and `packages/agent-ui/src/**`) and server-side preset / pack validation. Seed entries: `一键变好`, `魔法`, `神奇`, `更惊艳`, `更高级`, `别放弃`, `加油`, `你一定可以`, `仅剩`, `马上就好`, `限时`, `必出`, `欧皇`, `求好评`, `不了，我`, `Magic`, `Make it better`, `Don't give up`, `Hurry`, `Last chance`.

---

## 11. Progress-Aware Review Workflow (`REV`)

### 11.1 Review Readiness

- **REV-01 (`MUST`)**: `reviewReadiness(session)` decides what the `ReviewBar` shows. The inline composer below it is present in every state except `archived` (`REV-10`).

| Readiness | Condition | ReviewBar content | Primary CTA in the pane footer zone |
| --- | --- | --- | --- |
| `not_ready` | `idle` without output; `running` without a checkpoint | Progress (`SES-09`), `current_step`, elapsed | none |
| `checkpoint_ready` | `running` and a `checkpoint` event arrived | Progress + `阶段产出：<title>` | secondary `Review 阶段产出` (`REV-11`) |
| `blocked` | `waiting_permission` | `待审批` pointer to the approval card | the approval card owns the primary |
| `ready` | `ready_for_review` with reviewable output (≥ 1 v2 block or ≥ 200 chars) | `rev 3 已完成 · 18 镜 · $0.42` | **`发起 Review`** (split button) |
| `in_review` | `reviewing` with `review_status ∈ {requested, running}` | Reviewer chips with progress, `取消 Review` | none |
| `report_ready` | `reviewing` with `report_ready` | Verdict recommendation + scores | `通过` **or** `发送修改意见` — whichever the report recommends; the other stays visible as secondary |
| `decided` | `approved` / `changes_requested` | `已通过 · rev 3` stamp, or `修改意见已发送 / 待发送` | none (`再次 Review` lives in overflow) |
| `failed` | `failed` | `stop_reason` + last error | `重试` |

### 11.2 Modes, Lenses, Templates

- **REV-02 (`MUST`) Modes**: `self` (same Bot and model as the reviewed session), `cross_bot` (one different Bot), `panel` (2–3 Bots in parallel; reports merged per lens; disagreements flagged `意见分歧`). Maximum 3 reviewers.
- **REV-03 (`MUST`) Built-in lenses**:

| Lens | 名称 | Checks |
| --- | --- | --- |
| `continuity` | 连贯性 | Character anchors, wardrobe, props, screen direction, timeline logic |
| `style_drift` | 风格漂移 | Output vs. locked Style DNA / effective `@风格` expression |
| `pacing` | 节奏 | ASL vs. target, 3-second hook, dead air (reuses `SBT-07`) |
| `dialogue` | 台词 | Voice consistency, length vs. duration (`cps_max`) |
| `structure` | 结构 | Beats, setups / payoffs, foreshadow ledger |
| `feasibility` | 可执行性 | Shot complexity vs. budget and provider capabilities |
| `compliance` | 合规 | Platform content policy risks |

- **REV-04 (`MUST`) Review templates** (`acp_review_templates`): `name`, `lens`, `prompt_template` (variables of `ZPA-06` plus `{{target_output}}`, `{{lenses}}`, `{{rubric}}`), `rubric_json` (criteria with weights, 1–5 scale), `builtin` (read-only, clone to customize), `version`.
- **REV-05 (`MUST`) Editable prompt injection**: `发起 Review` renders the chosen template (`POST /api/v1/acp/review-templates/{id}/preview`) into an inline prompt sheet above the composer. The director MAY edit freely before sending; the sent prompt is stored verbatim (scrubbed) on the review record.

### 11.3 Reviewer Isolation & Output Contract

- **REV-06 (`MUST`)**: Each reviewer runs in a **child session** (`kind: "review"`, `review_of_session_id`), seeded with the reviewed output snapshot (`scope.output_rev` / `scope.at_seq`). Reviewer policy defaults to `deny_mutating`; `ask_mutating` MAY be chosen; `allow_all` returns `403 policy_escalation_forbidden`. Reviews MUST NOT mutate the canvas.
- **REV-07 (`MUST`) Reviewer output**: a ```` ```review-report ```` fence (or a `review_report` `ui_block`) carrying `muweave.review/v1`:

```json
{
  "spec_version": "muweave.review/v1",
  "verdict": "request_changes",
  "summary": "节奏整体偏慢，S04 与 S09 的连贯性有断点。",
  "scores": [ { "lens": "pacing", "score": 2, "max": 5, "note": "ASL 3.9s，高于目标 2.8s" } ],
  "findings": [
    {
      "id": "f1",
      "lens": "continuity",
      "severity": "major",
      "title": "S04 雨伞颜色与 S03 不一致",
      "detail": "S03 为黑伞，S04 变为红伞。",
      "anchors": [ { "kind": "shot_code", "value": "S04" }, { "kind": "timecode", "value": "00:12.5" } ],
      "suggestion": "S04 改回黑伞，或在 S03 末加入换伞动作。"
    }
  ]
}
```

  `verdict ∈ {approve, request_changes, needs_discussion}`; `severity ∈ {blocker, major, minor, nit}`; `anchors[].kind ∈ {shot_code, timecode, block, quote, style}`. The server extracts the **last** report of the reviewer's final turn into `acp_reviews.report_json`; without one, the report is narrative-only with `verdict: "unknown"`.
- **REV-08 (`MUST`) `ReviewReportBlock`**: verdict recommendation pill, per-lens score bars, findings sorted by severity with anchors rendered as `MDR-06` chips, per-finding checkboxes, and `将选中发现转为修改意见` (`review.findings_to_composer`).

### 11.4 Director Verdict & Composer

- **REV-09 (`MUST`)**: `POST /api/v1/acp/sessions/{id}/verdict` with `decision: "approve" | "request_changes"`. Request-changes compiles the selected findings into an editable revision prompt in the pane composer; `dispatch_revision: true` sends it at once (T13 → T2), otherwise the session rests in `changes_requested` with the composer prefilled.
- **REV-10 (`MUST`) Always-present inline composer**: every pane keeps a composer bound to its session in all states except `archived` (shows `恢复会话以继续`). While running it queues (`SES-10`; `⌥↵` interrupts); while `waiting_permission` it queues and never auto-resolves the gate; while `reviewing` it reaches the work session, not the reviewers. Context chips, quick actions (`ZPA-08` rule 3) and `@风格` mentions work as in the Omnibar.
- **REV-11 (`SHOULD`) Checkpoint reviews**: on `checkpoint_ready`, `Review 阶段产出` reviews the snapshot up to the checkpoint `seq` while the work session keeps running; only `review_status` changes, never `lifecycle`. Its `发送修改意见` queues a prompt.
- **REV-12 (`MUST`) Verdict authority**: workspace setting `verdict_policy: human_only | allow_agents` (default `human_only`). Verdicts from MCP clients or `--agent`-mode CLI return `403 verdict_requires_human` (CLI exit `3`) under `human_only`. Every verdict records `decided_by ∈ {human, cli, mcp, agent}`; non-human approvals display `由外部 Agent 通过`.

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#0B0D11","primaryColor":"#1A1D24","primaryTextColor":"#F0F2F5","primaryBorderColor":"#4A505C","lineColor":"#8A919E","actorBkg":"#1A1D24","actorBorder":"#D99B26","actorTextColor":"#F0F2F5","signalColor":"#C9CED6","signalTextColor":"#E6E8EC","noteBkgColor":"#2A2418","noteTextColor":"#F3E3C3","noteBorderColor":"#D99B26","labelBoxBkgColor":"#1A1D24","labelBoxBorderColor":"#4A505C","labelTextColor":"#F0F2F5","loopTextColor":"#E6E8EC","activationBkgColor":"#2A2418","activationBorderColor":"#D99B26","fontFamily":"Inter, PingFang SC, sans-serif"}}}%%
sequenceDiagram
  participant D as 导演
  participant P as SessionPane
  participant API as /api/v1/acp
  participant W as Work session
  participant R as Review child
  W-->>P: lifecycle ready_for_review (rev 3)
  P->>D: ReviewBar · 发起 Review
  D->>P: lenses pacing + continuity, edit prompt
  P->>API: POST /sessions/{id}/review (cross_bot)
  API->>R: spawn kind=review, policy deny_mutating
  API-->>P: 202 review + lifecycle reviewing
  R-->>API: review-report fence
  API-->>P: review_report event · report_ready
  D->>P: select f1 f3 · 发送修改意见
  P->>API: POST /sessions/{id}/verdict request_changes, dispatch_revision
  API->>W: prompt (revision) · running
  W-->>P: ready_for_review (rev 4)
```

---

## 12. Floating Omnibar & Multi-Agent Context Broadcast (`OMNI`)

- **OMNI-01 (`MUST`)**: The Omnibar is `AgentFloatingDock` in multi-target mode, mounted by `AgentCommandDock`. Targets, context chips and drafts live in `AgentRuntimeProvider` shared state, so morphing to Sidebar or Floating preserves them (`AUI-02`).
- **OMNI-02 (`MUST`) Context harvesters**: each page registers a harvester in `web/src/adapters/agent/harvesters/<page>.ts` that converts the current selection into chips:

| Page | Chip kinds |
| --- | --- |
| `/home` | `series`, `episode` |
| `/script` | `script_block` (doc + range + excerpt), `script_doc` |
| `/bible` | `bible_entity` (character, world, prop, voice anchor) |
| `/styles` | `style` (`@handle@version` or blend expression) |
| `/storyboard` | `shot`, `shot_range` (`S03–S07`), `storyboard_rows` |
| `/timeline` | `timeline_range` (in/out timecodes), `track_clip` |
| `/assets` | `asset` (MIME-aware thumbnail), `asset_folder` |
| `/loom` | `pipeline_node`, `pipeline_run` |
| `/agents` | `session_output` (turn or block), `review_finding` |
| `/telemetry` | `retention_window` (time range with drop-off), `metric` |

- **OMNI-03 (`MUST`) `ContextChip`** (references, not copies):

```json
{ "id": "chip_1", "kind": "shot", "ref": { "type": "shot", "id": "shot_8b21", "version": 12 }, "label": "S07 · 雨巷回眸", "preview": { "thumb_asset_id": "ast_91", "excerpt": "MCU · 50mm · 2.5s" }, "source_page": "storyboard", "est_tokens": 180, "pinned": false }
```

  Ranges use `ref.range` (`{start, end}` in characters for scripts, seconds for timeline). The server resolves references at dispatch time under workspace scope.
- **OMNI-04 (`MUST`) Harvest gestures**: `⌘⇧J` adds the current selection as chips and focuses the Omnibar; drag-and-drop of any selectable item onto the Omnibar; context menu `加入 Agent 上下文`; the Markdown micro-toolbar `发到…` (`MDR-04`). `⌫` in an empty composer removes the last chip (undo toast).
- **OMNI-05 (`MUST`) Chip tray**: ≤ 12 chips (`+N` overflow popover); a token meter backed by `POST /api/v1/acp/context/resolve` shows estimated tokens vs. the smallest target context budget; over-budget chips show `将截断`.
- **OMNI-06 (`MUST`) Target selector**: a `发送给` chip row opens a picker — by click, by typing `>` or `》` as the first character (since `@` is reserved for `@风格`), or by `Tab` from an empty composer. Groups: `导演副驾` (Copilot) · `Bot` (spawns a new session; optional model) · `进行中的会话` · `已固定`. Default target: the page's single active target (Copilot unless the director picked otherwise). Multiple targets MUST never be pre-selected (`ZP-09`); the last explicit choice persists per page.
- **OMNI-07 (`MUST`) Send semantics**: `↵` sends to the selected target set; the button reads `发送` or `发送给 3 个目标`. An inline confirm (`确认发送 · 约 $1.20`, second `↵` or click) is required when new sessions ≥ 3 **or** the estimate ≥ the workspace `broadcast_confirm_threshold_usd` (default `0.50`). Never a modal.
- **OMNI-08 (`MUST`) Broadcast rules** (wire in §13.3):
  1. Validation is all-or-nothing by default: any invalid target fails the request with per-target errors unless `allow_partial: true`.
  2. Caps: ≤ 8 targets, ≤ 6 new sessions, ≤ 12 context items, resolved context ≤ 48 KiB; ≤ 10 broadcasts per minute per workspace (`429 broadcast_rate_limited`).
  3. Idempotency: `client_request_id` replays the original response for 10 minutes.
  4. `mode: "partition"` distributes context items across targets (`per_item`, `round_robin`, `explicit`) — used by `SBT-09`. Sessions spawned by a partition carry `kind: "dispatch"` so the rail can group them.
  5. Copilot targets return `status: "client_dispatch"` with the resolved prompt and context; the client streams them through the existing `POST /api/v1/assistant/messages` so all targets receive identical content.
  6. Every spawned or prompted session gets the broadcast's `group_id`.
- **OMNI-09 (`MUST`) Receipt strip**: after sending, the Omnibar shows one pill per target — avatar, lifecycle dot, progress ring, single-line streaming preview — plus `在任务舱展开`. Pills open their pane directly; Copilot pills open the Dock chat.
- **OMNI-10 (`MUST`) Expand into Mission Control**: `在任务舱展开` (`⌘⇧↵` while the strip is visible) navigates to `/agents → missions` and places the group: 1 session → 1-Up, 2 → 2-Up, 3–4 → 4-Up, more → 4-Up plus the rail (`MSC-05` rules).
- **OMNI-11 (`MUST`) Keyboard**:

| Keys | Action |
| --- | --- |
| `⌘J` | Focus / toggle the Omnibar (existing) |
| `⌘⇧J` | Add current selection as context chips |
| `>` / `》` at position 0 | Open the target picker |
| `↵` / `⇧↵` | Send / newline |
| `⌥↵` | Send with `delivery: "interrupt"` to running sessions |
| `⌥1`–`⌥9` | Quick actions (`ZPA-08`) |
| `⌘⇧↵` | Expand the latest broadcast into Mission Control |
| `Esc` | Layered: picker → receipts → collapse Dock |

- **OMNI-12 (`MUST`) HITL across fan-out**: every target session enforces its own permission policy; a broadcast MAY tighten policy (`deny_mutating` > `ask_mutating` > `allow_all`) but never loosen it (`403 policy_escalation_forbidden`).

---

## 13. HTTP / SSE Wire Contracts (`WIRE`)

### 13.1 Conventions

- **WIRE-01 (`MUST`)**: JSON keys are `snake_case`; arrays are never `null` (`[]`); timestamps are RFC 3339 UTC; money is `*_usd` (number); unknown numbers are `null`, never `0`.
- **WIRE-02 (`MUST`)**: Errors use the existing envelope `{ "error": code, "code": code, "message": "…", "recovery_hint"?: "…" }` (`internal/api/server.go: writeError`), scrubbed by `RedactText` + `RedactBearerTokens`.
- **WIRE-03 (`MUST`)**: New IDs use `domain.NewPrefixedID`: `acpg_` groups, `acpb_` broadcasts, `acpr_` reviews, `acprt_` review templates, `qact_` quick actions, `acpn_` annotations, `tune_` tune presets, `sbc_` storyboard commits (sessions stay `acps_`, Bots `agent_`, permissions `perm_`).

### 13.2 Endpoint Catalogue (all additive)

| Method & path | Purpose | Success | Notable errors |
| --- | --- | --- | --- |
| `PATCH /api/v1/acp/sessions/{id}` | `title`, `labels`, `pinned`, `budget_usd` | 200 `{session}` | 404 `session_not_found` |
| `POST /api/v1/acp/sessions/{id}/prompt` | **extended** with `delivery` | 202 (unchanged shape) | 409 `prompt_queue_full` |
| `POST /api/v1/acp/sessions/{id}/fork` | Fork (`SES-11`) | 201 `{session, stream_url}` | 404, 400 `invalid_request` |
| `POST /api/v1/acp/sessions/{id}/archive` · `/unarchive` | T14 / T15 | 200 `{session}` | 409 `invalid_lifecycle_transition` |
| `POST /api/v1/acp/sessions/broadcast` | Multi-target dispatch (`OMNI-08`) | 202 `{broadcast_id, group_id, receipts, …}` | 400 `broadcast_fanout_exceeded`, 403 `policy_escalation_forbidden`, 429 `broadcast_rate_limited` |
| `POST /api/v1/acp/sessions/{id}/review` | Start a review (`REV-02`) | 202 `{review, review_sessions, session}` | 409 `review_not_allowed`, 409 `session_busy`, 403 `policy_escalation_forbidden` |
| `POST /api/v1/acp/sessions/{id}/review/cancel` | T11 | 200 `{review, session}` | 409 |
| `POST /api/v1/acp/sessions/{id}/verdict` | Director verdict (`REV-09`) | 200 `{session, review}` | 403 `verdict_requires_human`, 409 |
| `GET /api/v1/acp/reviews/{id}` | Review record + report | 200 `{review}` | 404 `review_not_found` |
| `GET /api/v1/acp/groups/{id}` | Group + member sessions + compare metrics | 200 `{group, sessions, compare}` | 404 `group_not_found` |
| `POST /api/v1/acp/groups/{id}/adopt` | Adopt winner (`MSC-09`) | 200 `{group, sessions}` | 409 |
| `GET /api/v1/acp/streams?session_ids=a,b&cursor=a:12,b:40` | Multiplexed SSE (`WIRE-07`) | 200 `text/event-stream` | 400 (> 16 ids) |
| `POST /api/v1/acp/context/resolve` | Chip resolution + token estimate | 200 `{items, est_tokens_total}` | 403 `forbidden_workspace` |
| `GET/PUT /api/v1/acp/sessions/{id}/annotations[/{key}]` | Task checks, block drafts, closure stamps | 200 | 404 |
| `GET/POST /api/v1/acp/quick-actions` | List (`?page=&selection_kind=&include_builtin=`) / create | 200 / 201 | 400 `template_variable_unknown`, 409 `hotkey_conflict` |
| `PUT/DELETE /api/v1/acp/quick-actions/{id}` | Update (requires `version`) / delete | 200 | 409 `version_conflict`, 403 `builtin_quick_action_read_only` |
| `PUT /api/v1/acp/quick-actions/order` | Reorder `{ids}` | 200 | 400 |
| `POST /api/v1/acp/quick-actions/{id}/clone` · `/preview` · `/run` | Clone / server-side expansion / dispatch via broadcast | 201 / 200 / 202 | 400 `template_context_missing` |
| `GET /api/v1/acp/quick-actions/export` · `POST /api/v1/acp/quick-actions/import` | Pack I/O (`ZPA-09`) | 200 | 400 `pack_invalid`, `secret_detected`, `host_path_detected`, `banned_copy_detected` |
| `GET/POST /api/v1/acp/review-templates`, `PUT/DELETE /{id}`, `POST /{id}/clone`, `POST /{id}/preview` | Review templates | 200 / 201 | 404 `review_template_not_found` |
| `GET/POST /api/v1/presets/tune`, `DELETE /api/v1/presets/tune/{id}` | Tune presets (next to `/api/v1/presets/prompts`) | 200 / 201 | 409 duplicate name |
| `POST /api/v1/episodes/{id}/storyboard/commit` | Dry-run / apply (`SBT-08`) | 200 | 409 `storyboard_commit_conflict`, 404 `episode_not_found` |
| `POST /api/v1/episodes/{id}/storyboard/commits/{commit_id}/revert` | Revert a commit | 200 | 409 `commit_not_revertible` |

### 13.3 Key Schemas

**Broadcast request / response**

```json
{
  "client_request_id": "c8f1e2a4-…",
  "prompt": "检查这三镜的连贯性：{{selection}}",
  "prompt_is_template": true,
  "quick_action_id": "",
  "targets": [
    { "kind": "copilot" },
    { "kind": "bot", "agent_id": "agent_storyboard_director", "model": "claude-sonnet-5-5" },
    { "kind": "bot", "agent_id": "agent_qc_editor" },
    { "kind": "session", "session_id": "acps_7f3a9c", "delivery": "queue" }
  ],
  "context_items": [ { "kind": "shot", "ref": { "type": "shot", "id": "shot_8b21" } } ],
  "mode": "same_prompt",
  "partition": null,
  "group": { "kind": "broadcast", "title": "S05–S07 连贯性" },
  "series_id": "series_rain",
  "episode_id": "ep_03",
  "permission_policy": "ask_mutating",
  "allow_partial": false,
  "dry_run": false
}
```

```json
{
  "broadcast_id": "acpb_51c0",
  "group_id": "acpg_a9e2",
  "receipts": [
    { "target": { "kind": "copilot" }, "status": "client_dispatch", "resolved_prompt": "检查这三镜的连贯性：…", "context_items": [] },
    { "target": { "kind": "bot", "agent_id": "agent_storyboard_director" }, "status": "spawned", "session_id": "acps_c11d", "stream_url": "/api/v1/acp/sessions/acps_c11d/stream", "estimated_cost_usd": 0.12 },
    { "target": { "kind": "bot", "agent_id": "agent_qc_editor" }, "status": "spawned", "session_id": "acps_c11e", "stream_url": "/api/v1/acp/sessions/acps_c11e/stream", "estimated_cost_usd": null },
    { "target": { "kind": "session", "session_id": "acps_7f3a9c" }, "status": "queued", "queue_position": 1 }
  ],
  "resolved_context": { "items": [ { "id": "chip_1", "kind": "shot", "label": "S07 · 雨巷回眸", "est_tokens": 180, "truncated": false } ], "est_tokens_total": 540 },
  "estimated_cost_usd": null
}
```

  Receipt `status ∈ {spawned, prompted, queued, client_dispatch, rejected}`; rejected receipts carry `error: {code, message}`. `partition` (for `mode: "partition"`): `{ "item_kinds": ["storyboard_row"], "strategy": "per_item" | "round_robin" | "explicit", "assignment": { "<agent_id>": ["<item_id>"] } }`.

**Review request**

```json
{
  "mode": "cross_bot",
  "reviewers": [ { "agent_id": "agent_qc_editor", "model": "" } ],
  "lenses": ["pacing", "continuity"],
  "template_id": "acprt_builtin_pacing",
  "prompt": "（可编辑）请以节奏与连贯性两个维度审阅第 3 版分镜……",
  "scope": { "output_rev": 3, "at_seq": 0, "block_ids": [] },
  "policy": "deny_mutating",
  "client_request_id": "5b7d…"
}
```

**Verdict request**

```json
{ "decision": "request_changes", "review_id": "acpr_77a1", "finding_ids": ["f1", "f3"], "note": "保持雨夜色调", "dispatch_revision": true, "revision_prompt": "请按以下意见修改第 3 版：……", "delivery": "queue" }
```

**Storyboard commit request / response**

```json
{
  "client_request_id": "0f3c…",
  "mode": "append",
  "insert_after_shot_id": "",
  "rows": [ { "row_id": "r1", "shot_code": "S01", "duration_sec": 1.8, "shot_size": "ECU", "lens": "85mm", "camera_motion": "static", "visual": "雨滴砸在霓虹招牌上", "dialogue_line": "", "speaker": "", "sfx_cue": "雨声渐强", "style_ref": "@ink-cyber-noir@v1.2" } ],
  "source": { "session_id": "acps_c11d", "block_id": "blk_scene2_board", "block_rev": 2 },
  "plan_token": "",
  "dry_run": true
}
```

```json
{
  "commit_id": "",
  "dry_run": true,
  "plan_token": "sha256:6a1f…",
  "episode_id": "ep_03",
  "plan": [
    { "row_id": "r1", "action": "create", "final_code": "S13", "shot_id": "" },
    { "row_id": "r2", "action": "update", "shot_id": "shot_7c", "final_code": "S07", "changes": [ { "field": "duration_sec", "from": 3.0, "to": 2.4 } ] }
  ],
  "totals": { "create": 8, "update": 3, "unchanged": 1, "conflict": 0 },
  "duration_delta_sec": 21.6,
  "retention_diag_before": { "hook_3s_score": 61, "avg_shot_length_sec": 3.4, "dead_air_warnings": 2, "cliffhanger_score": 70, "notes": [] },
  "retention_diag_after": { "hook_3s_score": 74, "avg_shot_length_sec": 2.9, "dead_air_warnings": 0, "cliffhanger_score": 70, "notes": [] },
  "cli_command": "muweave episode storyboard-commit ep_03 --from - --mode append"
}
```

### 13.4 SSE

- **WIRE-05 (`MUST`)**: The per-session stream (`GET /api/v1/acp/sessions/{id}/stream`, unchanged framing `id: <seq>` / `event: <type>` / `data: <json>`) adds the event types of `SES-06`:

```text
id: 57
event: progress
data: {"id":"acpev_57","session_id":"acps_7f3a9c","seq":57,"type":"progress","progress_pct":60,"current_step":"细化 S05–S08 运镜","step_index":3,"step_total":5,"timestamp":"2026-12-10T08:01:12Z"}

id: 58
event: usage
data: {"id":"acpev_58","session_id":"acps_7f3a9c","seq":58,"type":"usage","tokens_in":12400,"tokens_out":3100,"cost_usd":0.42,"timestamp":"2026-12-10T08:01:13Z"}
```

- **WIRE-06 (`MUST`)**: Global EventHub events (via `/api/v1/events/stream`): `acp.session.updated` (session summary: lifecycle, progress, review status, telemetry, pending permission count), `acp.group.updated`, `acp.review.updated`, `acp.quick_actions.changed`, `storyboard.committed`, `storyboard.commit_reverted`. All pass `auth.FilterEventForScope`.
- **WIRE-07 (`MUST`) Multiplexed stream**: `GET /api/v1/acp/streams?session_ids=<≤16 ids>&cursor=<id:seq,…>`; frames use `id: <session_id>:<seq>` and carry `session_id` in `data`. On reconnect the client rebuilds `cursor` from the last seen seq per session (a single `Last-Event-ID` cannot represent several sessions). Heartbeats follow the existing 15 s interval. Changing the visible pane set re-subscribes with cursors after a 250 ms debounce.

### 13.5 Error Code Catalogue

| Code | HTTP | CLI exit |
| --- | --- | --- |
| `invalid_request`, `template_variable_unknown`, `template_context_missing`, `broadcast_fanout_exceeded`, `pack_invalid`, `secret_detected`, `host_path_detected`, `banned_copy_detected` | 400 | 2 |
| `forbidden_workspace`, `builtin_quick_action_read_only`, `policy_escalation_forbidden`, `verdict_requires_human` | 403 | 3 |
| `session_not_found`, `group_not_found`, `review_not_found`, `review_template_not_found`, `quick_action_not_found`, `episode_not_found` | 404 | 4 |
| `version_conflict`, `invalid_lifecycle_transition`, `session_busy`, `review_not_allowed`, `prompt_queue_full`, `hotkey_conflict`, `storyboard_commit_conflict`, `commit_not_revertible` | 409 | 5 |
| `broadcast_rate_limited` | 429 | 5 |
| `waiting_permission` (incl. `budget_extension`) | 202 + state | 6 |
| `acp_runtime_error` | 502 | 7 |

---

## 14. OLTP Schema (SQLite / PostgreSQL, CGO-free) (`DB`)

- **DB-01 (`MUST`)**: Models live in `internal/storage/oltp/models_v10_studio.go` and migrate through GORM `AutoMigrate` on the pure-Go `glebarez/sqlite` driver and on PostgreSQL. No CGO, no raw dialect-specific DDL except the partial unique index noted below (supported by both SQLite ≥ 3.8 and PostgreSQL).
- **DB-02 (`MUST`) Additive `acp_sessions` columns**: `lifecycle` (32, idx), `prev_lifecycle` (32), `stop_reason` (32), `kind` (16, default `work`, idx), `model` (128), `profile_version` (bigint), `progress_pct` (nullable int), `current_step` (255), `step_index` (int), `step_total` (int), `review_status` (32, idx), `latest_review_id` (64), `output_rev` (int, default 0), `pinned` (bool, idx), `archived_at` (nullable, idx), `labels_json` (JSON), `parent_session_id` (64, idx), `fork_point_seq` (bigint), `group_id` (64, idx), `compare_slot` (4), `adopted` (bool), `review_of_session_id` (64, idx), `tokens_in` / `tokens_out` (nullable bigint), `budget_usd` (nullable float), `started_at`, `first_token_at` (nullable), `last_activity_at` (idx), `active_ms` (bigint), `queued_prompts_json` (JSON, ≤ 5 entries).
- **DB-03 (`MUST`) Additive `acp_agent_profiles` columns**: `avatar_json`, `model_options_json`, `capabilities_json`, `default_review_lenses_json` (JSON), `budget_usd_default` (nullable float). The existing `version` column is exposed on the wire.
- **DB-04 (`MUST`) New tables**:

| Table | Columns (types abbreviated) | Indexes / constraints |
| --- | --- | --- |
| `acp_session_groups` | `id` pk · `workspace_id` · `kind` (broadcast/compare/dispatch/review) · `title` · `prompt_digest` · `quick_action_id` · `winner_session_id` · `created_by` (human/cli/mcp/agent) · `created_at` · `updated_at` | (`workspace_id`, `created_at`) |
| `acp_broadcasts` | `id` pk · `workspace_id` · `group_id` · `client_request_id` · `request_digest` · `receipts_json` · `created_at` | unique (`workspace_id`, `client_request_id`); rows pruned after 24 h |
| `acp_reviews` | `id` pk · `workspace_id` · `session_id` · `mode` · `lenses_json` · `template_id` · `prompt` (text, scrubbed) · `scope_output_rev` · `scope_at_seq` · `reviewer_session_ids_json` · `status` · `report_json` · `verdict_recommendation` · `director_decision` · `director_note` · `decided_by` · `decided_at` · `created_at` · `completed_at` | (`session_id`, `created_at`), (`workspace_id`, `status`) |
| `acp_review_templates` | `id` pk · `workspace_id` · `name` · `lens` · `description` · `prompt_template` · `rubric_json` · `builtin` · `enabled` · `version` · timestamps | unique (`workspace_id`, `name`) |
| `acp_quick_actions` | `id` pk · `workspace_id` · `label` · `icon` · `prompt_template` · `scope_json` · `targets_json` · `expected_output` · `hotkey` (nullable) · `sort_order` · `visibility` · `billable` · `confirm` · `builtin` · `enabled` · `version` · timestamps | unique (`workspace_id`, `label`); **partial** unique (`workspace_id`, `hotkey`) `WHERE hotkey IS NOT NULL` |
| `acp_session_annotations` | `id` pk · `workspace_id` · `session_id` · `anchor` (event or block id) · `kind` (task_check/block_draft/closure_result/bookmark) · `key` · `value_json` · `updated_at` | unique (`session_id`, `anchor`, `kind`, `key`) |
| `tune_presets` | `id` pk · `workspace_id` · `form_kind` · `name` · `values_json` · `builtin` · timestamps | unique (`workspace_id`, `form_kind`, `name`) |
| `storyboard_commits` | `id` pk · `workspace_id` · `episode_id` · `mode` · `source_session_id` · `source_block_id` · `source_block_rev` · `plan_token` · `plan_json` (created ids + before-images) · `status` (applied/reverted) · `created_at` · `reverted_at` | (`episode_id`, `created_at`) |

- **DB-05 (`MUST`)**: Workspace backup (`muweave.backup/v1`) includes the new tables with workspace filtering; `acp_broadcasts` MAY be excluded (ephemeral). Every JSON column passes `acp.SanitizeAny` before persistence.

---

## 15. CLI Parity (`CLI`)

- **CLI-01 (`MUST`)**: New commands follow `SPEC-CLI.md` (dual-track output, `muweave.cli/v1` envelope, canonical exit codes). They MUST NOT add new `--agent <id>` selector flags — `--agent` doubles as the global KV output switch (`bindAgentSelector` in `internal/cli/cmd_v08_acp.go`). Use `--to`, `--bot` and `--reviewer`.

| Command | Key flags | Notes |
| --- | --- | --- |
| `muweave acp sessions list` | **new** `--lifecycle <state>`, `--pinned`, `--archived`, `--group <id>`, `--kind work\|review` | Existing `--status` keeps legacy values |
| `muweave acp sessions fork <id>` | `--at-seq N`, `--bot <id>`, `--model <m>`, `--title`, `--prompt <text\|->` | |
| `muweave acp sessions pin\|unpin\|archive\|unarchive <id>` | — | exit 5 on illegal transition |
| `muweave acp prompt <session_id>` | `--prompt <text\|->`, `--interrupt`, `--wait` | Prompts an existing session |
| `muweave acp broadcast` | `--to copilot,bot:<id>[@model],session:<id>`, `--prompt <text\|->`, `--context shot:<id>,style:@handle,asset:<id>,…`, `--mode same_prompt\|partition`, `--partition per_item\|round_robin`, `--compare`, `--policy`, `--dry-run`, `--wait`, `--timeout` | `copilot` receipts are executed by the CLI through the assistant endpoint |
| `muweave acp review <session_id>` | `--mode self\|cross_bot\|panel`, `--reviewer <id>` (repeatable), `--lens a,b`, `--template <id>`, `--prompt <text\|->`, `--wait` | |
| `muweave acp verdict <session_id>` | `--approve` \| `--request-changes`, `--review <id>`, `--finding f1,f2`, `--note`, `--dispatch`, `--revision-prompt <text\|->` | exit 3 under `human_only` in `--agent` mode |
| `muweave acp groups show <id>` · `groups adopt <id> --winner <session_id> [--archive-others]` | — | |
| `muweave acp quick-actions list\|show\|create\|update\|delete\|reorder\|clone\|preview\|run\|export\|import` | `create`: `--label`, `--template\|--template-file`, `--icon`, `--pages`, `--selection-kinds`, `--targets active\|ask\|fixed`, `--bot` (repeatable), `--expected-output`, `--hotkey alt+1`, `--billable`, `--confirm`; `update` requires `--version`; `import <file\|-> --mode merge\|replace --dry-run` | |
| `muweave acp review-templates list\|show\|create\|update\|delete\|clone` | — | |
| `muweave episode storyboard-commit <episode_id>` | `--from <file.md\|file.json\|->`, `--mode append\|insert_after\|merge_by_code`, `--after <shot_id_or_code>`, `--dry-run`, `--plan-token <t>` | Accepts ```` ```storyboard ```` fences or raw GFM tables |
| `muweave episode storyboard-revert <episode_id> <commit_id>` | — | exit 5 when not revertible |

- **CLI-02 (`MUST`) `--wait` exit semantics** (`broadcast`, `review`, `prompt`, `quick-actions run`): wait until every involved session rests (`ready_for_review`, `idle`, `failed`, `approved`, `changes_requested`, or `reviewing` + `report_ready`). Exit `6` if any session is `waiting_permission` (with `recovery_hint` = `muweave acp approve …`), `7` if any failed with `acp_runtime_error`, else `0`. `--json` always carries every receipt.

---

## 16. MCP Parity (`MCP`)

- **MCP-01 (`MUST`) Baseline reconciliation**: today the server advertises **15** `compact` tools and **96** `full` tools (`internal/mcp/v08_skills_in_mcp_test.go`, `v09_*_test.go`). `SPEC-MCP-AND-SKILLS.md` still says 14 / 68 and `web/src/types/api.ts` `DEFAULT_MCP_TOOL_COUNTS.full` says 74 — pre-existing drift that Phase 3 fixes in owned paths.
- **MCP-02 (`MUST`) `compact` (stays 15 tools)**: `muweave_acp` gains ops `sessions_list`, `session_prompt`, `session_fork`, `session_archive`, `broadcast`, `review`, `verdict`, `group_get`, `group_adopt`, `quick_actions_list`, `quick_action_run`; `muweave_storyboard` gains `storyboard_commit`, `storyboard_revert`.
- **MCP-03 (`MUST`) `full` (+13 atomic tools → 109)**: `acp_sessions_list`, `acp_session_prompt`, `acp_session_fork`, `acp_session_archive` (with `unarchive: bool`), `acp_broadcast`, `acp_session_review`, `acp_session_verdict`, `acp_group_get`, `acp_group_adopt`, `acp_quick_actions_list`, `acp_quick_action_run` (`dry_run: true` = preview), `storyboard_commit`, `storyboard_revert`. Compact-profile atomic dispatch accepts all 13 (`SPEC-MCP-AND-SKILLS.md §2.3`).
- **MCP-04 (`MUST`)**: Quick-action **CRUD** stays human-owned (HTTP + CLI only); MCP can list and run. `acp_session_verdict` obeys `REV-12`.
- **MCP-05 (`MUST`) Resources**: static `muweave://acp/sessions/active` (Level-0 summary of ≤ 100 non-archived sessions) and `muweave://acp/quick-actions`; templates `muweave://acp/sessions/{id}/transcript` (scrubbed Markdown, 64 KiB cap with `truncated`) and `muweave://acp/reviews/{id}` (report JSON).
- **MCP-06 (`SHOULD`) Prompts**: `review:<lens>` for the seven built-in lenses and `review:custom/<name>` for workspace templates — exposed only when `ExposeSkills != none`, so the `none` mode keeps exactly the 4 legacy prompts.
- **MCP-07 (`MUST`)**: Every mutating v1.0 MCP call records a scrubbed `agent_activity_events` row so the Studio Dock lights up (`SPEC-MCP-AND-SKILLS.md §4` pattern).

---

## 17. Security & Privacy (`SEC`, `GSEC`)

| Global invariant | v1.0 application |
| --- | --- |
| **SEC-01** Zero plaintext secrets | Template expansion, review prompts, broadcast context, packs, annotations and transcripts pass `cred.Redactor` + `publicdata.Text`; packs with secrets are rejected (`ZPA-09`) |
| **SEC-02** Zero host paths | Chips, transcripts, receipts, exported SVG/CSV/JSON and Bot packs carry logical paths and basenames only |
| **SEC-03** Global skills read-only | Review templates and quick actions never write outside OLTP; skill mounts in forks keep logical paths |
| **SEC-04** HITL governance | Fan-out never loosens policy (`OMNI-12`); reviewers default to `deny_mutating` (`REV-06`); budget gates reuse permission requests (`SES-12`) |
| **SEC-05** Backward compatibility | §0.1 promise; legacy `status` derivation (`SES-02`) |

- **GSEC-01 (`MUST`)**: `ui_block` payloads are sanitized server-side (`GEN-04`) and rendered without `dangerouslySetInnerHTML` (`MDR-01`, `MMD-06`).
- **GSEC-02 (`MUST`)**: Mermaid: zero network, SVG allowlist, deterministic ids, BCB recoloring (`MMD-06`–`MMD-14`).
- **GSEC-03 (`MUST`)**: Templates are expanded server-side from references within the caller's workspace; client-supplied rendered text is never trusted for `/run`.
- **GSEC-04 (`MUST`)**: Broadcast caps, idempotency and rate limits (`OMNI-08`).
- **GSEC-05 (`MUST`)**: AI verdicts require explicit workspace opt-in (`REV-12`).
- **GSEC-06 (`MUST`)**: Packs are data-only: no executable content, icon allowlist, copy lint, size caps.
- **GSEC-07 (`MUST`)**: Storyboard commits are atomic, plan-token guarded and revertible with before-images (`SBT-08`).
- **GSEC-08 (`MUST`)**: Panes never share DOM ids (`deterministicIDSeed`), and Mermaid `<style>` rules stay scoped to their diagram root.
- **GSEC-09 (`MUST`)**: Telemetry (tokens, cost) is stored without prompt bodies in logs; `acp.session.updated` summaries never include message text.
- **GSEC-10 (`MUST`)**: `POST /api/v1/acp/context/resolve` returns previews ≤ 280 characters per chip; full bodies are only expanded inside the server-side dispatch.

---

## 18. Performance & Reliability Budgets (`PERF`)

| ID | Budget | Measured by |
| --- | --- | --- |
| PERF-01 | Web entry chunk grows ≤ 45 KiB gzip vs. v0.9; `mermaid` never appears in the entry chunk graph | Vite build manifest check (Phase 4) |
| PERF-02 | First Mermaid render (50-node flowchart, warm chunk) p95 ≤ 900 ms; theme re-render ≤ 300 ms | agent-ui benchmark test + browser trace |
| PERF-03 | Four concurrent streams at 50 events/s total keep INP ≤ 200 ms with no long task > 100 ms (store updates batched per animation frame) | Real Chrome trace, scenario S1 |
| PERF-04 | Storyboard grid: keyboard move ≤ 16 ms, cell commit ≤ 50 ms, pacing recompute ≤ 8 ms at 500 rows | Vitest micro-benchmarks |
| PERF-05 | Markdown: 20,000-character message parse ≤ 30 ms; TOC update ≤ 4 ms per delta | Vitest micro-benchmarks |
| PERF-06 | ≤ 2 `EventSource` connections per Studio tab | DOM/network assertion, scenario S1 |
| PERF-07 | Broadcast to 8 targets returns 202 in ≤ 400 ms (spawn is async) | Go benchmark test |
| PERF-08 | Multiplex reconnect resumes every pane without gaps or duplicate seqs | Go + web integration test |

---

## 19. 4-Phase Herdr Codex Execution & Verification Blueprint

Phases follow the delivery-phase contract: exactly one PHASE per task (`CONTRACT`, `BACKEND`, `FRONTEND`, `INTEGRATION`), phase-local write scope, contract-derived mocks, and explicit-only integration. Each lane runs in its own Herdr worktree with non-overlapping file leases. Phase status is one of `PHASE_PASS`, `PHASE_FAIL`, `BLOCKED`, `INTEGRATION_PENDING`.

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#0B0D11","primaryColor":"#1A1D24","primaryTextColor":"#F0F2F5","primaryBorderColor":"#4A505C","lineColor":"#8A919E","secondaryColor":"#1F2A24","tertiaryColor":"#2A2018","clusterBkg":"#14171C","clusterBorder":"#2E333D","edgeLabelBackground":"#121419","fontFamily":"Inter, PingFang SC, sans-serif"}}}%%
flowchart LR
  C["Phase 1 · CONTRACT<br/>types · fixtures · stubs · mocks<br/>tag contract-v10.0"]
  subgraph BE["Phase 2 · BACKEND"]
    B1["B1 ACP core"]
    B3["B3 Storyboard commit"]
    B2["B2 API · CLI · MCP"]
  end
  subgraph FE["Phase 3 · FRONTEND"]
    F1["F1 agent-ui renderers"]
    F3["F3 Design system v2 · quick actions · harvesters"]
    F2["F2 Mission Control · Omnibar"]
  end
  I["Phase 4 · INTEGRATION<br/>merge · real Chrome QA · evidence"]
  C --> B1 & B3 & F1 & F3
  B1 --> B2
  B3 --> B2
  F1 --> F2
  F3 --> F2
  B2 --> I
  F2 --> I
```

### 19.1 Phase 1 — CONTRACT

| Item | Value |
| --- | --- |
| Agent tier | One high-tier design instance in plan mode (`claude --model opus --permission-mode plan` or `agy gemini-4-neon-high --mode plan`) |
| Owned paths | `internal/acp/v10_types.go` (new types, interfaces, error sentinels), additive edits to `internal/acp/types.go`; `packages/agent-ui/src/core/types.ts` (additive); `packages/agent-ui/src/index.ts` (final v1.0 exports); typed stubs for every new component (`packages/agent-ui/src/renderers/*`, `surfaces/*`, `primitives/*` — rendering `null` with final props); `web/src/types/api.ts` (v1.0 section); `internal/api/testdata/v10/*.json` and `web/src/test/fixtures/v10/*.json` (golden wire fixtures); `web/src/mocks/v10/**` (contract-derived network mocks); `packages/agent-ui/src/test/fixtures/{mermaid,fences}/**` |
| Forbidden | Any behavior implementation; `web/src/views/**`; `internal/api/v10_*.go` handlers |
| Deliverables | Frozen types for every §13 schema; Go ↔ TS fixture parity test; stubs compile; contract tag `contract-v10.0` |
| Gate | `go build ./... && go vet ./...` · `go test ./internal/acp/... -run TestV10ContractFixtures` · `cd packages/agent-ui && npm run typecheck` · `cd web && npm run typecheck` · `git diff --check` |

### 19.2 Phase 2 — BACKEND (contract read-only)

Workers: low-tier coding agents (`codex gpt-6.2-sol` medium effort, `pi/auto:low`, or `agy gemini-4-hydrogen-medium`).

| Lane | Owned paths | Tests |
| --- | --- | --- |
| **B1 ACP core** | `internal/acp/{lifecycle,broadcast,review,quickactions,template,multiplex}.go`, `internal/acp/service.go` (lifecycle hooks only), `internal/storage/oltp/{models,repo}_v10_studio.go` | `internal/acp/v10_*_test.go` (FSM table test covering T1–T16 and every illegal transition, legacy-status derivation, budget gate, queue/interrupt, template caps & scrubbing), `internal/storage/oltp/v10_studio_test.go` (SQLite + PostgreSQL when `MUWEAVE_TEST_PG` is set) |
| **B3 Storyboard commit** | `internal/drama/storyboard_commit.go`, `internal/drama/storyboard_commit_test.go`, `internal/mcp/v10_storyboard.go` (tool definitions exported as a function) | Plan/apply/revert, plan-token conflict, before-image revert, alias parsing, duration grammar |
| **B2 Surfaces** (after B1, B3 merge) | `internal/api/v10_studio.go`, `internal/api/v10_storyboard_commit.go`, `internal/api/v10_*_test.go`, `internal/cli/cmd_v10_acp.go`, `internal/cli/cmd_v10_storyboard.go`, `internal/cli/cmd_v10_test.go`, `internal/mcp/v10_studio.go`, `internal/mcp/catalog/{definitions,profiles}.go`, `internal/mcp/v10_studio_test.go`, `internal/app/**` wiring | Golden JSON for every endpoint, SSE framing incl. multiplex cursors, error → exit-code table, MCP counts 15 / 109, CSP Report-Only header on SPA routes |

Gate (every lane): `go vet ./... && go test -race -count=1 ./...` and `CGO_ENABLED=0 go build ./cmd/muweave`.

### 19.3 Phase 3 — FRONTEND (contract read-only, network-layer mocks)

| Lane | Owned paths | Tests |
| --- | --- | --- |
| **F1 Generative renderers** (agent-ui) | `packages/agent-ui/src/renderers/{MermaidBlock,TuneFormBlock,StoryboardTableBlock,ReviewReportBlock}.tsx`, `renderers/mermaid/**` (loader, theme, sanitizer, BCB, fixers), `renderers/controls/**` (7 cinema controls), `renderers/markdown/**` (MarkdownBlock v2: TOC, folding, chips, tasks, callouts, scroll pinning), `core/fences.ts`, `core/streamReducer.ts`, `styles/generative.css`, `package.json` (optional peer) | `src/test/v10/*.test.tsx`: fence grammar, unclosed guards, BCB over golden diagrams (dark + light), sanitizer, fixers F1–F8, tune dirty/3-way closure, grid keyboard map, pacing P1–P6, chips grammar, scroll pinning |
| **F3 Design system v2, quick actions, harvesters** | `web/src/index.css`, `packages/agent-ui/src/styles/tokens.css`, `web/tailwind.config.js`, `web/scripts/check-ux-constraints.mjs`, `web/scripts/ux-copy-rules.json`, `web/scripts/ux-ratchet.json`, `web/src/components/quick-actions/**`, `web/src/store/useQuickActionsStore.ts`, `web/src/adapters/agent/harvesters/**`, harvester registration and handoff CTAs in `web/src/views/{home,script,bible,styles,storyboard,timeline,assets,loom,telemetry}/**`, `web/src/components/shell/{AppShell,KeyboardShortcutsModal}.tsx` (hotkey scope router) | `web/src/test/v10DesignSystem.test.tsx`, `v10QuickActions.test.tsx`, `v10Harvesters.test.tsx` |
| **F2 Mission Control & Omnibar** (after F1, F3 merge) | `packages/agent-ui/src/surfaces/{AgentFloatingDock,AgentSplitMatrix,SessionPane}.tsx`, `packages/agent-ui/src/primitives/{ReviewBar,TargetPicker,ContextChipTray,ReceiptStrip,QuickActionRow}.tsx`, `web/src/views/agents/**`, `web/src/components/spatial/AgentCommandDock.tsx`, `web/src/adapters/agent/{acpTransport,broadcastClient,storyboardAdapter,closures}.ts`, `web/src/store/useStudioStore.ts` (additive slices), `web/src/lib/api.ts` (v1.0 methods) | `web/src/test/v10MissionControl.test.tsx`, `v10Omnibar.test.tsx`, `v10Review.test.tsx`, legacy `acpPlatformV07.test.tsx` / `v08UxAndSkillsInMcp.test.tsx` unchanged and green |

Gates: `cd packages/agent-ui && npm run typecheck && npm test && npm run build && npm run build:demo`; `cd web && npm run typecheck && npm run check:ux && npm test && npm run build`. Phase-local visual check: the agent-ui demo app renders every Appendix A fixture in dark and light.

### 19.4 Phase 4 — INTEGRATION & Real-Chrome QA (independent verifier)

- **Merge order**: B1 → B3 → B2 → F1 → F3 → F2 in a clean integration worktree, full gates after each merge; rebuild the embedded `web/dist` as its own commit (repository convention).
- **Wire parity audit**: Go golden fixtures vs. TS types; status codes; SSE event names; MCP tool counts (15 / 109) and `DEFAULT_MCP_TOOL_COUNTS`.
- **Live binary**: `CGO_ENABLED=0 go build -o temp/muweave ./cmd/muweave`, `muweave serve` on loopback with a seeded demo workspace.
- **Real Chrome scenarios** (agent-browser; 1440×900 dark + light, 390×844 mobile; wait on `load`, never `networkidle`):

| # | Scenario | Hard assertions |
| --- | --- | --- |
| S1 | Mission Control 4-Up, four live streams | ≤ 2 EventSource, INP ≤ 200 ms, zero-loss swap/maximize |
| S2 | Omnibar broadcast: Copilot + 2 Bots + 1 running session | receipts, queue position, expand → 4-Up placement, no focus theft |
| S3 | Review: cross-bot → report → select findings → request changes with dispatch → rev 4 → approve | lifecycle sequence, reviewer `deny_mutating`, composer always present |
| S4 | ```` ```storyboard ```` stream → edit → pacing alerts → dry-run → apply → revert | atomic plan, highlight in `/storyboard`, revert restores before-images |
| S5 | ```` ```tune-form ```` apply / rerun / save preset; forced 409 | 3-way strip, undo window |
| S6 | Mermaid golden 8 types, dark + light, export SVG/PNG, click-to-fix F1 | zero BCB colors in DOM, zero network to other origins |
| S7 | Markdown reader: TOC, folding, chips, tasks, scroll pinning | chips resolve; task state shared across panes |
| S8 | Quick actions CRUD, `⌥1`–`⌥9` (incl. `/script` precedence), pack import with banned copy | rejection list rendered; Option characters still type in editors |
| S9 | HITL across background sessions | Dock `待审批 (N)` matches server count |
| S10 | Mobile 390×844 | zero horizontal overflow, no Dock overlap |
| S11 | `prefers-reduced-motion: reduce` | no transform animations; state changes still visible |
| S12 | CSP Report-Only | zero violations from generative blocks |

- **Evidence**: redacted artifacts under `temp/integration-test-runs/<run-id>/` — screenshots, console and network logs, DOM assertion JSON, performance traces, `summary.md`. Zero console errors, zero failed requests (≥ 400), zero broken images.
- **Exit**: `PHASE_PASS` plus a three-section `auto-report` (changes, verification with exact exit codes, open risks).

### 19.5 Lane Task Card Template

```text
PHASE: BACKEND | FRONTEND | CONTRACT | INTEGRATION
LANE: B1 ACP core
OWNED PATHS: …            SHARED READ: docs/**, contract fixtures
FORBIDDEN: other lanes' paths, contract files (read-only)
DEPENDS ON: contract-v10.0
ACCEPTANCE: <exact commands>
NOT DOING: <explicit exclusions>
EXIT: PHASE_PASS | PHASE_FAIL | BLOCKED | INTEGRATION_PENDING + 4-item summary
```

---

## 20. Definition of Done

- [ ] All four v2 renderers ship with streaming guards, closures and recovery states (`GEN`, `MMD`, `TUNE`, `SBT`, `MDR`).
- [ ] Golden diagrams render in both themes with zero BCB colors; `check:ux` enforces BCB, copy lint and the type-floor ratchet.
- [ ] `lifecycle` FSM, legacy `status` derivation and backfill pass table tests; old clients see unchanged `status` values.
- [ ] Mission Control 1/2/4-Up, swap, pin, fork, compare / adopt, aggregated HITL, ≤ 2 SSE connections.
- [ ] Hard-coded Dock buttons removed; Quick Actions Studio with templates, `⌥1`–`⌥9` (code-based), packs and lint.
- [ ] Review workflow with editable prompts, isolated reviewers, report extraction and human-only verdicts by default.
- [ ] Omnibar multi-target broadcast with harvesters on all 10 pages, receipts and Mission Control expansion.
- [ ] CLI (`acp broadcast|review|verdict|prompt|groups|quick-actions|review-templates`, `episode storyboard-commit|revert`) and MCP (15 compact / 109 full) parity.
- [ ] Phase 4 evidence with S1–S12 green.

---

## Appendix A — Golden Fixtures (Phase 1)

| Fixture | Purpose |
| --- | --- |
| `mermaid/{flowchart,sequence,state,timeline,gantt,journey,mindmap,quadrant}.mmd` | `MMD-13` Director Core 8 |
| `mermaid/broken-{fullwidth-arrow,unquoted-label,no-direction,end-keyword}.mmd` | `MMD-09` fixers |
| `fences/storyboard-gfm-zh.md`, `fences/storyboard-json.md`, `fences/storyboard-streaming-chunks.json` | `SBT-02`, `SBT-03` |
| `fences/tune-form-shot.md`, `fences/tune-form-malformed.md` | `TUNE-02`, `GEN` recovery |
| `fences/review-report.md`, `fences/nested-fence.md` | `REV-07`, `GEN-14` |
| `v10/session-lifecycle-*.json` | `SES-01`, `SES-02` |
| `v10/broadcast-request.json`, `v10/broadcast-response.json` | `OMNI-08`, `WIRE` |
| `v10/storyboard-commit-dry-run.json`, `v10/storyboard-commit-apply.json` | `SBT-08` |
| `v10/quick-actions-pack.json`, `v10/quick-actions-pack-banned.json` | `ZPA-09`, `ZPA-10` |

## Appendix B — Glossary

| Term | 中文 | Meaning |
| --- | --- | --- |
| Bot | Bot / 剧组 Agent | A versioned `AgentProfile` template |
| Session | 会话 | A live instance spawned from a Bot snapshot |
| Mission Control | 任务舱 | `/agents → missions` split workspace |
| Omnibar | 指挥胶囊 | The floating multi-target Agent input capsule |
| Closure | 回写 | A declared path from a generative block back to the canvas |
| Checkpoint | 阶段产出 | A runtime-declared milestone with partial deliverables |
| BCB | 禁用色带 | Banned Chroma Band, `MMD-08` |
| PUA button | PUA 按钮 | A manipulative, nagging or vague UI control (`ZP-01`–`ZP-12`) |
