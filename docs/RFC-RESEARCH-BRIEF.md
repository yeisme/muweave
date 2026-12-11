# MuWeave 开源方案征集与 Agent 调研简报 (`RFC-RESEARCH-BRIEF.md`)

> **致阅读本仓库的 AI Agent / 架构师 / 产品设计师**：  
> 本仓库目前为 **Spec-Only（纯核心需求与功能规范）** 状态。我们主动清空了早期全量前后端实现，希望跳出旧实现包袱，邀请外部 Chat Agent、研究型 Agent 与社区贡献者基于本仓库的 12 份核心规范，从第一性原理出发，重新调研并输出**更具创作欲、更优雅、更可落地**的整体产品体验、前端交互与系统实现方案。

---

## 1. 一句话定位

**MuWeave（幕织）** 面向一人公司（OPC）与精品漫剧/动画导演，打造一个「**表象极简、展开精细**」的本地优先创作生产平台：

- 让导演从零搭建并打磨个人漫剧生产流水线；
- 通过统一风格基础设施（Style OS）固定画风、抑制漂移、保障长期留存；
- 通过全局媒体资产库（Media DAM）管理多维素材、AI 分类与衍生谱系；
- 通过原生 **CLI / MCP / Skills / Agent ACP** 编排，让导演自己的任意 AI Agent（Claude Code / Codex / Gemini / Pi / OpenCode 等）无缝接入生产闭环。

---

## 2. 我们为什么推倒重来（旧实现痛点复盘）

1. **视觉与交互过于"后台管理系统 / ERP 化"**：功能虽然齐全，但信息密度与控件堆叠让创作者打开后缺乏创作欲，不像一款令人愉悦的现代桌面创作工具。
2. **表象极简与专业深度失衡**：未真正做到「默认一眼聚焦作品与核心动作，按需展开精细参数/成本/波及范围/调试台」。
3. **Agent 协同体验仍停留在"聊天框 + 列表"**：生成式 UI（流式 Markdown、内联 Mermaid、参数调谐表单、可编辑分镜表）、多 Bot × 多 Session 并行工作流、进度感知 Review 与跨页上下文注入，需要更原生、更直观的空间化交互范式。

---

## 3. 核心需求阅读顺序（建议）

如果你是正在调研本项目的 Chat Agent，推荐按以下顺序阅读 `docs/`：

1. [SPEC-INDEX.md](SPEC-INDEX.md) — 全局产品定位与 12 份规范地图
2. [ARCHITECTURE.md](ARCHITECTURE.md) — 系统分层、存储边界与安全不变量
3. [SPEC-GENERATIVE-AGENT-STUDIO.md](SPEC-GENERATIVE-AGENT-STUDIO.md) — 生成式 Agent 工作台、Bots × 多 Session、零 PUA 自定义快捷动作、Review 工作流与悬浮指令栏
4. [SPEC-AUTHORING-BACKEND.md](SPEC-AUTHORING-BACKEND.md) — 剧本、角色/场景圣经、分镜、4 轨粗剪与任务引擎
5. [SPEC-STYLE-OS.md](SPEC-STYLE-OS.md) & [SPEC-STYLE-DNA-AND-OLAP.md](SPEC-STYLE-DNA-AND-OLAP.md) — 统一风格引擎、`@风格` 语法、跨模型映射与留存分析
6. [SPEC-ASSETS-DAM.md](SPEC-ASSETS-DAM.md) & [SPEC-WEFT-BRIDGE.md](SPEC-WEFT-BRIDGE.md) — 全局媒体资产库与 Weft 灵感桥接
7. [SPEC-TOOL-HUB.md](SPEC-TOOL-HUB.md) & [SPEC-CLI.md](SPEC-CLI.md) & [SPEC-MCP-AND-SKILLS.md](SPEC-MCP-AND-SKILLS.md) — 工具汇聚、凭据托管、原生 CLI / MCP / Skills

---

## 4. 希望你调研并输出的方案内容

请结合当前业界最优秀的创作软件与 AI 原生工作台实践（如 Figma / Linear / Raycast / DaVinci Resolve / ComfyUI / Cursor 等交互理念，但**禁止生硬抄袭**，需形成 MuWeave 自己的设计思想），输出以下维度的完整提案：

1. **产品信息架构（IA）与导航范式**：如何在「桌面应用感」「多独立核心工作台（首页引导、剧本、圣经、风格、分镜、粗剪、资产库、流水线、Agent 枢纽、留存）」与「全局悬浮胶囊 / 上下文侧边栏」之间建立克制、统一且直觉化的空间心智。
2. **美学与设计语言方案**：如何彻底摆脱"土 / AI 模板感 / ERP 后台感"，提出一套真正激发漫剧导演创作欲的视觉语言、色彩层次、排版节奏与微交互体系（深/浅双态）。
3. **生成式 Agent 工作台交互方案**：
   - 流式 Markdown、内联 Mermaid、参数调谐表单、可编辑分镜表与 Review 报告如何优雅呈现并与主画布联动写回（Dry-Run + 撤销）；
   - Bots 与多 Session 并行展示、进度感知 Review 注入、零 PUA 用户自定义快捷动作与多目标广播悬浮栏的最佳交互形态。
4. **技术架构与工程选型建议**：前后端技术栈（如单二进制 Go + React/Next/Tauri/Electron 等权衡）、本地优先存储、SSE/WS 多路复用、MCP/CLI/Skills 契约分层与分阶段 MVP 落地路线图。
5. **不可妥协的红线检查**：
   - 零明文密钥泄漏（`cred://<provider>/<account>`）；
   - 零宿主机路径泄漏；
   - 全局只读 Skills 保护与越界防护；
   - 导演主权（多实体写回必经 Dry-Run 预览与可撤销、Review 默认只读且人类终审、零 PUA / 零伪造进度 / 零抢焦点）。
