# RFC-001: MuWeave — Open Creative Production OS (`RFC-AIGC-CREATIVE-PRODUCTION-OS.md`)

> **状态**：Canonical Architectural RFC（项目第一性原理总纲）  
> **定位**：`Open production system for generative stories.` / **开放式创作生产系统（Open Creative Production OS）**  
> **许可证策略**：核心内核与标准协议采用 **MIT**；所有 GPLv3 开源创作工具（Blender / Krita / Kdenlive / ComfyUI）均通过进程外 Worker 协议集成。

---

## 1. 产品重新定义：MuWeave 到底统一什么？

**MuWeave 不是开源版 Adobe，也不是又一个 AI 视频生成器或模型聚合套壳，而是一个开放的 Creative Production OS（面向故事、图像、视频、音频、3D 和 Agent 的统一创作生产系统）。**

市面上已有五类成熟但割裂的产品：
1. **AI 生成平台**（Runway / Kling / Pika / Krea / 即梦）：已从单点 Prompt 演进为 `参考资产 → 工作流 → 多镜头 → 版本迭代 → 编辑 → 交付`，但绑定自家模型与封闭云格式，本地 GPU 与项目迁移受限。
2. **AI 影视工作室**（LTX Studio / Google Flow）：验证了 `Script/Concept → Scenes → Storyboards → Timeline → Sound → Export` 的连续空间价值，但属于商业化闭源云产品，缺乏开放生产基础设施。
3. **AI 视频编辑器**（Adobe Firefly Video Editor 等）：证明生成能力正进入时间线内部（播放头原位生成 → 历史候选 → 拖入时间线），「生成器 / 编辑器 / 资产库 / 时间线」的边界正在消失。
4. **专业开源 DCC 套件**（Blender / Krita / Kdenlive / ComfyUI）：单点能力极强且社区成熟，但彼此孤立、缺乏影视生产对象模型、版本谱系与制片审阅流。
5. **开放交换与溯源标准**（OpenTimelineIO / OpenUSD / OpenColorIO / C2PA）：工业级基础设施已就位，但极少有开源创作平台把它们整合成开箱即用的生产闭环。

### 三种「大一统」模式，只有一种值得做

- ❌ **错误模式一：功能大杂烩**（重造画笔、3D、剪辑、音频、模型商城 → 样样都做一点，样样不好用）。
- ❌ **错误模式二：模型聚合器**（一个输入框切不同视频模型 → 无法解决剧本结构、角色一致性、镜头关系、版本回滚、时间线与交付，极易被模型厂商吞掉）。
- ✅ **正确模式三：Production Fabric（统一生产底座）**：
  - **项目图（Project Graph）**负责理解作品；
  - **资产图（Asset / DAM + Provenance）**负责理解素材与来源许可；
  - **执行网（Job / Worker / Model Gateway）**负责调度本地 GPU、开源 DCC 与云端模型；
  - **版本图（Revision / Take）**负责保持一切可逆；
  - **审阅系统（Review）**负责人类导演主权与生产决策；
  - **插件与开放标准（Plugin SDK + OTIO/OpenUSD/OCIO/C2PA）**负责无限扩展边界与零锁定迁移。

---

## 2. 系统全局架构（四层分离 + 六大统一基础系统）

```mermaid
flowchart TD
    subgraph L4["Layer 4 · Creator Workbenches (可插拔视图与创作工作区)"]
        W1["Story Studio (剧本/拆镜)"]
        W2["Visual Board (画布/参考板)"]
        W3["Shot Studio (分镜/Take 对比)"]
        W4["Production Timeline (预演/粗剪)"]
        W5["Review & Delivery Center"]
        W6["Generative Agent Studio"]
    end

    subgraph L1["Layer 1–2 · MuWeave Core Production Fabric (MIT, Go + SQLite/CAS)"]
        PG["1. Project Graph (项目/场/镜/引用关系)"]
        DAM["2. Asset / DAM & Provenance (资产谱系 + C2PA-ready)"]
        REV["3. Revision & Review (不可变 Take + Plan→Diff→Apply)"]
        DEL["4. Delivery Engine (OTIO / OpenUSD / OCIO / 交付包)"]
        MG["5. Model Gateway (Generation Intent 中立层)"]
        JF["6. Job / Worker Fabric (队列 / 缓存 / 恢复 / 插件总线)"]
    end

    subgraph L3["Layer 3 · Out-of-Process Workers & Plugins (进程外隔离, 独立许可)"]
        E1["ComfyUI Worker (GPLv3)"]
        E2["Blender Worker (GPLv3)"]
        E3["Krita Worker (GPLv3)"]
        E4["Kdenlive / MLT / FFmpeg Worker"]
        E5["Whisper / TTS / Audio / Lip-Sync Workers"]
        E6["Cloud Model Providers (Runway/Kling/Seedance/LTX/Veo/Jimeng)"]
        E7["External AI Agents (MCP / CLI / ACP / Skills)"]
    end

    L4 --> L1
    JF --> L3
    MG --> JF
    E7 <--> L1
```

