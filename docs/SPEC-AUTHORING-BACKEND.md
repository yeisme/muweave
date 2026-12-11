# MuWeave v0.6 Pure-Backend Narrative Semantic Kernel & Auctra Bridge Specification

> **Status**: FROZEN Backend Architecture Spec for MuWeave v0.6 (Pure-Backend First, Zero Frontend Scope).
> **Baseline**: Builds strictly on top of frozen v0.1–v0.4 Drama Studio Platform ([v0.4 wire contract](v0.4-api-contract.md)) and frozen **v0.5 Loom Spatial OS** ([v0.5 wire contract](v0.5-api-contract.md)).
> **Companion Wire Contract**: [v0.6 Authoring & Auctra Bridge Wire Contract](v0.6-authoring-api-contract.md).
> **Delivery Strategy**: Strictly two-wave pure-Go backend delivery — **Wave A** (`internal/auctrabridge/**`, new `internal/drama/*.go` semantic modules, `internal/hub/templates/auctra.yaml`) has **100% zero file overlap** with in-flight v0.5 Loom Spatial OS work; **Wave B** wires OLTP `V06Models`, HTTP routes, CLI, MCP, `app.App`, and `muweave.backup/v1` after v0.5 lands.

---

## 1. Architectural Positioning & v0.5 Reuse

MuWeave v0.4 established the body-split Drama Tree (`drama_documents` + `drama_document_bodies`), Voice Casting (`voice_profiles`), Style Bible anchors, and deterministic script-to-shots compiler (`internal/drama`). MuWeave v0.5 (**Loom Spatial OS**) added live provider execution with transparent graceful degradation (`execution_mode`), interactive DAG graph editing, cross-process CLI/MCP/Assistant presence (`agent_activity_events` + `AgentActivityRelay`), and expanded native MCP to 42 tools.

**MuWeave v0.6** introduces the **Pure-Backend Narrative Semantic Kernel & Auctra Deep Bridge** directly above v0.1–v0.5, elevating long-form serialized fiction (`novel_serial_v1`) and episodic screenplay authoring (`fountain` / `markdown`) into a single governed, dual-mode backend architecture without touching a single line of frontend code in this phase.

### 1.1 Direct Reuse of v0.1–v0.5 Foundations

| Foundation (v0.1–v0.5) | Concrete v0.6 Backend Reuse |
| --- | --- |
| **Graceful Degradation Paradigm (v0.5)** | Mirrors v0.5's `execution_mode` (`live_provider \| builtin_fallback`) with `authoring_engine`: `"auctra_bridge" \| "builtin_semantic"`. When local `auctra serve` is absent, offline, or missing a required capability, MuWeave fails closed on capability check and gracefully degrades to `"builtin_semantic"` with scrubbed `degraded_from` + `missing_capability` + `fallback_reason`. |
| **Cross-Process Presence (`agent_activity_events`, v0.5)** | Reuses `oltp.Store.AppendAgentActivity` & `AgentActivityRelay` (800ms relay) for authoring telemetry (`target_type`: `"document" \| "entity" \| "foreshadow" \| "graph" \| "candidate"`), reporting affected `target_ids` and downstream `blast_radius_ids` across prose, Bible anchors, and compiled storyboard shots. |
| **Hard Server-Side Approval Gate (v0.4–v0.5)** | Every AI/Agent/Auctra/cross-doc rename/graph-completion write enforces `auto_accept: false`: `Proposal → Ghost Diff Preview → Explicit Human Confirm → Optimistic-Lock Atomic Commit → Receipt`. |
| **Multi-Workspace Isolation (v0.3–v0.5)** | Every v0.6 OLTP table carries `workspace_id`, every HTTP/SSE/MCP/CLI path runs behind `auth.HTTPMiddleware` and `domain.ScopeFromContext`, returning `403 forbidden_workspace` across tenant boundaries. |
| **Single-Binary `CGO_ENABLED=0` Dual-Dialect OLTP** | All new Go packages (`internal/drama/*`, `internal/auctrabridge/*`, `V06Models`) use pure Go standard library + existing `go.mod` dependencies (`glebarez/sqlite`, `gorm`, `datatypes.JSON`, `oklog/ulid/v2`), zero CGo and zero new external runtime requirements. |
| **Zero Secret & Host Path Leaks** | All outbound Auctra requests, error messages, diagnostics, and receipts pass through `cred.Redactor` + `publicdata.Text`. `internal/hub/templates/auctra.yaml` keeps `0600` `~/.config/auctra/muweave.env` credential provisioning via `cred://...` references only. |
| **Verified Backups (`muweave.backup/v1`, v0.3)** | Incrementally extends `oltpWorkspaceSnapshot` with backward-compatible `omitempty` JSON fields covering v0.4 + v0.5 + v0.6 tables and `bible/` `.md`/`.fountain` GitFS mirrors while strictly excluding `.auctra/**`, `.muweave/`, keyfiles, and foreign workspaces. |

### 1.2 System Layering & Dual-Mode Topology

```mermaid
flowchart LR
    subgraph Surfaces["Unified Control Plane Surfaces (Wave B)"]
        REST["HTTP/SSE REST\n/api/v1/drama/* & /api/v1/auctra/*"]
        CLI["Cobra CLI\nmuweave drama|auctra"]
        MCP["MCP JSON-RPC\n42 (v0.5) -> 52 Tools"]
        ASST["AI Director Assistant\nReview-Gated Tool Families"]
    end

    subgraph Orchestrator["v0.6 Dual-Mode Authoring Orchestrator"]
        ROUTER["Engine Selector\nauthoring_engine:\n'auctra_bridge' | 'builtin_semantic'"]
        GOV["Governed Write Gate\nauto_accept: false\nProposal -> Diff -> Confirm -> Receipt"]
    end

    subgraph ModeA["Mode A: Built-in Semantic Kernel (Wave A, internal/drama)"]
        LEX["lexicon.go\nCJK No-Space Aho-Corasick\n+ Exclude/SceneBoost"]
        MEN["mentions.go\nZero-Pollution UTF-16 Index\n+ Safe Rename Planner"]
        HOV["hover_card.go\nTemporal + AV Hover (<15ms)"]
        DIA["diagnostics.go\n6 Deterministic Continuity Rules"]
        FSH["foreshadow.go & plot_grid.go\nF01..Fn Ledger, Matrix & Dual Timeline"]
    end

    subgraph ModeB["Mode B: Auctra Deep Bridge (Wave A, internal/auctrabridge)"]
        PRB["probe.go\nFail-Closed Capability Probe\nauctra.workbench.owner.v1"]
        CLI_HTTP["client.go\nTyped Loopback HTTP Consumer\n(manifest-driven, NO .auctra/** IO)"]
        MAP["mapper.go\nAuctra DTO <-> MuWeave AV Fusion"]
    end

    subgraph External["Optional Local Daemon"]
        AUCTRA["auctra serve (127.0.0.1)\ntext.working-copy.* (17 ops)\ngraph_projection.v2 (10D)\nnarrative_room & hover_diagnostics"]
    end

    subgraph Storage["Shared Storage & Telemetry (v0.1-v0.6)"]
        OLTP["OLTP SQLite/PG\nCore + v0.4 + v0.5 + V06Models (8 tables)"]
        GITFS["GitFS Clean Mirrors\nbible/*.md & episodes/*.fountain"]
        CAS["CAS Blobs\nPortraits & Playable WAVs"]
        EV["EventHub + agent_activity_events\nSSE & Cross-Process Presence"]
    end

    Surfaces --> ROUTER
    Surfaces --> GOV
    ROUTER --> ModeA
    ROUTER --> ModeB
    GOV --> ModeA
    GOV --> ModeB
    ModeB -->|"Loopback HTTP/JSON only"| AUCTRA
    ModeA --> OLTP
    ModeA --> CAS
    GOV --> OLTP
    GOV --> GITFS
    GOV --> EV
```

### 1.3 Capability Fail-Closed Degradation & Governed Write Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Client as Caller (REST/CLI/MCP)
    participant Orch as v0.6 Authoring Service
    participant Bridge as internal/auctrabridge
    participant Auctra as auctra serve (loopback)
    participant Kernel as internal/drama (Mode A)
    participant OLTP as OLTP + EventHub

    Note over Client,Kernel: Flow A: Fail-Closed Probe & Graceful Degradation
    Client->>Orch: GET /api/v1/drama/entities/{id}/hover-card?doc_id=doc_1&chapter_seq=3
    Orch->>Bridge: GetEntityHoverCard(ctx, req)
    Bridge->>Auctra: Check cached CapabilityMatrix (auctra.entity_hover_card.v1)
    alt Capability verified & daemon healthy
        Bridge->>Auctra: Loopback HTTP query (typed manifest contract)
        Auctra-->>Bridge: Temporal state + epistemic boundary + graph context
        Bridge->>OLTP: Enrich with MuWeave StyleAnchor CASURI + VoiceProfile WAV + CastMatrix
        Orch-->>Client: 200 OK (authoring_engine: "auctra_bridge")
    else Daemon offline OR capability missing
        Bridge-->>Orch: ErrCapabilityMissing("auctra.entity_hover_card.v1")
        Orch->>Kernel: ResolveHoverCard(local entities, states, anchors, voices, cast)
        Kernel-->>Orch: Audiovisual + Temporal HoverCard (<15ms)
        Orch-->>Client: 200 OK (authoring_engine: "builtin_semantic", degraded_from: "auctra_bridge")
    end

    Note over Client,OLTP: Flow B: Governed Write Loop (auto_accept: false)
    Client->>Orch: POST /api/v1/drama/entities/{id}/rename-preview
    Orch->>Kernel: PlanEntityRename (scan docs, build UTF-16 hunks, record versions)
    Orch->>OLTP: AppendAgentActivity(status: "awaiting_approval", blast_radius_ids)
    Orch-->>Client: 200 OK (plan_id, hunks, expected_doc_versions, auto_accept: false)
    Client->>Orch: POST /api/v1/drama/entities/{id}/rename-apply {plan_id, approved: true}
    Orch->>OLTP: Tx: verify every doc version (409 on stale) -> atomic splice -> update entity -> GitFS mirror
    Orch->>OLTP: AppendAgentActivity(status: "completed") + Publish SSE drama.lexicon_updated
    Orch-->>Client: 200 OK (receipt_id, updated_docs, new_versions)
