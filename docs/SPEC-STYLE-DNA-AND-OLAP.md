# Style DNA, episode assembly, retention optimizer and analytics

## Style versions and lookdev

A Style DNA version records palette groups, lighting, camera grammar, target average shot length, audio profile and prompt directives. Its directory includes character or scene anchors and scoped positive or negative taste rules. `CompileStyleIRForShot` selects applicable anchors and rules and incorporates the shot override into a provider-independent `StylePayload`.

HTTP lookdev runs one to three calibration prompts through the invoker and drift auditor. Each result includes its CAS artifact, preview URL, scores and drift flags. Calibration evidence and the compiled fingerprint are persisted with the version. The lock operation checks that the calibration passed for the current inputs. It writes `lookdev.lock.json` with DNA, anchor and taste hashes, composite fingerprint, actor, time and evidence. The series then selects that version for subsequently created episodes.

`GET /api/v1/styles/diff` defaults to the two most recently created versions. A single available version compares to itself. The response includes swatch changes by palette role and position, anchor field changes by ID, taste additions/removals/changes and other DNA fields. Its measured deltas compare average episode-version style score, first pass, three-second hold and cost. The frozen Studio response uses a numeric zero when a comparison lacks observations.

## Recompute and boutique guardrails

The stage cache key combines upstream artifact hashes, the relevant DNA and anchor slice, applicable taste rules, stage configuration and shot input/override hashes. A character anchor edit affects the shots referencing that character. Blast-radius planning follows dependencies from the affected stages, identifies surviving cache hits and estimates the work. The runner checks artifact existence before accepting a cache hit and applies episode and stage budget limits.

1. **Style Drift** compares a shot against style and anchor targets. QC gates can request a retry with correction hints until their retry or budget limit.
2. **Retention Craft Diagnostics** measures shot length, pacing, hook strength, dead air and cliffhanger signals from shots and beats. Imported platform retention supplies separate observed audience metrics.
3. **Taste Memory** turns a director’s review into a scoped rule for later generation. A promoted rule participates in compilation and future lineage hashes.

## Multi-season retention optimizer (`internal/optimizer`)

The Retention Optimizer closes the loop across multiple seasons and release cohorts (`season_number`, `release_cohort`) without ever mutating locked styles or pipelines autonomously:

- **Chronological Holdout Training**: `AnalyzeAndPropose` merges persisted cohort observations (`<project>/.muweave/optimizer/cohorts.json`) with live OLAP season trends, attribution and taste impacts, trains a 4-feature standardized ridge regression + empirical-Bayes tool/style offset model on prior seasons (`train_seasons`), and evaluates MAE (`mae_completion_pct`, `mae_hold_3s_pct`) and `directional_accuracy_pct` on the held-out latest season/cohort. Single-season starter data falls back explicitly to a synthetic benchmark with a non-empty `warning` and `confidence_label: "exploratory"`.
- **Uncertainty-Bounded Proposals**: Ranked recommendations across four levers (`style_asl`, `style_hook`, `pipeline_tool`, `taste_rule`) carry `expected_completion_lift_pct`, 95% Welch/Student-t intervals (`uncertainty_low_pct`, `uncertainty_high_pct`), `observation_count` and `confidence_label` (`high | moderate | exploratory`).
- **Explicit Director Decision Gate**: Proposals are never auto-applied. `POST /api/v1/optimizer/proposals/{id}/decision` (and `muweave optimize decide` / MCP `optimizer_decide`) records `approve`, `reject` or `defer`. Requesting `apply: true` on any non-`approve` decision fails with `400 apply_requires_approval`. When `decision == "approve"` and `apply == true`, `App.ApplyOptimizerDecision` applies the safe patch (bumping locked Style DNA minor versions automatically via `cloneStyleVersion` and returning the new `style_version`).

## Multi-track timeline, assembly and pro NLE delivery

