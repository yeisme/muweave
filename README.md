# MuWeave（幕织）

**Open production system for generative stories.**  
面向故事、图像、视频、音频、3D 和 Agent 的 **开放式创作生产系统（Open Creative Production OS）**。

[![License: MIT](https://img.shields.io/badge/License-MIT-amber.svg)](LICENSE)
[![Status: Open RFC & Spec Repository](https://img.shields.io/badge/Status-Open%20RFC%20%26%20Specs-black.svg)](docs/RFC-AIGC-CREATIVE-PRODUCTION-OS.md)

> **核心定位**：MuWeave **不是**开源版 Adobe，也**不是**又一个模型聚合套壳。  
> 它把 **项目图（Project Graph）、资产与 C2PA 溯源（Asset / DAM）、模型中立网关（Model Gateway）、进程外执行网（Worker Fabric）、不可变版本与审阅（Revision / Review）、以及开放标准交付（OTIO / OpenUSD / OCIO / C2PA）** 统一为 MIT 核心底座，让 **ComfyUI、Blender、Krita、Kdenlive、FFmpeg、本地 GPU、云端视频/图像/音频模型与外部 AI Agent** 协作在同一个可迁移、可复现、可审阅的创作项目之上。

---

## 三大基石 RFC（从这里开始）

1. **[RFC-AIGC-CREATIVE-PRODUCTION-OS.md](docs/RFC-AIGC-CREATIVE-PRODUCTION-OS.md)** — 产品重新定义、六大统一基础系统、四层边界、2025–2026 现代高性能开源技术栈（Go 1.24 + ConnectRPC/Huma + SQLite/River/NATS + Extism/`wazero` + Tauri v2 + React 19/Vite 6/PixiJS v8/XYFlow v12/WebCodecs-Mediabunny）、MIT × GPLv3 许可隔离与 Phase 0–5 路线图
2. **[RFC-PROJECT-GRAPH.md](docs/RFC-PROJECT-GRAPH.md)** — Project Graph 数据与引用图谱、`Shot` 意图与不可变 `Take` 分离、C2PA-Ready 溯源、Blast Radius 波及重算、`Plan → Diff → Impact → Apply → Commit` 治理与开放交付包
3. **[RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](docs/RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md)** — Model Gateway（`GenerationIntent`）、进程外 Worker 协议（ComfyUI/Blender/Krita/Kdenlive/FFmpeg/Cloud）、热加载插件清单 (`muweave.plugin.json`)、双沙盒与 CLI/MCP 自动桥接

> **致外部 Chat Agent 与社区贡献者**：请先阅读 [docs/RFC-RESEARCH-BRIEF.md](docs/RFC-RESEARCH-BRIEF.md) 与 [docs/SPEC-INDEX.md](docs/SPEC-INDEX.md)，获取调研重点与全量领域规范导航。

---

## 为什么是 Production Fabric？

- **模型可替换**：`Shot → Generation Intent → Provider Adapter → Worker → Take`，换模型不改项目结构。
- **Worker 可插拔、许可零污染**：MIT 核心通过进程外 Worker 协议编排 GPLv3 开源套件（ComfyUI / Blender / Krita / Kdenlive）与云端 Provider。
- **一切可追溯、可回滚**：每个镜头与资产保存完整输入血缘、模型、Seed 与 C2PA-Ready 来源许可；Agent 修改必经 Dry-Run Diff 确认。
- **项目零锁定迁移**：对齐 **OpenTimelineIO (`.otio`)、OpenUSD、glTF、OpenColorIO、C2PA** 开放标准，导出 `.muweave` 便携包零宿主机路径依赖。
- **原生 Agent 友好**：每个核心与第三方插件模块自动镜像为 **CLI + MCP + Skills**，零 PUA、导演主权优先。

---

## 文档目录结构

```text
muweave/
├── LICENSE                                  # MIT 开源许可证
├── README.md                                # 项目总览与三大 RFC 入口
├── AGENTS.md                                # AI 协作守则与不可妥协红线
└── docs/
    ├── RFC-AIGC-CREATIVE-PRODUCTION-OS.md   # [RFC-001] Open Creative Production OS 总纲与技术栈
    ├── RFC-PROJECT-GRAPH.md                 # [RFC-002] Project Graph、溯源、版本审阅与开放交付
    ├── RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md   # [RFC-003] Model Gateway、Worker 协议与开放插件架构
    ├── RFC-RESEARCH-BRIEF.md                # 外部 Chat Agent 与社区调研简报
    ├── SPEC-INDEX.md                        # 全量规范总索引
    ├── ARCHITECTURE.md                      # 2026 系统进程、存储、安全与脱敏架构
    ├── AGENT-INTEGRATION.md                 # 外部 AI Agent 接入指南
    ├── SPEC-AUTHORING-BACKEND.md            # 叙事语义内核与剧本连续性诊断规范
    ├── SPEC-ASSETS-DAM.md                   # 全局媒体资产库与 AI 分类复核规范
    ├── SPEC-STYLE-OS.md                     # 统一风格引擎与 @风格 跨模型编译规范
    ├── SPEC-STYLE-DNA-AND-OLAP.md           # 风格 DNA 校准、漂移守卫与留存 OLAP 规范
    ├── SPEC-TOOL-HUB.md                     # 通用工具汇聚与凭据托管细则
    ├── SPEC-WEFT-BRIDGE.md                  # Weft 姊妹项目桥接规范
    ├── SPEC-CLI.md                          # 原生 CLI 命令与标准退出码规范
    ├── SPEC-MCP-AND-SKILLS.md               # 原生双档 MCP 与 Skills-in-MCP 规范
    └── SPEC-GENERATIVE-AGENT-STUDIO.md      # 生成式 Agent 工作台交互细则
```

## License

MuWeave Core and Specifications are released under the [MIT License](LICENSE). Out-of-process Workers integrating third-party GPL/LGPL tools (such as Blender, Krita, Kdenlive, ComfyUI, FFmpeg) live in isolated adapters under their respective licenses and generate `THIRD_PARTY_NOTICES.md` on delivery.