```

---

## 2. Core Backend Invariants

### 2.1 Clean Prose Sovereignty (Zero Syntax Pollution)

1. **`drama_document_bodies.Body` and GitFS mirror files (`bible/**/*.md`, `episodes/**/*.fountain`) MUST remain 100% pure Markdown or Fountain text.**
2. MuWeave MUST NEVER inject proprietary inline tokens such as `[[char:lin_mo]]`, `@ent_01J...`, or XML comment markers into document bodies.
3. All entity mentions, disambiguation overrides (`pin`, `ignore`, `rebind`), continuity diagnostic spans, foreshadow anchor links, and Ghost Diff hunks are stored exclusively in `V06Models` sidecar tables addressed by **UTF-16 code-unit offsets** (`start_utf16`, `end_utf16`) paired with the body's `content_hash` (`sha256:<hex>`).
4. Whenever a document body is updated, sidecar mentions are re-anchored deterministically:
   - Exact `content_hash` match → reuse cached mentions in `O(1)`.
   - Body changed → recompute L1/L2 auto-mentions via `AhoCorasickMatcher`, then relocate persisted `pin`/`ignore`/`rebind` overrides using bounded surrounding context window (`prefix_ctx`, `surface_text`, `suffix_ctx`, ±64 runes) before marking unmatchable overrides as `stale` (never silently deleting user disambiguation intent).

### 2.2 UTF-16 Coordinate Contract (Go UTF-8 ↔ Editor UTF-16)

Go strings are UTF-8 byte sequences, whereas browsers, ProseMirror/Tiptap, LSP diagnostics, and Auctra's `auctra.entity_hover_card.v1` / `auctra.mention_index.v1` / `auctra.editor_diagnostics.v1` contracts address text spans in **UTF-16 code units** (matching JavaScript `String.prototype.length` and `slice`).

Every Wave A module in `internal/drama/` shares one deterministic line-ending and UTF-16 coordinate normalizer (`utf16Index` in `lexicon.go`):

1. **Line Ending Normalization**: Before offset calculation, normalize `\r\n` and bare `\r` to `\n` consistently with `drama_document_bodies.Body` storage.
2. **UTF-16 Code-Unit Width**:
   - Unicode scalar `r <= 0xFFFF` (all ASCII, BMP CJK Unified Ideographs, CJK punctuation) = **1 UTF-16 unit**.
   - Unicode scalar `r > 0xFFFF` (emoji, CJK Extension B/C/D surrogate pairs) = **2 UTF-16 units** (`utf16.RuneLen(r) == 2`).
3. **Invariant Check**: Any API request submitting `(start_utf16, end_utf16)` MUST satisfy `0 <= start_utf16 < end_utf16 <= UTF16Len(body)` and align to valid Unicode scalar boundaries (never bisecting a UTF-16 surrogate pair); violations return `400 invalid_utf16_range`.
4. **Reverse-Order Splicing**: Cross-document rename and diff application sort non-overlapping hunks by `start_utf16 DESC` so splicing later spans never invalidates earlier UTF-16 coordinates.

### 2.3 Unified Narrative Core & Dual-Format Support

The backend treats both **long-form serialized novels** (`novel_serial_v1`) and **episodic screenplays** (`fountain` / `markdown`) as first-class citizens over the existing `drama_documents` hierarchy:

- **Serialized Novel Layout (`novel_serial_v1`)**:
  - Uses existing `NodeKind` values (`folder`, `season` for Volumes/卷, `episode_outline` for Chapter/章 outlines or scene cards, `scene_script` for Chapter prose / 分场剧本, `series_bible`/`character`/`location`/`prop`/`note` for canonical sheets & decoupled technical/lore side-stories) without breaking v0.4's 9-value `NodeKind.IsValid()` enum.
  - Narrative profile metadata (`metadata_json.narrative_profile: "novel_serial_v1" | "episodic_screenplay_v1"`, `metadata_json.chapter_seq`, `metadata_json.volume_no`, `metadata_json.is_side_lore`) lives cleanly inside `DramaDocumentModel.MetadataJSON` (already GIN-indexed on PostgreSQL in v0.4!).
- **Controlled Promotion Lineage (`Novel Canon → Script Adaptation → Storyboard Shots`)**:
  - Preserves end-to-end cryptographic & semantic provenance across stages via `PromotionProvenance`:
    - `source_doc_id`: immediate script document compiled into shots.
    - `adapted_from_doc_id`: upstream novel chapter document from which the script was adapted (optional).
    - `entity_ids`: deduplicated canonical `ent_*` IDs matched in the scene/shot.
    - `scene_ref`: deterministic logical scene reference (e.g., `vol01/ch03/sc02` or `ep01/sc01`).
    - `auctra_canon_digest`: SHA-256 canon digest from Auctra (Mode B) or `local_sha256:<digest>` computed from `content_hash` + `lexicon_digest` (Mode A).

---

## 3. Built-in Semantic Kernel (`internal/drama/` — Wave A Pure-Go Modules)

All six Wave A files live in package `drama` (`internal/drama/`) and MUST NOT modify existing v0.4 files (`types.go`, `service.go`, `compiler.go`, `novel_import.go`) during Wave A. They operate on clean Go value types and repository interfaces so Wave A compiles and passes 100% of unit tests and benchmarks standalone while v0.5 finishes.

> **Symbol Non-Collision Check** (verified against current `internal/drama/*.go`):
> Existing exports in `internal/drama` are `NodeKind`, `Kind*`, `DocumentFormat`, `Format*`, `DocumentStatus`, `Status*`, `Err*` (5 sentinels), `DocumentNode`, `DocumentDetail`, `CreateDocumentRequest`, `UpdateDocumentRequest`, `MoveDocumentRequest`, `MoveDocumentResult`, `CompileShotsRequest`, `CompiledBeat`, `CompiledShot`, `CompileShotsResult`, `ImportNovelRequest`, `ExtractedCharacter`, `ExtractedLocation`, `ExtractedEpisodeOutline`, `ImportNovelResult`, `GenreTemplate`, `DefaultGenreTemplates`, `ScriptCompilerAdapter`, `ServiceDeps`, `Service`, `NewService`, `CountDramaWords`, `EstimateDurationSec`, `ParseScreenplayToBeatsAndShots`.
> None of the new v0.6 symbols below collide with any v0.4 symbol.

### 3.1 `internal/drama/lexicon.go` — Unified Entity Lexicon & Chinese No-Space Aho-Corasick Automaton

#### Responsibilities
1. **Multi-Source Lexicon Aggregation**: Deterministically merges:
   - Explicit registered entities (`DramaEntityInput` from `drama_entities` in Wave B, or derived in-memory in Wave A).
   - `DramaDocument` nodes of kinds `character`, `location`, `prop`, `series_bible`, `note` (auto-extracting canonical title stripped of prefixes like `角色档案：`, `场景设定：`, `核心道具：` plus bilingual parenthetical aliases like `林墨 (Lin Mo)` → `["林墨", "Lin Mo"]`).
   - `domain.StyleAnchor` visual metadata (`AssetURI` portrait `CASURI`, `Traits`, `AppearancePrompt`, `MoodHex`, `Weight`, `Required/Locked`).
   - `VoiceProfileRef` vocal metadata (`ID`, `Name`, `Timbre`, `StylePrompt`, `SampleCASURI`, `SampleURL`, `Language`).
   - `CastMatrixRef` production shot counts (`EpisodeShots`, `TotalShots`).
2. **Chinese No-Space 3-Layer Disambiguation Pipeline**:
   - **L1 — Pure-Go Rune-Trie Aho-Corasick Automaton (`<2ms` per 10k-rune chapter)**:
     - Compiles every `CanonicalName` + `Aliases` (length `>= 2` runes, or explicit single-rune alias only when `SceneBoostRequired == true`) into a rune-indexed trie with BFS failure links and dictionary output links.
     - Single `O(N + Z)` pass over document runes while incrementally maintaining exact UTF-16 offset (`utf16Pos += utf16.RuneLen(r)`).
     - **Latin/ASCII Word Boundary Guard**: If a matched alias begins or ends with an ASCII alphanumeric (`[A-Za-z0-9_]`), verify adjacent runes are NOT ASCII alphanumeric (so alias `Lin` never matches inside `Linear` or `Outline`, while CJK `林墨` matches seamlessly with zero spaces).
     - **Negative Context Exclusion (`ExcludePatterns`)**: Before accepting a candidate hit at rune span `[rStart, rEnd)`, inspect the surrounding context window `[max(0, rStart-8), min(len(runes), rEnd+8))`. If any compiled `exclude_patterns` substring (e.g., `一块石头`, `搬起石头`, `石头路`, `石头城`) overlaps the matched span, suppress the hit immediately!
     - **Longest-Match-First Conflict Resolution**: When candidate spans overlap:
       1. Prefer strictly longer rune span (`len` DESC).
       2. Tie-break by exact canonical name match over alias match.
       3. Tie-break by explicit `Priority` DESC, then entity kind rank (`character > location > prop > faction > tech_term > concept`), then lexical `EntityID` ASC for determinism.
   - **L2 — Scene Cast Boost & Sidecar Overrides**:
     - Entries flagged `SceneBoostRequired: true` (common-noun nicknames like `石头`, `黑鸦`, `白纸`, `老钟`) are emitted **only if**:
       - `entity_id` is in `ScanOptions.SceneEntityIDs` (explicit scene cast roster / Fountain speaker block / dialogue attribution in the current scene), OR
       - the entity already has a `confirmed`/`pin` mention or canonical full-name occurrence earlier in the same document.
     - Explicit sidecar overrides (`pin`, `ignore`, `rebind`) indexed by `(start_utf16, end_utf16)` override L1/L2 deterministically.
   - **L3 — Asynchronous Continuity Diagnostics**: Executed separately by `diagnostics.go` on pause/save/checkpoint, never on the keystroke critical path.

#### Exact Exported Go Types & Signatures (Wave A)

```go
package drama

// EntityKind enumerates canonical v0.6 narrative entity categories.
type EntityKind string

const (
	EntityCharacter       EntityKind = "character"
	EntityLocation        EntityKind = "location"
	EntityProp            EntityKind = "prop"
	EntityFaction         EntityKind = "faction"
	EntityConcept         EntityKind = "concept"
	EntityTechTerm        EntityKind = "tech_term"
	EntityForeshadowToken EntityKind = "foreshadow_token"
)

func (k EntityKind) IsValid() bool

type VoiceProfileRef struct {
	ID           string  `json:"id"`
	Name         string  `json:"name"`
	AnchorID     string  `json:"anchor_id,omitempty"`
	Timbre       string  `json:"timbre,omitempty"`
	StylePrompt  string  `json:"style_prompt,omitempty"`
	SampleCASURI string  `json:"sample_cas_uri,omitempty"`
	SampleURL    string  `json:"sample_url,omitempty"`
	Language     string  `json:"language,omitempty"`
	Speed        float64 `json:"speed,omitempty"`
	Pitch        float64 `json:"pitch,omitempty"`
}

type CastMatrixRef struct {
	AnchorID     string              `json:"anchor_id"`
	CharacterID  string              `json:"character_id,omitempty"`
	Name         string              `json:"name"`
	EpisodeShots map[string][]string `json:"episode_shots"`
	TotalShots   int                 `json:"total_shots"`
}

type LexiconEntry struct {
	EntityID           string            `json:"entity_id"`
	SeriesID           string            `json:"series_id"`
	Kind               EntityKind        `json:"kind"`
	CanonicalName      string            `json:"canonical_name"`
	Aliases            []string          `json:"aliases"`
	ExcludePatterns    []string          `json:"exclude_patterns"`
	SceneBoostRequired bool              `json:"scene_boost_required"`
	Priority           int               `json:"priority"`
	Summary            string            `json:"summary"`
	LinkedDocID        string            `json:"linked_doc_id,omitempty"`
	LinkedAnchorID     string            `json:"linked_anchor_id,omitempty"`
	PortraitCASURI     string            `json:"portrait_cas_uri,omitempty"`
	PortraitURL        string            `json:"portrait_url,omitempty"`
	MoodHex            string            `json:"mood_hex,omitempty"`
	Traits             []string          `json:"traits"`
	AppearancePrompt   string            `json:"appearance_prompt,omitempty"`
	VoiceProfile       *VoiceProfileRef  `json:"voice_profile,omitempty"`
	CastStats          *CastMatrixRef    `json:"cast_stats,omitempty"`
	AuctraEntityID     string            `json:"auctra_entity_id,omitempty"`
	Attributes         map[string]string `json:"attributes,omitempty"`
	Version            int64             `json:"version"`
}

type LexiconBuildInput struct {
	SeriesID       string
	StoredEntities []LexiconEntry
	Documents      []DocumentNode
	Anchors        []domain.StyleAnchor
	Voices         []VoiceProfileRef
	CastMatrix     []CastMatrixRef
}

type LexiconSnapshot struct {
	SeriesID        string         `json:"series_id"`
	AuthoringEngine string         `json:"authoring_engine"` // "builtin_semantic" | "auctra_bridge"
	LexiconDigest   string         `json:"lexicon_digest"`   // sha256:<hex>
	Entries         []LexiconEntry `json:"entries"`
}

type MentionOverrideKind string

const (
	OverridePin    MentionOverrideKind = "pin"
	OverrideIgnore MentionOverrideKind = "ignore"
	OverrideRebind MentionOverrideKind = "rebind"
)

type MentionOverride struct {
	ID         string              `json:"id"`
	DocumentID string              `json:"document_id"`
	EntityID   string              `json:"entity_id"`
	Kind       MentionOverrideKind `json:"kind"`
	Surface    string              `json:"surface_text"`
	StartUTF16 int                 `json:"start_utf16"`
	EndUTF16   int                 `json:"end_utf16"`
	PrefixCtx  string              `json:"prefix_ctx,omitempty"`
	SuffixCtx  string              `json:"suffix_ctx,omitempty"`
}

type ScanOptions struct {
	SceneEntityIDs  []string
	Overrides       []MentionOverride
	CaseInsensitive bool // applies to ASCII aliases; default true
}

type LexiconMatch struct {
	EntityID    string     `json:"entity_id"`
	Kind        EntityKind `json:"kind"`
	SurfaceText string     `json:"surface_text"`
	MatchedTerm string     `json:"matched_term"`
	StartUTF16  int        `json:"start_utf16"`
	EndUTF16    int        `json:"end_utf16"`
	StartByte   int        `json:"-"`
	EndByte     int        `json:"-"`
	Source      string     `json:"source"` // "auto" | "pin" | "rebind"
	Confidence  float64    `json:"confidence"`
	Snippet     string     `json:"snippet"`
}

type AhoCorasickMatcher struct { /* unexported rune trie + failure links + term metadata */ }

