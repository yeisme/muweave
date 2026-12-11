# MuWeave v0.9 Next-Gen Media DAM Specification (`docs/SPEC-ASSETS-DAM.md`)

> **Status**: **FROZEN** normative contract for Milestone A (`internal/dam/**`, `internal/decision/**`, `internal/storage/oltp/*_v09_dam.go`, `internal/api/v09_dam.go`, `internal/mcp/v09_dam.go`, `internal/cli/cmd_v08_assets_jobs.go`, `web/src/components/assets/**`, `web/src/views/assets/AssetsPageView.tsx`).
> **Parent Index**: [SPEC-INDEX.md](SPEC-INDEX.md) · **Companion Specs**: [SPEC-STYLE-OS.md](SPEC-STYLE-OS.md) · [SPEC-WEFT-BRIDGE.md](SPEC-WEFT-BRIDGE.md) · [SPEC-UX-AND-INTERACTION.md](SPEC-UX-AND-INTERACTION.md)

---

## 1. Global Invariants

1. **Workspace Isolation (`MUST`)**: Every DAM table, folder, tag, custom field, relation, classification run, dedupe query, and ZIP export MUST scope strictly to `workspace_id` (`403 forbidden_workspace` across tenant boundaries).
2. **Zero Host Path & Zero Secret Leakage (`MUST NOT`)**: API responses, SSE frames, CLI `--json`/`--agent`, MCP outputs, and exported ZIP `manifest.json` MUST NEVER expose host filesystem paths (`/Users/...`, `/home/...`, `/tmp/...`) or plaintext API keys / tokens.
3. **Non-Null JSON Arrays (`MUST`)**: Every array field MUST serialize as `[]` (never `null`).
4. **Loom Cinema 7-Color Palette (`MUST`, UX-04 compliant — ZERO purple/violet/indigo)**:
   - Allowed `color_label` values: `"" | "amber" | "vermilion" | "emerald" | "cobalt" | "teal" | "ochre" | "graphite"`.
   - Any other color string MUST be rejected with `400 invalid_request`.
5. **Backward Compatibility (`MUST`)**: All existing v0.7 `/api/v1/assets` query params (`type`/`asset_type`, `source`, `series_id`, `episode_id`, `shot_id`, `anchor_id`, `starred`, `q`, `limit`, `offset`), `POST /api/v1/assets/upload`, `GET/PATCH/DELETE /api/v1/assets/{id}`, `POST /api/v1/assets/{id}/apply`, and `PromptPresets` endpoints MUST remain 100% backward-compatible.

---

## 2. Database Schema (`internal/storage/oltp`)

### 2.1 Extended Columns on `media_assets` (`models_v07.go` / GORM AutoMigrate)

| Column | Go Field | Type | Default / Semantics |
| --- | --- | --- | --- |
| `folder_id` | `FolderID` | `string` (size 64, indexed) | `""` = root |
| `color_label` | `ColorLabel` | `string` (size 24, indexed) | `""` or one of the 7 Loom colors |
| `rating` | `Rating` | `int` | `0..5` (0 = unrated) |
| `phash` | `PHash` | `uint64` (indexed) | 64-bit DCT perceptual hash (0 for non-image) |
| `dominant_colors_json` | `DominantColorsJSON` | `datatypes.JSON` | `[]string` up to 5 uppercase `#RRGGBB` hex swatches |
| `style_ref` | `StyleRef` | `string` (size 128, indexed) | Logical style ref e.g. `ink-cyber-noir@v1.0` |
| `style_drift_score` | `StyleDriftScore` | `float64` | `0.0` (exact) .. `1.0` (high drift), `-1` = unmeasured |
| `ai_category` | `AICategory` | `string` (size 48, indexed) | `character_sheet \| keyframe \| environment \| prop_texture \| mood_broll \| voice_audio \| draft_reject \| ""` |
| `ai_confidence` | `AIConfidence` | `float64` | `0.0..1.0` |
| `ai_verdict` | `AIVerdict` | `string` (size 24, indexed) | `pass \| needs_review \| fail \| ""` |
| `ai_review_status` | `AIReviewStatus` | `string` (size 24, indexed) | `unclassified \| auto_applied \| pending_review \| accepted \| overridden` |
| `ai_decision_id` | `AIDecisionID` | `string` (size 64) | Linked `internal/decision` history ID |
| `ai_summary_json` | `AISummaryJSON` | `datatypes.JSON` | Structured probabilities, proposed tags, Pro diagnosis, revert snapshot |
| `custom_fields_json` | `CustomFieldsJSON` | `datatypes.JSON` | `map[string]any` keyed by `asset_custom_fields.key` |
| `external_uri` | `ExternalURI` | `string` (size 255) | e.g. `weft://asset/<id>` provenance URI |
| `deleted_at` | `DeletedAt` | `*time.Time` (indexed) | `nil` = active; non-nil = in macOS Trash |

