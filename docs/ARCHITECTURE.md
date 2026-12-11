# MuWeave 系统架构规范 (`ARCHITECTURE.md`)

> **权威总纲**：[RFC-AIGC-CREATIVE-PRODUCTION-OS.md](RFC-AIGC-CREATIVE-PRODUCTION-OS.md) · [RFC-PROJECT-GRAPH.md](RFC-PROJECT-GRAPH.md) · [RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md)

---

## 1. 进程与模块边界（Open Creative Production OS）

MuWeave 采用 **「MIT 精薄核心内核 (`muweave-core`) + 高性能创作前端 (`muweave-studio`) + 进程外执行网 (`muweave-workers`) + 开放热加载插件 (`muweave-plugins`)」** 四段式架构：

| 层次 | 推荐 2025–2026 现代技术栈 | 核心职责 |
| :--- | :--- | :--- |
| **Core Kernel (`muweave-core`)** | **Go 1.24+ (`CGO_ENABLED=0`)** 单静态二进制 + **ConnectRPC** + **Huma v2 (OpenAPI 3.1)** | 统一承载 Project Graph、Asset/DAM、Provenance、Revision/Review、Model Gateway、Delivery Engine、Auth/Tenancy、CLI 与 MCP Server |
| **Transactional State & Jobs** | **SQLite (`modernc.org/sqlite`, WAL)** + **River Queue** + **Embedded NATS** | 零外部依赖的本地事务持久化、崩溃可恢复作业队列、微秒级进程内实时事件扇出与单页 `≤ 2` 连接多路复用 SSE / Connect Stream |
| **Content-Addressed Media (CAS)** | **BLAKE3 / SHA-256 LocalCAS** + 可选 S3/R2 SigV4 后端 | 媒体大对象内容寻址、全局去重、跨机无断链 `.muweave` 项目迁移与断点续传下载 |
| **In-Process Wasm & C2PA** | **Extism + `wazero`**（纯 Go 零 CGO）+ **`c2pa-rs` (Wasm)** | 安全沙盒执行第三方轻量转换插件，并在纯 Go 静态二进制中原生签发/验证 C2PA Content Credentials |
| **Local OLAP Analytics** | **DuckDB**（独立进程外分析 Worker） | 面向百万行留存、风格漂移与成本指标的本地嵌入式分析，零集群运维且不破坏主二进制零 CGO 约束 |
| **Creator Studio (`muweave-studio`)** | **React 19 + React Compiler** + **Vite 6 (Rolldown)** + **Tailwind CSS v4** + **Biome** + **TanStack Router / Query** + **Zustand** + **Base UI / shadcn** + 可选 **Tauri v2** 轻量桌面壳 | 以同一张 Project Graph 为单一事实源渲染 Story / Visual Board / Shot / Timeline / Review / Delivery / Agent 工作区 |
| **Spatial Graphics & Media** | **PixiJS v8 (WebGPU/WebGL2)** + **XYFlow v12** + **WebCodecs / Mediabunny** + **OTIO JSON** | 60/120fps 空间画布渲染、按需展开的节点流水线、零上传浏览器硬件加速时间线预演与 OpenTimelineIO 开放互导 |
| **Frontend Plugin Sandbox** | **QuickJS WASM (`quickjs-emscripten`)** / 隔离 Web Worker + 能力声明 UI 槽位 | 第三方 UI 插件安全隔离执行，杜绝宿主 DOM 篡改与凭据泄漏 |
| **Out-of-Process Workers** | HTTP / ConnectRPC / CLI / MCP 进程外协议 | 隔离调度 **ComfyUI / Blender / Krita / Kdenlive (MLT) / FFmpeg / Whisper / TTS / Diffusers / 云端模型**，保持 MIT 核心与 GPLv3 开源工具严格解耦 |

---

## 2. 事务一致性与版本不可变性

1. **强引用图谱 + 乐观锁**：Project Graph 的所有实体与引用边存储在 SQLite WAL（或可选 PostgreSQL）中；并发修改强制校验 `expected_version`，冲突返回 `409 version_conflict` 及最新服务端快照，杜绝静默覆盖。
2. **不可变 Take 与 Revision**：镜头生成结果一律落为不可变 `Take`（`tak_*`），项目多实体修改一律产出 `Revision`（`rev_*`），支持一键 Diff、回滚与精准 Blast Radius 重算。
3. **原子 Outbox / 事件一致**：关键状态提交与 NATS / Outbox 事件写入在同一事务内完成，避免状态已改而前端/外部 Agent 丢事件。

---

## 3. 内容寻址存储（CAS）与便携项目迁移

- 本地 CAS 以 `cas://blake3/<prefix>/<digest>` 存储对象与元数据旁路文件，彻底消除宿主机路径依赖。
- 团队协作或大项目场景可配置 S3 / Cloudflare R2 兼容对象存储（支持 `force_path_style` 与标准 SigV4 签名，敏感环境变量仅在内存中使用）。
- `muweave project export --portable` 打包 Project Graph 快照 + 引用的 CAS 对象 + 开放清单（`.otio` / `provenance_manifest.json` / `THIRD_PARTY_NOTICES.md`），严禁夹带宿主机路径与密钥文件。

---

## 4. 多工作区隔离、凭据安全与脱敏出口

- **零配置本地默认 + 多席位可选认证**：单人本地使用默认免登录（`ws_local_default`）；开启多席位模式后，全量 API / Stream / CAS 下载强制校验 HMAC-SHA256 Bearer Token 与工作区隔离（跨工作区返回 `403 forbidden_workspace`）。
- **零明文密钥（`cred://`）**：外部模型与工具凭据统一托管于本机加密密钥库，执行期仅在内存中短暂解密注入出站请求并立即清零。
- **全出口自动脱敏**：HTTP / ConnectRPC 响应、错误信封、SSE 帧、CLI 结构化输出、MCP 返回与项目备份包统一经过密钥与宿主机路径脱敏过滤器。

---

## 5. 关联规范索引

- 总纲与路线图：[RFC-AIGC-CREATIVE-PRODUCTION-OS.md](RFC-AIGC-CREATIVE-PRODUCTION-OS.md)
- 项目图、资产溯源与交付：[RFC-PROJECT-GRAPH.md](RFC-PROJECT-GRAPH.md)
- 开放插件、模型网关与 Worker 协议：[RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md)
- 领域细则：[SPEC-INDEX.md](SPEC-INDEX.md)
