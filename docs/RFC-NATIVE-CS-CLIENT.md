# RFC-004: Pure Native C/S Architecture & Desktop Client Design (`RFC-NATIVE-CS-CLIENT.md`)

> **状态**：Canonical Client/Server & Native Desktop Client RFC  
> **核心决策**：**彻底放弃 Web / Electron / Tauri WebView 前端**，采用 **纯粹原生桌面客户端 + 独立后端守护进程（Pure Native C/S Architecture）**。  
> **上游总纲**：[RFC-AIGC-CREATIVE-PRODUCTION-OS.md](RFC-AIGC-CREATIVE-PRODUCTION-OS.md) · [RFC-PROJECT-GRAPH.md](RFC-PROJECT-GRAPH.md) · [RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md)

---

## 1. 为什么采用纯粹原生 C/S 架构（零 Web / 零浏览器内核）

做剧与多模态创作软件（高帧率画布缩放、多 Take 视频对比、逐帧时间线拖拽、局部涂抹重绘、音频波形对齐）在浏览器/WebView 形态下存在天然结构短板：
1. **显存与内存争抢**：Electron/Chromium 常驻 600MB–1.5GB 内存与独立 GPU 进程，直接与本机 ComfyUI / Flux / Blender / 本地推理模型抢夺统一内存（macOS Apple Silicon）与显存。
2. **原生多媒体编解码受限**：Web 端受限于浏览器容器格式与内存沙盒，无法直连原生硬件解码管线（`AVFoundation` / `VideoToolbox` / `libmpv` / `Metal` / `Vulkan`）流畅播放 ProRes、HEVC、多轨高清代理与精确逐帧拖拽。
3. **交互质感与窗口系统割裂**：专业创作工具需要真正的原生多窗格停靠（Docking）、多显示器独立审片副屏、原生快捷键（不被浏览器拦截 `⌘W/⌘T/⌘R`）、低延迟触控板双指缩放/压感笔输入与系统级文件拖放。
4. **C/S 天然支持「轻量本机剪片 + 远端 GPU 算力机」**：通过严格的 C/S 协议解耦，创作者可在 MacBook 上运行极轻量的纯粹原生客户端，直连本地守护进程或局域网/云端 Linux RTX 4090/5090 上的 `muweaved`，同时让 CLI / MCP / 外部 AI Agent 共享完全一致的生产后端。

---

## 2. C/S 系统拓扑与三种连接模式

```mermaid
flowchart LR
    subgraph Clients["Pure Native Clients & Automation (零 Web 依赖)"]
        C1["MuWeave Desktop Client<br/>(Flutter Impeller / Rust GPUI / macOS Native)"]
        C2["MuWeave CLI (muweave)"]
        C3["External AI Agents (MCP / ACP / Skills)"]
    end

    subgraph Transport["Strict Versioned C/S Transport (Protobuf v1)"]
        T1["Local Mode: gRPC over Unix Domain Socket / Named Pipe"]
        T2["Remote Mode: gRPC over HTTP/2 + mTLS / Bearer"]
        T3["Media Data Plane: Local Zero-Copy Lease / HTTP/2 Range Proxy"]
    end

    subgraph Server["muweaved — Production OS Daemon (Go 1.24+, CGO_ENABLED=0)"]
        S1["Project Graph & Revision Engine (SQLite WAL)"]
        S2["Asset / DAM / BLAKE3 CAS / Proxy Generator"]
        S3["Model Gateway & River Durable Job Queue"]
        S4["Embedded NATS Event Bus (Cursor Replay)"]
        S5["Extism / wazero Wasm Plugin Host + C2PA"]
    end

    subgraph Workers["Out-of-Process Workers (GPLv3 / GPU / Cloud Isolated)"]
        W1["ComfyUI / Diffusers"]
        W2["Blender / Krita / Kdenlive / FFmpeg"]
        W3["Whisper / TTS / Lip-Sync / Cloud APIs"]
    end

    C1 & C2 & C3 --> Transport --> Server
    Server --> Workers
```

### 三种开箱即用连接模式

| 模式 | 传输协议 | 媒体数据面（避免走 gRPC 传大视频） | 典型使用场景 |
| :--- | :--- | :--- | :--- |
| **Mode A · Local Embedded（默认单机）** | 客户端启动时自动拉起并托管本机 `muweaved`，经 **UDS**（`~/.muweave/run/muweaved.sock`, `0600`）或 **Windows Named Pipe** 通信 | **`LocalMediaLease`（零拷贝）**：Server 签发短时只读媒体租约，客户端原生播放器直接以只读句柄映射本地代理/CAS 文件，零网络拷贝 | 个人 OPC 单机做剧（macOS / Windows / Linux） |
| **Mode B · Remote GPU Studio（跨机算力）** | **gRPC over HTTP/2 + mTLS / HMAC Bearer Token** | **HTTP/2 Range 流式代理 + 客户端本地 LRU Proxy Cache**（优先拉取 720p H.264/HEVC 代理帧，母版按需拉取） | MacBook 流畅操作 UI，后台连办公室 4090/5090 Linux 工作站 |
| **Mode C · Headless / Agent（自动化）** | 复用同一 UDS / HTTP/2 gRPC 端口与 Stdio MCP | 通过 `cas://` 与 `asset://` 逻辑 URI 交换元数据 | CLI 批处理、Claude Code / Codex / Pi / CI 流水线 |

