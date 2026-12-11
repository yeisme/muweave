# RFC-003: Open Plugin, Model Gateway & Worker Fabric Protocol (`RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md`)

> **状态**：Canonical Extensibility & Execution Protocol Specification  
> **所属核心层**：`muweave-core`（MIT）× 进程外 Workers / 第三方热加载插件生态  
> **上游总纲**：[RFC-AIGC-CREATIVE-PRODUCTION-OS.md](RFC-AIGC-CREATIVE-PRODUCTION-OS.md)、[RFC-PROJECT-GRAPH.md](RFC-PROJECT-GRAPH.md)

---

## 1. 设计原则：开放编排内核 × 独立执行器 × 热插拔微模块

1. **核心薄、生态厚**：`muweave-core` 不内嵌模型推理代码、不内嵌 GPLv3 软件源码、不写死任何单一厂商 API；一切重计算与垂类创作能力均通过 **Model Gateway + Worker Protocol + Open Plugin Manifest** 接入。
2. **第一方与第三方同协议（Dogfooding）**：画布、分镜、拆镜、九宫格、局部重绘、首尾帧、运镜控制、配音对口型等核心小功能，与社区第三方插件使用**完全相同的 `muweave.plugin.json` 规范**，均支持独立沙盒开发、独立视觉验收与本地目录热加载。
3. **一次声明，四端自动注册**：任一合规插件声明后，自动同步注册到 **Studio 创作界面扩展点 + HTTP/ConnectRPC API + CLI 子命令 + MCP Tool / Skill**，消除重复胶水代码。
4. **MIT 与 GPL 严格隔离**：Blender / Krita / Kdenlive / ComfyUI 等 GPLv3 工具一律运行在独立进程/容器/远端节点，通过标准 Worker 协议通信并附带独立 `THIRD_PARTY_NOTICES.md`。

---

## 2. Model Gateway（模型中立层）

### 2.1 彻底解耦 `Shot` 与具体模型

禁止在 `Shot`、剧本或时间线里硬编码模型厂商字段。业务层一律提交标准化的 **`GenerationIntent`**，由 Model Gateway 根据工作区路由策略与成本/画质档位自动匹配 `ProviderAdapter`：

```text
Shot / Canvas Node
   └─▶ GenerationIntent (模型中立意图 + Style OS `@style` + 参考资产 CAS URI)
          └─▶ Model Gateway (路由矩阵 + 成本预估 + 凭据解析 cred://)
                 └─▶ Provider Adapter (参数编译 + 风格方言转译 + 错误映射)
                        └─▶ Worker Execution (本地 GPU / 远端集群 / 云端 API)
                               └─▶ Immutable Take + ProvenanceRecord
```

### 2.2 标准 `GenerationIntent` 契约

```json
{
  "intent": "cinematic_image_to_video",
  "project_id": "prj_01JXYZ0001",
  "shot_id": "sht_01JXYZ0007",
  "style_ref": "sty_ink_noir@v3",
  "prompt": "林舟在雨雾湖畔抬手轻晃铜铃，涟漪泛起冷青微光",
  "negative_prompt": "blurry, deformed hands, watermark",
  "inputs": {
    "first_frame_asset_id": "ast_kf_001",
    "last_frame_asset_id": "ast_kf_002",
    "reference_asset_ids": ["ast_char_linzhou_sheet"],
    "control_masks": [
      { "kind": "motion_path", "asset_id": "ast_path_01", "weight": 0.8 }
    ]
  },
  "constraints": {
    "duration_sec": 5,
    "aspect_ratio": "9:16",
    "fps": 24,
    "motion": "slow_tracking",
    "character_consistency": true,
    "quality": "preview",
    "seed": 48291033
  },
  "routing": {
    "preferred_provider": "auto",
    "fallback_providers": ["provider-comfyui-local", "provider-kling", "provider-seedance"],
    "max_cost_usd": 0.50
  }
}
```

### 2.3 统一错误映射与幂等缓存

所有 Provider Adapter 必须将厂商原始错误归一化为标准错误码，并支持基于 `hash(canonical_intent + input_cas_hashes + provider_model_version + seed)` 的结果缓存：
- `ERR_AUTH_INVALID`（凭据失效，绝不打印明文）
- `ERR_RATE_LIMITED`（携带 `retry_after_ms`，由 River Queue 自动指数退避重试）
- `ERR_CONTENT_POLICY`（内容策略拦截，原样提示用户修改意图）
- `ERR_GPU_OOM`（触发降级分辨率或路由至远端/云端 Worker）
- `ERR_PROVIDER_UNAVAILABLE`（按 `fallback_providers` 策略提示切换）

---

## 3. Job / Worker Fabric（统一执行网）

### 3.1 统一任务类型与状态机

- **标准 `job_type`**：
  `script_parse`, `script_generate`, `video_breakdown`, `asset_generate`, `image_generate`, `image_inpaint`, `image_multigrid`, `image_upscale`, `video_generate`, `video_first_last`, `audio_generate`, `voice_clone`, `lip_sync`, `blender_render`, `krita_export`, `composite`, `timeline_render`, `subtitle_generate`, `asset_index`, `agent_execute`, `delivery_export`。
