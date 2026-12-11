# MuWeave 核心需求与功能规范索引 (`SPEC-INDEX.md`)

> **仓库状态**：当前仓库为开源 **Spec-Only（纯核心需求文档与功能规范）** 状态，详见 [RFC-RESEARCH-BRIEF.md](RFC-RESEARCH-BRIEF.md)，供外部 Chat Agent 与社区调研并提供下一阶段重新设计与实现方案。

---

## 一、核心产品定位

**MuWeave（幕织）** 面向一人公司（OPC）与精品漫剧/动画导演，提供「**导演个人漫剧生产流水线 + 风格固定引擎 + 资产中枢 + 原生 Agent/CLI/MCP/Skills 编排平台**」：

1. **从零搭建导演专属漫剧流水线**：自由汇聚任意外部 CLI / HTTP API / MCP Server / 鉴权网站工具，支持凭据安全托管与底层工具（如 Auctra 等）配置下发。
2. **风格大一统基础设施（Style OS）**：从资产与样片提取风格 DNA、跨模型映射与 `@风格` 语法引用、Lookdev 校准与不可变版本锁版，保证长期留存与画风稳定。
3. **全局媒体资产中枢（Media DAM）**：多维表格 + 图网 + 谱系关系（衍生/参考/分镜绑定）+ AI 分类决策复核 + Weft 姊妹项目桥接。
4. **原生 Agent ACP / Skills / MCP 编排**：原生支持外部 AI Agent 与内置剧组 Bot 协同、多 Session 并行任务舱、生成式交互内容（Markdown / Mermaid / 调谐表单 / 可编辑分镜表 / Review 报告）、零 PUA 用户自定快捷动作与进度感知的 Review 工作流。
5. **表象极简，展开精细**：默认聚焦导演核心创作决策，按需渐进展开参数、成本、漂移与波及范围（Blast Radius）控制。

---

## 二、规范文档清单（12 份）

### 核心架构与集成

| 文档 | 职责 |
| :--- | :--- |
| [ARCHITECTURE.md](ARCHITECTURE.md) | 系统分层架构、数据流边界、本地优先存储模型与安全不变量 |
| [AGENT-INTEGRATION.md](AGENT-INTEGRATION.md) | 外部 Agent（Claude Code / Codex / AGY / Pi 等）接入 MuWeave 的协议与实践指南 |

### 创作平台核心功能规范

| 文档 | 核心能力范围 |
| :--- | :--- |
| [SPEC-AUTHORING-BACKEND.md](SPEC-AUTHORING-BACKEND.md) | 剧集/分集项目管理、小说导入、故事树剧本、分镜台与镜头 CRUD、角色/场景圣经、4 轨粗剪时间线与成片导出、异步任务队列与实时事件流 |
| [SPEC-ASSETS-DAM.md](SPEC-ASSETS-DAM.md) | 全局媒体资产库（图网/多维表/分栏/画廊/谱系图谱）、标签与自定义字段、AI 分类与复核箱、资产衍生关系与跨页面复用 |
| [SPEC-STYLE-OS.md](SPEC-STYLE-OS.md) | 统一风格操作系统：多风格包版本管理、`@风格` 语法解析、跨生图/生视频模型映射表、风格-资产绑定矩阵、`.mwstyle.zip` 导入导出 |
| [SPEC-STYLE-DNA-AND-OLAP.md](SPEC-STYLE-DNA-AND-OLAP.md) | Style DNA 提取与 Lookdev 校准、风格漂移检测、留存诊断指标与品味记忆（Taste Memory）沉淀 |
| [SPEC-TOOL-HUB.md](SPEC-TOOL-HUB.md) | 通用工具汇聚中心（CLI / HTTP / MCP / Web-Driver）、凭据逻辑指针（`cred://`）与安全托管、波及范围（Blast Radius）重算 |
| [SPEC-WEFT-BRIDGE.md](SPEC-WEFT-BRIDGE.md) | 与姊妹项目 Weft 的双向灵感库、资产与工作流桥接规范 |

### 原生 Agent / CLI / MCP / Skills 规范

| 文档 | 核心能力范围 |
| :--- | :--- |
| [SPEC-CLI.md](SPEC-CLI.md) | 原生 CLI 命令面、结构化 JSON 输出契约与标准退出码体系 |
| [SPEC-MCP-AND-SKILLS.md](SPEC-MCP-AND-SKILLS.md) | 原生 MCP Server（Compact / Full 工具面）、项目与全局 Skills 治理、Skills-in-MCP 只读资源访问规范 |
| [SPEC-GENERATIVE-AGENT-STUDIO.md](SPEC-GENERATIVE-AGENT-STUDIO.md) | 生成式 Agent 工作台核心功能需求：生成式内容协议（Markdown / Mermaid / 调谐表单 / 可编辑分镜表 / Review 报告）、Bots × 多 Session 并行任务舱、零 PUA 用户自定快捷动作、进度感知 Review 工作流、全站上下文拾取与多目标广播悬浮指令栏 |

---

## 三、核心安全与设计不变量（重建必须遵守）

1. **零明文密钥泄漏**：所有外部凭据使用 `cred://<provider>/<account>` 逻辑指针与受限权限加密存储，HTTP / SSE / MCP / CLI 出口统一脱敏。
2. **零宿主路径泄漏**：API、SSE、MCP、结构化 CLI 与 UI 均不暴露本机绝对路径（如 `/Users/...`、`/home/...`、`/tmp/...`），统一使用逻辑路径。
3. **全局 Skills 只读保护**：仅允许修改项目级 Skills，禁止篡改或删除全局只读 Skills。
4. **导演主权与人机协作底线**：高风险写操作与多实体写回必须提供 Dry-Run 预览与可撤销能力；Review 隔离会话默认只读（`deny_mutating`），终审裁决默认归属人类导演；禁止任何 PUA / 强推销 / 假进度 / 抢焦点模式。