### 2.2 Five New OLTP Tables (`internal/storage/oltp/models_v09_dam.go`, registered in `AllModels()`)

1. **`asset_folders`** (`AssetFolderModel`):
   - `ID` (pk, `fld_...` / `smart_...`), `WorkspaceID` (idx), `SeriesID`, `ParentID` (idx), `Name`, `Kind` (`"folder" | "smart_folder"`), `Icon`, `ColorLabel`, `SortOrder`, `QueryExpr` (SOOTY string for smart folders), `QueryJSON` (structured filter JSON), `Builtin` (`bool`), `CreatedAt`, `UpdatedAt`.
   - Seeded workspace builtin smart folders (idempotent):
     - `smart_pending_triage` (`待复核 AI 分拣箱`, `QueryExpr: "review:pending_review"`)
     - `smart_gemini_passed` (`Gemini 精选通过`, `QueryExpr: "verdict:pass"`)
     - `smart_lineage_hubs` (`高关联衍生核心`, `QueryExpr: "has:relation"`)
     - `smart_recent_7d` (`近 7 天新入库`, `QueryExpr: "added:7d"`)
2. **`asset_tags`** (`AssetTagModel`):
   - `ID` (pk, `tag_...`), `WorkspaceID` (idx), `Name` (normalized lowercase, unique per workspace), `GroupName` (default `"通用"`; standard groups: `角色`, `场景`, `光影情绪`, `镜头语言`, `交付状态`, `AI 发现`), `ColorLabel`, `AliasesJSON` (`[]string`), `Description`, `AutoRulesJSON` (`map[string]any`), `Pinned` (`bool`), `CreatedAt`, `UpdatedAt`.
3. **`asset_relations`** (`AssetRelationModel`):
   - `ID` (pk, `rel_...`), `WorkspaceID` (idx), `SourceAssetID` (idx), `TargetAssetID` (idx), `RelationType` (idx), `CustomLabel` (size 64), `Direction` (`"directed" | "bidirectional"`), `Weight` (`float64`, `0.1..1.0`, default `1.0`), `Note` (`text`), `Source` (`"auto_pipeline" | "manual" | "ai_inferred"`), `MetadataJSON`, `CreatedBy`, `CreatedAt`.
   - Reject self-loop (`source_asset_id == target_asset_id`) with `400 invalid_relation_self_loop`.
   - Canonical `relation_type` enum:
     - **Lineage layer (`layer: "lineage"`)**: `derived_from`, `reroll_sibling`, `first_frame_of`, `last_frame_of`, `inpaint_of`, `mask_of`, `upscale_of`, `lip_sync_audio_of`, `extracted_frame_of`.
     - **Semantic layer (`layer: "semantic"`)**: `style_ref_for`, `palette_twin`, `character_turnaround_of`, `scene_continuity_next`, `inspired_by`, `mood_contrast`, `easter_egg_echo`, `audio_foley_pair`.
     - **Custom layer (`layer: "custom"`)**: `custom` (requires non-empty `custom_label`).
4. **`asset_custom_fields`** (`AssetCustomFieldModel`):
   - `ID` (pk, `flddef_...`), `WorkspaceID` (idx), `Key` (unique snake_case per workspace), `Name`, `FieldType` (`"text" | "number" | "single_select" | "multi_select" | "rating" | "date" | "checkbox"`), `OptionsJSON` (`[{value, label, color_label}]`), `VisibleDefault` (`bool`), `WidthPx` (`int`), `SortOrder` (`int`), `CreatedAt`, `UpdatedAt`.