func BuildLexicon(in LexiconBuildInput) LexiconSnapshot
func CompileMatcher(lex LexiconSnapshot) (*AhoCorasickMatcher, error)
func (m *AhoCorasickMatcher) Scan(text string, opts ScanOptions) []LexiconMatch

// UTF-16 coordinate helpers and sentinel error shared across all semantic modules.
var ErrInvalidUTF16Range = errors.New("drama: invalid utf-16 range")

func UTF16Len(s string) int
func ValidateUTF16Range(s string, startUTF16, endUTF16 int) error
func UTF16RangeToBytes(s string, startUTF16, endUTF16 int) (startByte, endByte int, err error)
```

---

### 3.2 `internal/drama/mentions.go` — Bidirectional Mention Indexer & Safe Cross-Doc Rename

#### Responsibilities
1. **Zero-Pollution Forward Index**: Scans a document's clean body via `AhoCorasickMatcher`, reconciles explicit `pin`/`ignore`/`rebind` overrides (including relocation if the document was edited slightly), and emits deduplicated `MentionSpan` items with `content_hash` and context snippets.
2. **Reverse Backlink Aggregation**: Given a series' mention sets + `CastMatrixRef`, computes per-entity backlinks grouped by document (`doc_id`, `doc_title`, `doc_kind`, `chapter_seq`, `count`, `samples[]`) plus storyboard shot cross-references.
3. **Safe Cross-Document Rename (`PlanEntityRename` & `ApplyEntityRenameHunks`)**:
   - **Dry-Run Planner**: Scans all documents in the series, identifies every confirmed/auto mention of `entity_id` matching the target surface term(s), generates reverse-sorted UTF-16 `RenameHunk` patches + unified diff previews, checks for:
     - **Alias collision**: `new_name` already belongs to another entity in the series (flagged in `conflicts[]`).
     - **Exclusion trap**: `new_name` matches one of the entity's own `exclude_patterns`.
     - **Locked document guard**: documents with `status == "locked"` are flagged with `requires_locked_ack: true` unless `include_locked: true` is explicitly passed.
   - **Atomic Optimistic Commit**: `ApplyEntityRenamePlan` checks every affected document's `version` against `expected_doc_versions`; any mismatch aborts the entire transaction with `ErrRenameConflict` (`409 rename_conflict`), leaving zero partial mutations.

#### Exact Exported Go Types & Signatures (Wave A)

```go
package drama

type MentionSpan struct {
	ID          string     `json:"id"`
	DocumentID  string     `json:"document_id"`
	EntityID    string     `json:"entity_id"`
	Kind        EntityKind `json:"kind"`
	SurfaceText string     `json:"surface_text"`
	StartUTF16  int        `json:"start_utf16"`
	EndUTF16    int        `json:"end_utf16"`
	ContentHash string     `json:"content_hash"`
	Source      string     `json:"source"` // "auto" | "pin" | "ignore" | "rebind" | "auctra"
	Confidence  float64    `json:"confidence"`
	Snippet     string     `json:"snippet"`
	Stale       bool       `json:"stale,omitempty"`
}

type MentionIndexResult struct {
	DocumentID  string        `json:"document_id"`
	ContentHash string        `json:"content_hash"`
	Mentions    []MentionSpan `json:"mentions"`
	EntityCounts map[string]int `json:"entity_counts"`
}

type BacklinkDocumentGroup struct {
	DocumentID  string        `json:"document_id"`
	Title       string        `json:"title"`
	Kind        NodeKind      `json:"kind"`
	ChapterSeq  int           `json:"chapter_seq,omitempty"`
	Count       int           `json:"count"`
	Mentions    []MentionSpan `json:"mentions"`
}

type EntityBacklinks struct {
	EntityID          string                  `json:"entity_id"`
	CanonicalName     string                  `json:"canonical_name"`
	TotalDocMentions  int                     `json:"total_doc_mentions"`
	DocumentCount     int                     `json:"document_count"`
	Documents         []BacklinkDocumentGroup `json:"documents"`
	LinkedShotsCount  int                     `json:"linked_shots_count"`
	EpisodeShots      map[string][]string     `json:"episode_shots"`
}

