# RFC-002: MuWeave Project Graph, Asset Provenance, Revision & Delivery (`RFC-PROJECT-GRAPH.md`)

> **状态**：Canonical Data & Governance Specification  
> **所属核心层**：`muweave-core`（MIT，SQLite `modernc.org/sqlite` + BLAKE3 CAS + Open Standards）  
> **上游总纲**：[RFC-AIGC-CREATIVE-PRODUCTION-OS.md](RFC-AIGC-CREATIVE-PRODUCTION-OS.md)

---

## 1. 核心命题：关系图谱，而非文件夹

在 MuWeave 中，**项目不是散落文件与孤立页面的拼盘，而是一张强引用、不可变版本、可遍历影响范围的有向图（Project Graph）**。

所有创作工作台（Story Studio、Visual Board、Shot Studio、Production Timeline、Review Center、Delivery Center、Agent Studio）都是**同一张 Project Graph 的不同实时投影视图**——绝不允许任何工具各自维护私有的角色库、任务队列、版本栈或评论表。

```mermaid
erDiagram
    PROJECT ||--o{ STORY_DOC : contains
    PROJECT ||--o{ ENTITY : defines
    PROJECT ||--o{ SEQUENCE : organizes
    PROJECT ||--o{ ASSET : owns
    PROJECT ||--o{ TIMELINE : builds
    PROJECT ||--o{ DELIVERY : publishes

    SEQUENCE ||--o{ SCENE : contains
    SCENE ||--o{ SHOT : breaks_down_into
    SHOT ||--o{ TAKE : iterates

    TAKE }o--|| JOB : produced_by
    TAKE }o--o{ ASSET : consumes_refs
    TAKE ||--|| PROVENANCE : records
    TAKE ||--o{ REVIEW : audited_by

    ENTITY }o--o{ ASSET : anchored_by
    SHOT }o--o{ ENTITY : casts
    TIMELINE ||--o{ TAKE : selects
    DELIVERY ||--|| REVISION : freezes
```

---

## 2. 一等对象模型（Canonical Entities）

所有对象主键采用 **ULID / TypeID 风格前缀**（如 `prj_`, `seq_`, `scn_`, `sht_`, `tak_`, `ast_`, `ent_`, `sty_`, `job_`, `rev_`, `rvw_`, `dlv_`），天然按时间有序且全局唯一，便于跨机迁移与离线合并。

### 2.1 项目层级树与图谱骨架

```text
Project (prj_*)
├── Story
│   ├── Script Documents (Clean Prose, UTF-16 anchor spans; 零标记污染)
│   ├── Story Bible & World Rules
│   ├── Entities: Character / Location / Prop / Costume / VoiceProfile
│   └── Styles: Unified Style OS (`@style@vX`, Lookdev 锁版)
├── Sequences (分集 / 章节)
│   └── Scenes (分场)
│       └── Shots (镜头意图对象)
│           └── Takes / Versions (不可变生成/编辑产物)
├── Timelines (OpenTimelineIO `.otio` 兼容模型)
├── Assets (全局 + 项目资产及衍生谱系)
├── Jobs (统一异步执行记录)
├── Revisions (项目级与实体级原子变更日志)
├── Reviews (版本对比、帧级评论与导演裁决)
└── Deliveries (可复现、可验证的完整交付包)
```

### 2.2 Shot（镜头意图）与 Take（不可变版本）分离契约

**铁律**：`Shot` 保存**导演意图（模型中立）**，`Take` 保存**某次具体执行的不可变产物**。换模型、换 Worker、换 Seed 绝不破坏 `Shot` 结构。