---

## 3. 纯粹原生客户端技术选型评审（2025–2026）

针对用户关注的 **Flutter Desktop**、**Rust GPUI**、**macOS 原生（SwiftUI/Metal）** 与 **Go 原生 GUI（Gio/Fyne）**，从**做剧创作软件的真实硬指标**（视频逐帧硬解、无限画布 120fps、中文剧本输入法 CJK IME、跨平台、生态成熟度与 AI 辅助工程交付速度）做客观对比：

| 评审维度 | **Flutter Desktop** (`Impeller` + `media_kit`) | **Rust GPUI** (`gpui` + `gpui-component`) | **macOS 原生** (`SwiftUI` + `AppKit` + `Metal`) | **Go 原生** (`Gio` / `Fyne`) |
| :--- | :--- | :--- | :--- | :--- |
| **渲染架构（零 Web）** | **Impeller 原生 GPU**（macOS Metal / Win Vulkan·ANGLE），60–120fps，无着色器卡顿 | **Metal / Vulkan / DX12 直接着色器**（Zed 游戏引擎式），120fps，内存极低（~60MB） | **Metal / CoreAnimation**，macOS 生态最高原生质感 | Gio 为 GPU 矢量即时模式；Fyne 偏企业表单风 |
| **视频播放与逐帧拖拽（核心刚需）** | **★★★★★ 开箱即用**：`media_kit`（封装 `libmpv`）+ Native Texture 硬件零拷贝解码 H.264/HEVC/ProRes/AV1 | **★★★☆☆ 需自研桥接**：无现成官方 `<Video>`，需自桥 `GStreamer`/`ffmpeg-next` → `CVPixelBuffer`/GPU 纹理（如 `gpui-video-player`） | **★★★★★ macOS 极强**：`AVFoundation` + `Metal` 零拷贝硬解 | **★☆☆☆☆ 缺失**：需手工 cgo 推帧，无成熟 NLE 视频组件 |
| **画布 / 分镜 / 时间线自绘能力** | **★★★★★** `CustomPainter` + 虚拟化视口 + 成熟缩放/压感/拖拽手势 | **★★★★★** 直接 GPU 原语绘制 + `gpui-component` 75+ 停靠/虚拟表格控件 | **★★★★★** Metal + CoreGraphics | **★★☆☆☆** 生态薄、开发成本高 |
| **中文输入法（CJK IME）与长剧本编辑** | **★★★★★** macOS / Windows / Linux 稳定成熟，富文本与高亮稳定 | **★★★☆☆** 可用（Zed 已落地），但跨平台自定义输入框偶发候选窗边缘问题 | **★★★★★** 系统级 `NSTextView` 完美支持 | **★★☆☆☆** Gio CJK 支持弱 |
| **跨平台（macOS + Win 4090 + Linux）** | **★★★★★** 单代码库原生编译三端 | **★★★★★** 单代码库原生编译三端 | **★☆☆☆☆** 仅限 macOS（无法覆盖 Windows/Linux GPU 机） | **★★★★☆** 跨平台但多媒体不达标 |
| **框架稳定性与工程落地速度** | **★★★★★** 生产级稳定，API 冻结，团队与 AI 编码产出质量极高 | **★★★☆☆** Pre-1.0 快速演进，文档少、API 偶发破坏性变更 | **★★★★☆** 稳定，但仅单端 | **★★★☆☆** 不适合重媒体创作软件 |

### 最终架构建议（双轨兼容、主次分明）

得益于 **C/S 严格解耦（Protobuf v1 冻结契约）**，客户端与服务端完全独立，建议：

1. **官方首选主客户端（Phase 1–3 主力落地）：`Flutter Desktop (Impeller + media_kit/libmpv + gRPC + flutter_rust_bridge)`**
   - **理由**：彻底零 WebView/零 JS/零 HTML，原生 Metal/Vulkan 渲染；同时拿下**开箱即用的 `libmpv` 专业级多格式硬件视频解码与逐帧定位**、**零坑中文剧本输入法**、**macOS + Windows 4090 + Linux 全平台覆盖**，以及比 pre-1.0 框架高一个数量级的迭代速度与组件美观度；局部重计算（如音频波形峰值提取、像素级 Mask 羽化）通过 `flutter_rust_bridge` 调轻量 Rust 库，彻底避开 Dart GC 抖动。
2. **官方极客 / 极致轻量客户端选项（同协议并行演进）：`Rust GPUI (gpui + gpui-component + tonic gRPC)`**
   - 适合追求 Zed 级 ~60MB 内存与全 Rust 栈的极客创作者；复用同一套 `proto/muweave/v1` 契约与 `muweaved` 守护进程，可在 Phase 1 内核稳定后直接共享全部后端能力，并随着 GPUI 1.0 成熟无缝升级。
