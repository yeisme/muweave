# MuWeave 工程落地方案与分阶段实施计划 (`PLAN-EXECUTION-ROADMAP.md`)

> **状态**：Executable Engineering Roadmap (Pure Native C/S Edition)  
> **配套架构**：[RFC-AIGC-CREATIVE-PRODUCTION-OS.md](RFC-AIGC-CREATIVE-PRODUCTION-OS.md) · [RFC-PROJECT-GRAPH.md](RFC-PROJECT-GRAPH.md) · [RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md) · [RFC-NATIVE-CS-CLIENT.md](RFC-NATIVE-CS-CLIENT.md) · [SPEC-DRAMA-WORKBENCH-AND-COMPONENTS.md](SPEC-DRAMA-WORKBENCH-AND-COMPONENTS.md)

---

## 1. 目标 Monorepo 工程目录结构（严格解耦、MIT 与 GPL 零混入）

```text
muweave/
├── proto/muweave/v1/                 # 唯一冻结 C/S 契约（buf lint / breaking 守门）
│   ├── system.proto
│   ├── project.proto
│   ├── story.proto
│   ├── shot.proto
│   ├── asset.proto
│   ├── job_worker.proto
│   ├── revision_review.proto
│   ├── timeline_delivery.proto
│   ├── plugin_sdui.proto             # 原生声明式插件 UI (UiNode) & CanvasDrawOp
│   └── events.proto
│
├── server/                           # muweaved + muweave CLI + MCP（Go 1.24+, CGO_ENABLED=0, MIT）
│   ├── cmd/muweaved/                 # 守护进程入口（UDS / Named Pipe / HTTP2 gRPC + mTLS + Media Range Proxy）
│   ├── cmd/muweave/                  # CLI & MCP 客户端（全部复用同一 Protobuf 契约连入 muweaved）
│   └── internal/
│       ├── graph/                    # Project Graph、Blast Radius 反向边遍历、SQLite WAL (`modernc.org/sqlite`)
│       ├── cas/                      # BLAKE3 LocalCAS + S3/R2 SigV4 + LocalMediaLease 签发
│       ├── revision/                 # 不可变 Revision、乐观锁、Plan → Diff → Apply → Revert
│       ├── review/                   # 帧级锚定评论、deny_mutating 审阅会话隔离、人类终审闸门
│       ├── gateway/                  # Model Gateway (GenerationIntent → ProviderAdapter + 成本预估 + 缓存)
│       ├── queue/                    # River Queue 持久化任务调度 + Embedded NATS 15Hz 节流事件扇出
│       ├── delivery/                 # OTIO / EDL / Provenance / THIRD_PARTY_NOTICES / .muweave 便携打包
│       ├── pluginhost/               # Extism + wazero Wasm 宿主（含 c2pa-rs Wasm 签验）+ 插件热加载总线
│       ├── cred/                     # 零明文凭据托管（cred:// + OS Keychain / 0600 Vault + 全出口脱敏）
│       └── drama/                    # 叙事语义内核（Clean Prose、中文实体识别、对白时长精算、连续性诊断）
│
├── clients/
│   ├── desktop-flutter/              # 官方主推纯粹原生桌面客户端（Flutter Impeller + media_kit/libmpv + gRPC）
│   │   ├── lib/core/                 # ConnectionSupervisor (UDS/Remote), ProjectGraphStore, MediaLeaseCache
│   │   ├── lib/shell/                # NativeTopBar, SlimToolRail, DockHost, ContextInspectorDock, CommandPalette
│   │   ├── lib/workbenches/          # story_breakdown/, visual_board/, shot_studio/, review/, timeline/, delivery/, agent/
│   │   ├── lib/sdui/                 # 原生声明式插件渲染器（UiNode → Native Widgets & CanvasDrawOp）
│   │   ├── sandbox/                  # 每个核心做剧微工具的独立视觉验收沙盒入口（先验收单个组件再挂载）
│   │   └── native_rust/              # 可选轻量 Rust FFI（音频波形峰值、高速本地 Mask 羽化，通过 flutter_rust_bridge）
│   │
│   └── desktop-gpui/                 # 可选官方极客原生客户端（Rust GPUI + gpui-component + tonic gRPC，同协议复用）
│
├── workers/                          # 进程外独立执行器（按工具独立许可证隔离，永不静链进 server/）
│   ├── worker-provider-http/         # MIT：Runway / Kling / Seedance / LTX / Veo / 即梦 / OpenAI / Anthropic / Gemini
│   ├── worker-ffmpeg/                # 独立进程：确定性拉片切镜、代理转码、音画合流、母版渲染
│   ├── worker-comfyui/               # 独立进程（GPLv3 隔离）：ComfyUI 节点流执行与 PNG 参数反推
│   ├── worker-blender/               # 独立进程（GPLv3 隔离）：Phase 5 3D 渲染与 OpenUSD/glTF 导出
│   ├── worker-krita/                 # 独立进程（GPLv3 隔离）：概念图/立绘图层往返同步
│   ├── worker-kdenlive/              # 独立进程（GPLv3 隔离）：OTIO/MLT 交接精剪
│   └── worker-audio/                 # 独立进程：Whisper 字幕对齐 / TTS 配音 / Lip-Sync / SFX / BGM
│
└── plugins/                          # 第一方标准微模块插件（狗食 muweave.plugin.json 协议）
    ├── core-script-breakdown/
    ├── core-video-breakdown/
    ├── core-multigrid/
    ├── core-inpaint/
    ├── core-first-last-bridge/
    └── core-camera-rig/
```

