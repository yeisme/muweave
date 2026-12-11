# MuWeave 系统架构规范 (`ARCHITECTURE.md`)

> **权威总纲**：[RFC-AIGC-CREATIVE-PRODUCTION-OS.md](RFC-AIGC-CREATIVE-PRODUCTION-OS.md) · [RFC-PROJECT-GRAPH.md](RFC-PROJECT-GRAPH.md) · [RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md) · [RFC-NATIVE-CS-CLIENT.md](RFC-NATIVE-CS-CLIENT.md) · [SPEC-DRAMA-WORKBENCH-AND-COMPONENTS.md](SPEC-DRAMA-WORKBENCH-AND-COMPONENTS.md)

---

## 1. 纯粹原生 C/S 进程与模块边界（零 Web / 零浏览器内核）

MuWeave 采用 **「MIT 独立守护进程 (`muweaved`) + 纯粹原生桌面客户端 (`clients/desktop-*`) + 进程外执行网 (`workers/*`) + 开放热加载插件 (`plugins/*`)」** 四段式 C/S 架构：

| 层次 | 推荐 2025–2026 现代原生技术栈 | 核心职责 |
| :--- | :--- | :--- |
| **Server Daemon (`muweaved`)** | **Go 1.24+ (`CGO_ENABLED=0`)** 单静态二进制 + **Protobuf v1 / gRPC / ConnectRPC** | 统一承载 Project Graph、Asset/DAM、Provenance、Revision/Review、Model Gateway、Delivery Engine、Auth/Tenancy、CLI 与 MCP Server；本地走 UDS/Named Pipe，远端走 HTTP/2 + mTLS |
| **Transactional State & Jobs** | **SQLite (`modernc.org/sqlite`, WAL)** + **River Queue** + **Embedded NATS** | 零外部依赖的本地事务持久化、崩溃可恢复作业队列、微秒级进程内事件扇出与单 gRPC Stream 15Hz 节流游标续传 |
| **Media Data Plane & CAS** | **BLAKE3 LocalCAS** + 可选 S3/R2 SigV4 + **`LocalMediaLease` / HTTP/2 Range Proxy** | 严禁经 gRPC 传大视频；本地模式零拷贝只读租约直供播放器硬解，远端模式走 HTTP/2 Range 代理与本地 LRU Proxy Cache |
| **In-Process Wasm & C2PA** | **Extism + `wazero`**（纯 Go 零 CGO）+ **`c2pa-rs` (Wasm)** | 安全沙盒执行第三方轻量转换插件，并在纯 Go 静态二进制中原生签发/验证 C2PA Content Credentials |
| **Local OLAP Analytics** | **DuckDB**（独立进程外分析 Worker） | 面向百万行留存、风格漂移与成本指标的本地嵌入式分析，零集群运维且不破坏主二进制零 CGO 约束 |
| **Pure Native Desktop Client** | **主推：Flutter Desktop (Impeller GPU + `media_kit`/libmpv + gRPC + `flutter_rust_bridge`)**<br>**极客备选：Rust GPUI (`gpui` + `gpui-component` + `tonic` gRPC)** | 零 WebView / 零 Electron / 零 HTML·JS；原生多窗格停靠（Docking）、120fps GPU 画布/分镜/时间线与 `libmpv` 硬件零拷贝解码 |
| **Native Plugin UI Extension** | **SDUI (`UiNode` 原生声明树) + `CanvasDrawOp` 向量叠加流** | 第三方插件运行于服务端 Wasm / Worker，以声明式协议驱动客户端原生渲染，零样式割裂、零客户端 `dlopen` 闪退风险 |
| **Out-of-Process Workers** | gRPC / HTTP / CLI / MCP 进程外协议 | 隔离调度 **ComfyUI / Blender / Krita / Kdenlive (MLT) / FFmpeg / Whisper / TTS / Diffusers / 云端模型**，保持 MIT 核心与 GPLv3 开源工具严格解耦 |

---

## 2. 事务一致性与版本不可变性

1. **强引用图谱 + 乐观锁**：Project Graph 的所有实体与引用边存储在 SQLite WAL（或可选 PostgreSQL）中；并发修改强制校验 `expected_version`，冲突返回 `409 / FAILED_PRECONDITION (version_conflict)` 及最新服务端快照，杜绝静默覆盖。
2. **不可变 Take 与 Revision**：镜头生成结果一律落为不可变 `Take`（`tak_*`），项目多实体修改一律产出 `Revision`（`rev_*`），客户端撤销栈与服务端 Revision 严格对齐，支持一键 Diff、回滚与精准 Blast Radius 重算。
3. **原子 Outbox / 事件一致**：关键状态提交与 Embedded NATS 事件写入在同一事务内完成，桌面客户端、CLI 与外部 Agent 共享同一 `last_event_seq` 游标。

---

## 3. 内容寻址存储（CAS）与便携项目迁移

- 本地 CAS 以 `cas://blake3/<prefix>/<digest>` 存储对象与元数据旁路文件，彻底消除宿主机路径依赖。
- 跨机/工作室场景支持 S3 / Cloudflare R2 兼容对象存储（`force_path_style` + 标准 SigV4 签名，密钥仅在内存中使用）。
- `muweave project export --portable` 打包 Project Graph 快照 + 引用的 CAS 对象 + 开放清单（`.otio` / `provenance_manifest.json` / `THIRD_PARTY_NOTICES.md`），严禁夹带宿主机路径与密钥文件。

---

## 4. 多工作区隔离、凭据安全与脱敏出口

- **零配置本地 UDS 默认 + 远端多席位认证**：本机单人模式经 `0600` Unix Domain Socket / Named Pipe 零配置直连；远端 GPU 工作室模式强制开启 mTLS / HMAC-SHA256 Bearer Token 与工作区隔离（跨工作区返回 `PERMISSION_DENIED / forbidden_workspace`）。
- **零明文密钥（`cred://`）**：外部模型与工具凭据统一托管于本机加密密钥库，执行期仅在内存中短暂解密注入出站请求并立即清零。
- **全出口自动脱敏**：gRPC / HTTP 响应、错误信封、实时事件流、CLI 结构化输出、MCP 返回与项目备份包统一经过密钥与宿主机路径脱敏过滤器。

---

## 5. 关联规范与计划索引

- 四大基石 RFC：[RFC-AIGC-CREATIVE-PRODUCTION-OS.md](RFC-AIGC-CREATIVE-PRODUCTION-OS.md) · [RFC-PROJECT-GRAPH.md](RFC-PROJECT-GRAPH.md) · [RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md) · [RFC-NATIVE-CS-CLIENT.md](RFC-NATIVE-CS-CLIENT.md)
- 组件接口与做剧工作台：[SPEC-DRAMA-WORKBENCH-AND-COMPONENTS.md](SPEC-DRAMA-WORKBENCH-AND-COMPONENTS.md)
- 分阶段实施计划：[PLAN-EXECUTION-ROADMAP.md](PLAN-EXECUTION-ROADMAP.md)
- 全量规范索引：[SPEC-INDEX.md](SPEC-INDEX.md)
