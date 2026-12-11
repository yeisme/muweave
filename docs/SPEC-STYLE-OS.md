# MuWeave v0.9 Unified Style OS Specification (`docs/SPEC-STYLE-OS.md`)

> **Status**: **FROZEN** normative contract for Milestone B (`internal/styleos/**`, `internal/storage/oltp/models_v09_styleos.go`, `internal/storage/oltp/repo_v09_styleos.go`, `internal/api/v09_styleos.go`, `internal/mcp/**`, `internal/cli/**`, `web/src/views/styles/**`, `web/src/components/styles/**`, `web/src/components/shell/AppShell.tsx`).
> **Parent Index**: [SPEC-INDEX.md](SPEC-INDEX.md) · **Companion Specs**: [SPEC-ASSETS-DAM.md](SPEC-ASSETS-DAM.md) · [SPEC-WEFT-BRIDGE.md](SPEC-WEFT-BRIDGE.md) · [SPEC-UX-AND-INTERACTION.md](SPEC-UX-AND-INTERACTION.md)

---

## 1. Architectural Thesis — Style as First-Class Unified Infrastructure

Style (`风格`) is **NOT** a sub-tab of Character Bible (`/bible`).
- **Character Bible (`/bible`, `⌘2`)** owns narrative entities (*WHO & WHAT*): Characters, Worlds, Props, Voices, and binds to `@风格`.
- **Style Engine (`/styles`, `⌘3`)** is a workspace-scoped **Unified Style OS** (*HOW IT LOOKS, MOVES & SOUNDS*) that cuts across Script, Bible, Storyboard, Timeline, Media DAM, Pipeline DAG, ACP Agents, CLI, MCP, and Weft Inspiration!

### 1.1 10-Page Desktop App Shell (`⌘0–⌘9`, UX-01 Compliant)

| Shortcut | `AppPageId` | Path | Label | Group |
| --- | --- | --- | --- | --- |
| `⌘0` | `home` | `/home` | 首页 | `home` |
| `⌘1` | `script` | `/script` | 剧本 | `creative` |
| `⌘2` | `bible` | `/bible` | 圣经 | `creative` |
| **`⌘3`** | **`styles`** | **`/styles`** | **风格** | **`creative`** |
| `⌘4` | `storyboard` | `/storyboard` | 分镜 | `creative` |
| `⌘5` | `timeline` | `/timeline` | 粗剪 | `creative` |
| `⌘6` | `assets` | `/assets` | 资产库 | `creative` |
| `⌘7` | `loom` | `/loom` | 流水线 | `orchestration` |
| `⌘8` | `agents` | `/agents` | Agent 枢纽 | `orchestration` |
| `⌘9` | `telemetry` | `/telemetry` | 留存 | `orchestration` |

Titlebar MUST remain strictly single-row `52px` height at `>= 1280px` with zero wrap, and zero overlap at `390×844` mobile!

---

## 2. Database Schema (`internal/storage/oltp/models_v09_styleos.go`)

1. **`style_packs`** (`StylePackModel`):
   - `ID` (pk, logical style ID e.g. `ink-cyber-noir`), `WorkspaceID` (idx), `Handle` (unique lowercase ASCII slug per workspace e.g. `ink-cyber-noir`), `AliasesJSON` (`[]string`, e.g. `["雨夜赛博水墨", "墨雨"]`), `Name`, `Description`, `ActiveVersion` (`v1.0`), `LockedVersion` (`v1.0` or `""`), `ExtendsStyleRef` (optional parent `<handle>@<version>` for CSS-like inheritance!), `CoverAssetID`, `TagsJSON` (`[]string`), `Scope` (`"workspace" | "series"`), `SeriesID`, `CreatedAt`, `UpdatedAt`.
   - On first access of a workspace, `styleos.Service` MUST automatically seed/sync any existing GitFS styles (such as `ink-cyber-noir@v1.0`) into `style_packs` so existing projects appear immediately with zero migration friction!
2. **`style_asset_links`** (`StyleAssetLinkModel`):
   - `ID` (pk, `sal_...`), `WorkspaceID` (idx), `StyleID` (idx), `StyleVersion` (idx), `AssetID` (idx), `Role` (idx), `Weight` (`float64`, `0.1..1.0`, default `1.0`), `Note`, `DriftScore` (`float64`, `-1` if unmeasured), `CreatedAt`.
   - **10 Canonical `role` Values**:
     - Defining roles: `palette_ref`, `lighting_ref`, `lineart_ref`, `texture_grain`, `lut_cube`, `motion_ref`, `audio_bed`, `anti_ref`
     - Proof/Output roles: `calibration_proof`, `rendered_output`
   - Unique index on `(workspace_id, style_id, style_version, asset_id, role)`.