### 2.1 六大必须自研并统一的基础系统

| 基础系统 | 统一职责 | 详细规范 |
| :--- | :--- | :--- |
| **1. Project Graph** | 统一 `Project → Story(Script/Bible/Character/Location/Prop/Style) → Sequence → Scene → Shot → Take` 引用图谱与波及范围（Blast Radius） | [RFC-PROJECT-GRAPH.md](RFC-PROJECT-GRAPH.md) |
| **2. Asset / DAM & Provenance** | 统一 20+ 种媒体与工程资产类型、状态机、跨镜头引用关系、多维检索与 C2PA-ready 来源/许可元模型 | [RFC-PROJECT-GRAPH.md](RFC-PROJECT-GRAPH.md)、[SPEC-ASSETS-DAM.md](SPEC-ASSETS-DAM.md) |
| **3. Job / Worker Fabric** | 统一提交、排队、GPU 调度、流式日志、结果缓存、断点恢复与产物自动归档 | [RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md) |
| **4. Model Gateway** | 彻底解耦业务对象与具体模型：以 `GenerationIntent` 表达导演意图，经 Provider Adapter 路由到任意本地或云端模型 | [RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md)、[SPEC-STYLE-OS.md](SPEC-STYLE-OS.md) |
| **5. Revision & Review** | 一切写操作生成新 Revision/Take，永不静默覆写；Agent 写回强制走 `Plan → Diff → Impact → User Apply → Commit → New Revision` | [RFC-PROJECT-GRAPH.md](RFC-PROJECT-GRAPH.md)、[SPEC-GENERATIVE-AGENT-STUDIO.md](SPEC-GENERATIVE-AGENT-STUDIO.md) |
| **6. Delivery System** | 作品交付为完整可追溯交付包（母版/预览/字幕/音轨分轨/分镜/剧本/资产清单/C2PA 溯源清单/OTIO/USD 工程） | [RFC-PROJECT-GRAPH.md](RFC-PROJECT-GRAPH.md) |

### 2.2 四层能力金字塔（绝不越界重造轮子）

1. **第一层 · 生产基础设施（自研核心，MIT）**：Project Graph、Asset/DAM、Job Center、Worker Manager、Model Gateway、Revision System、Review Center、Delivery Center、Provenance、Plugin SDK + Native CLI/MCP/Skills。
2. **第二层 · 首个完整创作闭环（Phase 1–2 优先打磨）**：
   - **Story Studio**（创意、大纲、剧本、分场、双源拆镜、圣经与 `@风格` 规范）
   - **Visual Board**（无限画布参考板、角色/场景/色彩板、九宫格与局部精修节点）
   - **Shot Studio**（结构化镜头意图 → 多 Take 抽卡/对比/审阅/回滚，首个重点打磨的杀手级工作台）
   - **Review Studio**（A/B 左右卷帘对比、帧级锚定评论、审批/退回与修改计划）
   - **Delivery Studio**（预览/母版/字幕/分镜/OTIO/溯源清单打包导出）
3. **第三层 · 成熟开源 DCC 与云端执行器（严禁重写，通过 Worker 协议集成）**：
   - 图像/节点：ComfyUI、Flux、Diffusers、InvokeAI、云端生图模型
   - 视频：Runway、Kling、Seedance、LTX、Veo、即梦、本地视频模型、ComfyUI 视频流
   - 2D 绘画：Krita、GIMP、Inkscape
   - 3D：Blender、Godot（MIT）、OpenUSD、glTF
   - 剪辑与媒体：Kdenlive、MLT、FFmpeg、OpenTimelineIO
   - 音频与录制：Whisper、TTS（Sonora/ElevenLabs/MiniMax 等）、SFX/BGM 生成、Audacity、OBS