type RenameHunk struct {
	DocumentID  string `json:"document_id"`
	StartUTF16  int    `json:"start_utf16"`
	EndUTF16    int    `json:"end_utf16"`
	OldText     string `json:"old_text"`
	NewText     string `json:"new_text"`
	LineNumber  int    `json:"line_number"`
	BeforeLine  string `json:"before_line"`
	AfterLine   string `json:"after_line"`
}

type RenameDocumentPreview struct {
	DocumentID      string       `json:"document_id"`
	Title           string       `json:"title"`
	Status          DocumentStatus `json:"status"`
	ExpectedVersion int64        `json:"expected_version"`
	ContentHash     string       `json:"content_hash"`
	Hunks           []RenameHunk `json:"hunks"`
	LockedWarning   bool         `json:"locked_warning"`
}

type RenamePlan struct {
	PlanID              string                  `json:"plan_id"`
	SeriesID            string                  `json:"series_id"`
	EntityID            string                  `json:"entity_id"`
	OldName             string                  `json:"old_name"`
	NewName             string                  `json:"new_name"`
	AutoAccept          bool                    `json:"auto_accept"` // ALWAYS false
	TotalReplacements   int                     `json:"total_replacements"`
	AffectedDocuments   []RenameDocumentPreview `json:"affected_documents"`
	ExpectedDocVersions map[string]int64        `json:"expected_doc_versions"`
	Conflicts           []string                `json:"conflicts"`
}

type RenameDocInput struct {
	Node       DocumentNode
	Body       string
	ChapterSeq int
	Overrides  []MentionOverride
}

var ErrRenameConflict = errors.New("drama: entity rename version or alias conflict")

func IndexDocumentMentions(docID, body string, matcher *AhoCorasickMatcher, opts ScanOptions) MentionIndexResult
func BuildEntityBacklinks(entity LexiconEntry, docs []RenameDocInput, mentionsByDoc map[string][]MentionSpan) EntityBacklinks
func PlanEntityRename(lex LexiconSnapshot, entityID, newName string, includeAliases, includeLocked bool, docs []RenameDocInput) (RenamePlan, error)
func ApplyRenameHunks(body string, hunks []RenameHunk) (string, error)
```

---

### 3.3 `internal/drama/hover_card.go` — Audiovisual + Temporal Hover Card Resolver

#### Responsibilities
Resolves an entity's complete contextual dossier at a specific narrative point (`doc_id` / `chapter_seq` / `beat_id` / `story_time`) in **`<15ms` P99** locally, uniting narrative temporality with MuWeave's visual and vocal production assets:

1. **Temporal State Slicing**: Binary-searches sorted `EntityStateSlice[]` by `EffectiveChapterSeq <= query.ChapterSeq` (exact `EffectiveDocID` match wins ties), returning:
   - `active_state`: identity/role at this chapter, current physical/emotional status, current location, active goal/motivation.
   - `state_progression`: compact chronological trail (`[{chapter_seq, label, status_summary}]`) so the caller sees how the character evolved up to — and without spoiling beyond — the active chapter.
2. **Epistemic / Knowledge Boundary**:
   - `known_facts[]`: facts established as known by this character at `<= chapter_seq`.
   - `forbidden_or_unknown_facts[]`: secrets/events this character MUST NOT know yet (directly feeds `knowledge_boundary_leak` diagnostic!).
3. **Audiovisual Production Assets (MuWeave Differentiator)**:
   - `visual_anchor`: `anchor_id`, `portrait_cas_uri`, `portrait_url`, `mood_hex`, `traits[]`, `appearance_prompt`, `weight`, `locked`.
   - `voice_casting`: `voice_profile_id`, `name`, `timbre`, `style_prompt`, `sample_cas_uri`, `sample_url` (playable WAV endpoint `/api/v1/artifacts/<sha256>`), `speech_style_rules[]`, `voice_taboos[]`.
4. **Local & Global Graph / Mention Stats**:
   - `active_relations[]`: edges to other entities valid at this chapter (`target_entity_id`, `target_name`, `relation`, `sentiment`, `note`).
   - `mention_stats`: `doc_mention_count`, `chapter_spread`, `linked_shot_count`, `episode_shots`.

#### Exact Exported Go Types & Signatures (Wave A)

```go
package drama

type EntityRelationEdge struct {
	TargetEntityID string `json:"target_entity_id"`
	TargetName     string `json:"target_name"`
	Relation       string `json:"relation"`
	Sentiment      string `json:"sentiment,omitempty"` // "ally" | "rival" | "hostile" | "neutral" | "hidden"
	Note           string `json:"note,omitempty"`
}

type EntityStateSlice struct {
	ID                       string               `json:"id"`
	EntityID                 string               `json:"entity_id"`
	EffectiveDocID           string               `json:"effective_doc_id,omitempty"`
	EffectiveChapterSeq      int                  `json:"effective_chapter_seq"`
	StoryTimeLabel           string               `json:"story_time_label,omitempty"`
	RoleAtChapter            string               `json:"role_at_chapter,omitempty"`
	StatusSummary            string               `json:"status_summary"`
	CurrentLocationEntityID  string               `json:"current_location_entity_id,omitempty"`
	CurrentLocationName      string               `json:"current_location_name,omitempty"`
	KnownFacts               []string             `json:"known_facts"`
	ForbiddenOrUnknownFacts  []string             `json:"forbidden_or_unknown_facts"`
	SpeechStyleRules         []string             `json:"speech_style_rules"`
	VoiceTaboos              []string             `json:"voice_taboos"`
	Relations                []EntityRelationEdge `json:"relations"`
	Version                  int64                `json:"version"`
}

type HoverCardQuery struct {
	SeriesID   string
	EntityID   string
	DocID      string
	BeatID     string
	ChapterSeq int
	StoryTime  string
}

type HoverCardVisualAnchor struct {
	AnchorID         string   `json:"anchor_id"`
	PortraitCASURI   string   `json:"portrait_cas_uri"`
	PortraitURL      string   `json:"portrait_url"`
	MoodHex          string   `json:"mood_hex"`
	Traits           []string `json:"traits"`
	AppearancePrompt string   `json:"appearance_prompt"`
	Weight           float64  `json:"weight"`
	Locked           bool     `json:"locked"`
}

type HoverCardVoiceCasting struct {
	VoiceProfileID   string   `json:"voice_profile_id"`
	Name             string   `json:"name"`
	Timbre           string   `json:"timbre"`
	StylePrompt      string   `json:"style_prompt"`
	SampleCASURI     string   `json:"sample_cas_uri"`
	SampleURL        string   `json:"sample_url"`
	SpeechStyleRules []string `json:"speech_style_rules"`
	VoiceTaboos      []string `json:"voice_taboos"`
}

type HoverCardMentionStats struct {
	TotalDocMentions int                 `json:"total_doc_mentions"`
	ChapterSpread    int                 `json:"chapter_spread"`
	LinkedShotCount  int                 `json:"linked_shot_count"`
	EpisodeShots     map[string][]string `json:"episode_shots"`
}

type HoverCard struct {
	EntityID                string                 `json:"entity_id"`
	Kind                    EntityKind             `json:"kind"`
	CanonicalName           string                 `json:"canonical_name"`
	Aliases                 []string               `json:"aliases"`
	Summary                 string                 `json:"summary"`
	AuthoringEngine         string                 `json:"authoring_engine"`
	DegradedFrom            string                 `json:"degraded_from,omitempty"`
	FallbackReason          string                 `json:"fallback_reason,omitempty"`
	ChapterSeq              int                    `json:"chapter_seq"`
	ActiveState             *EntityStateSlice      `json:"active_state,omitempty"`
	StateProgression        []EntityStateSlice     `json:"state_progression"`
	KnownFacts              []string               `json:"known_facts"`
	ForbiddenOrUnknownFacts []string               `json:"forbidden_or_unknown_facts"`
	VisualAnchor            *HoverCardVisualAnchor `json:"visual_anchor,omitempty"`
	VoiceCasting            *HoverCardVoiceCasting `json:"voice_casting,omitempty"`
	ActiveRelations         []EntityRelationEdge   `json:"active_relations"`
	MentionStats            HoverCardMentionStats  `json:"mention_stats"`
	LinkedDocID             string                 `json:"linked_doc_id,omitempty"`
	LatencyMs               int64                  `json:"latency_ms"`
}

type HoverResolveInput struct {
	Query      HoverCardQuery
	Entry      LexiconEntry
	States     []EntityStateSlice
	Backlinks  *EntityBacklinks
}