- **标准 `job_status`**：
  `queued` → `waiting_approval`（可选，超预算/高风险写操作）→ `running` → `succeeded` | `failed` | `cancelled`。
- **持久化与实时扇出**：
  - 作业状态与重试元数据持久化于 **SQLite + River Queue**（进程崩溃重启后自动恢复或安全标记中断）；
  - 进度百分比、流式预览帧与结构化日志经 **Embedded NATS** 发布，由统一多路复用 SSE / Connect Stream 推送给前端与 CLI。

### 3.2 进程外 Worker 协议（Worker Contract）

每一个 Worker（无论是本机进程、局域网 GPU 机器还是容器服务）向 `muweave-core` 注册自身能力描述，并通过 **ConnectRPC / HTTP JSON** 或 **Stdio JSON-RPC** 接收作业：

```json
{
  "id": "wrk_local_comfy_4090",
  "type": "comfyui",
  "name": "Local RTX 4090 ComfyUI",
  "license": "GPL-3.0-only",
  "transport": "http",
  "endpoint": "http://127.0.0.1:8188",
  "location": "local",
  "capabilities": ["image_generate", "image_inpaint", "image_multigrid", "video_generate"],
  "hardware": {
    "gpu": "NVIDIA RTX 4090",
    "vram_gb": 24,
    "max_concurrency": 1
  },
  "health_check": {
    "interval_sec": 15,
    "status": "healthy",
    "queue_depth": 0
  },
  "input_schema_ref": "schema://comfyui/v1/input",
  "output_schema_ref": "schema://comfyui/v1/output"
}
```

### 3.3 标准开源 DCC 与执行器 Worker 矩阵

| Worker 包（独立仓库/目录） | 集成协议 | 职责定位 | 许可证隔离 |
| :--- | :--- | :--- | :--- |
| `worker-comfyui` | ComfyUI HTTP + WebSocket API | 执行节点工作流 JSON、Seed/参数精准复现、局部重算、反推 PNG 内嵌工作流 | GPLv3 进程外隔离 |
| `worker-blender` | Headless CLI (`blender -b --python ...`) / RPC | 3D 资产预览、场景打光、虚拟摄影机动画渲染、OpenUSD/glTF 导出 | GPLv3 进程外隔离 |
| `worker-krita` | Krita Python Bridge / 文件监视回流 | 概念设计、角色立绘、场景原画、图层 PSD/KRA 往返同步为新 Take | GPLv3 进程外隔离 |
| `worker-kdenlive` | OTIO / MLT XML 桥接 + `melt` CLI | 接收 MuWeave `.otio` 工程进行复杂精剪或调用 MLT 渲染母版 | GPLv3 进程外隔离 |
| `worker-ffmpeg` | CLI 子进程 + `ffprobe` | 确定性拉片切镜、代理转码、音画合流、多格式母版封装 | LGPL/GPL 进程外隔离 |
| `worker-audio` | HTTP / CLI（Whisper / TTS / SFX / BGM） | 语音转字幕对齐、多角色配音、声线克隆、自动配音效与卡点分析 | 按后端各自许可隔离 |
| `worker-provider-http` | HTTP/SSE 通用适配器 | 统一接入 Runway / Kling / Seedance / LTX / Veo / 即梦 / 自定义 API | MIT（无外部源码） |
| `worker-duckdb-olap` | 进程外 RPC / CLI | 本地百万级留存/漂移/成本 Parquet 分析，保持主二进制零 CGO | MIT 进程外隔离 |

---

## 4. 开放式第三方插件架构（Figma + ComfyUI 混合模型）

### 4.1 发现路径与热加载机制

MuWeave 按以下优先级自动发现并热加载插件目录（文件变更触发安全重载，无需重新编译主程序）：
1. 内置第一方核心插件：`builtin://plugins/core-*`（只读）
2. 用户全局插件目录：`~/.muweave/plugins/<plugin-id>/`
3. 当前项目作用域插件：`<project>/.muweave/plugins/<plugin-id>/`

### 4.2 标准插件清单 (`muweave.plugin.json`)

```json
{
  "schema_version": "muweave.plugin/v1",
  "id": "community.inpaint-touch",
  "name": "Touch Edit & Local Inpaint",
  "version": "1.2.0",
  "license": "MIT",
  "author": "example-creator",
  "description": "画布原地圈选涂抹局部重绘，自动保留资产谱系并生成新 Take",
  "permissions": [
    "graph:read",
    "asset:write",
    "job:submit:image_inpaint",
    "credential:use:cred://inpaint/*"
  ],
  "backend": {
    "runtime": "extism-wasm",
    "entry": "dist/plugin.wasm",
    "fallback_worker_capability": "image_inpaint"
  },
  "frontend": {
    "sandbox": "quickjs-worker",
    "entry": "dist/ui.mjs",
    "slots": [
      { "target": "canvas.selection_toolbar", "label": "局部重绘", "icon": "brush", "when": "selection.kind == 'image'" },
      { "target": "canvas.node_renderer", "node_type": "inpaint_mask" },
      { "target": "inspector.panel", "when": "selection.kind == 'image'" },
      { "target": "command_palette", "command": "inpaint.open" }
    ]
  },
  "actions": [
    {
      "id": "inpaint.apply",
      "cli": "muweave inpaint apply",
      "mcp_tool": "image_inpaint_apply",
      "mutating": true,
      "supports_dry_run": true,
      "input_schema": "schemas/inpaint.input.json",
      "output_schema": "schemas/inpaint.output.json"
    }
  ]
}
```