---

## 2. 分阶段执行里程碑与门禁验收标准

> **铁律**：**先钉契约与内核，再建独立微工具沙盒，严禁一口气堆出 10 个半成品页面。**

### Milestone 0（Phase 0）：Protobuf 契约 + `muweaved` 生产内核（预计 2–3 周）
- **交付清单**：
  1. 冻结 `proto/muweave/v1/*.proto`，接入 `buf lint` + `buf breaking` 与 Go / Dart / Rust 三端代码生成流水线；
  2. 实现 `muweaved`（Go 1.24+ `CGO_ENABLED=0`）：SQLite WAL Project Graph、BLAKE3 CAS + `LocalMediaLease`、River Queue + Embedded NATS、Model Gateway 骨架、`RevisionService`（Plan → Diff → Apply → Revert）、`cred://` 密钥库与脱敏中间件；
  3. 实现 `muweave` CLI（`project / shot / asset / job / worker / revision / mcp`）与 1 个 `worker-provider-http` + 1 个 `worker-ffmpeg`（Mock + 真实本地 FFmpeg 切镜/代理）；
- **自动化验收门禁**：
  - `buf lint` 通过；
  - `CGO_ENABLED=0 go vet ./... && go test -race -count=1 ./...` 全绿；
  - E2E 剧本：用纯 CLI 跑通「建项目 → 建角色与镜头 → 提交生成 Job → 落盘不可变 Take → 切换 Take → 回滚 Revision → 导出 `.muweave.zip` 便携包 → 扫描零宿主路径与零明文密钥」。