func ResolveHoverCard(in HoverResolveInput) (HoverCard, error)
```

---

### 3.4 `internal/drama/diagnostics.go` — Deterministic Continuity Diagnostics Engine

#### Responsibilities
Runs strictly read-only, deterministic continuity checks over a clean document body plus its temporal context, returning exact UTF-16 range alerts and optional **review-gated** Quick-Fix proposals (`auto_accept: false`, NEVER mutates prose directly).

#### Canonical 6 Diagnostic Rules

| `rule_id` | Default Severity | Detection Logic (Pure Go Deterministic) | Optional Quick-Fix Proposal (`auto_accept: false`) |
| --- | --- | --- | --- |
| `knowledge_boundary_leak` | `error` | Extracts dialogue utterances (`林墨：...`, Fountain speaker blocks, or inline quotes attributed to character `C`) and checks whether any phrase/keyword from `C`'s active `ForbiddenOrUnknownFacts` at `chapter_seq` appears in `C`'s speech or POV inner thought. | Proposes a flagged review note or suggests moving the secret reveal / updating `EntityStateSlice.KnownFacts` (never silently rewrites prose). |
| `chronology_contradiction` | `error` | Parses explicit day/time/countdown anchors (`第N天`, `倒计时N小时`, `Day N`, `T-N`) and checks monotonicity against `BeatCard.StoryDayOffset`, `CountdownValue`, and prior chapters on the same `timeline_branch_id`. | Proposes a timeline metadata correction or UTF-16 diff suggestion for the conflicting time phrase. |
| `foreshadow_overdue_or_missing` | `warning` | Inspects the series foreshadowing ledger at `chapter_seq`: flags any `planted`/`echoed` entry where `due_by_chapter_seq > 0 && chapter_seq > due_by_chapter_seq`, or any `paid_off` marker (`F01..Fn`) with no prior `planted` record. | Proposes creating a `foreshadow_echo` beat card or registering the missing `F##` ledger entry. |
| `craft_contract_guard` | `warning` | Enforces configurable authoring redlines: (1) **Exposition Wall Cap**: any single non-dialogue prose paragraph containing technical/lore keywords or lacking action/speech breaks that exceeds `MaxExpositionChars` (default `150` Han chars / words) triggers an exact paragraph-range alert; (2) optional `BannedTerms[]` / `VoiceTaboos[]` check inside a character's dialogue lines. | Proposes splitting the exposition into a decoupled side-lore note (`is_side_lore: true`) or tightening into dialogue beats (Ghost Diff preview). |
| `entity_attribute_drift` | `warning` | Checks mentions of entities whose active `EntityStateSlice.StatusSummary` marks them as `deceased`/`absent`/`destroyed` (or whose locked `StyleAnchor` forbids contradictory attributes) when prose places them as active dialogue speakers or contradicting locked traits. | Proposes updating entity state slice or flagging the conflicting sentence for director review. |
| `unregistered_recurring_entity` | `info` | Runs lightweight CJK/English proper-noun candidate mining (reusing stopword & speech-subject heuristics compatible with `novel_import.go`), filtering out existing lexicon entries; flags any unregistered candidate occurring `>= MinRecurrence` (default `3`) times across `>= 2` paragraphs. | Proposes a review-gated `"register_entity"` candidate (`POST /api/v1/drama/entities`) pre-populated with extracted surface form and context snippets. |

#### Exact Exported Go Types & Signatures (Wave A)

```go
package drama

type DiagnosticSeverity string

const (
	DiagError   DiagnosticSeverity = "error"
	DiagWarning DiagnosticSeverity = "warning"
	DiagInfo    DiagnosticSeverity = "info"
)

type DiagnosticRuleID string

const (
	RuleKnowledgeBoundaryLeak       DiagnosticRuleID = "knowledge_boundary_leak"
	RuleChronologyContradiction     DiagnosticRuleID = "chronology_contradiction"
	RuleForeshadowOverdueOrMissing  DiagnosticRuleID = "foreshadow_overdue_or_missing"
	RuleCraftContractGuard          DiagnosticRuleID = "craft_contract_guard"
	RuleEntityAttributeDrift        DiagnosticRuleID = "entity_attribute_drift"
	RuleUnregisteredRecurringEntity DiagnosticRuleID = "unregistered_recurring_entity"
)

type CraftContractConfig struct {
	MaxExpositionChars   int      `json:"max_exposition_chars"` // default 150
	ExpositionKeywords   []string `json:"exposition_keywords,omitempty"`
	BannedTerms          []string `json:"banned_terms,omitempty"`
	MinRecurringEntity   int      `json:"min_recurring_entity"` // default 3
}

type ProposedQuickFix struct {
	ProposalKind    string `json:"proposal_kind"` // "text_diff" | "register_entity" | "update_state" | "create_beat_card"
	AutoAccept      bool   `json:"auto_accept"`   // ALWAYS false
	Title           string `json:"title"`
	ReplacementText string `json:"replacement_text,omitempty"`
	Payload         map[string]any `json:"payload,omitempty"`
}

type DiagnosticFinding struct {
	ID            string             `json:"id"`
	RuleID        DiagnosticRuleID   `json:"rule_id"`
	Severity      DiagnosticSeverity `json:"severity"`
	DocumentID    string             `json:"document_id"`
	StartUTF16    int                `json:"start_utf16"`
	EndUTF16      int                `json:"end_utf16"`
	LineNumber    int                `json:"line_number"`
	Message       string             `json:"message"`
	EntityID      string             `json:"entity_id,omitempty"`
	ForeshadowID  string             `json:"foreshadow_id,omitempty"`
	Evidence      []string           `json:"evidence"`
	ProposedFix   *ProposedQuickFix  `json:"proposed_fix,omitempty"`
	Source        string             `json:"source"` // "builtin_semantic" | "auctra_bridge"
}

type DiagnosticsInput struct {
	SeriesID        string
	Document        DocumentDetail
	ChapterSeq      int
	Lexicon         LexiconSnapshot
	Mentions        []MentionSpan
	StatesByEntity  map[string][]EntityStateSlice
	Foreshadows     []ForeshadowItem
	BeatCards       []BeatCardItem
	EnabledRules    []DiagnosticRuleID // empty = all 6 rules
	CraftContract   CraftContractConfig
}

type DiagnosticsReport struct {
	DocumentID      string              `json:"document_id"`
	ContentHash     string              `json:"content_hash"`
	AuthoringEngine string              `json:"authoring_engine"`
	DegradedFrom    string              `json:"degraded_from,omitempty"`
	FallbackReason  string              `json:"fallback_reason,omitempty"`
	Findings        []DiagnosticFinding `json:"findings"`
	Counts          map[string]int      `json:"counts"` // error, warning, info
	LatencyMs       int64               `json:"latency_ms"`
}

func DefaultCraftContractConfig() CraftContractConfig
func RunDiagnostics(in DiagnosticsInput) DiagnosticsReport
```

---

### 3.5 `internal/drama/foreshadow.go` & `internal/drama/plot_grid.go` — Foreshadowing Ledger, Plot Grid & Dual-Track Timeline

#### Foreshadowing Ledger (`internal/drama/foreshadow.go`)
- **State Machine**:
  - Allowed statuses: `planned`, `planted`, `echoed`, `paid_off`, `dropped`.
  - Valid transitions:
    - `planned → planted | dropped`
    - `planted → echoed | paid_off | dropped`
    - `echoed → echoed | paid_off | dropped`
    - `paid_off → paid_off` (metadata edits only; cannot regress to `planned`)
    - `dropped → planned` (explicit revival allowed)
  - Transitioning to `dropped` requires a non-empty `drop_reason`. Transitioning to `planted` or `paid_off` requires `planted_doc_id` / `payoff_doc_id` (or explicit chapter sequence). Any invalid transition returns `ErrInvalidForeshadowTransition` (`400 invalid_foreshadow_transition`).
- **Overdue Health Evaluation**:
  - `healthy`: `due_by_chapter_seq == 0` or `current_chapter_seq <= due_by_chapter_seq - 2`
  - `approaching`: `current_chapter_seq >= due_by_chapter_seq - 1 && current_chapter_seq <= due_by_chapter_seq`
  - `overdue`: `status ∈ {planted, echoed} && due_by_chapter_seq > 0 && current_chapter_seq > due_by_chapter_seq` (`overdue_chapters = current_chapter_seq - due_by_chapter_seq`)
  - `resolved` (`paid_off`) / `dropped` (`dropped`).

```go
package drama

type ForeshadowStatus string

const (
	ForeshadowPlanned ForeshadowStatus = "planned"
	ForeshadowPlanted ForeshadowStatus = "planted"
	ForeshadowEchoed  ForeshadowStatus = "echoed"
	ForeshadowPaidOff ForeshadowStatus = "paid_off"
	ForeshadowDropped ForeshadowStatus = "dropped"
)

type ForeshadowEchoRef struct {
	DocumentID string `json:"document_id"`
	ChapterSeq int    `json:"chapter_seq"`
	StartUTF16 int    `json:"start_utf16,omitempty"`
	EndUTF16   int    `json:"end_utf16,omitempty"`
	Note       string `json:"note"`
}

type ForeshadowItem struct {
	ID                string              `json:"id"`
	SeriesID          string              `json:"series_id"`
	Code              string              `json:"code"` // F01, F02, ...
	Title             string              `json:"title"`
	Description       string              `json:"description"`
	Status            ForeshadowStatus    `json:"status"`
	PlantedDocID      string              `json:"planted_doc_id,omitempty"`
	PlantedChapterSeq int                 `json:"planted_chapter_seq,omitempty"`
	PlantedStartUTF16 int                 `json:"planted_start_utf16,omitempty"`
	PlantedEndUTF16   int                 `json:"planted_end_utf16,omitempty"`
	EchoRefs          []ForeshadowEchoRef `json:"echo_refs"`
	PayoffDocID       string              `json:"payoff_doc_id,omitempty"`
	PayoffChapterSeq  int                 `json:"payoff_chapter_seq,omitempty"`
	DueByChapterSeq   int                 `json:"due_by_chapter_seq,omitempty"`
	RelatedEntityIDs  []string            `json:"related_entity_ids"`
	DropReason        string              `json:"drop_reason,omitempty"`
	Health            string              `json:"health"` // healthy | approaching | overdue | resolved | dropped
	OverdueChapters   int                 `json:"overdue_chapters"`
	Version           int64               `json:"version"`
}

var ErrInvalidForeshadowTransition = errors.New("drama: invalid foreshadow status transition")

func ValidateForeshadowTransition(from, to ForeshadowStatus, dropReason string) error
func EvaluateForeshadowHealth(item ForeshadowItem, currentChapterSeq int) (health string, overdueChapters int)
func NextForeshadowCode(existing []ForeshadowItem) string
```

