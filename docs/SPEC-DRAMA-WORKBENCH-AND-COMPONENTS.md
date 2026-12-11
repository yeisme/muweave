# SPEC: MuWeave Native C/S Interfaces, Component Architecture & Drama Studio Tooling (`SPEC-DRAMA-WORKBENCH-AND-COMPONENTS.md`)

> **状态**：Canonical Interface, Component & Drama-Making Workbench Specification  
> **适用范围**：`proto/muweave/v1/*`（C/S 契约）、`muweaved`（Go 守护进程）、`clients/desktop-*`（Flutter Impeller / Rust GPUI 纯粹原生桌面客户端）  
> **上游总纲**：[RFC-AIGC-CREATIVE-PRODUCTION-OS.md](RFC-AIGC-CREATIVE-PRODUCTION-OS.md) · [RFC-PROJECT-GRAPH.md](RFC-PROJECT-GRAPH.md) · [RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md) · [RFC-NATIVE-CS-CLIENT.md](RFC-NATIVE-CS-CLIENT.md)

---

## 1. C/S 冻结通信接口设计 (`proto/muweave/v1/*.proto`)

所有客户端（原生桌面客户端、CLI、MCP Server、外部 Agent 桥、远端 Worker）统一通过 **Protobuf v1 over gRPC / ConnectRPC** 与 `muweaved` 通信。

### 1.1 控制面服务全景（12 个内聚服务）