4. **第四层 · 高级演进能力（Phase 4–5 渐进上线，绝不在 Day 1 铺开）**：
   - 高级节点工作流图（展开态，默认对普通创作者隐藏）、3D 导演台与虚拟摄影机（Godot / Blender + OpenUSD）、镜头连续性自动检测、多人实时协作、插件/Agent 市场、自定义 LoRA 训练、多语言发行。

---

## 3. 2025–2026 现代高性能开源技术栈选型（拒绝过时与臃肿方案）

本规范明确要求选用当前开源生态**最成熟、性能最优、维护活跃**的现代技术组合，主动淘汰存在明显性能、体积或工程债问题的旧方案。

| 架构层 | 推荐现代开源方案（2025–2026） | 选型理由与性能优势 | 明确淘汰的旧方案及原因 |
| :--- | :--- | :--- | :--- |
| **核心后端引擎** | **Go 1.24+ (`CGO_ENABLED=0`)** 单静态二进制 | 零运行时依赖、毫秒级冷启动、原生高并发调度、极简跨平台分发（macOS/Linux/Windows） | 重型 Python/Node 主后端（打包与并发调度脆弱、依赖地狱） |
| **API 通信双轨** | **ConnectRPC (`connect-go` / `connect-es`)** + **Huma v2 (OpenAPI 3.1)** | ConnectRPC 负责强类型 Protobuf 双向流与内部 Worker/Studio RPC（浏览器直连无需 grpc-gateway）；Huma v2 基于 Go 泛型自动生成标准 OpenAPI 3.1 REST/JSON，零注释宏 | 手写散落 REST + 无 Schema 同步；或笨重的 gRPC + Envoy/grpc-gateway |
| **本地 OLTP 与任务队列** | **SQLite (`modernc.org/sqlite`, WAL)** + **River Queue** | 纯 Go 零 CGO；WAL 模式亚毫秒级本地事务；River Queue 直接复用 SQLite/PostgreSQL 实现崩溃可恢复的持久化作业队列 | **Temporal**（本地桌面单机场景需集群+ES，过重）；内存 `chan` 队列（重启即丢任务） |
| **实时事件总线** | **Embedded NATS (`nats-server`)** + **SSE 多路复用** | Go 进程内嵌入式 NATS 提供微秒级事件路由与主题扇出，前端单标签页保持 `≤ 2` 条 SSE 连接 | 无界轮询或每会话独立 WebSocket/EventSource 风暴 |
| **本地分析（OLAP）** | **DuckDB**（独立分析 Worker / 进程外插件） | 针对百万行留存/漂移/成本 Parquet/CSV 日志的零集群嵌入式极速分析，且不污染主二进制的 `CGO_ENABLED=0` 约束 | 强绑远程 ClickHouse 集群导致个人 OPC 无法零配置启动 |
| **内容寻址存储（CAS）** | **BLAKE3 / SHA-256 本地 CAS** + 可选 S3/R2 兼容同步 | 资产全局去重、版本秒级回滚、项目可完整打包迁移 | 散落宿主机绝对路径引用（换机即断链） |
| **进程内 Wasm 扩展与溯源** | **Extism + `wazero`**（纯 Go Wasm）+ **`c2pa-rs` (Wasm)** | 零 CGO 安全沙盒运行第三方数据转换插件，并把 Rust 官方 `c2pa-rs` 编成 Wasm 模块无缝签发/校验 C2PA Content Credentials | 直接用 CGO 链接 Rust/C++ 动态库（破坏跨平台静态编译与安全隔离） |
| **桌面端分发形态** | **浏览器本地工作台优先** + **Tauri v2** 可选轻量桌面壳 | Tauri v2 仅 ~15MB 体积、原生低内存、通过 `tauri-plugin-shell` 托管 Go Sidecar 与能力级 IPC 权限 | **Electron**（150MB+ 体积、双 V8/Chromium 高内存占用，和本地 GPU 抢内存） |
| **前端核心框架与工具链** | **React 19 + React Compiler** + **Vite 6 (Rolldown)** + **Tailwind CSS v4 (Oxide)** + **Biome** + **TanStack Router / Query** + **Zustand** + **Base UI / shadcn** | React Compiler 编译期自动记忆化消除画布/分镜高频重渲染；React 19.2 `<Activity>` 后台保活重视图不卡主线程；Vite 6/Rolldown + Tailwind v4 Oxide + Biome 全 Rust 工具链极速构建；Base UI 零冗余无头原语 | Webpack/Babel、ESLint+Prettier 慢链、Tailwind v3 JS 配置、手写海量 `useMemo` |
| **空间画布与节点图引擎** | **PixiJS v8 (WebGPU/WebGL2, `@pixi/react` v8)** + **XYFlow / React Flow v12** | **双引擎分层**：高密度视觉画板/图网/局部涂抹/数千张缩略图走 **PixiJS v8 WebGPU**（60/120fps，v8 原生 JSX 代理无包装开销）；结构化节点流水线（Phase 4）走 **XYFlow v12**（细粒度 `useNode` 订阅，兼容 React Compiler） | 纯 DOM 渲染数千张画布素材（必卡顿）；或拿自研 Canvas 重写完整节点图 |
| **浏览器端预演与时间线** | **WebCodecs API + Mediabunny** + **WebGPU `OffscreenCanvas`** + **OTIO JSON** | 零上传硬件加速逐帧解码/混流/拖拽预演，Web Worker 内运行不阻塞 UI，时间线原生对齐 `.otio` 开放格式 | 在浏览器里跑慢且吃内存的 `ffmpeg.wasm` 做日常时间线拖拽 |
| **前端第三方插件沙盒** | **QuickJS WASM (`quickjs-emscripten`)** / 隔离 Web Worker + 能力声明面板 | 第三方社区插件脚本运行在隔离 Wasm 虚拟机或受限 Worker 中，通过声明式 UI 协议或受限能力桥与宿主画布交互，永不窃取凭据与宿主 DOM | 直接 `eval` / 无隔离 `<script>` 注入第三方插件 |
| **原生 Agent 协议** | **MCP (Model Context Protocol)** + **ACP** + **CLI (`muweave.cli/v1`)** + **Skills-in-MCP** | 精简/全量双档 Token 预算控制，让 Claude Code / Codex / AGY / Pi / Cursor 直接把 MuWeave 当作原生工具调用 | 封闭的私有聊天框，无法接入用户自己的外部 Agent |