#### Plot Grid & Dual-Track Story Timeline (`internal/drama/plot_grid.go`)
- **Plot Grid Projection**: Builds a sparse matrix of `StoryLaneItem[]` × ordered `PlotColumn[]` (derived from chapters/episodes in the Drama Tree), placing `BeatCardItem` cells at `(lane_id, chapter_seq)` with linked `document_id`, `entity_ids`, and `foreshadow_ids`.
- **Dual-Track Story Timeline**: Strictly distinct from v0.4's Room 5 AV `timeline_tracks` (seconds/frames). Projects every `BeatCardItem` onto two orthogonal axes:
  1. **Narrative Track** (`narrative_order_key`): exact reader/viewer reveal order.
  2. **Chronological Track** (`story_day_offset`, `story_time_iso`, `era_label`, `timeline_branch_id`): in-universe historical time, supporting parallel timeline branches (e.g., `main`, `flashback_2088`, `branch_b`) and **Countdown Invariant Validation** (`ValidateDualTrackTimeline`: detects non-monotonic countdown ticks on the same branch, flashbacks missing chronological anchors, and cross-branch teleportation overlaps where one character appears simultaneously in two distant locations).
- **Promotion Lineage Helper**: Defines `PromotionProvenance` and `AttachPromotionProvenance` (ready for Wave B integration with `CompileSceneToShots`).

```go
package drama

type StoryLaneItem struct {
	ID         string  `json:"id"`
	SeriesID   string  `json:"series_id"`
	Code       string  `json:"code"`
	Title      string  `json:"title"`
	LaneKind   string  `json:"lane_kind"` // main_plot | tech_tree | faction_conflict | antagonist_arc | foreshadow_track | character_arc | side_lore
	ColorToken string  `json:"color_token"`
	SortKey    float64 `json:"sort_key"`
	Collapsed  bool    `json:"collapsed"`
	Version    int64   `json:"version"`
}

type BeatCardItem struct {
	ID                string   `json:"id"`
	SeriesID          string   `json:"series_id"`
	LaneID            string   `json:"lane_id"`
	DocumentID        string   `json:"document_id,omitempty"`
	EpisodeID         string   `json:"episode_id,omitempty"`
	ChapterSeq        int      `json:"chapter_seq"`
	NarrativeOrderKey float64  `json:"narrative_order_key"`
	StoryTimeISO      string   `json:"story_time_iso,omitempty"`
	StoryDayOffset    float64  `json:"story_day_offset"`
	EraLabel          string   `json:"era_label,omitempty"`
	TimelineBranchID  string   `json:"timeline_branch_id"` // default "main"
	CountdownLabel    string   `json:"countdown_label,omitempty"`
	CountdownValue    *float64 `json:"countdown_value,omitempty"`
	Title             string   `json:"title"`
	Summary           string   `json:"summary"`
	Status            string   `json:"status"` // planned | drafted | revised | locked
	EntityIDs         []string `json:"entity_ids"`
	ForeshadowIDs     []string `json:"foreshadow_ids"`
	Version           int64    `json:"version"`
}

type PlotColumn struct {
	ChapterSeq int      `json:"chapter_seq"`
	DocumentID string   `json:"document_id,omitempty"`
	EpisodeID  string   `json:"episode_id,omitempty"`
	Title      string   `json:"title"`
	WordCount  int      `json:"word_count"`
	Status     string   `json:"status"`
}

type PlotGridProjection struct {
	SeriesID     string           `json:"series_id"`
	Lanes        []StoryLaneItem  `json:"lanes"`
	Columns      []PlotColumn     `json:"columns"`
	BeatCards    []BeatCardItem   `json:"beat_cards"`
	Foreshadows  []ForeshadowItem `json:"foreshadows"`
}

type TimelineValidationIssue struct {
	Code       string   `json:"code"` // countdown_non_monotonic | simultaneous_character_conflict | branch_anchor_missing
	Severity   string   `json:"severity"`
	BranchID   string   `json:"branch_id"`
	BeatCardIDs []string `json:"beat_card_ids"`
	Message    string   `json:"message"`
}

type DualTrackTimelineProjection struct {
	SeriesID           string                    `json:"series_id"`
	NarrativeTrack     []BeatCardItem            `json:"narrative_track"`
	ChronologicalTrack []BeatCardItem            `json:"chronological_track"`
	Branches           []string                  `json:"branches"`
	Issues             []TimelineValidationIssue `json:"issues"`
}

type PromotionProvenance struct {
	SourceDocID       string   `json:"source_doc_id"`
	AdaptedFromDocID  string   `json:"adapted_from_doc_id,omitempty"`
	EntityIDs         []string `json:"entity_ids"`
	SceneRef          string   `json:"scene_ref"`
	AuctraCanonDigest string   `json:"auctra_canon_digest"`
}

func BuildPlotGrid(seriesID string, docs []DocumentNode, lanes []StoryLaneItem, cards []BeatCardItem, foreshadows []ForeshadowItem) PlotGridProjection
func BuildDualTrackTimeline(seriesID string, cards []BeatCardItem) DualTrackTimelineProjection
func ValidateDualTrackTimeline(cards []BeatCardItem) []TimelineValidationIssue
func ComputeLocalCanonDigest(docContentHash, lexiconDigest string) string
func AttachPromotionProvenance(shot *domain.Shot, prov PromotionProvenance)
```

---

## 4. Auctra Deep Bridge Layer (`internal/auctrabridge/` — Wave A Pure-Go Package)

### 4.1 Consumer-Neutral Boundary & Security Rules

`internal/auctrabridge` is a **strictly consumer-neutral typed loopback client**. It enforces four non-negotiable security & coupling invariants:

1. **NO Direct Filesystem or Database Coupling**: `internal/auctrabridge` MUST NEVER read `.auctra/**`, Auctra connection lockfiles, or Auctra SQLite files. Every byte exchanged with Auctra goes through documented HTTP/JSON endpoints declared by `auctra serve contract --format manifest` (or `auctra.workbench.owner.v1` discovery on loopback).
2. **Loopback-Only Transport Guard**: Endpoint URLs MUST parse to `http://127.0.0.1:<port>` or `http://localhost:<port>` or `http://[::1]:<port>`. Any non-loopback or non-HTTP(S) URL is rejected immediately with `ErrNonLoopbackEndpoint` (`400 non_loopback_auctra_endpoint`), preventing SSRF.
3. **Fail-Closed Capability Negotiation**: Before invoking any remote capability, the client verifies that the capability ID and compatible schema/event digests exist in the probed `ContractManifest`. Missing capabilities or digest mismatches NEVER fall back to undocumented endpoints — they return `*CapabilityMissingError` or `*ContractMismatchError`, allowing MuWeave's upper layer to degrade cleanly to `authoring_engine: "builtin_semantic"`.
4. **Zero Plaintext Secret / Host Path Exposure**: Outbound requests never embed provider API keys (Auctra reads its own `0600` provisioned `~/.config/auctra/muweave.env`); any error returned from Auctra is scrubbed through `publicdata.Text` before surfacing on MuWeave's wire.

### 4.2 Locked Cross-Repo Auctra Capability Catalog (Aligned Verbatim with s101)

| Capability / Contract ID | Source | Operations / Dimensions Consumed | Mode A Degradation Strategy |
| --- | --- | --- | --- |
| `auctra.workbench.owner.v1` | Existing Auctra | Loopback owner discovery, daemon identity, `schema_digest`, `event_digest`, active project scope | Mark `auctra_bridge` offline; stay in `builtin_semantic` |
| `text.working-copy.*` | Existing Auctra (17 loopback ops) | Read ops (`status`, `list`, `read`, `diff`, `validate`, `history`, `export`); Review-gated write ops (`draft`, `patch`, `stage`, `unstage`, `commit`, `rollback`, `resolve`, `lock`, `unlock`, `sync`) | Read/write MuWeave OLTP `drama_document_bodies` + GitFS mirrors directly |
| `auctra.screenplay_room.v1alpha1` | Existing Auctra | Screenplay room breakdown, beat alignment, scene adaptation handoff | Built-in `ParseScreenplayToBeatsAndShots` + `CompileSceneToShots` |
| `auctra.graph_projection.v2` | Existing Auctra (Graph Kit v2 — 10D) | All 10 canonical dimensions: `cast.relationship`, `volume.architecture`, `power.resource_backlash`, `faction.cohort`, `regret.accountability`, `foreshadow.payoff`, `knowledge.boundary`, `continuity.state`, `rule.obligation`, `source.coverage_gap` | Built-in co-occurrence & `EntityRelationEdge` + `ForeshadowItem` projection (`strict=false`); `424 auctra_capability_missing` (`strict=true`) |
| `auctra.graph_workspace_session.v1` | Existing Auctra | Persisted graph viewport, pinned node layouts, dimension filters, saved sessions | MuWeave OLTP `drama_canvas_states` (`canvas_kind: "knowledge_graph"`) |
| `atlas.project` | Existing Auctra | Multi-scale world maps, location pins, character movement trajectories, chapter time slices | MuWeave Bible `location` anchors + `drama_canvas_states` (`canvas_kind: "story_atlas"`) |
| `kg` | Existing Auctra | Underlying knowledge graph query & canonical digest (`canon_digest`) | Local `ComputeLocalCanonDigest(content_hash, lexicon_digest)` |
| `work.candidate.*` | Existing Auctra | Pending AI/graph-completion/rename proposals, human review decisions (`approve`/`reject`), atomic apply receipts (`auto_accept: false`) | Local review-gated `RenamePlan` + `DiagnosticFinding.ProposedFix` queue |
| `auctra.narrative_room.v1alpha1` | s101 OpenSpec `auctra-narrative-authoring-room-v1` | Unified narrative authoring room projection (chapters, scene cards, active threads, canon digest) | MuWeave `drama_documents` + `PlotGridProjection` + `DualTrackTimelineProjection` |
| `auctra.entity_lexicon.v1` | s101 OpenSpec `auctra-entity-hover-diagnostics-v1` | Rich entity lexicon with aliases, exclusions, scene-boost rules & canonical IDs | `drama.BuildLexicon` (local `drama_entities` + Bible anchors) |
| `auctra.entity_hover_card.v1` | s101 OpenSpec `auctra-entity-hover-diagnostics-v1` | Temporal hover card (state evolution, epistemic `known_facts`/`forbidden_or_unknown_facts`, active relations) — fused with MuWeave portrait `CASURI` & WAV `SampleURL` | `drama.ResolveHoverCard` (local `<15ms`) |
| `auctra.mention_index.v1` | s101 OpenSpec `auctra-entity-hover-diagnostics-v1` | Bidirectional UTF-16 mention spans & disambiguation overrides | `drama.IndexDocumentMentions` + `drama.BuildEntityBacklinks` |
| `auctra.editor_diagnostics.v1` | s101 OpenSpec `auctra-entity-hover-diagnostics-v1` | Deep continuity diagnostics & review-gated quick-fix candidates | `drama.RunDiagnostics` (local 6-rule deterministic engine) |