3. **`style_model_mappings`** (`StyleModelMappingModel`):
   - `ID` (pk, `smm_...`), `WorkspaceID` (idx), `StyleID` (idx), `StyleVersion` (idx), `Dialect` (idx: `image | video | audio | script | qc`), `ProviderID` (idx: e.g. `flux`, `seedream`, `midjourney`, `openai-image`, `comfyui`, `kling-api`, `seedance`, `runway`, `elevenlabs`, `fishaudio`, `sonora`, `deepseek`, `claude`, `gemini`, `gemini_decision`, or `*` for dialect default), `OverridesJSON` (`map[string]any` — e.g. `cfg_scale`, `steps`, `sampler`, `lora_weights`, `ip_adapter_strength`, `motion_strength`, `camera_control`, `voice_stability`, `speaking_rate`, `bgm_bpm_range`, `hook_intensity`, `prefix_override`, `suffix_override`, `negative_override`, `min_style_score`), `Notes`, `UpdatedAt`.

---

## 3. `@风格` Universal Grammar, Blending & 4-Level CSS Cascade (`internal/styleos`)

### 3.1 `@风格` Expression Syntax (`internal/styleos/mention.go`)

Supported expressions anywhere in prompts, scripts, shot cards, Agent Command Dock, ACP prompts, CLI `--style`, and MCP:
- Single handle (latest locked or active version): `@ink-cyber-noir` or `@雨夜赛博水墨`
- Version pinned: `@ink-cyber-noir@v1.2`
- Weighted multi-style blend: `@ink-cyber-noir*0.75 + @film-grain*0.25` (weights normalized to sum = `1.0`; max 4 styles per blend)
- Inline taste modifiers: `@ink-cyber-noir !无霓虹 +细雨反光` (`!` appends temporary forbidden directive, `+` appends temporary positive directive)
- Unified Markdown mention URI: `@[雨夜赛博水墨](muweave://style/ink-cyber-noir@v1.2)` (automatically recognized and stripped cleanly from raw generation prompts while parsed into structured `StyleMentionSpec`!)

### 3.2 4-Level CSS-Style Cascade (`internal/styleos/cascade.go`)

Resolution order (higher layer wins or blends deterministically):
1. **L0 `workspace`**: Workspace default style pack (`style_packs` default or active config style)
2. **L1 `series`**: Series bound `default_style_ref` (plus parent chain via `extends_style_ref`, max depth 5 with strict cycle detection `400 cyclic_style_inheritance`)
3. **L2 `episode_or_stage`**: Episode `style_id@style_version` or Pipeline Stage override
4. **L3 `shot_or_mention`**: Shot override or inline `@风格` blend expression

`ResolveCascade` MUST return:
- `effective_dna`: merged `domain.StyleDNA`
- `resolved_handles`: `[{ style_id, handle, version, weight, layer }]`
- `provenance_trace`: `[{ field, value, source_layer, source_style_ref }]` (DevTools-style CSS cascade inspection!)
- `bound_assets`: merged weighted `style_asset_links`
- `fingerprint`: deterministic SHA-256 hash for Blast Radius & cache keying.

---

## 4. Five-Dialect Multi-Model Style Mapping Compiler (`internal/styleos/mapper.go`)

`CompileForDialect(ctx, CompileMappingRequest)` compiles an effective (single, inherited, or blended) `StyleDNA` + `style_asset_links` + `style_model_mappings` overrides into native provider-ready output:

| Dialect | Target Providers | Compiled Output Fields (`compiled_payload`) |
| --- | --- | --- |
| `image` | `flux`, `seedream`, `midjourney`, `openai-image`, `comfyui`, `eikona`, `builtin-director` | `positive_prompt`, `negative_prompt`, `aspect_ratio`, `cfg_scale`, `steps`, `sampler`, `lora_weights[]`, `reference_images[{asset_id, cas_uri, role, weight}]`, `midjourney_flags` (e.g. `--ar 16:9 --sref ... --no ...`), `comfyui_params` |
| `video` | `kling-api`, `kling-web`, `seedance`, `runway`, `jimeng-web` | `motion_prompt`, `negative_prompt`, `motion_strength`, `target_asl_sec`, `camera_grammar`, `fps`, `style_consistency_weight`, `reference_frames[]` |
| `audio` | `elevenlabs`, `fishaudio`, `sonora` | `voice_tone`, `speaking_rate`, `voice_stability`, `reverb_preset`, `bgm_style_prompt`, `bgm_bpm_range`, `audio_bed_assets[]` |
| `script` | `deepseek`, `claude`, `gemini`, `openai` | `system_style_brief`, `pacing_target_asl_sec`, `hook_3s_directives`, `visual_vocabulary[]`, `forbidden_tropes[]` |
| `qc` | `gemini_decision` | `rubric_pack_id`, `min_style_score`, `min_anchor_score`, `palette_hex[]`, `reference_assets[]`, `anti_reference_assets[]`, `forbidden_checks[]` |

