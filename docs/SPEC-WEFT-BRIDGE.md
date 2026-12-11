# MuWeave × Weft Sister Project Bridge Specification (`docs/SPEC-WEFT-BRIDGE.md`)

> **Status**: **FROZEN** normative contract for Milestone A (`internal/weftbridge/**`, `internal/api/v09_weft.go`, `internal/cli/cmd_v09_weft.go`, `internal/mcp/v09_dam.go`, `web/src/components/assets/WeftBridgeDrawer.tsx`).
> **Parent Index**: [SPEC-INDEX.md](SPEC-INDEX.md) · **Companion Specs**: [SPEC-ASSETS-DAM.md](SPEC-ASSETS-DAM.md) · [SPEC-STYLE-OS.md](SPEC-STYLE-OS.md)

---

## 1. Sister-Project Symbiosis Boundary

| Product | Primary Role | Shared Protocols |
| --- | --- | --- |
| **Weft (`v1.4.0+`)** | Upstream Creator Inspiration Vault, Multi-Board Spatial Canvas, Autonomous Research Watches, Bilingual Knowledge & `.weftpack` Storefront Monetization | `weftd.json` loopback daemon, SOOTY query syntax, `weft://asset/<id>` URIs, `.weftpack` archives, 10-tool MCP 2.0 |
| **MuWeave (`v0.9.0+`)** | Downstream Unified Style OS (`@风格`), Boutique Episodic Drama Authoring, Multi-Model Storyboard/I2V/TTS/Timeline, Gemini Decision QC & Retention Telemetry | `muweave://style/<handle>@<ver>`, `muweave://asset/<id>`, `internal/weftbridge` loopback client, Media DAM `inspired_by` provenance |

Both binaries MUST remain **100% standalone when the sister daemon is offline**, and unlock instant bidirectional inspiration-to-production synergy whenever Weft is running locally!

---

## 2. Security & Loopback Discovery (`internal/weftbridge`)

1. **Auto-Discovery (`DiscoverLocalWeft`)**:
   - Probes standard Weft runtime discovery locations (`WEFT_DISCOVERY_PATH`, `$WEFT_DATA/run/weftd.json`, OS user cache/runtime `weft/run/weftd.json`) or an explicit workspace loopback URL override (`127.0.0.1` / `localhost` ONLY — SSRF guard MUST reject non-loopback hosts with `400 weft_non_loopback_forbidden`!).
   - Parses `weftd.json` (`{ pid, version, api, endpoint, token_path, started_at }`) and reads the bearer token from `token_path` strictly in memory for outbound `Authorization: Bearer ...` headers ONLY.
2. **Strict SEC-01 / SEC-02 Compliance (`MUST`)**:
   - NEVER return `token_path`, raw token, `WEFT_DATA`, or any `/Users/...` host path in HTTP, SSE, CLI `--json`/`--agent`, or MCP responses!
   - Public status response returns ONLY logical fields:
     ```json
     {
       "connected": true,
       "status": "online",
       "version": "1.4.0",
       "endpoint_kind": "loopback",
       "vault_asset_count": 42,
       "tag_count": 18,
       "hint": ""
     }
     ```
   - When offline, returns `200 OK` with `{ "connected": false, "status": "offline", "hint": "Run `weft up` locally to bridge your Weft Inspiration Vault." }` (never `500`).

---

## 3. Frozen HTTP API Wire Contract (`internal/api/v09_weft.go`)

1. **`GET /api/v1/weft/status`** — probes Weft daemon health & vault summary (returns `200 OK` whether online or offline).
2. **`GET /api/v1/weft/search?q=<sooty>&tag=<tag>&color=<hex>&limit=30`** — proxies SOOTY query to Weft's `GET /api/v1/vault/assets`, returning normalized scrubbed items:
   ```json
   {
     "connected": true,
     "query": "tag:editorial",
     "items": [
       {
         "weft_id": "ast_w01",
         "weft_uri": "weft://asset/ast_w01",
         "title": "Warm Editorial Paper Grid",
         "media_kind": "image",
         "mime_type": "image/png",
         "rating": 5,
         "tags": ["editorial", "纸张"],
         "palette": ["#F4EFE6", "#D99B26"],
         "thumb_url": "/api/v1/weft/assets/ast_w01/thumb",
         "already_pulled_asset_id": ""
       }
     ],
     "total": 1
   }
   ```
3. **`GET /api/v1/weft/assets/{weftId}/thumb`** — authenticated loopback proxy streaming thumbnail bytes with `X-Content-Type-Options: nosniff` so browser clients NEVER touch Weft's bearer token.
4. **`POST /api/v1/weft/pull`** — pulls 1..20 Weft assets into MuWeave CAS + `media_assets`:
   - Request: `{ weft_ids: [], folder_id?: "", target_asset_id?: "", relation_type?: "inspired_by", bind_style_handle?: "", bind_style_role?: "palette_ref" }`
   - Behavior: downloads blob over loopback (25 MiB cap + magic-byte MIME check), hashes into MuWeave CAS, extracts Median-Cut palette + 64-bit pHash, creates `media_assets` with `source: "weft_bridge"` and `external_uri: "weft://asset/<id>"`, optionally links `asset_relations` (`inspired_by`) to `target_asset_id` or binds to `style_asset_links`.
   - Response (`201 Created`): `{ pulled_assets: [MediaAssetView], relations: [...], skipped_ids: [] }`.
5. **`POST /api/v1/weft/push`** — pushes 1..10 MuWeave assets (or a locked Style Pack summary card) into a running Weft vault via Weft's capture/ingest API with provenance tags (`muweave:style:<handle>`, `muweave:series:<id>`).
   - Response (`200 OK`): `{ pushed: [{ asset_id, weft_id, weft_uri }] }`.
6. **`POST /api/v1/weft/pack/export` & `POST /api/v1/weft/pack/import`**:
   - Offline `.weftpack` ZIP interop (with zip-slip rejection, SHA-256 verification, `manifest.json` carrying assets, tags, palettes, relations, and optional Style DNA metadata — strictly excluding secrets and host paths).

---

## 4. CLI & MCP Contract

- **CLI**: `muweave weft status`, `muweave weft search <sooty-query> [--limit 20]`, `muweave weft pull <weft-ids...> [--folder <id> --style <handle> --role palette_ref]`, `muweave weft push <asset-ids...>`, `muweave weft pack-export <asset-ids...> --output out.weftpack`, `muweave weft pack-import <file.weftpack>`.
- **MCP**: Integrated cleanly into `muweave_workspace` (`compact` profile stays at **14 tools**!) via ops `weft_status`, `weft_search`, `weft_pull`, `weft_push` (and atomic tools `weft_status`, `weft_search`, `weft_pull`, `weft_push` in `full` profile).