```json
{
  "id": "sht_01JXYZ0007",
  "project_id": "prj_01JXYZ0001",
  "scene_id": "scn_01JXYZ0003",
  "order_index": 7,
  "code": "S007",
  "source_script_span": {
    "doc_id": "doc_01JXYZ0002",
    "paragraph_id": "para_42",
    "utf16_start": 1240,
    "utf16_end": 1368
  },
  "cast_entity_ids": ["ent_char_linzhou"],
  "location_entity_id": "ent_loc_misty_lake",
  "prop_entity_ids": ["ent_prop_bronze_bell"],
  "style_lock_ref": "sty_ink_noir@v3",
  "camera": {
    "shot_size": "medium_close_up",
    "angle": "low_angle",
    "movement": "slow_push_in",
    "lens_mm": 50,
    "aspect_ratio": "9:16"
  },
  "narrative": {
    "action": "林舟在雨雾湖畔抬手轻晃铜铃，涟漪泛起冷青微光",
    "expression": "克制警觉，眼神微凝",
    "dialogue": [
      { "speaker_entity_id": "ent_char_linzhou", "text": "有人进了阵眼。", "min_duration_ms": 1800 }
    ],
    "sound_design": "细雨击打湖面 + 低频青铜余震"
  },
  "duration_ms": 3200,
  "reference_asset_ids": ["ast_001", "ast_009"],
  "generation_intent": {
    "intent": "cinematic_image_to_video",
    "motion": "slow_tracking",
    "character_consistency": true,
    "quality": "preview"
  },
  "active_take_id": "tak_01JXYZ0034",
  "delivery_take_id": "tak_01JXYZ0034",
  "version": 4
}
```

每一个 `Take`（`tak_*`）严格不可变，完整记录生产血缘：

```json
{
  "id": "tak_01JXYZ0034",
  "shot_id": "sht_01JXYZ0007",
  "take_number": 4,
  "parent_take_id": "tak_01JXYZ0029",
  "job_id": "job_01JXYZ1024",
  "output_asset_id": "ast_video_9912",
  "input_asset_ids": ["ast_001", "ast_009", "ast_keyframe_8820"],
  "entity_versions_snapshot": {
    "ent_char_linzhou": 3,
    "ent_loc_misty_lake": 2,
    "sty_ink_noir": 3
  },
  "execution": {
    "provider_id": "provider-seedance",
    "model_id": "seedance-2.5",
    "worker_id": "wrk_remote_gpu_01",
    "compiled_prompt": "...",
    "negative_prompt": "...",
    "seed": 48291033,
    "params": { "cfg": 5.5, "fps": 24, "duration_sec": 3.2 },
    "workflow_asset_id": "ast_comfy_wf_012"
  },
  "review_status": "approved",
  "in_timeline": true,
  "created_by": "human:director",
  "created_at": "2026-12-11T10:20:00Z"
}
```

### 2.3 图谱必须可回答的 9 个核心生产问题

任意时刻，基于 Project Graph 的边索引（`graph_edges` 表）均可毫秒级回答：
1. 这个画面是如何生成的？（`Take → Job → Provider/Model/Worker/Workflow/Prompt/Seed`）
2. 它使用了哪个版本的角色、场景与 `@风格`？（`entity_versions_snapshot`）
3. 该角色参考图来自哪里？（`Asset.parent_asset_ids` 递归回溯至原始导入/生成源）
4. 能否精确复现？（原 `Seed + Model + Params + Input CAS Hash + Workflow JSON` 均锁定）
5. 修改某角色三视图或风格版本，**波及哪些镜头（Blast Radius）**？（反向遍历 `graph_edges` 命中所有引用该实体/风格且未锁定的 `Shot`）
6. 能否只重算受影响的 3 个镜头而不动其他 40 个镜头？（按影响集精确派发局部 Job）
7. 能否无缝把该镜头切到另一个视频模型对比？（同 `Shot.generation_intent` 派发不同 Provider 生成新 `Take`）
8. 能否一键回滚到上一次定稿版本？（将 `Shot.active_take_id` 或项目 Revision 原子回指）
9. 导出作品时，能否自动输出全量素材授权与 AI 生成声明清单？（遍历 `Delivery` 引用的全部 `Asset.provenance`）

---

## 3. Asset / DAM 与 C2PA-Ready 溯源模型

### 3.1 统一资产类型（覆盖全媒介与工程源）

| 大类 | `asset_kind` 枚举 |
| :--- | :--- |
| **角色与美术参考** | `character_sheet`, `location_concept`, `prop_sheet`, `costume_ref`, `motion_ref`, `expression_ref`, `style_board` |
| **影像与声音媒体** | `storyboard_frame`, `keyframe_image`, `video_clip`, `audio_dialogue`, `audio_sfx`, `audio_bgm`, `subtitle_track` |
| **视觉与后期资源** | `font`, `color_lut`, `hdri`, `texture_map` |
| **3D 与工程源文件** | `mesh_3d`, `usd_scene`, `gltf_asset`, `blender_project`, `krita_doc`, `kdenlive_project`, `otio_timeline` |
| **可执行配方与智能资产** | `comfyui_workflow`, `prompt_template`, `beat_blueprint`, `agent_skill` |

