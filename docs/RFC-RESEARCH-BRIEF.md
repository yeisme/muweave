# MuWeave 开源方案评审与 Agent 调研简报 (`RFC-RESEARCH-BRIEF.md`)

> **致阅读本仓库的 AI Agent / 架构师 / 原生桌面工程师**：  
> 本仓库目前为开源 **Spec & RFC（MIT）** 状态。我们已明确 **Open Creative Production OS** 顶层定位，并进一步冻结为 **纯粹原生 C/S 架构（零 Web / 零 Electron，Go `muweaved` 守护进程 + Protobuf/gRPC + Flutter Impeller / Rust GPUI 纯粹原生桌面客户端）**。  
> 欢迎外部 Chat Agent、架构师与开源社区对现行四份 RFC、C/S 接口设计与工程实施计划进行深度 Review、挑刺验证并提出优化建议。

---

## 1. 已冻结的核心产品与架构共识

1. **Open Creative Production OS（Production Fabric）**：统一 Project Graph、Asset/DAM & C2PA Provenance、Job/Worker Fabric、Model Gateway (`GenerationIntent`)、Revision/Review 与 Open Delivery（OTIO / OpenUSD / OCIO / C2PA），绝不重造 Blender / Krita / Kdenlive / ComfyUI，一律进程外 Worker 隔离集成（MIT × GPLv3 零污染）。
2. **纯粹原生 C/S 架构（彻底放弃 Web 前端）**：
   - **Server (`muweaved`)**：Go 1.24+ (`CGO_ENABLED=0`) 单二进制，承载 SQLite WAL + River Queue + Embedded NATS + BLAKE3 CAS + Extism/`wazero` Wasm 宿主；
   - **Transport**：单机自动托管走 **UDS / Named Pipe** + 零拷贝 `LocalMediaLease`；跨机连 4090/5090 工作室走 **HTTP/2 gRPC + mTLS + HTTP/2 Range Proxy**；
   - **Pure Native Client**：主推 **Flutter Desktop (Impeller GPU + `media_kit`/libmpv + gRPC + `flutter_rust_bridge`)**，同协议兼容 **Rust GPUI (`gpui-component` + `tonic`)** 与 macOS 原生客户端；
   - **Native Plugin UI**：零 JS/HTML/dlopen，采用服务端 Extism Wasm / Worker 产出 **Protobuf SDUI (`UiNode`)** 与 **120fps 画布向量指令流 (`CanvasDrawOp`)**。

---

## 2. 推荐阅读顺序（给外部 Agent）

1. **[RFC-AIGC-CREATIVE-PRODUCTION-OS.md](RFC-AIGC-CREATIVE-PRODUCTION-OS.md)** — Production OS 总纲、市场空白、2026 原生 C/S 技术栈与 Phase 0–5 路线
2. **[RFC-PROJECT-GRAPH.md](RFC-PROJECT-GRAPH.md)** — Project Graph、Shot/Take、Asset Provenance、Revision/Review 与开放交付
3. **[RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md)** — Model Gateway、进程外 Worker 协议、热加载插件与 CLI/MCP 桥接
4. **[RFC-NATIVE-CS-CLIENT.md](RFC-NATIVE-CS-CLIENT.md)** — 纯粹原生 C/S 架构、Flutter vs Rust GPUI vs macOS/Go 对比、媒体数据面分离与 6 大风险防线
5. **[SPEC-DRAMA-WORKBENCH-AND-COMPONENTS.md](SPEC-DRAMA-WORKBENCH-AND-COMPONENTS.md)** — 完整 `proto/muweave/v1` 服务接口、原生停靠组件树与 7 大做剧核心工具规格
6. **[PLAN-EXECUTION-ROADMAP.md](PLAN-EXECUTION-ROADMAP.md)** — Monorepo 目录结构与 Milestone 0–3 工程落地计划

---

## 3. 希望外部 Agent 重点 Review 与深化的课题

1. **C/S 协议与媒体数据面边界压测**：评审 `proto/muweave/v1` 12 个服务的粒度与 `LocalMediaLease` / HTTP/2 Range Proxy 在跨机 4K 代理预览与千镜分镜滚动下的吞吐瓶颈。
2. **Flutter Desktop (Impeller + `media_kit`) vs Rust GPUI 的关键原型验证**：针对「120fps 无限参考板 + 局部涂抹 Mask + `libmpv` 双视频同步卷帘对比 + 中文剧本 CJK IME」给出最小原型验证方案与踩坑清单。
3. **SDUI (`UiNode`) 与 `CanvasDrawOp` 原生插件协议完整性**：检视声明式原生控件原语是否足够覆盖九宫格拆格、局部重绘、首尾帧连线、3D 机位圆盘与第三方 ComfyUI 自定义节点 UI。
4. **ComfyUI / FFmpeg / Cloud Provider 首批 Worker 适配细节**：如何把复杂 ComfyUI JSON 封装成极简 `GenerationIntent`，同时保持 Seed/Workflow 100% 可复现。
5. **红线合规复核**：严守零明文密钥（`cred://`）、零宿主机路径泄漏、MIT 与 GPLv3 隔离、全局 Skills 只读、导演主权与零 PUA。