### 4.3 `internal/auctrabridge/` Package Layout & Go Interface Signatures (Wave A)

```text
internal/auctrabridge/
├── types.go        # ContractManifest, CapabilityID, GraphDimension (10 constants), typed errors, DTOs
├── probe.go        # Prober: CLI manifest parser + loopback owner discovery + digest verification + TTL cache
├── client.go       # BridgeClient interface + HTTPClient (loopback-only guard, fail-closed capability checks)
├── mapper.go       # Pure DTO mappers fusing Auctra semantics with MuWeave StyleAnchor/VoiceProfile/CastMatrix
└── bridge_test.go  # httptest loopback fixtures: happy path, fail-closed capability_missing, digest mismatch, SSRF guard
```

Key exported Go signatures:

```go
package auctrabridge

type CapabilityID string

const (
	CapWorkbenchOwner        CapabilityID = "auctra.workbench.owner.v1"
	CapTextWorkingCopy       CapabilityID = "text.working-copy"
	CapScreenplayRoom        CapabilityID = "auctra.screenplay_room.v1alpha1"
	CapGraphProjectionV2     CapabilityID = "auctra.graph_projection.v2"
	CapGraphWorkspaceSession CapabilityID = "auctra.graph_workspace_session.v1"
	CapAtlasProject          CapabilityID = "atlas.project"
	CapKG                    CapabilityID = "kg"
	CapWorkCandidate         CapabilityID = "work.candidate"
	CapNarrativeRoom         CapabilityID = "auctra.narrative_room.v1alpha1"
	CapEntityLexicon         CapabilityID = "auctra.entity_lexicon.v1"
	CapEntityHoverCard       CapabilityID = "auctra.entity_hover_card.v1"
	CapMentionIndex          CapabilityID = "auctra.mention_index.v1"
	CapEditorDiagnostics     CapabilityID = "auctra.editor_diagnostics.v1"
)

type GraphDimension string

const (
	DimCastRelationship      GraphDimension = "cast.relationship"
	DimVolumeArchitecture    GraphDimension = "volume.architecture"
	DimPowerResourceBacklash GraphDimension = "power.resource_backlash"
	DimFactionCohort         GraphDimension = "faction.cohort"
	DimRegretAccountability  GraphDimension = "regret.accountability"
	DimForeshadowPayoff      GraphDimension = "foreshadow.payoff"
	DimKnowledgeBoundary     GraphDimension = "knowledge.boundary"
	DimContinuityState       GraphDimension = "continuity.state"
	DimRuleObligation        GraphDimension = "rule.obligation"
	DimSourceCoverageGap     GraphDimension = "source.coverage_gap"
)

// AllGraphDimensions returns all 10 canonical Graph Kit v2 dimensions in deterministic order.
func AllGraphDimensions() []GraphDimension
func (d GraphDimension) IsValid() bool

// Typed fail-closed errors.
type CapabilityMissingError struct {
	Capability CapabilityID
	Reason     string
	Available  []CapabilityID
}
type ContractMismatchError struct {
	Field    string // "schema_digest" | "event_digest" | "contract_version"
	Expected string
	Actual   string
}

var (
	ErrNonLoopbackEndpoint = errors.New("auctrabridge: endpoint must be loopback (127.0.0.1, localhost, or ::1)")
	ErrDaemonUnavailable   = errors.New("auctrabridge: local auctra serve daemon is unavailable")
)

type ContractManifest struct {
	ContractVersion string                       `json:"contract_version"`
	OwnerContract   string                       `json:"owner_contract"` // "auctra.workbench.owner.v1"
	SchemaDigest    string                       `json:"schema_digest"`
	EventDigest     string                       `json:"event_digest"`
	Capabilities    map[CapabilityID]CapEndpoint `json:"capabilities"`
}

type CapEndpoint struct {
	Version    string   `json:"version"`
	BasePath   string   `json:"base_path"`
	Operations []string `json:"operations,omitempty"`
}

type ProbeResult struct {
	Reachable           bool              `json:"reachable"`
	EndpointURL         string            `json:"endpoint_url"`
	ContractVersion     string            `json:"contract_version"`
	SchemaDigest        string            `json:"schema_digest"`
	EventDigest         string            `json:"event_digest"`
	Capabilities        []CapabilityID    `json:"capabilities"`
	MissingCapabilities []CapabilityID    `json:"missing_capabilities"`
	CanonDigest         string            `json:"canon_digest,omitempty"`
	ProbedAt            time.Time         `json:"probed_at"`
	FallbackReason      string            `json:"fallback_reason,omitempty"`
}

// BridgeClient is the consumer-neutral interface implemented by HTTPClient and mock test doubles.
type BridgeClient interface {
	Probe(ctx context.Context, forceRefresh bool) (ProbeResult, error)
	HasCapability(cap CapabilityID) bool
	GetEntityLexicon(ctx context.Context, projectID string) (RemoteLexiconPayload, error)
	GetEntityHoverCard(ctx context.Context, req RemoteHoverCardRequest) (RemoteHoverCardPayload, error)
	GetMentionIndex(ctx context.Context, projectID, docRef string) (RemoteMentionIndexPayload, error)
	GetEditorDiagnostics(ctx context.Context, req RemoteDiagnosticsRequest) (RemoteDiagnosticsPayload, error)
	GetNarrativeRoom(ctx context.Context, projectID string) (RemoteNarrativeRoomPayload, error)
	GetGraphProjection(ctx context.Context, projectID string, dim GraphDimension, chapterSeq int) (RemoteGraphProjectionPayload, error)
	GetGraphWorkspaceSession(ctx context.Context, projectID, sessionID string) (RemoteGraphSessionPayload, error)
	SaveGraphWorkspaceSession(ctx context.Context, projectID string, session RemoteGraphSessionPayload) (RemoteGraphSessionPayload, error)
	GetAtlasProject(ctx context.Context, projectID string, chapterSeq int) (RemoteAtlasPayload, error)
	ListCandidates(ctx context.Context, projectID, status string) ([]RemoteCandidate, error)
	DecideCandidate(ctx context.Context, projectID, candidateID string, req RemoteCandidateDecision) (RemoteCandidateReceipt, error)
	InvokeWorkingCopy(ctx context.Context, projectID string, req WorkingCopyRequest) (WorkingCopyResponse, error)
}

// ValidateLoopbackURL enforces strict loopback-only endpoints (127.0.0.1 / localhost / ::1).
func ValidateLoopbackURL(rawURL string) error
func ParseContractManifest(raw []byte) (ContractManifest, error)
func NewHTTPClient(cfg ClientConfig) (*HTTPClient, error)
```

### 4.4 `internal/hub/templates/auctra.yaml` Upgrade Path (Wave A)

**Audit Finding**: Current `internal/hub/templates/auctra.yaml` declares an obsolete `story_bible` action calling `auctra bible --json --path ...` which no longer aligns with canonical Auctra CLI subcommands and lacks contract discovery / graph export hooks.

**v0.6 Upgraded Manifest Spec (`internal/hub/templates/auctra.yaml`)**:
- Retires `auctra bible` and replaces it with canonical Auctra CLI actions:
  - `serve_contract`: `auctra serve contract --format manifest` (used by `auctrabridge.Prober` for CLI-side manifest inspection without starting a server)
  - `project_status`: `auctra project status --json --path {{.input.project_dir}}`
  - `graph_export`: `auctra graph workspace export --json --path {{.input.project_dir}}`
  - `adapt_episode`: `auctra adaptation --json --path {{.input.project_dir}}` (preserved for backward compatibility with v0.4 pipelines)
- Expands `slots` to `["text.script", "text.adaptation", "text.story_bible", "text.narrative_authoring", "text.knowledge_graph"]`.
- Strictly preserves `credentials.inject_env` (`OPENAI_API_KEY: "cred://openai/default"`, `OPENAI_BASE_URL: "cred://openai/default#base_url"`, `ANTHROPIC_API_KEY: "optional:cred://anthropic/default"`) and `credentials.provision_target` (`kind: rendered_env_file`, `path: "~/.config/auctra/muweave.env"`, `mode: "0600"`).

---

## 5. Governed Write Loop & v0.5 `agent_activity_events` Integration

Every write originating from AI Director Assistant, MCP tools, Auctra `work.candidate.*`, or Safe Cross-Doc Rename executes the exact same 5-step state machine:

1. **Proposal**: Computed read-only (with `auto_accept: false`), producing exact UTF-16 hunks or entity/graph deltas plus `expected_doc_versions` and `blast_radius_ids`.
2. **Activity Broadcast (v0.5 Reuse)**: Calls `oltp.Store.AppendAgentActivity` with `status: "awaiting_approval"`, `target_type` (`"document" | "entity" | "foreshadow" | "graph" | "candidate"`), `target_ids`, and `blast_radius_ids` so v0.5's `AgentActivityRelay` streams the pending action to all subscribers.
3. **Explicit Human Confirm**: Requires an explicit human confirmation call (`POST /api/v1/drama/entities/{id}/rename-apply` or `POST /api/v1/auctra/candidates/{id}/decision` or `POST /api/v1/assistant/actions/{id}/confirm`) with `approved: true` / `decision: "approve"`.
4. **Optimistic-Lock Atomic Commit**: Inside one database transaction, validates every affected record's `version` (`409 version_conflict` or `409 rename_conflict` on mismatch), commits OLTP rows + clean GitFS mirror updates atomically, and never inserts syntax pollution.
5. **Receipt & Event Emission**: Emits an immutable `Receipt` (`receipt_id`, `applied_at`, `updated_ids`, `new_versions`, `canon_digest`), appends `agent_activity_events` with `status: "completed"`, and publishes the corresponding v0.6 SSE event (`drama.lexicon_updated`, `drama.candidate_changed`, etc.).