### 3.2 资产状态机与引用完整性

```text
draft ──▶ approved ──▶ deprecated ──▶ archived
  │           │
  └───────────┴──▶ blocked (版权/安全/内容拦截，禁止进入 Delivery)
```

- 任何被 `active_take_id`、`Timeline` 或 `Delivery` 引用的资产受引用计数保护，禁止物理删除，仅可软归档或标记 `deprecated`。
- 所有二进制大对象均落入本地 **BLAKE3 CAS 存储**（逻辑路径 `cas://blake3/<hash>`），零宿主机绝对路径暴露。

### 3.3 C2PA-Ready Provenance 元模型

每个资产自创建第一天起绑定 `ProvenanceRecord`（并与 [SPEC-ASSETS-DAM.md](SPEC-ASSETS-DAM.md) 兼容）：

```json
{
  "asset_id": "ast_video_9912",
  "content_hash": "blake3:9f82c1...",
  "source_type": "ai_generated",
  "source_uri": "job://job_01JXYZ1024",
  "creator": "human:director",
  "license": {
    "spdx_or_id": "proprietary-commercial",
    "terms_url": "",
    "commercial_allowed": true,
    "attribution_required": false
  },
  "generation": {
    "provider": "provider-seedance",
    "model": "seedance-2.5",
    "model_version": "2026-09",
    "worker_software": "muweave-worker-provider-http@1.0.0",
    "prompt_digest": "sha256:...",
    "seed": 48291033
  },
  "parent_assets": ["ast_001", "ast_009"],
  "c2pa": {
    "claim_generator": "MuWeave/1.0",
    "signed": false,
    "manifest_cas_uri": "cas://blake3/...",
    "signing_engine": "c2pa-rs-wasm"
  },
  "created_at": "2026-12-11T10:20:00Z"
}
```

> **实现策略**：后端通过 **Extism + `wazero`** 加载编译为 Wasm 的官方 Rust **`c2pa-rs`**（前端预览校验可用 `@contentauth/c2pa-js`），在不引入 CGO 的前提下原生支持读取、嵌入与验证 C2PA Content Credentials。

---

## 4. Revision / Review 不可变治理闭环

### 4.1 永不静默覆写：Revision 与 Optimistic Locking

- 所有改变项目图状态的写操作（含人类批量编辑、拆镜导入、Agent 修改、模型结果采用）MUST 生成一条单调递增的 `Revision`（`rev_*`），附带 RFC 6902 JSON Patch / 实体级 `before` / `after` 快照，支持单步或多步精确回滚。
- 并发写入采用乐观锁（`expected_version`），冲突返回 `409 version_conflict` 并携带服务端最新快照供前端展示冲突对比（禁止盲覆盖）。

### 4.2 Agent 治理写回协议（`Plan → Diff → Impact → Apply → Commit`）

任何内置 Bot 或外部 MCP/CLI Agent 修改项目图，必须严格执行六步闭环：

```mermaid
sequenceDiagram
    participant Agent as Agent / Bot
    participant Core as MuWeave Core
    participant Director as 人类导演

    Agent->>Core: 1. Submit ChangePlan (dry_run=true)
    Core->>Core: 2. Compute Entity Diff & Blast Radius Impact
    Core-->>Director: 3. Return plan_token + Diff + Impact Summary
    Director->>Core: 4. Explicit Apply (plan_token)
    Core->>Core: 5. Atomic Transaction Commit → New Revision
    Core-->>Director: 6. Return commit_id (支持一键 Revert)
```

### 4.3 Review（帧级审阅与人类终审权）

- **审阅对象**：可挂载在 `Shot`、`Take`、`Asset`、`Timeline` 或 `Delivery` 上。
- **帧级锚定评论**：支持精确到时间戳/帧号（`timecode_ms` / `frame_index`）及归一化画布坐标（`x, y, w, h ∈ [0, 1]`）的圈选批注。
- **权限红线**：AI 审阅会话默认以 `deny_mutating` 只读策略隔离运行；`verdict = approved / request_changes / rejected` 默认仅允许人类导演签发（非人类尝试越权终审返回 `403 verdict_requires_human`），详见 [SPEC-GENERATIVE-AGENT-STUDIO.md](SPEC-GENERATIVE-AGENT-STUDIO.md)。

