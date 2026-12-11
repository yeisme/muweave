# MuWeave 核心规范与 RFC 总索引 (`SPEC-INDEX.md`)

> **产品定位**：`Open production system for generative stories.` — **MuWeave（幕织）** 是面向故事、图像、视频、音频、3D 和 Agent 的 **开放式创作生产系统（Open Creative Production OS）**。  
> **仓库状态**：当前仓库为开源 **Spec & RFC Repository（MIT）**，供外部 Chat Agent、架构师与开源社区共同完善方案并指导分阶段工程落地。

---

## 一、三大基石 RFC（必读主干）

任何调研、架构提案或代码施工，MUST 优先阅读以下三份基石 RFC：

| RFC 文档 | 核心解决的问题 |
| :--- | :--- |
| **[RFC-AIGC-CREATIVE-PRODUCTION-OS.md](RFC-AIGC-CREATIVE-PRODUCTION-OS.md)** | **总纲**：产品重新定义（Production Fabric vs 大杂烩/模型聚合器）、六大统一基础系统、四层能力边界、2025–2026 现代高性能开源技术栈选型、MIT × GPLv3 许可隔离、开放交换标准（OTIO/OpenUSD/OCIO/C2PA）与 Phase 0–5 路线图 |
| **[RFC-PROJECT-GRAPH.md](RFC-PROJECT-GRAPH.md)** | **数据与治理核心**：Project Graph 实体与引用关系图谱、`Shot`（模型中立意图）与 `Take`（不可变产物）分离、Asset/DAM 与 C2PA-Ready 溯源模型、Blast Radius 波及遍历、`Plan → Diff → Impact → Apply → Commit` 不可变版本治理、帧级 Review 与开放交付包 |
| **[RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md)** | **执行与扩展协议**：Model Gateway（`GenerationIntent`）、Job/Worker Fabric（River Queue + Embedded NATS）、ComfyUI/Blender/Krita/Kdenlive/FFmpeg/云端模型进程外 Worker 协议、开放热加载插件清单 (`muweave.plugin.json`)、Extism/`wazero` 与 QuickJS WASM 双沙盒、`cred://` 凭据安全与 CLI/MCP 自动桥接 |

---

## 二、架构总览与外部调研入口

| 文档 | 职责 |
| :--- | :--- |
| [RFC-RESEARCH-BRIEF.md](RFC-RESEARCH-BRIEF.md) | 给外部 Chat Agent 与社区贡献者的开源调研与方案征集简报 |
| [ARCHITECTURE.md](ARCHITECTURE.md) | 2026 Production OS 系统进程边界、存储、CAS、鉴权隔离与脱敏架构总览 |
| [AGENT-INTEGRATION.md](AGENT-INTEGRATION.md) | 外部 AI Agent（Claude Code / Codex / AGY / Pi / Cursor）接入协议与实践 |

---

## 三、领域细则规范（挂载在三大基石 RFC 之下的专业子域）

### 叙事、风格、资产与外部桥接

| 文档 | 核心能力范围 |
| :--- | :--- |
| [SPEC-AUTHORING-BACKEND.md](SPEC-AUTHORING-BACKEND.md) | 叙事语义内核（Clean Prose 零污染剧本、中文无空格实体识别、连续性诊断、伏笔账本、双轨剧情网格与 Auctra 桥接） |
| [SPEC-ASSETS-DAM.md](SPEC-ASSETS-DAM.md) | 全局媒体资产库细则（SOOTY 查询语言、主色调与 pHash 去重、多维属性、AI 分类决策复核箱与衍生谱系） |
| [SPEC-STYLE-OS.md](SPEC-STYLE-OS.md) | 统一风格操作系统（`@风格` 语法与 4 级级联、5 套跨模型方言映射编译、多图反推 Style DNA、`.mwstyle.zip`） |
| [SPEC-STYLE-DNA-AND-OLAP.md](SPEC-STYLE-DNA-AND-OLAP.md) | Lookdev 校准锁版、风格漂移守卫、多季留存优化分析与本地 OLAP 指标口径 |
| [SPEC-TOOL-HUB.md](SPEC-TOOL-HUB.md) | 通用外部工具汇聚、8 槽位路由矩阵、签名插件校验与 `cred://` 凭据安全托管细则 |
| [SPEC-WEFT-BRIDGE.md](SPEC-WEFT-BRIDGE.md) | 与姊妹项目 Weft 的安全回环发现与灵感/资产双向桥接规范 |

### 原生 Agent / CLI / MCP / Skills 与生成式工作台

| 文档 | 核心能力范围 |
| :--- | :--- |
| [SPEC-CLI.md](SPEC-CLI.md) | 原生 CLI 命令面、`muweave.cli/v1` JSON 信封与标准机器退出码 |
| [SPEC-MCP-AND-SKILLS.md](SPEC-MCP-AND-SKILLS.md) | 双档 Token 预算 MCP Server（Compact / Full）、Skills-in-MCP 三层渐进暴露与外部 MCP 联邦 |
| [SPEC-GENERATIVE-AGENT-STUDIO.md](SPEC-GENERATIVE-AGENT-STUDIO.md) | 生成式 Agent 工作台交互细则（Markdown / Mermaid / 调谐表单 / 可编辑分镜表 / Review 报告协议、Bots × 多 Session 并行、零 PUA 自定义快捷动作、进度感知 Review 与多目标广播悬浮栏） |

---

## 四、不可妥协红线（全仓库适用）

1. **零明文密钥泄漏**：一律使用 `cred://<provider>/<account>` 逻辑指针，全出口强制脱敏。
2. **零宿主机路径泄漏**：对外 API / RPC / SSE / CLI / MCP / 交付包 / UI 一律使用逻辑 URI（`cas://`、`project://`、`asset://`）。
3. **MIT 与 GPL 严格隔离**：核心内核保持 MIT；Blender / Krita / Kdenlive / ComfyUI 等 GPLv3 工具一律进程外 Worker 协议集成。
4. **导演主权与可逆性**：一切写操作可追溯、可回滚；Agent 多实体写回必经 Dry-Run Diff 确认；Review 隔离会话默认只读且人类终审；严禁 PUA 按钮、假进度与抢焦点。
5. **全局 Skills 只读与路径越界防护**：禁止篡改全局只读 Skills，禁止路径穿越与符号链接逃逸。