```protobuf
syntax = "proto3";
package muweave.v1;

// 1. 守护进程握手、能力协商与健康监控
service SystemService {
  rpc Handshake(HandshakeRequest) returns (HandshakeResponse); // 校验 protocol_version, 返回 local_cas_mode / capabilities
  rpc GetRuntimeStatus(Empty) returns (RuntimeStatus);         // 在线 Workers / 队列深度 / 存储占用
}

// 2. 项目生命周期与便携包迁移
service ProjectService {
  rpc CreateProject(CreateProjectRequest) returns (Project);
  rpc ListProjects(ListProjectsRequest) returns (ListProjectsResponse);
  rpc GetProjectSnapshot(GetProjectRequest) returns (ProjectGraphSnapshot); // 返回完整轻量图元数据与 head_revision
  rpc ExportPortableBundle(ExportPortableRequest) returns (JobRef);         // 产出 .muweave.zip（零宿主路径/零密钥）
  rpc ImportPortableBundle(ImportPortableRequest) returns (Project);
}

// 3. 故事、剧本、实体圣经与双源拆镜
service StoryService {
  rpc UpsertScriptDoc(UpsertScriptDocRequest) returns (ScriptDoc);          // Clean Prose + expected_version 乐观锁
  rpc ListEntities(ListEntitiesRequest) returns (ListEntitiesResponse);     // Character / Location / Prop / Voice / Style
  rpc UpsertEntity(UpsertEntityRequest) returns (Entity);                   // 更新实体并自动计算受影响镜头
  rpc BreakdownScriptPreview(ScriptBreakdownRequest) returns (ChangePlan);  // 文本拆镜 → 必先返回 Dry-Run ChangePlan
  rpc BreakdownVideoSubmit(VideoBreakdownRequest) returns (JobRef);         // 爆款视频 ffmpeg 切镜 + 多模态拉片拆镜
  rpc RunContinuityDiagnostics(DiagnosticsRequest) returns (DiagnosticsReport);
}

// 4. 镜头意图、Take 迭代与 Blast Radius（做剧核心服务）
service ShotService {
  rpc ListShots(ListShotsRequest) returns (ListShotsResponse);
  rpc UpsertShot(UpsertShotRequest) returns (Shot);                         // 修改结构化镜头意图（模型中立）
  rpc ReorderShots(ReorderShotsRequest) returns (Revision);
  rpc GenerateShotTakes(GenerateShotTakesRequest) returns (BatchJobRef);    // 通过 Model Gateway 生成 1×/4×/9× Take
  rpc ListTakes(ListTakesRequest) returns (ListTakesResponse);
  rpc SetActiveTake(SetActiveTakeRequest) returns (Shot);                   // 切换当前选中 Take（不可变历史保留）
  rpc ComputeBlastRadius(BlastRadiusRequest) returns (BlastRadiusReport);   // 精确列出受角色/风格变更影响的镜头清单
}

// 5. 资产中心、谱系追踪与媒体租约（控制面 ↔ 数据面桥梁）
service AssetService {
  rpc RegisterAsset(RegisterAssetRequest) returns (Asset);
  rpc QueryAssets(QueryAssetsRequest) returns (QueryAssetsResponse);        // 支持 SOOTY 过滤语法、色板/标签/类型筛选
  rpc GetAssetLineage(AssetIdRequest) returns (LineageGraph);               // 上下游衍生血缘图
  rpc GetAssetProvenance(AssetIdRequest) returns (ProvenanceRecord);        // 模型/Prompt/Seed/许可/C2PA 声明
  rpc AcquireMediaLease(MediaLeaseRequest) returns (MediaLease);            // 签发本地零拷贝只读租约或 HTTP/2 Range Proxy URL
  rpc SetAssetStatus(SetAssetStatusRequest) returns (Asset);                // draft/approved/deprecated/archived/blocked
}

// 6. 统一异步作业队列与进度控制
service JobService {
  rpc SubmitJob(SubmitJobRequest) returns (Job);
  rpc ListJobs(ListJobsRequest) returns (ListJobsResponse);
  rpc CancelJob(JobIdRequest) returns (Job);
  rpc RetryJob(JobIdRequest) returns (Job);
  rpc ApproveJob(ApproveJobRequest) returns (Job);                          // 超预算/高风险任务人工放行
}

// 7. 进程外 Worker 与 Model Gateway 路由管理
service WorkerService {
  rpc ListWorkers(Empty) returns (ListWorkersResponse);                     // ComfyUI / Blender / Krita / Kdenlive / FFmpeg / Cloud
  rpc RegisterWorker(RegisterWorkerRequest) returns (WorkerInfo);
  rpc TestWorkerHealth(WorkerIdRequest) returns (WorkerHealth);
  rpc GetModelRoutes(GetRoutesRequest) returns (ModelRoutingMatrix);        // 8 槽位路由与 fallback 策略
  rpc UpdateModelRoutes(UpdateRoutesRequest) returns (ModelRoutingMatrix);
}

// 8. 不可变版本治理（Plan → Diff → Apply → Commit → Revert）
service RevisionService {
  rpc ListRevisions(ListRevisionsRequest) returns (ListRevisionsResponse);
  rpc CreateChangePlan(CreatePlanRequest) returns (ChangePlan);             // 计算实体 Diff + Blast Radius + 签发 plan_token
  rpc ApplyChangePlan(ApplyPlanRequest) returns (Revision);                 // 原子事务提交，产出新 Revision
  rpc RevertRevision(RevertRevisionRequest) returns (Revision);             // 单调向前生成回滚 Revision
}

// 9. 帧级锚定审阅与人类导演终审
service ReviewService {
  rpc CreateReviewSession(CreateReviewRequest) returns (ReviewSession);     // AI 审阅默认 deny_mutating 隔离
  rpc AddFrameAnnotation(AddAnnotationRequest) returns (FrameAnnotation);   // 绑定 take_id + frame_index + 归一化 rect[0..1]
  rpc SubmitVerdict(SubmitVerdictRequest) returns (ReviewSession);          // 非人类终审默认返回 PERMISSION_DENIED (verdict_requires_human)
}

// 10. 生产时间线（OTIO 原生）与播放头原位生成
service TimelineService {
  rpc GetTimeline(TimelineIdRequest) returns (OtioTimelineDoc);
  rpc PatchTimeline(PatchTimelineRequest) returns (Revision);               // 轨道增删、裁剪、音画对齐、字幕
  rpc GenerateAtPlayhead(PlayheadGenerateRequest) returns (JobRef);         // 播放头原位生成候选 Take（不打断编辑）
  rpc ExportOtio(ExportOtioRequest) returns (Asset);                        // 导出 .otio / FCPXML / EDL / 剪映草稿
}

// 11. 开放交付打包与插件管理
service DeliveryService {
  rpc PreflightDelivery(PreflightRequest) returns (PreflightReport);        // 校验 blocked 资产、未审定镜头与缺失音轨
  rpc CreateDelivery(CreateDeliveryRequest) returns (JobRef);               // 冻结 Revision 生成完整交付包 + THIRD_PARTY_NOTICES
}

service PluginService {
  rpc ListPlugins(Empty) returns (ListPluginsResponse);                     // 第一方核心模块 + 热加载第三方插件
  rpc ReloadPlugins(Empty) returns (ReloadPluginsResponse);
  rpc InvokePluginAction(PluginActionRequest) returns (PluginActionResponse); // 支持 dry_run + 返回原生 SDUI UiNode / CanvasDrawOp
}

// 12. 单连接多路复用实时事件流（带游标断点续传）
service EventStreamService {
  rpc Subscribe(SubscribeRequest) returns (stream StudioEvent);             // 携带 last_event_seq, 服务端 15Hz 节流合并进度帧
}
```

