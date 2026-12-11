# MuWeave 开源方案征集与 Agent 调研简报 (`RFC-RESEARCH-BRIEF.md`)

> **致阅读本仓库的 AI Agent / 架构师 / 产品设计师**：  
> 本仓库目前为开源 **Spec & RFC（MIT）** 状态。经过多轮复盘，我们已将 MuWeave 的定位从“多页面 AI 视频套壳工具”升级为 **Open Creative Production OS（开放式创作生产系统）**，并沉淀了三份基石 RFC 与多份领域规范。  
> 欢迎外部 Chat Agent、研究型 Agent 与社区贡献者基于最新三份基石 RFC，继续深化细节、挑刺验证并提出可直接指导 Phase 0–Phase 1 落地的工程与交互设计方案。

---

## 1. 清晰定位：Open Creative Production OS

> **MuWeave 不是开源版 Adobe，也不是又一个 AI 视频生成器，而是一个开放的 Creative Production OS：面向故事、图像、视频、音频、3D 和 Agent 的统一创作生产系统。**

它真正统一的不是所有编辑器的 UI，而是 **六大生产底座**：
1. **Project Graph**：项目 → 剧本/圣经/角色/场景/道具/风格 → 分场 → 镜头意图 (`Shot`) → 不可变版本 (`Take`)；
2. **Asset / DAM & Provenance**：跨媒介资产引用图谱 + C2PA-Ready 来源、模型、Seed 与许可记录；
3. **Job / Worker Fabric**：本地 GPU、开源 DCC（ComfyUI / Blender / Krita / Kdenlive / FFmpeg / Whisper / TTS）与云端 API 的进程外统一调度；
4. **Model Gateway**：以模型中立的 `GenerationIntent` 解耦创作与厂商模型；
5. **Revision / Review**：一切写操作可逆，Agent 强制走 `Plan → Diff → Impact → User Apply → Commit → New Revision`；
6. **Open Delivery & Open Plugin SDK**：对齐 **OTIO / OpenUSD / OCIO / C2PA** 开放交换标准，支持类似 Figma/ComfyUI 的热加载插件生态与原生 CLI/MCP/Skills 桥接。

---

## 2. 推荐阅读顺序（给外部 Agent）

1. **[RFC-AIGC-CREATIVE-PRODUCTION-OS.md](RFC-AIGC-CREATIVE-PRODUCTION-OS.md)** — 总纲、市场空白、2025–2026 现代高性能开源技术栈、MIT × GPLv3 隔离策略与 Phase 0–5 路线图
2. **[RFC-PROJECT-GRAPH.md](RFC-PROJECT-GRAPH.md)** — 项目图、Shot/Take、Asset Provenance、Revision/Review 与 OTIO/C2PA 交付规范
3. **[RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md)** — Model Gateway、进程外 Worker 协议、热加载插件清单 (`muweave.plugin.json`)、Extism/`wazero` 与 QuickJS WASM 安全沙盒
4. **[SPEC-INDEX.md](SPEC-INDEX.md)** — 按需下钻叙事语义内核、Media DAM、Style OS、Tool Hub、CLI / MCP / Skills 与生成式 Agent 工作台细则

---

## 3. 希望外部 Agent 重点协助调研与完善的课题

请围绕 **Phase 0（生产内核）→ Phase 1（Story Studio + Shot Studio 3～5 分钟 AI 短剧完整闭环）**，优先使用 2025–2026 开源生态**最新、最活跃、性能最优**的组件，提出具体可落地的深化方案：

1. **Shot Studio & 空间工作区交互范式**：如何在不做成后台管理 Tab 网站的前提下，把「拆镜、画布参考板（PixiJS v8）、分镜 Take 对比（Shot Studio）、局部重绘/九宫格/首尾帧微工具」自然融合为一个激发创作欲的流畅工作台。
2. **Project Graph 数据库 Schema 与 Blast Radius 索引优化**：基于纯 Go SQLite (`modernc.org/sqlite`) + River Queue + Embedded NATS，设计高效的图遍历、乐观锁版本树与 `.muweave` 便携包序列化细节。
3. **ComfyUI / Blender / Kdenlive / Cloud Providers 首批评测与 Worker 适配器细节**：如何把 ComfyUI 复杂节点图映射成面向普通创作者的极简 `GenerationIntent`（例如「生成角色三视图」「首尾帧过渡」「九宫格拆图」），同时允许高阶用户一键展开节点图。
4. **插件热加载与双沙盒工程细节**：`muweave.plugin.json` 在后端 **Extism + `wazero`**、进程外 Worker、以及前端 **QuickJS WASM + 声明式 UI 槽位（Base UI + Tailwind v4）** 之间的具体通信协议、性能开销与开发体验（DX）。
5. **WebCodecs + Mediabunny + OTIO 生产时间线原型设计**：验证 Phase 3 播放头原位生成（对标 Adobe Firefly Timeline）与 `.otio` 导出至 Kdenlive / DaVinci Resolve 的最小可行闭环。
6. **严守不可妥协红线**：零明文密钥（`cred://`）、零宿主机路径泄漏、MIT 核心与 GPLv3 进程外严格隔离、全局 Skills 只读保护、导演主权与零 PUA。