5. **`asset_classification_runs`** (`AssetClassificationRunModel`):
   - `ID` (pk, `cls_...`), `WorkspaceID` (idx), `AssetID` (idx), `DecisionID`, `RubricPackID`, `Category`, `Confidence`, `Verdict`, `ProbabilitiesJSON`, `ProposedTagsJSON`, `SuggestedRelationsJSON`, `ProDiagnosis`, `PreviousSnapshotJSON`, `ReviewStatus`, `ReviewedBy`, `CreatedAt`, `ReviewedAt`.

---

## 3. Core Engines (`internal/dam` & `internal/decision`)

### 3.1 SOOTY Query Parser & Evaluator (`internal/dam/sooty.go`)
Supports: `OR` / `或` / `|`, adjacency `AND`, `NOT (...)`, `-predicate`, quoted phrases `"..."`, comma-separated OR values, and fields:
- `tag:` / `#` (prefix `*` supported), `type:`, `source:`, `folder:`, `color:` (7 names or `#RRGGBB` RGB distance `<= 65`), `rating:` (`n`, `>=n`, `a..b`), `ai:`, `verdict:`, `review:`, `style:` (matches `@handle` or prefix), `drift:` (`>=0.25`, etc.), `rel:` (asset has relation of given type or layer), `aspect:` (`wide|landscape|square|portrait`), `size:` (`>=1mb`, `4kb..2mb`), `added:` (`today|yesterday|24h|7d|30d|YYYY-MM-DD..YYYY-MM-DD`), `has:` (`tag|relation|style|note|weft`), `weft:` (`true|false`), bare text matching title/prompt/tags/notes.

### 3.2 Pure-Go Visual Analysis (`internal/dam/palette.go`, `internal/dam/phash.go`)
- `ExtractPalette(img, 5)` -> Median-Cut 64×64 downsampled up to 5 dominant `#RRGGBB` hex swatches.
- `ComputeDCT64(img)` -> 32×32 grayscale 2D DCT low-frequency 8×8 median threshold 64-bit `uint64` perceptual hash + `HammingDistance(a, b) int`.
- Runs automatically on `UploadAsset` and `RegisterGeneratedAsset` (for PNG/JPEG/GIF/WebP; SVG falls back cleanly to regex hex color extraction without error).

### 3.3 Gemini Decision Model Dual Rubrics (`internal/decision/rubrics.go` & `fallback_ffprobe.go`)
Add two builtin RubricPacks:
1. **`asset_taxonomy_gate`** (`Category: "asset_taxonomy"`, `DefaultMinPassScore: 0.72`):
   - `choice("asset_category", "资产主分类", "character_sheet=角色定妆", "keyframe=剧情关键帧", "environment=场景概念", "prop_texture=道具材质", "mood_broll=情绪空镜", "voice_audio=配音音频", "draft_reject=废片草稿")`
   - `score("reusability_craft", "资产复用价值", 0.5)`
   - `score("visual_clarity", "画面清晰度与构图完成度", 0.5)`
2. **`asset_curation_gate`** (`Category: "asset_curation"`, `DefaultMinPassScore: 0.78`):
   - `block("has_critical_artifact", "严重画面或音频缺陷", ...)`
   - `block("has_unwanted_watermark", "意外水印或乱码", ...)`
   - `score("style_dna_adherence", "风格贴合度", 0.45)`
   - `score("production_readiness", "直接可用程度", 0.35)`
   - `score("emotional_impact", "镜头情绪张力", 0.20)`
   - `choice("curation_tier", "策展推荐等级", "hero=精选主图", "usable=可用素材", "reference_only=仅作参考", "archive_draft=草稿归档")`
- Deterministic offline fallback in `fallback_ffprobe.go` MUST handle both new packs cleanly when no Gemini API key is configured (deriving sensible category/probabilities from MIME, dimensions, title/prompt/tags heuristics so tests and offline local users get rich realistic classifications with zero network calls!).

### 3.4 Auto-Lineage Hooks (`internal/app/v07.go` & `internal/dam`)
Automatically insert `asset_relations` (`source: "auto_pipeline"`) whenever:
- `shot_reroll_4x` generates N candidates -> `reroll_sibling` clique edges among candidates + `derived_from` from source shot asset (if any);
- First/last-frame video generation -> `first_frame_of` / `last_frame_of`;
- Inpaint / Lip-sync -> `inpaint_of` / `lip_sync_audio_of`;
- `POST /api/v1/assets/{id}/duplicate` -> `derived_from`;
- Weft pull (`internal/weftbridge`) -> stores `external_uri: "weft://asset/<id>"` and links `inspired_by` when pulling into an existing asset or style.