### 1.2 媒体数据面分离规范（绝不经 gRPC 传大视频）

```protobuf
message MediaLease {
  string asset_id = 1;
  string variant = 2;             // "thumbnail_320" | "proxy_720p" | "master" | "audio_peaks"
  oneof access {
    LocalReadHandle local = 3;    // Mode A 本地模式：只读 CAS 句柄/租约，原生播放器零拷贝直读
    RemoteHttpRange remote = 4;   // Mode B 远端模式：短时签名 HTTP/2 Range URL（支持客户端本地 LRU 缓存）
  }
  int64 expires_at_unix = 5;
}
```

---

## 2. 纯粹原生桌面客户端架构与组件树设计

彻底抛弃「网页导航栏 + 10 个 ERP 后台页面」模式，采用类似 **DaVinci Resolve × Figma × Zed** 的**专业创作停靠工作区（Pro Creative Docking Studio）**：

```text
MuWeaveNativeApp (Flutter Impeller / Rust GPUI)
├── ConnectionSupervisor                # 托管本地 muweaved UDS 启动 / 切换远端 GPU Server / 断线重连
├── ProjectGraphStore                   # 单一实时缓存源，由 EventStreamService 增量投影，按 EntityID 细粒度订阅
├── LocalMediaProxyCache                # 缩略图 + 720p 代理视频本地 LRU 缓存 + libmpv/Metal 纹理池
└── StudioWindowShell
    ├── NativeTopBar (36px 紧凑原生标题栏)
    │   ├── ProjectSequenceSwitcher     # 当前项目 / 分集快速切换
    │   ├── WorkspacePresetBar          # 4 个核心工作流焦点预设：Story · Board · Shot · Cut（仅切布局焦点，非割裂网页）
    │   ├── DaemonHealthPill            # [Local UDS · 2 Workers] 或 [Remote RTX 4090 · 18ms]
    │   ├── GlobalUndoRedoCluster       # 绑定服务端 RevisionService（显示上一条变更摘要）
    │   ├── CommandPaletteTrigger (⌘K)  # 全站命令、镜头跳转、插件动作一键呼出
    │   └── DeliverButton               # 交付预检与导出弹窗
    │
    ├── SlimToolRail (44px 左侧窄工具条)
    │   ├── ModeIcons                   # 剧本/拆镜 · 空间画布 · 分镜台 · 审阅对比 · 资产库 · 任务/Worker · 插件箱
    │   └── QuickDrawersToggle          # 一键弹出左侧「资产与 @风格 抽屉」（可随时拖放素材到任何主视口）
    │
    ├── DockHost (原生多窗格自由分割/停靠/多屏弹出主舞台)
    │   ├── StoryBreakdownWorkbench     # 剧本编辑器 + 文本/视频双源拆镜 Diff 器
    │   ├── VisualBoardCanvas           # GPU 120fps 无限空间参考板 / 节点连线 / 局部涂抹重绘 / 九宫格拆格
    │   ├── ShotStudioWorkbench         # 做剧核心：灯箱/分镜表/胶片带/4×抽卡叠卡/左右卷帘对比/180°连贯检查
    │   ├── ReviewComparatorPane        # 双 Take 同步播放 + 帧级几何圈选批注 + 导演终审栏
    │   └── AgentMissionSplitPane       # 多 Bot × 多 Session 并行分屏 + 原生生成式交互卡片 + 审签卡
    │
    ├── ContextInspectorDock (右侧上下文属性面板，未选中对象时自动折叠保持画布呼吸感)
    │   ├── ShotIntentEditor            # 景别/机位圆盘/运镜/角色/道具/@风格/台词时长校验/模型路由
    │   ├── AssetProvenanceCard         # 来源模型/Seed/血缘树/C2PA 验真状态/许可证
    │   └── NativePluginSduiHost        # 渲染第三方插件声明的原生 UiNode 面板
    │
    ├── CollapsibleBottomDock (底部按需拉起抽屉)
    │   ├── ProductionTimelineDock      # 生产时间线 + Animatic 预演 + 播放头原位生成 + 音轨/字幕/审阅标记
    │   └── JobWorkerMonitorBar         # 实时渲染/生图/生视频队列进度、GPU 占用与失败一键重试
    │
    └── FloatingAgentCommandBar (⌘J 悬浮指令胶囊，零 PUA)
        ├── ActiveSelectionChips        # 自动拾取当前选中镜头/剧本段落/画布节点/审阅帧作为上下文
        ├── TargetSelector              # 定向发给单个或多个 Bot / 外部 Agent
        └── UserCustomActionChips       # 100% 由导演自定义的快捷指令与热键（⌥1–⌥9）
```

