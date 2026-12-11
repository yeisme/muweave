# MuWeave 协作与架构守则 (`AGENTS.md`)

> **当前状态**：本仓库为开源 **Spec & RFC Repository（MIT）**，定位为 **纯粹原生 C/S 开放式创作生产系统（Open Creative Production OS，零 Web / 零 Electron）**。任何调研、评审或后续施工前，MUST 先阅读四大基石 RFC、接口组件规范与工程计划（[docs/SPEC-INDEX.md](docs/SPEC-INDEX.md)）。

## 核心规范入口（必读顺序）

1. **总纲与 2026 技术栈**：`docs/RFC-AIGC-CREATIVE-PRODUCTION-OS.md`
2. **项目图、资产溯源、版本与开放交付**：`docs/RFC-PROJECT-GRAPH.md`
3. **模型网关、Worker 协议与开放插件架构**：`docs/RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md`
4. **纯粹原生 C/S 架构与客户端选型（Flutter Impeller / Rust GPUI）**：`docs/RFC-NATIVE-CS-CLIENT.md`
5. **Protobuf C/S 接口、原生组件树与 7 大做剧工具**：`docs/SPEC-DRAMA-WORKBENCH-AND-COMPONENTS.md`
6. **分阶段工程实施计划与 Monorepo 结构**：`docs/PLAN-EXECUTION-ROADMAP.md`
7. **外部调研简报与全量索引**：`docs/RFC-RESEARCH-BRIEF.md`、`docs/SPEC-INDEX.md`、`docs/ARCHITECTURE.md`
8. **领域细则**：`SPEC-AUTHORING-BACKEND.md`、`SPEC-ASSETS-DAM.md`、`SPEC-STYLE-OS.md`、`SPEC-STYLE-DNA-AND-OLAP.md`、`SPEC-TOOL-HUB.md`、`SPEC-WEFT-BRIDGE.md`、`SPEC-CLI.md`、`SPEC-MCP-AND-SKILLS.md`、`SPEC-GENERATIVE-AGENT-STUDIO.md`、`AGENT-INTEGRATION.md`

## 架构与施工期不可妥协不变量

1. **纯粹原生 C/S（零 Web / 零 WebView 妥协）**：服务端采用 Go 1.24+ (`CGO_ENABLED=0`) `muweaved` + Protobuf/gRPC（本地 UDS / Named Pipe，远端 HTTP/2 + mTLS）；桌面客户端采用 **Flutter Desktop (Impeller + `media_kit`/libmpv)**（主推）或 **Rust GPUI (`gpui-component` + `tonic`)**（极客备选），严禁退回 Web SPA / Electron / WebView；大媒体一律走 `LocalMediaLease` / HTTP/2 Range 数据面，绝不经 gRPC 传输大视频。
2. **Production Fabric 优先（不造功能大杂烩或纯模型套壳）**：优先钉牢 Project Graph、Asset/Provenance、Job/Worker、Model Gateway、Revision/Review 与 Delivery 六大基础系统；不重造 Blender / Krita / Kdenlive / ComfyUI，一律通过进程外 Worker 协议集成。
3. **MIT 核心与 GPL 严格隔离**：禁止将任何 GPL/AGPL 源码拷贝或静态链接进核心仓库；GPL 工具一律进程外通信并随交付自动生成 `THIRD_PARTY_NOTICES.md`。
4. **开放标准与原生插件安全**：时间线对齐 **OTIO**、3D 对齐 **OpenUSD / glTF**、色彩对齐 **OCIO**、溯源预留 **C2PA**（`c2pa-rs` Wasm）；第三方插件运行于服务端 **Extism/`wazero` Wasm** 或进程外 Worker，通过 **SDUI (`UiNode`) + `CanvasDrawOp`** 驱动原生渲染，严禁在客户端进程内 `dlopen` 不可信动态库。
5. **零明文密钥泄漏**：外部凭据统一使用 `cred://<provider>/<account>` 逻辑指针，所有 gRPC / HTTP / 事件流 / MCP / CLI / 交付包输出强制脱敏。
6. **零宿主路径泄漏**：对外接口、事件流、MCP、CLI 结构化输出、便携项目包与 UI 严禁暴露 `/Users/...`、`/home/...`、`/tmp/...` 等宿主机路径，统一使用逻辑 URI（`cas://`、`project://`、`asset://`）。
7. **全局 Skills 只读与路径越界防护**：禁止修改或删除全局只读 Skills；禁止 `..`、绝对路径、符号链接逃逸，读取脚本禁止执行。
8. **导演主权与零 PUA**：
   - 所有写操作生成不可变 `Take` / `Revision`，禁止静默覆盖；
   - Agent 多实体写回必须执行 `Plan → Diff → Impact → User Apply → Commit → New Revision`；
   - Review 隔离会话默认只读（`deny_mutating`），终审裁决默认仅由人类导演确认；
   - 禁止 PUA 提示、伪造进度、抢夺焦点与硬编码推销按钮，快捷动作由用户自定义管理。