---

## 4. Frozen HTTP API Wire Contract (`internal/api/v09_dam.go`)

All arrays MUST serialize as `[]` (never `null`). All JSON keys are `snake_case`.

### 4.1 Extended `MediaAssetView` Fields (added onto existing v0.7 `MediaAssetView`)
```json
{
  "folder_id": "",
  "color_label": "amber",
  "rating": 4,
  "phash": "148291042100421",
  "dominant_colors": ["#0B0D11", "#D99B26", "#2B3A4A"],
  "style_ref": "ink-cyber-noir@v1.0",
  "style_drift_score": 0.12,
  "ai_category": "keyframe",
  "ai_confidence": 0.91,
  "ai_verdict": "pass",
  "ai_review_status": "auto_applied",
  "ai_decision_id": "dec_01J...",
  "ai_summary": {
    "probabilities": { "keyframe": 0.91, "environment": 0.06 },
    "proposed_tags": ["雨夜", "霓虹反光"],
    "curation_tier": "hero",
    "pro_diagnosis": "",
    "can_revert": true
  },
  "custom_fields": { "shot_mood": "紧张" },
  "external_uri": "",
  "relation_count": 3,
  "in_trash": false,
  "deleted_at": ""
}
```
Note: `phash` is serialized as a decimal/hex string (`strconv.FormatUint(m.PHash, 16)`) so JavaScript `Number` never loses 64-bit precision!

### 4.2 Endpoints
1. `GET /api/v1/assets` — supports all v0.7 params + `sooty` (or `q`), `folder_id`, `smart_folder_id`, `tag`, `tags_all`, `color_label`, `min_rating`, `ai_category`, `ai_verdict`, `ai_review_status`, `style_ref`, `has_relations`, `include_trash`, `only_trash`, `sort_by` (`created_at|updated_at|title|rating|size_bytes|cost_usd|ai_confidence|relation_count`), `sort_dir` (`asc|desc`). Returns `{ assets, counts_by_type, counts_by_review, trash_count, total }`.
2. `PATCH /api/v1/assets/{id}` — extended to accept `folder_id`, `color_label`, `rating`, `style_ref`, `custom_fields`, `title`, `starred`, `tags`, `episode_id`, `shot_id`, `anchor_id`.
3. `DELETE /api/v1/assets/{id}` — default soft-deletes to Trash (`?permanent=true` permanently deletes from OLTP; preserves backward compatibility returning `{ deleted: true, id, permanent }`).
4. `POST /api/v1/assets/batch` — `{ asset_ids: [], op: "move_folder|add_tags|remove_tags|set_color|set_rating|set_custom_field|set_style_ref|trash|restore|permanent_delete", folder_id?, tags?, color_label?, rating?, field_key?, field_value?, style_ref? }` -> `{ updated_count, asset_ids, assets }`.
5. `POST /api/v1/assets/{id}/duplicate` -> `201 Created` `{ asset, relation }` (automatically creates `derived_from` edge!).
6. `GET /api/v1/assets/{id}/similar?max_distance=10&limit=12` -> `{ source_id, items: [{ asset, distance, match_kind: "exact_sha256|phash|palette|tag", similarity_score }] }`.
7. `GET /api/v1/assets/duplicates?max_distance=6` -> `{ exact_groups: [{ cas_uri, assets }], near_groups: [{ phash_anchor, max_distance, assets }] }`.
8. `POST /api/v1/assets/duplicates/merge` -> `{ primary_asset_id, duplicate_asset_ids: [] }` -> merges tags, ratings, custom fields, and rewires all `asset_relations` onto `primary_asset_id` before trashing duplicates -> `{ primary_asset, merged_count, rewired_relations }`.
9. `POST /api/v1/assets/export-zip` -> `{ asset_ids: [], include_relations: true }` -> streams `application/zip` containing media files + scrubbed `manifest.json` (zero host paths/secrets).
10. **Folders & Smart Folders**:
    - `GET /api/v1/assets/folders` -> `{ folders: [...], smart_folders: [...] }` (each includes live `asset_count`)
    - `POST /api/v1/assets/folders` -> `{ name, kind: "folder|smart_folder", parent_id?, icon?, color_label?, query_expr?, query_json? }` -> `201 { folder }`
    - `PUT /api/v1/assets/folders/{id}` & `DELETE /api/v1/assets/folders/{id}` (cannot delete builtin smart folders -> `403 builtin_folder_protected`).
