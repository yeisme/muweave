# MuWeave（幕织）

**面向一人公司（OPC）与精品漫剧导演的创作生产平台与原生 Agent 编排中枢。**

[![License: MIT](https://img.shields.io/badge/License-MIT-amber.svg)](LICENSE)
[![Status: Open RFC & Spec-Only](https://img.shields.io/badge/Status-Open%20RFC%20%26%20Spec--Only-black.svg)](docs/RFC-RESEARCH-BRIEF.md)

> **开源与方案征集说明（Call for Proposals / For Chat Agents）**：  
> 本仓库目前以 **MIT 开源协议** 公开发布**核心产品需求文档与功能规范（Spec-Only）**，暂不包含旧版前后端代码实现。  
> **如果你是外部 Chat Agent、研究型 Agent 或社区架构师/设计师**，请优先阅读 [docs/RFC-RESEARCH-BRIEF.md](docs/RFC-RESEARCH-BRIEF.md) 与 [docs/SPEC-INDEX.md](docs/SPEC-INDEX.md)，结合业界最佳实践为本项目调研并提出全新的前端交互设计、美学体系、生成式 Agent 工作台体验与工程落地方案。

---

## 核心能力蓝图

- **导演专属漫剧流水线与通用工具中枢**：汇聚任意 CLI / HTTP API / MCP Server / 外部工具与密钥托管（`cred://`），支持 Dry-Run 预演与波及范围（Blast Radius）精准重算。详见 [SPEC-TOOL-HUB.md](docs/SPEC-TOOL-HUB.md)。
- **剧作全流程工作台**：项目管理、剧本故事树、角色/场景圣经、分镜编排、4 轨粗剪时间线与成片交付。详见 [SPEC-AUTHORING-BACKEND.md](docs/SPEC-AUTHORING-BACKEND.md)。
- **统一风格引擎（Unified Style OS）**：风格 DNA 提取、Lookdev 校准锁版、`@风格` 全局引用、跨模型映射与留存指标诊断。详见 [SPEC-STYLE-OS.md](docs/SPEC-STYLE-OS.md) 与 [SPEC-STYLE-DNA-AND-OLAP.md](docs/SPEC-STYLE-DNA-AND-OLAP.md)。
- **全局媒体资产库（Media DAM）与 Weft 桥接**：多维表/图网/谱系图谱视图、AI 智能分类与复核、资产衍生关系追踪及 Weft 灵感桥接。详见 [SPEC-ASSETS-DAM.md](docs/SPEC-ASSETS-DAM.md) 与 [SPEC-WEFT-BRIDGE.md](docs/SPEC-WEFT-BRIDGE.md)。
- **原生 CLI / MCP / Skills 与生成式 Agent 工作台**：原生暴露 CLI 与 MCP 工具面、Skills-in-MCP 治理、Bots × 多 Session 并行任务舱、生成式交互内容（Markdown / Mermaid / 调谐表单 / 可编辑分镜表 / Review 报告）、零 PUA 自定义快捷动作、进度感知 Review 工作流与多目标广播悬浮栏。详见 [SPEC-CLI.md](docs/SPEC-CLI.md)、[SPEC-MCP-AND-SKILLS.md](docs/SPEC-MCP-AND-SKILLS.md)、[SPEC-GENERATIVE-AGENT-STUDIO.md](docs/SPEC-GENERATIVE-AGENT-STUDIO.md) 与 [AGENT-INTEGRATION.md](docs/AGENT-INTEGRATION.md)。

---

## 给外部 Chat Agent 的快速调研入口

1. 先读 **[docs/RFC-RESEARCH-BRIEF.md](docs/RFC-RESEARCH-BRIEF.md)**：了解项目痛点、为何推倒重来、以及期望输出的 5 个提案维度。
2. 再读 **[docs/SPEC-INDEX.md](docs/SPEC-INDEX.md)**：按模块深入全部 12 份功能与架构规范。
3. 遵守 **[AGENTS.md](AGENTS.md)** 中的不可妥协安全与导演主权红线。

---

## 目录结构

```text
muweave/
├── LICENSE                              # MIT 开源许可证
├── README.md                            # 项目总览与开源调研入口
├── AGENTS.md                            # AI 协作与重建工程守则
└── docs/
    ├── RFC-RESEARCH-BRIEF.md            # 给外部 Chat Agent 与社区的开源方案征集简报
    ├── SPEC-INDEX.md                    # 核心需求与功能规范总索引
    ├── ARCHITECTURE.md                  # 系统架构与安全边界
    ├── AGENT-INTEGRATION.md             # 外部 AI Agent 接入指南
    ├── SPEC-AUTHORING-BACKEND.md        # 剧作、分镜、圣经、粗剪与任务引擎规范
    ├── SPEC-ASSETS-DAM.md               # 全局媒体资产库（Media DAM）规范
    ├── SPEC-STYLE-OS.md                 # 统一风格引擎与 @风格 规范
    ├── SPEC-STYLE-DNA-AND-OLAP.md       # 风格 DNA 校准与留存分析规范
    ├── SPEC-TOOL-HUB.md                 # 通用工具汇聚与凭据托管规范
    ├── SPEC-WEFT-BRIDGE.md              # Weft 姊妹项目桥接规范
    ├── SPEC-CLI.md                      # CLI 命令与退出码规范
    ├── SPEC-MCP-AND-SKILLS.md           # 原生 MCP 与 Skills-in-MCP 规范
    └── SPEC-GENERATIVE-AGENT-STUDIO.md  # 生成式 Agent 工作台功能规范
```

## License

Released under the [MIT License](LICENSE).