### Milestone 1（Phase 1）：纯粹原生客户端底座 + Story Studio + Shot Studio 闭环（预计 3–4 周）
- **交付清单**：
  1. 初始化 `clients/desktop-flutter`（Impeller GPU 默认开启，零 WebView），打通 `ConnectionSupervisor`（自动托管本机 `muweaved` UDS + 切换远端 HTTP/2 gRPC 工作室服务器）、`ProjectGraphStore` 与 `EventStreamService` 游标续传；
  2. 独立沙盒逐个打磨并挂载 3 个核心组件：
     - **StoryBreakdownWorkbench**：Clean Prose 剧本编辑 + 文本拆镜 Diff + 中文对白时长精算护栏 + 爆款视频拉片拆镜；
     - **ShotStudioWorkbench**：灯箱网格 + 键盘流分镜表 + 4×/9× Take 版本叠卡 + 左右卷帘对比（Split-Wipe）+ 邻镜尾帧连贯性对照 + 3D/2D 机位圆盘；
     - **JobWorkerMonitorBar**：底部实时任务进度条、错误重试与成本统计；
  3. 接入真实 `worker-comfyui`（本机/局域网 4090）与 `worker-provider-http`（主流生图/生视频 API）；
- **自动化与实机验收门禁**：
  - `flutter analyze` + `flutter test` 全绿；
  - **核心成功标准**：在 macOS 原生客户端（可连本机或远端 Linux 4090 `muweaved`）独立完成一部 **3–5 分钟 AI 短剧（40+ 镜头）** 的拆镜、多模型 Take 生成、对比定稿与回滚；常驻内存 `< 250MB`，1000 镜头分镜表滚动稳定 `60/120fps`。

### Milestone 2（Phase 2）：GPU Visual Board + 资产/风格锁 + 帧级审阅 + 开放交付（预计 3–4 周）
- **交付清单**：
  1. 上线 **VisualBoardCanvas**（GPU 120fps 自由空间画布）+ 第一方标准微模块插件（`core-multigrid` 九宫格拆格、`core-inpaint` 原位涂抹重绘、`core-first-last-bridge` 首尾帧连线）；
  2. 落地 **Unified Style OS**（`@风格` 锁版 + 跨模型方言编译）与 **Blast Radius 波及重算**；
  3. 上线 **ReviewComparatorPane**（`media_kit`/`libmpv` 双版本同步播放 + 帧级几何圈选批注 + 人类终审闸门）与 **DeliveryCenter**（Preflight 预检 + 完整交付包 + `c2pa-rs` Wasm 溯源清单 + `THIRD_PARTY_NOTICES.md`）；
  4. 打通 **NativeAgentStudioPanel**（原生渲染结构化回复、Plan→Diff→Apply 审签卡、零 PUA 自定义快捷动作与 MCP/CLI 在线同步）。

### Milestone 3（Phase 3）：生产时间线、声画同步与开放插件热加载（预计 3–4 周）
- **交付清单**：
  1. 上线 **ProductionTimelineDock**（`libmpv` Native Texture 硬解预演、静态关键帧 Animatic 动态预演、播放头原位生成候选、多角色配音/对口型/SFX/BGM 轨、`.otio` 一键交接 Kdenlive / DaVinci Resolve）；
  2. 完整开放 **Extism/`wazero` + SDUI (`UiNode`) + `CanvasDrawOp` 第三方插件热加载机制**与插件开发文档；
  3. 启动可选 `clients/desktop-gpui`（Rust GPUI 极客客户端）骨架验证跨客户端协议复用。

---

## 3. 持续质量与安全审查制度

每个 Milestone 合并前必须通过 5 项硬门禁：
1. **契约兼容门禁**：`buf breaking --against main` 零破坏性变更；
2. **安全与隐私门禁**：零明文密钥、零宿主机路径泄漏、MIT 核心零 GPL 依赖扫描（`go-licenses` / Cargo/Pub license audit）；
3. **性能门禁**：客户端空闲内存 `< 250MB`（Flutter）/ `< 100MB`（GPUI），长列表/画布帧率 `≥ 60fps`，单连接事件流节流 `≤ 15Hz`；
4. **独立组件沙盒验收**：每个新做剧微工具先在 `sandbox/` 独立运行通过交互与视觉评审，再接入 `DockHost`；
5. **跨端联调闭环**：同时验证 **Mode A（本地 UDS 单机）** 与 **Mode B（跨机远端 GPU Server）** 两种 C/S 拓扑。