---

## 6. Two-Wave Zero-Conflict Implementation Plan (Codex Execution Blueprint)

To guarantee **zero merge conflict** with the parallel v0.5 Loom Spatial OS implementation in the same workspace, backend delivery is strictly split into **Wave A** and **Wave B**.

### 6.1 Wave A — Immediate Zero-Conflict Parallel Delivery

Wave A touches **ZERO files** owned by v0.5 (`docs/v0.5-api-contract.md`, `web/**`, `internal/storage/oltp/**`, `internal/api/**`, `internal/app/**`, `internal/mcp/**`, `internal/assistant/**`, `internal/domain/pipeline.go`).

| Lane | Exclusive File Lease (Wave A) | Deliverables |
| --- | --- | --- |
| **Lane A1: Built-in Semantic Kernel** | `internal/drama/lexicon.go`<br>`internal/drama/lexicon_test.go`<br>`internal/drama/mentions.go`<br>`internal/drama/mentions_test.go`<br>`internal/drama/hover_card.go`<br>`internal/drama/hover_card_test.go` | Unified lexicon builder, UTF-16 mapper, rune-trie Aho-Corasick matcher (`exclude_patterns` + `scene_boost_required` + ASCII word boundary + longest-match-first), bidirectional mention indexer + pin/ignore/rebind override relocation, safe rename planner/splicer, `<15ms` temporal audiovisual hover card resolver. |
| **Lane A2: Continuity, Foreshadowing & Plot Grid** | `internal/drama/diagnostics.go`<br>`internal/drama/diagnostics_test.go`<br>`internal/drama/foreshadow.go`<br>`internal/drama/foreshadow_test.go`<br>`internal/drama/plot_grid.go`<br>`internal/drama/plot_grid_test.go` | All 6 deterministic diagnostic rules (incl. 150-char exposition guard & knowledge boundary leak), foreshadowing ledger state machine + overdue calculator, sparse Plot Grid builder, Dual-Track Timeline + countdown validator, `PromotionProvenance` helpers. |
| **Lane A3: Auctra Deep Bridge & Template** | `internal/auctrabridge/types.go`<br>`internal/auctrabridge/probe.go`<br>`internal/auctrabridge/client.go`<br>`internal/auctrabridge/mapper.go`<br>`internal/auctrabridge/bridge_test.go`<br>`internal/hub/templates/auctra.yaml` | Fail-closed capability prober (`auctra serve contract --format manifest` + `auctra.workbench.owner.v1`), loopback-only typed HTTP client for all locked s101 contracts + 10D Graph Kit v2 + 17 working-copy ops, MuWeave AV fusion mappers, upgraded `auctra.yaml` retiring `auctra bible`. |

#### Mandatory Wave A Test & Benchmark Matrix

1. **Chinese No-Space Disambiguation Tests (`lexicon_test.go`)**:
   - Longest-match-first: aliases `["林", "林墨", "林墨白"]` on `"林墨白与林墨对视"` → matches `"林墨白"` and `"林墨"`, never overlapping fragments.
   - Negative exclusion: character `"石头"` with `exclude_patterns: ["一块石头", "石头路"]` on `"他捡起一块石头砸向石头"` → first `"石头"` excluded, second `"石头"` matched when boosted.
   - `scene_boost_required`: common-noun alias suppressed when absent from `SceneEntityIDs` and enabled when present or explicitly `pin`ned.
   - UTF-16 fidelity: mixed CJK + ASCII + emoji (`"林墨🔥在九号扇区"`) verifies exact UTF-16 offsets (surrogate pair = 2 units) and rejects mid-surrogate ranges with `ErrInvalidUTF16Range`.
   - Performance benchmark: `BenchmarkAhoCorasickScan10kCJK` MUST complete in **`<2ms/op`** on a 10,000-rune Chinese chapter with 200 registered entities/aliases.
2. **Zero-Pollution Mentions & Safe Rename Tests (`mentions_test.go`)**:
   - Body SHA-256 hash identical before and after indexing.
   - `pin`/`ignore`/`rebind` override survives small edits upstream via context relocation.
   - `PlanEntityRename` detects alias collisions, locked-document warnings, and `ApplyRenameHunks` preserves exact UTF-16 spacing across multi-match lines without corrupting neighboring characters.
3. **Temporal Hover Card Tests (`hover_card_test.go`)**:
   - Entity with state slices at chapters 1, 4, 8 queried at chapter 5 returns chapter 4 state (zero chapter 8 spoilers!), fuses portrait `CASURI`, WAV `SampleURL`, `CastMatrix` shot counts, and completes `BenchmarkResolveHoverCard` in **`<15ms/op`** (target `<1ms/op` in-memory).
4. **Continuity Diagnostics Tests (`diagnostics_test.go`)**:
   - Fires exact UTF-16 ranges for all 6 rules: character speaking a `forbidden_or_unknown_facts` secret, backward day/countdown contradiction, overdue `F01`, a 180-Han-char continuous technical exposition paragraph (`craft_contract_guard`), deceased character speaking, and 3x recurring unregistered character — verifying every `ProposedQuickFix.AutoAccept == false`.
5. **Foreshadowing & Dual-Track Timeline Tests (`foreshadow_test.go`, `plot_grid_test.go`)**:
   - Enforces all legal/illegal state transitions, mandatory `drop_reason`, overdue chapter math, parallel timeline branches, and countdown non-monotonicity detection.
6. **Auctra Bridge Contract Tests (`bridge_test.go`)**:
   - Mock `httptest` loopback server serving `ContractManifest` + all capabilities; tests fail-closed `*CapabilityMissingError` when `auctra.entity_hover_card.v1` or `auctra.graph_projection.v2` is absent, `*ContractMismatchError` on stale `schema_digest`, `ErrNonLoopbackEndpoint` on `http://10.0.0.5:8080` or `https://evil.example.com`, secret/host-path redaction on upstream 500 errors, and zero filesystem access assertions.

**Wave A Gate Commands**:
```sh
CGO_ENABLED=0 go vet ./internal/drama/... ./internal/auctrabridge/... ./internal/hub/...
CGO_ENABLED=0 go test -count=1 ./internal/drama/... ./internal/auctrabridge/... ./internal/hub/...
CGO_ENABLED=1 go test -count=1 -race ./internal/drama/... ./internal/auctrabridge/...
CGO_ENABLED=0 go test -bench=. -benchmem ./internal/drama/...
```

### 6.2 Wave B — Post-v0.5 Wiring & Full Control Plane Integration

Executed strictly after v0.5 Loom Spatial OS merges into `main`:

| Touchpoint | Files (Wave B) | Responsibility |
| --- | --- | --- |
| **OLTP v0.6 Schema & Repo** | `internal/storage/oltp/models_v06.go` (new)<br>`internal/storage/oltp/repo_v06.go` (new)<br>`internal/storage/oltp/v06_test.go` (new)<br>`internal/storage/oltp/db.go` (1-line `MigrateV06` hook) | 8 `V06Models()` tables, SQLite + PostgreSQL GIN indexes, workspace-scoped optimistic-lock CRUD. |
| **App Container & Orchestrator** | `internal/app/v06.go` (new)<br>`internal/app/container.go` (wire `AuctraBridge` + `Authoring`) | Dual-mode selector (`auctra_bridge` ↔ `builtin_semantic`), governed rename/candidate commit tx, `agent_activity_events` & SSE emission. |
| **Promotion Provenance** | `internal/drama/compiler.go` (additive metadata fields only) | Populate `source_doc_id`, `adapted_from_doc_id`, `entity_ids`, `scene_ref`, `auctra_canon_digest` onto compiled shots and `ArtifactLineage`. |
| **HTTP/SSE API** | `internal/api/v06_authoring.go` (new)<br>`internal/api/v06_auctra.go` (new)<br>`internal/api/v06_test.go` (new)<br>`internal/api/server.go` (1-line `registerV06Routes(mux)`) | All `/api/v1/drama/*` & `/api/v1/auctra/*` endpoints defined in [v0.6 wire contract](v0.6-authoring-api-contract.md). |
| **CLI & MCP Parity** | `internal/cli/cmd_v06.go` (new) + `root.go` wire<br>`internal/mcp/v06.go` (new) + `server.go` wire (42 → 52 tools) | Complete `--json`/`--agent`/`--dry-run` CLI parity and 10 new native MCP tools. |
| **Verified Backup Extension** | `internal/auth/backup.go` + `internal/auth/auth_test.go` | Snapshot/restore v0.4 + v0.5 + v0.6 tables (`omitempty` backward-compatible `muweave.backup/v1`) + `bible/` & `.md`/`.fountain` GitFS allowlist + strict `.auctra/**` exclusion. |

**Wave B Full Verification Gate**:
```sh
CGO_ENABLED=0 go vet ./...
CGO_ENABLED=0 go test -count=1 ./...
CGO_ENABLED=1 go test -count=1 -race ./...
CGO_ENABLED=0 go build -o ./bin/muweave ./cmd/muweave
```
Plus mandatory negative security tests: cross-workspace `403 forbidden_workspace` across every v0.6 endpoint, zero plaintext secret/host-path leakage across HTTP/SSE/MCP/backup ZIP, `409 version_conflict` & `409 rename_conflict` rollback tests, and `muweave.backup/v1` round-trip verification.