3. **Go 的定位（绝对主力在 Server 与自动化层）**：
   - Go 1.24+（`CGO_ENABLED=0`）专注打造 **`muweaved` 核心守护进程 + `muweave` CLI + MCP Server**，绝不用 `Gio/Fyne` 硬啃重媒体 GUI。
4. **macOS 原生（`SwiftUI + AppKit + Metal`）**：
   - 作为 C/S 协议下的可选 Apple-First 社区/旗舰客户端，通过 `grpc-swift` 直连同一 `muweaved`。

---

## 4. 纯原生插件 UI 扩展架构（零 HTML / 零 JS / 零动态库崩溃风险）

放弃 Web 后，第三方热加载插件**绝不能依赖 React/HTML**，也**严禁在原生桌面客户端进程内 `dlopen` 不可信的 `.dylib/.dll`**（一次空指针就会导致整个创作客户端闪退）。

MuWeave 采用 **「三层原生安全扩展模型」**：

1. **后端逻辑与执行隔离（Server 侧）**：
   - 轻量插件（Prompt 编译、格式转换、C2PA 签验、规则检查）：运行在 `muweaved` 内嵌的 **Extism + `wazero`（纯 Go Wasm 沙盒）**；
   - 重计算/GPU/GPLv3 工具（ComfyUI、Blender、Krita、Kdenlive、Python 模型脚本）：运行在**进程外 Worker Protocol**。
2. **声明式原生界面协议（SDUI — Server-Driven Native UI）**：
   - 插件不写前端代码，只通过 Protobuf `UiNode` 声明自己的属性面板、参数表单、弹窗与工具栏按钮（包含 `Slider`、`AngleDial`、`ColorSwatch`、`AssetPicker`、`ShotTable`、`DiffPreview`、`SplitCompare`、`ActionButton` 等 20+ 原生高质感控件原语）；
   - 原生桌面客户端（Flutter / GPUI）以 **100% 统一的设计系统原语**实时渲染，做到「第三方插件天然长得和原生工具一样高级」，零样式污染、零崩溃风险！
3. **画布向量叠加指令流（`CanvasDrawOp`）**：
   - 对于局部重绘 Mask、运动轨迹箭头、构图辅助线、帧级审阅框选等交互型插件，插件只需声明交互工具模式（`brush` / `lasso` / `arrow` / `rect` / `point`），由原生客户端以 120fps GPU 完成采集与渲染，最终将归一化几何数据（`[0, 1]` 坐标与压感数组）通过 gRPC 回传给插件执行！

---

## 5. 架构 Review：C/S 创作软件 6 大高危陷阱与防线

在正式进入施工前，对本 C/S 方案做严格自我 Review，提前封堵 6 个经典工程坑：

| 风险编号 | 潜在高危问题 | 架构级防线（硬性约束） |
| :--- | :--- | :--- |
| **R1** | **通过 gRPC 传输 4K 视频帧/大图导致序列化风暴与 OOM** | **控制面与数据面严格分离**：gRPC 仅传元数据、命令、事件与小缩略图元数据；所有视频/高清图一律走 `LocalMediaLease`（本地零拷贝只读路径）或独立 HTTP/2 Range Proxy 流 + 客户端 LRU 磁盘缓存 |
| **R2** | **客户端与后台 `muweaved` 版本漂移或孤儿僵尸进程** | 启动握手强制调用 `Handshake(client_protocol_version)`；单机模式使用带父进程存活检测与 PID 锁文件的托管启动器（客户端退出后可配置优雅关闭或常驻后台队列）；断线自动携带 `last_event_seq` 重连补齐事件 |
| **R3** | **高频任务进度 / 1000+ 镜头分镜表导致客户端掉帧** | 服务端对 `job.progress` 节流合并（最大 15Hz）；客户端状态投影按实体 ID 细粒度订阅（Riverpod / Bloc / GPUI Entity），画布与分镜网格强制空间四叉树视口裁剪 + 后台 Isolate/线程池异步解码缩略图 |
| **R4** | **客户端本地撤销栈与服务端 Revision 脑裂** | 明确双层撤销边界：**瞬态交互撤销**（画笔笔触、未提交文字输入）归客户端本地；**一切持久化项目变更**统一提交服务端生成不可变 `Revision`（带 `expected_version` 乐观锁），`⌘Z` 跨实体操作直接调用 `RevisionService.Undo` |
| **R5** | **本地模式泄露宿主机路径或跨机打开项目断链** | 即使单机模式，Project Graph、API 响应、CLI/MCP 与导出包内也**永远只存 `cas://blake3/<hash>` 与 `asset://<id>`**；`LocalMediaLease` 仅在客户端播放器内存瞬时解析，绝不写回项目数据 |
| **R6** | **AI 做剧流程停留在「抽卡」而非「可控生产」** | 强制把 `Shot`（导演意图）与 `Take`（模型产物）解耦，且在 Phase 1 就内建「首尾帧衔接预览 + 4× 抽卡叠卡 + 左右卷帘对比 + 对白时长反算镜头时长 + 一键静态动态预演（Animatic）」 |
