# MuWeave 核心规范、RFC 与工程计划总索引 (`SPEC-INDEX.md`)

> **产品定位**：`Open production system for generative stories.` — **MuWeave（幕织）** 是面向故事、图像、视频、音频、3D 和 Agent 的 **纯粹原生 C/S 开放式创作生产系统（Open Creative Production OS）**。  
> **仓库状态**：当前仓库为开源 **Spec & RFC Repository（MIT）**，架构、C/S 接口、做剧组件树与分阶段实施计划已完整定型，欢迎社区评审与按 Milestone 施工。

---

## 一、四大基石 RFC + 接口组件与执行计划（必读主干）

任何调研、评审或代码施工，MUST 优先阅读以下六份主干文档：

| 文档 | 核心解决的问题 |
| :--- | :--- |
| **[RFC-AIGC-CREATIVE-PRODUCTION-OS.md](RFC-AIGC-CREATIVE-PRODUCTION-OS.md)** | **总纲**：Open Creative Production OS 重新定义、六大统一基础系统、四层能力边界、2025–2026 现代原生 C/S 技术栈、MIT × GPLv3 隔离、开放交换标准与 Phase 0–5 路线图 |
| **[RFC-PROJECT-GRAPH.md](RFC-PROJECT-GRAPH.md)** | **数据与治理核心**：Project Graph 引用图谱、`Shot` 意图与不可变 `Take` 分离、Asset/DAM 与 C2PA-Ready 溯源、Blast Radius 波及遍历、`Plan → Diff → Impact → Apply → Commit` 不可变版本治理、帧级 Review 与开放交付包 |
| **[RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md)** | **执行与扩展协议**：Model Gateway（`GenerationIntent`）、Job/Worker Fabric（River Queue + Embedded NATS）、ComfyUI/Blender/Krita/Kdenlive/FFmpeg/云端模型进程外 Worker 协议、热加载插件清单 (`muweave.plugin.json`)、Extism/`wazero` Wasm 宿主、`cred://` 零明文托管与 CLI/MCP 自动桥接 |
| **[RFC-NATIVE-CS-CLIENT.md](RFC-NATIVE-CS-CLIENT.md)** | **纯粹原生 C/S 客户端选型与设计**：零 Web / 零 Electron 架构决策、本地 UDS + 远端 GPU 工作室双模拓扑、**Flutter Desktop (Impeller + `media_kit`/libmpv)** vs **Rust GPUI (`gpui-component`)** vs macOS/Go GUI 深度评审、`LocalMediaLease` 数据面分离、SDUI 原生插件协议与 6 大 C/S 风险防线 |
| **[SPEC-DRAMA-WORKBENCH-AND-COMPONENTS.md](SPEC-DRAMA-WORKBENCH-AND-COMPONENTS.md)** | **接口、组件树与做剧核心工具规格**：完整 `proto/muweave/v1` 12 个 gRPC 服务接口、原生停靠工作区组件树、7 大做剧核心工具（双源拆镜+对白时长精算、GPU 无限画布+九宫格/局部重绘/首尾帧、多模型 Take 叠卡+卷帘对比+180°连贯检查、Animatic 生产时间线、帧级审阅与交付预检） |
| **[PLAN-EXECUTION-ROADMAP.md](PLAN-EXECUTION-ROADMAP.md)** | **分阶段工程实施计划**：Monorepo 目录结构（`proto/`、`server/`、`clients/desktop-flutter/`、`clients/desktop-gpui/`、`workers/`、`plugins/`）、Milestone 0–3 交付清单与 5 项硬验收门禁 |

---

## 二、架构总览与外部调研入口

| 文档 | 职责 |
| :--- | :--- |
| [ARCHITECTURE.md](ARCHITECTURE.md) | 纯粹原生 C/S 系统进程边界、CAS、鉴权隔离与脱敏架构总览 |
| [RFC-RESEARCH-BRIEF.md](RFC-RESEARCH-BRIEF.md) | 给外部 Chat Agent 与社区贡献者的评审与深化调研简报 |
| [AGENT-INTEGRATION.md](AGENT-INTEGRATION.md) | 外部 AI Agent（Claude Code / Codex / AGY / Pi / Cursor）接入协议与实践 |