---

## 5. Multi-Image Reverse Style Extraction (`POST /api/v1/styles/extract-from-assets`)

Accepts `{ asset_ids: [1..6 IDs], name, handle?, description?, base_style_ref?, use_gemini?: true }`:
1. Loads the selected DAM assets (including assets just pulled from Weft!), aggregates their Median-Cut `dominant_colors` into `Primary` (3), `Secondary` (2), and `Accent` (2) palette swatches.
2. Uses Gemini multimodal analysis when available (gracefully falling back to deterministic visual/prompt/tag synthesis offline) to infer `Lighting`, `CameraGrammar`, `PromptDirectives.Positive/Negative/Forbidden`, and `AudioProfile`.
3. Persists a brand-new unlocked `v1.0` Style DNA in GitFS + `style_packs` row in OLTP, and automatically binds the input assets into `style_asset_links` as `palette_ref` / `lighting_ref`!

---

## 6. Frozen HTTP API Wire Contract (`internal/api/v09_styleos.go`)

Preserves all v0.1–v0.7 `/api/v1/styles/lookdev`, `/styles/lock`, `/styles/diff`, `/styles/{id}` endpoints 100% backward-compatible, and adds:
1. `GET /api/v1/styles/packs` -> `{ packs: [StylePackView] }` (with palette swatches, locked/active version, extends parent, bound_asset_count, output_count, avg_drift_score)
2. `POST /api/v1/styles/packs` -> create new style pack or fork (`extends_style_ref`) -> `201 { pack, dna }`
3. `GET /api/v1/styles/packs/{handle}` -> `{ pack, dna, versions, taste_rules, asset_links, mappings, inheritance_chain }`
4. `PUT /api/v1/styles/packs/{handle}` -> update unlocked DNA / handle aliases / extends / metadata (updating a locked version returns `409 style_version_locked` with hint to fork/bump minor version, OR accepts `auto_bump_version: true` to atomically bump `v1.0 -> v1.1`!)
5. `DELETE /api/v1/styles/packs/{handle}` -> deletes custom non-active style pack (`409 style_in_use` if currently locked active default on a series unless `force=true`).
6. `GET /api/v1/styles/mentions?q=<query>` -> fast autocomplete feed for `@风格` across all input boxes `{ items: [{ handle, name, aliases, active_version, locked, palette, cover_url, bound_asset_count }] }`.
7. `POST /api/v1/styles/resolve` -> `{ expression?, workspace_style?, series_id?, episode_id?, stage_id?, shot_id? }` -> full 4-level CSS Cascade resolution `{ effective_dna, resolved_handles, provenance_trace, bound_assets, fingerprint, warnings }`.
8. `POST /api/v1/styles/compile` -> `{ expression?, style_ref?, dialect, provider_id, user_prompt?, series_id?, episode_id?, shot_id? }` -> `{ dialect, provider_id, resolved_handles, compiled_payload, applied_overrides, estimated_tokens }`.
9. `GET/PUT /api/v1/styles/packs/{handle}/mappings` -> read/save per-model override patches (`style_model_mappings`).
10. `GET/POST /api/v1/styles/packs/{handle}/assets` & `DELETE /api/v1/styles/packs/{handle}/assets/{linkId}` -> manage 10-role `style_asset_links` (also supports `sync_palette_from_refs: true` to pull swatches from bound `palette_ref` assets!).
11. `POST /api/v1/styles/extract-from-assets` -> reverse-extract new Style Pack from 1–6 DAM assets -> `201 { pack, dna, asset_links }`.
12. `GET /api/v1/styles/packs/{handle}/export` -> streams `.mwstyle.zip` portable bundle (zero host paths/secrets); `POST /api/v1/styles/packs/import` -> imports `.mwstyle.zip` safely (zip-slip guarded).

---

## 7. CLI & MCP Contract Extensions

- **CLI (`muweave style ...`)**: preserves existing `init|extract|lookdev|lock|diff|history`, and adds `list`, `show <handle>`, `create`, `fork <handle> --as <new>`, `resolve --expr "@..."`, `compile --expr "@..." --dialect image --provider flux --prompt "..."`, `bind-asset <handle> <asset_id> --role palette_ref`, `extract-assets <asset_ids...> --name "..."`, `export-pack <handle> --output file.mwstyle.zip`, `import-pack <file.mwstyle.zip>`.
- **MCP**:
  - `compact` (`muweave_style`, still **14 total compact tools**!): `op` enum expanded to `list | get | create | fork | resolve_cascade | compile_mapping | bind_asset | extract_from_assets | lookdev | lock | diff | taste_promote`.
  - `resources/list` adds `muweave://styles/index`; `resources/templates/list` adds `muweave://styles/{handle}` and `muweave://styles/{handle}/mapping/{dialect}`.