---

## 5. Production Timeline 与 Delivery 开放交付规范

### 5.1 时间线原生对齐 OpenTimelineIO (`.otio`)

MuWeave 内部时间线采用 **OTIO-Compatible JSON** 作为主存储模型：
- 支持多轨结构：`video_tracks`（主视轨 + 叠画轨）、`audio_tracks`（对白/SFX/BGM 分轨）、`subtitle_tracks`、`marker_tracks`（节拍点/审阅锚点/钩子标注）；
- 支持**播放头原位生成（In-Timeline Generation）**：在当前播放头 `playhead_ms` 处发起生成 → 新产物自动进入该槽位 `Take` 候选池 → 导演确认后插入轨道，不打断编辑流；
- 无缝导出 `.otio`、`FCPXML`、`CMX 3600 EDL` 及剪映草稿（通过导出插件），复杂精剪直接移交 Kdenlive / DaVinci Resolve / Premiere。

### 5.2 交付包（Delivery Bundle）与便携项目格式（`.muweave`）

一次正式交付（`dlv_*`）冻结对应的 `Revision` 并生成标准化交付包：

```text
delivery_<project>_<rev>/
├── video_master.mp4              # 或 ProRes / WebM / EXR / PNG Sequence
├── preview_720p.mp4              # 快速审片预览版
├── audio_stems/                  # dialogue.wav / sfx.wav / bgm.wav
├── subtitles/                    # zh.srt / en.vtt
├── thumbnail.png
├── storyboard/                   # storyboard.pdf + keyframes/
├── script.md                     # Clean Prose 终稿
├── timeline.otio                 # OpenTimelineIO 标准工程
├── scene_3d/                     # 可选 OpenUSD (.usdc/.usda) + .glb
├── color/                        # OCIO config + LUT 声明
├── asset_manifest.json           # 全量引用资产、哈希与状态
├── provenance_manifest.json      # C2PA 兼容来源、模型、Seed、外部工具与许可证清单
└── THIRD_PARTY_NOTICES.md        # 自动汇总所用 Worker / 插件第三方许可声明
```

### 5.3 跨机可迁移项目包（`.muweave.zip` / 目录格式）

执行 `muweave project export --portable` 时，打包 `project_graph.sqlite`（或确定性 JSON 快照）+ 引用的全部 `cas/blake3/*` 对象 + `manifest.json`，**不包含任何宿主机绝对路径与明文凭据**，可在任意 macOS / Linux / Windows 机器上零断链恢复完整项目、版本树与可复现参数。

---

## 6. Phase 0 冻结基础 API 面（ConnectRPC + Huma OpenAPI 3.1）

| 资源 | REST / Huma OpenAPI 3.1 端点 | ConnectRPC Service | 说明 |
| :--- | :--- | :--- | :--- |
| **Projects** | `POST/GET /api/v1/projects`, `POST /api/v1/projects/{id}/export` | `ProjectService` | 项目 CRUD 与便携包导入导出 |
| **Scenes & Shots** | `POST/GET/PATCH /api/v1/projects/{id}/scenes`, `/shots` | `GraphService` | 场镜结构、引用关系与 Blast Radius 查询 |
| **Takes** | `GET /api/v1/shots/{id}/takes`, `POST /api/v1/shots/{id}/active-take` | `GraphService` | 不可变版本列表、A/B 比较与切换 |
| **Assets & Provenance** | `POST/GET /api/v1/assets`, `GET /api/v1/assets/{id}/lineage`, `/provenance` | `AssetService` | CAS 入库、血缘图遍历与 C2PA 校验 |
| **Jobs** | `POST/GET /api/v1/jobs`, `POST /api/v1/jobs/{id}/cancel` | `JobService` | 任务提交、流式进度（SSE / Connect Stream） |
| **Revisions** | `POST /api/v1/projects/{id}/plans`, `POST /api/v1/revisions/{id}/revert` | `RevisionService` | Dry-Run Plan、原子 Apply 与版本回滚 |
| **Reviews** | `POST/GET /api/v1/reviews`, `POST /api/v1/reviews/{id}/verdict` | `ReviewService` | 帧级锚定评论与导演终审 |
| **Deliveries** | `POST/GET /api/v1/deliveries` | `DeliveryService` | 冻结 Revision 打包交付物与溯源清单 |
