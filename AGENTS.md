# MuWeave 协作与重建守则 (`AGENTS.md`)

> **当前状态**：本仓库目前为开源 **Spec-Only（纯核心需求与功能规范）** 状态，供外部 Chat Agent 与社区调研、提出全新设计与技术实现方案。任何调研、架构提案或后续施工前，MUST 先阅读 [docs/RFC-RESEARCH-BRIEF.md](docs/RFC-RESEARCH-BRIEF.md) 与 [docs/SPEC-INDEX.md](docs/SPEC-INDEX.md)。

## 核心规范入口

- **开源方案征集简报（Agent 首读）**：`docs/RFC-RESEARCH-BRIEF.md`
- **规范总索引**：`docs/SPEC-INDEX.md`
- **系统架构与边界**：`docs/ARCHITECTURE.md`
- **剧作与生产主干**：`docs/SPEC-AUTHORING-BACKEND.md`
- **全局媒体资产库（Media DAM）**：`docs/SPEC-ASSETS-DAM.md`
- **统一风格引擎（Style OS）与留存分析**：`docs/SPEC-STYLE-OS.md`、`docs/SPEC-STYLE-DNA-AND-OLAP.md`
- **通用工具中枢与 Weft 桥接**：`docs/SPEC-TOOL-HUB.md`、`docs/SPEC-WEFT-BRIDGE.md`
- **原生 CLI / MCP / Skills**：`docs/SPEC-CLI.md`、`docs/SPEC-MCP-AND-SKILLS.md`、`docs/AGENT-INTEGRATION.md`
- **生成式 Agent 工作台需求**：`docs/SPEC-GENERATIVE-AGENT-STUDIO.md`

## 重建期不可妥协不变量

1. **零明文密钥泄漏**：外部凭据统一使用 `cred://<provider>/<account>` 逻辑指针，所有 HTTP / SSE / MCP / CLI 输出必须脱敏。
2. **零宿主路径泄漏**：对外 API、SSE、MCP、CLI 结构化输出与 UI 不得暴露 `/Users/...`、`/home/...`、`/tmp/...` 等宿主机路径，统一使用逻辑路径与可执行文件 basename。
3. **全局 Skills 只读保护**：禁止修改或删除全局只读 Skills，仅允许在项目作用域内写入或克隆。
4. **Skills 资源读取越界防护**：禁止 `..`、绝对路径、符号链接逃逸，限制单次读取大小，读取脚本时禁止执行。
5. **导演主权与零 PUA**：
   - 多实体写回必须提供 Dry-Run 预览与可撤销机制；
   - Review 隔离会话默认只读（`deny_mutating`），终审裁决默认仅由人类导演确认；
   - 禁止 PUA 提示、伪造进度、抢夺焦点与硬编码推销按钮，快捷动作由用户自定义管理。
6. **前端重新设计自由度**：旧版实现与旧视觉文档已全部清空，新前端与交互体系欢迎从第一性原理重新设计，不受历史实现约束。