---

## 4. 开源许可证隔离策略（MIT 核心 × GPLv3 开源生态）

开源创作生态的核心 DCC 工具普遍采用强传染性 GPL 协议：
- **Blender**：GPLv3
- **Krita**：GPLv3
- **Kdenlive / MLT**：GPLv3 / LGPL
- **ComfyUI**：GPLv3
- **Godot Engine**：MIT（允许后续在 Phase 5 探索更紧密的 3D 实时预览集成，仍需保留版权与许可声明）

为确保 **MuWeave Core 长期保持 MIT 宽松协议**，制定以下硬性架构边界：

1. **零源码混入**：严禁将任何 GPL/AGPL 项目的源码或内部模块复制、静态链接进 `muweave-core` 或 `muweave-studio`。
2. **进程外边界**：所有 GPL 工具必须通过独立进程、HTTP / ConnectRPC、Job Queue、文件/对象存储或 CLI/MCP 的 **Worker Protocol** 通信。
3. **独立许可清单**：每个官方或第三方 Worker 适配器在独立包内携带自身 `LICENSE` 与 `THIRD_PARTY_NOTICES.md`，项目交付包自动记录所调用外部工具的版本与许可信息。

---

## 5. 开放交换标准边界（零平台锁定）

MuWeave 拥有内部的 `Project Graph` 以便实时编排，但**所有对外导入、导出与跨工具协作均锚定工业级开放标准**：

| 领域 | 开放交换标准 | 用途 |
| :--- | :--- | :--- |
| **剪辑时间线** | **OpenTimelineIO (`.otio`)** + FCPXML / CMX 3600 EDL | Clips / Tracks / Transitions / Markers / Metadata 无损互导，无缝移交 Kdenlive / DaVinci Resolve / Premiere / 剪映适配器 |
| **3D 场景与镜头** | **OpenUSD** + **glTF / GLB** | 复杂 3D 场景组合、虚拟摄影机轨与 WebGPU 实时预览 |
| **色彩管理** | **OpenColorIO (OCIO)** / ACES / LUT / EXR | 跨生图、生视频、Blender 渲染与成片调色的统一色彩空间 |
| **内容溯源与许可** | **C2PA (Content Credentials)** + `ProvenanceManifest` | 可验证绑定生成模型、Prompt、Seed、参考资产血缘、创作者与许可证 |