### 4.3 双层运行时安全沙盒（拒绝无隔离代码注入）

1. **后端插件双形态**：
   - **轻量纯逻辑/数据转换/协议校验插件**（如 Prompt 编译器、格式导入导出、C2PA 签名、`@风格` 方言映射）：通过 **Extism + `wazero`** 在 Go 进程内运行 `.wasm`，纯 Go 零 CGO，内存上限、CPU 超时、宿主函数白名单严格受控。
   - **重计算/GPU/外部工具插件**（如 ComfyUI 节点流、Python 脚本、本地推理、Blender/Krita 桥）：走进程外 **Worker Protocol**，通过能力令牌与 `cred://` 代理调用，绝不直接把用户全量密钥暴露给插件环境变量。
2. **前端 UI 插件隔离**：
   - **逻辑层**：运行于 **QuickJS WASM (`quickjs-emscripten`)** 或隔离 Web Worker，禁止直接访问 `window.localStorage`、宿主 Cookie 与任意跨域网络（所有网络请求必须经宿主审计代理并校验 `permissions`）。
   - **渲染层**：
     - **Tier 1（推荐，零视觉割裂）**：声明式 UI Schema（由宿主使用统一的 Base UI + Tailwind v4 Design Tokens 原生渲染，保证所有插件和主工作台拥有一致的高级质感）；
     - **Tier 2（重交互视觉工具，如局部涂抹画笔 / 3D 机位盘 / 音频波形）**：挂载于受限 Canvas/WebGPU 能力容器或隔离 Shadow/Iframe 通道，通过结构化 `postMessage` 协议向宿主提交 `ChangePlan` 与画布叠加层指令。

### 4.4 插件独立开发与验收沙盒（Plugin Workbench）

为了根治「巨型前端越改越丑、互相耦合」的问题，SDK 强制提供独立开发脚手架：
- 每个核心小功能插件（如 `core-script-breakdown`、`core-video-breakdown`、`core-storyboard-frame`、`core-multigrid`、`core-inpaint`、`core-first-last-bridge`）均可运行 `muweave plugin dev ./plugins/<id>`，在**独立轻量化画布沙盒**中单独预览视觉、运行自动化单测与契约检查；
- 只有通过视觉与契约验收的插件才启用并挂载至主工作台，确保每个小功能都达到精品级体验。

---

## 5. 凭据安全与 `cred://` 零明文托管

沿用并升级 [SPEC-TOOL-HUB.md](SPEC-TOOL-HUB.md) 的安全红线：
- 用户在本地加密密钥库（macOS Keychain / Linux Secret Service / 本地加密 Vault）配置一次 API Key，生成逻辑指针 `cred://<provider>/<account>`；
- `muweave.plugin.json`、Project Graph、Workflow JSON、`.muweave` 导出包、HTTP/ConnectRPC 响应、SSE 流、CLI 与 MCP 输出中**只允许出现逻辑指针**，绝不出现明文 Token；
- 当需要把凭据安全下发给底层受信任工具（如 Auctra / 本地 ComfyUI / 自定义 Worker）时，由 `muweave-core` 在执行期通过受控短时代理或一次性受限通道注入，并完整记录审计事件与回滚能力。

---

## 6. 原生 CLI / MCP / Skills 自动桥接

为了确保「用户自己的任何 AI Agent（Claude Code / Codex / AGY / Pi / Cursor）都能零阻碍驱动全部创作模块」：
- 凡在 `muweave.plugin.json` 中声明 `actions` 的插件，自动注册为：
  1. **CLI 子命令**（遵循 [SPEC-CLI.md](SPEC-CLI.md) 的 `muweave.cli/v1` JSON 信封与退出码）；
  2. **MCP 工具**（遵循 [SPEC-MCP-AND-SKILLS.md](SPEC-MCP-AND-SKILLS.md) 的 `compact` / `full` 双档预算）；
  3. **可选伴随 Skill**（插件目录自带 `SKILL.md`，自动以只读资源暴露到 Skills-in-MCP，教外部 Agent 如何按导演 SOP 组合调用该插件）。
- 所有标记 `"mutating": true` 的插件动作，经 Agent 调用时**默认强制先走 `dry_run: true`** 产出 Diff 与波及范围，经人类导演确认后再原子提交并写入 Project Graph Revision。