---

## 三、领域细则规范（挂载在四大基石 RFC 之下的专业子域）

### 叙事、风格、资产与外部桥接

| 文档 | 核心能力范围 |
| :--- | :--- |
| [SPEC-AUTHORING-BACKEND.md](SPEC-AUTHORING-BACKEND.md) | 叙事语义内核（Clean Prose 零污染剧本、中文无空格实体识别、连续性诊断、伏笔账本、双轨剧情网格与 Auctra 桥接） |
| [SPEC-ASSETS-DAM.md](SPEC-ASSETS-DAM.md) | 全局媒体资产库细则（SOOTY 查询语言、主色调与 pHash 去重、多维属性、AI 分类决策复核箱与衍生谱系） |
| [SPEC-STYLE-OS.md](SPEC-STYLE-OS.md) | 统一风格操作系统（`@风格` 语法与 4 级级联、5 套跨模型方言映射编译、多图反推 Style DNA、`.mwstyle.zip`） |
| [SPEC-STYLE-DNA-AND-OLAP.md](SPEC-STYLE-DNA-AND-OLAP.md) | Lookdev 校准锁版、风格漂移守卫、多季留存优化分析与本地 OLAP 指标口径 |
| [SPEC-TOOL-HUB.md](SPEC-TOOL-HUB.md) | 通用外部工具汇聚、8 槽位路由矩阵、签名插件校验与 `cred://` 凭据安全托管细则 |
| [SPEC-WEFT-BRIDGE.md](SPEC-WEFT-BRIDGE.md) | 与姊妹项目 Weft 的安全回环发现与灵感/资产双向桥接规范 |

### 原生 Agent / CLI / MCP / Skills 与生成式协同

| 文档 | 核心能力范围 |
| :--- | :--- |
| [SPEC-CLI.md](SPEC-CLI.md) | 原生 CLI 命令面、`muweave.cli/v1` JSON 信封与标准机器退出码 |
| [SPEC-MCP-AND-SKILLS.md](SPEC-MCP-AND-SKILLS.md) | 双档 Token 预算 MCP Server（Compact / Full）、Skills-in-MCP 三层渐进暴露与外部 MCP 联邦 |
| [SPEC-GENERATIVE-AGENT-STUDIO.md](SPEC-GENERATIVE-AGENT-STUDIO.md) | 生成式 Agent 协同细则（结构化交互回复协议、Bots × 多 Session 并行、零 PUA 自定义快捷动作、进度感知 Review 与多目标广播指令栏） |

---

## 四、不可妥协红线（全仓库适用）

1. **纯粹原生 C/S（零 WebView 妥协）**：客户端零 HTML/JS/Electron，控制面走 Protobuf/gRPC，大媒体走 `LocalMediaLease` / HTTP/2 Range 数据面。
2. **零明文密钥泄漏**：一律使用 `cred://<provider>/<account>` 逻辑指针，全出口强制脱敏。
3. **零宿主机路径泄漏**：对外 RPC / 事件流 / CLI / MCP / 交付包 / UI 一律使用逻辑 URI（`cas://`、`project://`、`asset://`）。
4. **MIT 与 GPL 严格隔离**：核心内核与原生客户端保持 MIT；Blender / Krita / Kdenlive / ComfyUI 等 GPLv3 工具一律进程外 Worker 协议集成。
5. **导演主权与可逆性**：一切写操作可追溯、可回滚；Agent 多实体写回必经 Dry-Run Diff 确认；Review 隔离会话默认只读且人类终审；严禁 PUA 按钮、假进度与抢焦点。
6. **全局 Skills 只读与路径越界防护**：禁止篡改全局只读 Skills，禁止路径穿越与符号链接逃逸。