---

## 3. 做剧核心工具链深度规格（直击漫剧/短剧生产痛点）

为了让创作者「打开就想做剧、3–5 分钟短剧全流程不卡壳」，第一阶段（Phase 1–2）必须把以下 **7 个专业做剧微工具** 打磨到行业一线水准：

### 工具 1：双源智能拆镜器（`StoryBreakdownWorkbench`）
- **文本拆镜（Script → Beats → Shots）**：
  - 左侧保持 Clean Prose 零标记污染剧本，悬停角色/场景词浮现圣经定妆小卡；
  - 右侧实时呈现结构化拆镜 Diff（场次、景别、主体动作、情绪、台词、建议时长、出镜实体），支持「合并两镜」「一镜拆二」「拖拽重排」；
  - **对白时长精算护栏**：按中文默认语速 `4.2 字/秒 + 停顿系数` 自动计算 `min_dialogue_ms`，当镜头预设时长 `< min_dialogue_ms` 时自动标黄提醒，彻底根治「2 秒画面配 6 秒台词」的剪辑灾难；
  - 点击「写入分镜」触发 `RevisionService.ApplyChangePlan` 原子提交，随时可 `⌘Z` 整批撤销。
- **视频拉片拆镜（Video → Beat Blueprint → Remix）**：
  - 拖入参考短剧/番剧视频 → `worker-ffmpeg` 确定性切镜抽帧 → 多模态解析每镜景别、运镜、时长曲线与色板；
  - 一键提炼为可复用 **`beat_blueprint`** 资产，套用你自己的角色与剧本直接生成原创分镜骨架。

### 工具 2：空间参考板与视觉定妆画布（`VisualBoardCanvas`）
- **120fps GPU 空间桌面**：自由拖入参考图、角色三视图、场景概念图、`@风格` 色板卡片、分镜帧组；
- **九宫格多机位拆格插件 (`core.multigrid`)**：输入 1 张角色/场景参考图，一次出 4/9 宫格多机位图，鼠标点选任意格一键切出高清独立资产并自动记入衍生血缘；
- **原位局部重绘与涂抹 (`core.inpaint`)**：在客户端本地 GPU 流畅绘制压感 Mask 涂抹区（零延迟），提交 `image_inpaint` 作业，结果自动作为该图的新子版本叠放对比；
- **首尾帧连线桥 (`core.first_last_bridge`)**：画布上从镜头 A 尾帧拉一根线连到镜头 B 首帧，自动生成 `video_first_last` 过渡候选，解决镜头跳切；
- **框选装箱（Snap to Storyboard）**：框选画布定稿图一键按空间序写入/更新分镜台。

### 工具 3：结构化镜头工作台与多 Take 抽卡池（`ShotStudioWorkbench`）
- **四视图同源切换**：
  1. **灯箱网格（Lightbox）**：聚焦视觉画风与连贯性审片；
  2. **专业分镜表（Spreadsheet）**：支持 Excel 式方向键/Tab 极速批改景别、时长、提示词与模型路由；
  3. **横向故事带（Filmstrip）**：按播放顺序快速顺片；
  4. **节奏与钩子曲线（Pacing Graph）**：实时展示开场 3 秒钩子强度、ASL（平均镜头时长）与情绪峰值。