---

## 6. 分阶段演进路线（Phase 0 → Phase 5）

> **核心纪律**：**不先画完整 App Shell 或 10 个大而全的空页面**。每一阶段围绕真实生产闭环推进，先钉牢内核与首个杀手级闭环，再按层级叠加。

### Phase 0 · 生产内核（Production Core）
- **目标**：冻结 `Project Graph`、`Asset/Provenance`、`Job/Worker`、`Model Gateway`、`Revision/Review`、`Plugin Manifest` 数据模型与核心 API（`POST /projects, /scenes, /shots, /assets, /jobs, /revisions, /reviews, /deliveries`），跑通 SQLite + River Queue + CAS + `cred://` 零明文密钥库 + CLI/MCP 基础面。
- **验收**：可用 CLI / API 跑完「建项目 → 建角色与镜头 → 派发 1 个 Mock/HTTP Worker → 产出 Take → 回滚版本」全链路且 100% 单元测试通过。

### Phase 1 · 首个可交付创作闭环（Story Studio + Shot Studio）
- **目标**：聚焦 **AI 短剧/漫剧 3～5 分钟成片生产闭环**：剧本导入与结构化拆场拆镜、角色/场景/道具提取、结构化镜头参数与资产引用、经 Model Gateway 批量生成、多 Take 抽卡比较、失败重试、版本回滚。
- **成功标准**：导演仅用 MuWeave（配 1 个本地 ComfyUI 或云端 Provider Worker）即可完成一部 3–5 分钟短剧的全镜头拆解、生成、对比与回溯。

### Phase 2 · 资产中心、审阅与交付（Asset / Visual Board / Review / Delivery）
- **目标**：上线 PixiJS v8 加速的 Visual Board（参考板/风格板/九宫格/局部重绘插件）、全局资产库与跨项目复用、`@风格` 锁版与 Blast Radius 波及重算、帧级锚定审阅与审批、完整交付包导出（含 Provenance 清单与项目迁移包）。

### Phase 3 · 生产时间线与声画同步（Timeline / Audio）
- **目标**：基于 **WebCodecs + Mediabunny + OTIO** 构建「生产时间线（Production Timeline）」：镜头顺片、时长拖拽、播放头原位生成候选（对标 Firefly Timeline 体验）、多角色配音/字幕/BGM 轨、一键动态预演（Animatic）、FFmpeg 渲染成片与 OTIO 移交 Kdenlive 精剪。

### Phase 4 · 节点工作流展开态与插件生态（Workflow Graph & Open Plugin Hub）
- **目标**：基于 **XYFlow v12** 提供「按需展开」的高级节点图视图（普通创作者仍看到「生成角色三视图 / 生成一组分镜 / 带口型对白」，高阶创作者一键展开节点图微调与另存模板）；开放第三方插件热加载、QuickJS/Extism 沙盒与社区工具模板。

### Phase 5 · 3D 导演台与虚拟制片（3D Stage）
- **目标**：完全建立在 Project Graph 与 Shot 模型之上，接入 **Blender Worker + OpenUSD + glTF/WebGPU（及可选 Godot MIT 实时预演）**，实现 3D 摆位、打光、虚拟摄影机轨迹同步回镜头参数。

---

## 7. 不可妥协的平台安全与导演主权红线

1. **零明文密钥泄漏**：所有外部模型/工具凭据一律以 `cred://<provider>/<account>` 逻辑指针引用，任何 HTTP / ConnectRPC / SSE / CLI / MCP / 日志 / 交付包出口均强制脱敏。
2. **零宿主机路径泄漏**：对外结构化响应、项目可迁移包与 UI 不得泄露 `/Users/...`、`/home/...`、`/tmp/...` 等宿主机路径，统一使用逻辑 URI（`cas://`、`project://`、`asset://`）。
3. **导演主权与可逆性**：一切 Agent 多实体写回必经 `Plan → Diff → Impact → User Apply → Commit → New Revision`；Review 隔离会话默认只读（`deny_mutating`），终审裁决权归属人类导演；严禁 PUA 按钮、伪造进度与抢夺焦点。
4. **全局 Skills 只读与路径越界防护**：禁止修改全局只读 Skills，禁止路径穿越与符号链接逃逸。