11. **Tags Management & Visual Collage Gallery**:
    - `GET /api/v1/assets/tags` -> `{ tags: [{ id, name, group_name, color_label, aliases, description, pinned, usage_count, preview_assets: [{id, title, preview_url, asset_type}], palette: ["#..."] }], groups: [{ name, count }], cooccurrence: [{ tag_a, tag_b, count }] }`
    - `POST /api/v1/assets/tags` · `PUT /api/v1/assets/tags/{id}` · `DELETE /api/v1/assets/tags/{id}`
    - `POST /api/v1/assets/tags/merge` -> `{ source_tag_names: [], target_tag_name }` -> migrates all matching assets + aliases -> `{ target_tag, affected_assets }`.
12. **Bitable Custom Fields**:
    - `GET /api/v1/assets/fields` -> `{ fields: [...] }`
    - `POST /api/v1/assets/fields` · `PUT /api/v1/assets/fields/{id}` · `DELETE /api/v1/assets/fields/{id}`.
13. **Relations & Lineage Graph**:
    - `GET /api/v1/assets/relations?asset_id=&relation_type=&layer=` -> `{ relations: [...] }`
    - `POST /api/v1/assets/relations` -> supports single `{ source_asset_id, target_asset_id, relation_type, custom_label?, direction?, weight?, note? }` OR batch `{ asset_ids: [], batch_mode: "chain|clique|star", relation_type, custom_label?, direction?, weight?, note? }` -> `201 { relations: [...] }`.
    - `PUT /api/v1/assets/relations/{id}` & `DELETE /api/v1/assets/relations/{id}`.
    - `GET /api/v1/assets/{id}/lineage?depth=2` -> `{ root_id, depth, nodes: [MediaAssetView], edges: [AssetRelationView], upstream: [...], downstream: [...], siblings: [...], semantic_links: [...], custom_links: [...] }`.
    - `GET /api/v1/assets/graph?series_id=&layer=&relation_type=&limit=120` -> `{ nodes: [...], edges: [...], stats: { node_count, edge_count, lineage_count, semantic_count, custom_count } }`.
14. **Two-Stage AI × Gemini Classification & Triage**:
    - `POST /api/v1/assets/classify` -> `{ asset_ids: [], auto_apply_threshold?: 0.85, escalate_gray_zone_to_pro?: false, discover_relations?: true, style_ref?: "" }` -> `{ runs: [...], auto_applied_count, pending_review_count, suggested_relations_count }`.
    - `GET /api/v1/assets/triage?status=pending_review` -> `{ items: [{ asset, latest_run }], counts: { pending_review, auto_applied, accepted, overridden } }`.
    - `POST /api/v1/assets/{id}/triage` -> `{ decision: "accept|override|reject|revert", override_category?, override_tags?, accept_suggested_relations?: bool }` -> `{ asset, run }`.

---

## 5. CLI & MCP Contract Extensions

- **CLI (`muweave assets ...`)**: `list [--sooty --folder --smart-folder --tag --color --min-rating --ai-category --verdict --review --trash]`, `folders {list|create|delete}`, `smart-folders {list|create|delete}`, `tags {list|create|merge|delete}`, `fields {list|create|delete}`, `classify <ids...> [--threshold 0.85 --pro]`, `triage {list|decide <id> --decision accept|override|reject|revert}`, `relations {list|create|batch|delete}`, `lineage <id> [--depth 2]`, `similar <id>`, `trash <ids...>`, `restore <ids...>`, `dedupe [--merge --primary <id>]`, `export-zip <ids...> --output <file.zip>`.
- **MCP**:
  - `compact` (`muweave_assets` keeps total compact tool count at **14**!): `op` enum expanded to `list | folders | smart_folders | tags | fields | classify | triage | relations_list | relation_create | lineage | similar | dedupe | trash | restore`.
  - `full`: adds matching atomic tools `assets_folders`, `assets_tags`, `assets_classify`, `assets_triage`, `assets_relations`, `assets_lineage`, `assets_similar`, `assets_dedupe`, `assets_batch` (preserving `assets_list` 100%).
