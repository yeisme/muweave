# MuWeave（幕织）

**Open production system for generative stories.**  
面向故事、图像、视频、音频、3D 和 Agent 的 **纯粹原生 C/S 开放式创作生产系统（Open Creative Production OS）**。

[![License: MIT](https://img.shields.io/badge/License-MIT-amber.svg)](LICENSE)
[![Architecture: Pure Native C/S](https://img.shields.io/badge/Architecture-Pure%20Native%20C%2FS-black.svg)](docs/RFC-NATIVE-CS-CLIENT.md)
[![Status: Open RFC & Spec Repository](https://img.shields.io/badge/Status-Open%20RFC%20%26%20Plan-blue.svg)](docs/PLAN-EXECUTION-ROADMAP.md)

> **核心定位**：MuWeave **不是**开源版 Adobe，也**不是**浏览器套壳或模型聚合器。  
> 它采用 **纯粹原生 C/S 架构**（Go `muweaved` 独立生产守护进程 + Protobuf/gRPC + **Flutter Impeller / Rust GPUI 纯粹原生桌面客户端**，零 WebView / 零 Electron），将 **Project Graph、Asset/DAM 与 C2PA 溯源、Model Gateway、进程外 Worker Fabric、不可变 Revision/Review 与 Open Delivery（OTIO / OpenUSD / OCIO / C2PA）** 统一为 MIT 核心底座，让 **ComfyUI、Blender、Krita、Kdenlive、FFmpeg、本地/远端 GPU 与外部 AI Agent** 协作在同一套可迁移、可复现、可审阅的创作项目之上。

---

## 核心 RFC、接口组件与实施计划（必读入口）

1. **[RFC-AIGC-CREATIVE-PRODUCTION-OS.md](docs/RFC-AIGC-CREATIVE-PRODUCTION-OS.md)** — Production OS 总纲、六大统一基础系统、2025–2026 纯原生 C/S 技术栈、MIT × GPLv3 隔离与 Phase 0–5 路线图
2. **[RFC-PROJECT-GRAPH.md](docs/RFC-PROJECT-GRAPH.md)** — Project Graph 数据与引用图谱、`Shot` 意图与不可变 `Take` 分离、C2PA-Ready 溯源、Blast Radius 波及重算、不可变治理与开放交付包
3. **[RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](docs/RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md)** — Model Gateway（`GenerationIntent`）、进程外 Worker 协议、热加载插件清单 (`muweave.plugin.json`)、Extism/`wazero` Wasm 宿主与 CLI/MCP 自动桥接
4. **[RFC-NATIVE-CS-CLIENT.md](docs/RFC-NATIVE-CS-CLIENT.md)** — 纯粹原生 C/S 架构（本地 UDS + 远端 GPU 工作室双模）、Flutter Impeller vs Rust GPUI vs macOS/Go 评审、`LocalMediaLease` 数据面分离、SDUI 原生插件协议与 6 大架构风险防线
5. **[SPEC-DRAMA-WORKBENCH-AND-COMPONENTS.md](docs/SPEC-DRAMA-WORKBENCH-AND-COMPONENTS.md)** — 完整 `proto/muweave/v1` 12 个 gRPC 服务接口、原生多窗格停靠组件树与 7 大做剧核心工具规格
6. **[PLAN-EXECUTION-ROADMAP.md](docs/PLAN-EXECUTION-ROADMAP.md)** — Monorepo 工程结构与 Milestone 0–3 分阶段执行计划与验收门禁

> **致外部 Chat Agent 与社区架构师**：请阅读 [docs/RFC-RESEARCH-BRIEF.md](docs/RFC-RESEARCH-BRIEF.md) 与 [docs/SPEC-INDEX.md](docs/SPEC-INDEX.md) 参与评审与方案深化。

---

## 为什么是 Pure Native C/S Production Fabric？

- **纯粹原生桌面体验（零 Web / 零 Electron）**：原生 Metal/Vulkan 60–120fps、开箱即用 `libmpv` 硬解逐帧拖拽、极低内存占用（绝不与本地 ComfyUI/Blender 抢显存）。
- **单机托管 + 跨机连 4090/5090 同构**：本机 UDS 零拷贝零端口冲突；切至远端模式即可在 MacBook 流畅操作原生客户端，由工作室 Linux/Windows GPU 节点满血渲染。
- **模型可替换、Worker 许可零污染**：`Shot → GenerationIntent → ProviderAdapter → Worker → Take`；MIT 核心进程外编排 GPLv3 开源套件（ComfyUI / Blender / Krita / Kdenlive）。
- **一切可追溯、可回滚、零锁定迁移**：全链路不可变 Take/Revision、Agent 写回必经 Dry-Run Diff 确认、原生对齐 **OTIO / OpenUSD / glTF / OCIO / C2PA**，并自动镜像暴露 **CLI + MCP + Skills**。

---

## 文档目录结构

```text
muweave/
├── LICENSE                                  # MIT 开源许可证
├── README.md                                # 项目总览与主干 RFC/计划入口
├── AGENTS.md                                # AI 协作守则与不可妥协红线
└── docs/
    ├── RFC-AIGC-CREATIVE-PRODUCTION-OS.md   # [RFC-001] Open Creative Production OS 总纲与技术栈
    ├── RFC-PROJECT-GRAPH.md                 # [RFC-002] Project Graph、溯源、版本审阅与开放交付
    ├── RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md   # [RFC-003] Model Gateway、Worker 协议与开放插件架构
    ├── RFC-NATIVE-CS-CLIENT.md              # [RFC-004] 纯粹原生 C/S 架构与桌面客户端选型（零 Web）
    ├── SPEC-DRAMA-WORKBENCH-AND-COMPONENTS.md # C/S Protobuf 接口、原生组件树与 7 大做剧工具规格
    ├── PLAN-EXECUTION-ROADMAP.md            # Monorepo 结构与 Milestone 0–3 工程落地计划
    ├── RFC-RESEARCH-BRIEF.md                # 外部 Chat Agent 与社区评审简报
    ├── SPEC-INDEX.md                        # 全量规范总索引
    ├── ARCHITECTURE.md                      # 2026 纯原生 C/S 系统进程、存储与安全架构
    ├── AGENT-INTEGRATION.md                 # 外部 AI Agent 接入指南
    ├── SPEC-AUTHORING-BACKEND.md            # 叙事语义内核与剧本连续性诊断规范
    ├── SPEC-ASSETS-DAM.md                   # 全局媒体资产库与 AI 分类复核规范
    ├── SPEC-STYLE-OS.md                     # 统一风格引擎与 @风格 跨模型编译规范
    ├── SPEC-STYLE-DNA-AND-OLAP.md           # 风格 DNA 校准、漂移守卫与留存 OLAP 规范
    ├── SPEC-TOOL-HUB.md                     # 通用工具汇聚与凭据托管细则
    ├── SPEC-WEFT-BRIDGE.md                  # Weft 姊妹项目桥接规范
    ├── SPEC-CLI.md                          # 原生 CLI 命令与标准退出码规范
    ├── SPEC-MCP-AND-SKILLS.md               # 原生双档 MCP 与 Skills-in-MCP 规范
    └── SPEC-GENERATIVE-AGENT-STUDIO.md      # 生成式 Agent 协同交互细则
```

## License

MuWeave Core, Native Clients, and Specifications are released under the [MIT License](LICENSE). Out-of-process Workers integrating third-party GPL/LGPL tools (Blender, Krita, Kdenlive, ComfyUI, FFmpeg) live in isolated adapters under their respective licenses and generate `THIRD_PARTY_NOTICES.md` on delivery.