- **跨模型多 Take 版本叠卡（Model-Neutral Take Stack）**：
  - 同一 `Shot-007` 下可并排存放 `Take #1 (ComfyUI Flux)`、`Take #2 (Seedance 2.5)`、`Take #3 (Kling)`、`Take #4 (Runway)`；
  - 支持悬停快速翻阅叠卡、**左右卷帘（Split-Wipe）像素级对比**、一键切换 `Active Take` 与回滚；
- **邻镜连贯性检查器（Continuity Checker）**：
  - 选中任意镜头，左侧半透明常驻「上一镜尾帧」对照，提示光线/色温/服装漂移与 180° 轴线方向；一键把「上一镜尾帧」设为「本镜首帧参考」。
- **直观 3D/2D 机位景别圆盘（Camera Rig Widget）**：
  - 拖拽景别（大特写/特写/近/中/全/远）+ 机位俯仰/水平角度 + 运镜类型（推/拉/摇/移/环绕），自动编译为对应模型的精准镜头词，告别手背英文 Prompt。

### 工具 4：统一风格锁与 Blast Radius 波及重算（`StyleOS + Impact Engine`）
- 任何角色三视图、`@风格` 包或场景概念图升级到 `@vN+1` 时，自动通过 `ShotService.ComputeBlastRadius` 在受影响镜头角标显示 `锚点已更新 (v2→v3)`；
- 导演可勾选「仅重算受影响的 4 个镜头」一键入队，保留所有未受影响镜头与历史 Take。

### 工具 5：一键动态预演与生产时间线（`ProductionTimelineDock`）
- **Animatic 即刻预演**：还没烧钱生成全片视频前，直接用静态关键帧 + 对白 TTS + BGM + 轻量推拉动效实时播放整集，验证 3 秒钩子与叙事节奏；
- **播放头原位生成（In-Timeline Generation）**：停在时间线任意位置一键补拍过渡镜或续写延长，产物落入候选条供拖拽替换；
- **无损交接外部 NLE**：一键导出 `.otio` 交由 Kdenlive / DaVinci Resolve / Premiere 精剪，或调用 `worker-ffmpeg` 直接渲染 1080p/4K 母版。

### 工具 6：帧级审阅与导演终审台（`ReviewComparatorPane`）
- 暂停在任意视频帧直接画矩形/箭头批注，评论自动锚定 `(take_id, frame_index, norm_rect)`；
- 审阅批注一键转化为 `ChangePlan` 修改指令派发给 Agent 或重绘任务；
- 终审签核严格遵守「AI 默认只读、人类导演最终拍板」。

### 工具 7：开放交付中心（`DeliveryCenter`）
- 交付前自动执行 `PreflightDelivery`（检查 `blocked` 版权/风险资产、未审核镜头、缺失对白音轨、超长静音空隙）；
- 一键导出标准化交付目录（母版视频 + 预览版 + 分轨音频 + SRT/VTT 字幕 + 分镜 PDF + 剧本 + `.otio` + `provenance_manifest.json` + `THIRD_PARTY_NOTICES.md`）。

---

## 4. 组件设计质量红线（防止重蹈旧前端覆辙）

1. **零业务状态直连 RPC**：所有 UI 组件只读 `ProjectGraphStore` 派生切片并派发意图 Action；严禁在视图组件里散落裸网络调用或私自维护副本数组。
2. **所有长列表与画布强制虚拟化**：分镜表、资产图网、任务队列、Take 历史均使用视口虚拟化渲染，1000 镜头项目内存增量 `< 150MB`、滚动稳锁 `60/120fps`。
3. **无干扰克制视觉层次**：默认隐藏技术参数（Seed、CFG、Worker ID、JSON 工作流），聚焦作品画面与核心创作动作；按需点击「展开精细参数」或切入高阶节点视图。
4. **每一个核心微工具都有独立沙盒工程入口**：开发每个做剧工具组件时，先在独立 `Storybook / Widget Sandbox` 中单独通过视觉与快捷键验收，再挂载进 `DockHost`。