In v0.4, `internal/assembly` (`timeline.go`, `edl.go`) extends single-track animatic assembly to a 4-track synchronized episode timeline (`video_clips`, `voice_clips`, `subtitles`, `bgm_cues`) persisted in OLTP `timeline_tracks` with optimistic locking (`GET/PUT /api/v1/episodes/{id}/timeline`).

`POST /api/v1/episodes/{id}/assemble` (and MCP `timeline_assemble`) invokes `assembly.AssembleTimeline` to render faststart H.264/AAC MP4s at **16:9** (`1280×720` / `1920×1080`) or vertical manju **9:16** (`720×1280` / `1080×1920`), mixing voice and BGM tracks, writing SubRip `.srt` captions (with optional `burn_subtitles` and graceful `mov_text`/sidecar fallback when `libass` is absent), and generating industry-standard **CMX 3600 EDL** (`GET /api/v1/episodes/{id}/edl`) importable into DaVinci Resolve, Adobe Premiere Pro, and Final Cut Pro. SVG cinema plates are rasterized cleanly when librsvg/AppKit/SVG-enabled FFmpeg is available.

The delivery ZIP (`GET /api/v1/episodes/{id}/export`) bundles `manifest.yaml`, `style-lock.json`, `retention-diag.json`, `olap-summary.json`, `subtitles.srt`, and `animatic.mp4` when assembled, while strictly excluding host paths and vault data. [v0.4 wire contract](v0.4-api-contract.md)

## Analytical grain, ClickHouse cluster resilience and OLAP parity

| Fact | Observation | Dimensions or measures |
| --- | --- | --- |
| `fact_stage_runs` | One stage execution | Series, episode, shot, pipeline version, tool, latency, retry count, cache hit and cost |
| `fact_shot_qc` | One QC audit | Episode, shot, style version, tool, adherence, first-pass result and rejection |
| `fact_taste_impact` | One taste-rule impact observation | Rule, previous/next style version, rejection, retry-cost and score deltas |
| `fact_episode_retention` | One retention observation | Episode, platform, style, pipeline, hold, completion, rewatch, ASL and hook |
| `fact_tool_invocations` | One provider invocation | Tool, protocol, action, status, latency, errors and cost |

Parquet partitions use `<table>/dt=YYYY-MM-DD/part-*.parquet`. Tier 0 uses GORM rollup tables in SQLite or PostgreSQL with a Parquet sink. Tier 1 invokes DuckDB SQL over Parquet and falls back to local rollup when its runner is unavailable. Tier 2 uses `olap.ClusterEngine` over one or more ClickHouse HTTP replicas (`MUWEAVE_CLICKHOUSE_ENDPOINTS` or `clickhouse_url`) with:

- **Versioned MergeTree Migrations**: `EnsureSchema` tracks idempotent DDL migrations in `<db>.schema_migrations` across all 5 fact tables and `dim_release_cohorts`.
- **Automatic Replica Failover & Outage Buffer**: Retryable 5xx/429/408/transport failures automatically fail over across replicas with exponential backoff; during total cluster outages, normalized batches buffer to `.muweave/olap/cluster_buffer` (while preserving local Parquet writes) and flush in FIFO order via `FlushPending` upon recovery.
- **Cross-Tier Parity Verification**: `olap.CompareParity` (`GET /api/v1/telemetry/olap-parity`, `muweave analytics parity`, MCP `olap_parity`) compares `QueryTelemetryOverview`, `QuerySeasonTrends`, nullable missing-metric flags and local Parquet partitions between `LocalRollupEngine` and the active/cluster backend, reporting `exact_match`, comparative latencies, cluster failover/buffer metrics and exact `ParityDelta` entries.

Season trends aggregate the three episode-bearing fact families separately before merging them. This prevents an episode’s spend from multiplying with its count of QC and retention observations. Use the analytical export when distinguishing an observed zero from missing coverage: CSV leaves unmeasured cells empty, JSON uses `null` and Parquet uses optional numeric columns. [v0.2 wire contract](v0.2-api-contract.md) · [v0.3 wire contract](v0.3-api-contract.md)
