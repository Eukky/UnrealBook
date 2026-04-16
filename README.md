# Unreal Engine 源码深度解析

## 目录结构总览

UE 引擎源码主要位于 `Engine/Source/` 目录下，按以下层级组织：

```
Engine/Source/
├── Runtime/          # 运行时核心模块（引擎运行的基础）
├── Editor/           # 编辑器模块（仅在编辑器模式下加载）
├── Developer/        # 开发者工具模块（开发期使用，shipping 时可剥离）
├── Programs/         # 独立工具程序（UBT、UHT 等）
├── ThirdParty/       # 第三方库
└── Plugins/          # 引擎内置插件
```

---

## 第一部分：构建系统与基础设施

### 第1章 UnrealBuildTool (UBT)
- 1.1 UBT 的职责与工作流程
- 1.2 `.Build.cs` 与 `.Target.cs` 文件解析
- 1.3 模块（Module）机制与依赖管理
- 1.4 平台编译链抽象
- 1.5 增量编译与 ActionGraph

### 第2章 UnrealHeaderTool (UHT)
- 2.1 UHT 的作用：从 `UCLASS`/`UPROPERTY` 宏到 `.generated.h`
- 2.2 反射代码生成流程
- 2.3 `GENERATED_BODY()` 宏展开分析
- 2.4 UHT 的替代：新版基于 C++ 的 UHT (UE5.x)

---

## 第二部分：Runtime 核心模块

### 第3章 Core 模块 (`Runtime/Core`)
- 3.1 基础类型系统：`FString`、`FName`、`FText`
- 3.2 容器：`TArray`、`TMap`、`TSet`、`TSparseArray`
- 3.3 智能指针：`TSharedPtr`、`TWeakPtr`、`TUniquePtr`
- 3.4 委托系统：`DECLARE_DELEGATE`、`DECLARE_MULTICAST_DELEGATE`、`DECLARE_DYNAMIC_DELEGATE`
- 3.5 内存分配器：`FMalloc` 层级结构、`TBB`/`Mimalloc`/`Binned2`
- 3.6 模块管理器：`FModuleManager` 与动态模块加载
- 3.7 日志系统：`UE_LOG`、`FOutputDevice`
- 3.8 多线程基础：`FRunnable`、`FThread`、`FQueuedThreadPool`
- 3.9 异步任务框架：`FAsyncTask`、`FNonAbandonableTask`
- 3.10 TaskGraph 并行调度系统
- 3.11 数学库：`FVector`、`FRotator`、`FQuat`、`FTransform`、`FMatrix`
- 3.12 序列化：`FArchive` 与序列化接口
- 3.13 平台抽象层 (HAL)：文件系统、进程、时间

### 第4章 CoreUObject 模块 (`Runtime/CoreUObject`)
- 4.1 `UObject` 基类全解析
- 4.2 反射系统：`UClass`、`UProperty`（`FProperty`）、`UFunction`、`UField`
- 4.3 `UPackage` 与资产序列化
- 4.4 垃圾回收 (GC)：标记-清除、簇引用、增量GC
- 4.5 对象查找与路径解析：`StaticFindObject`、`FSoftObjectPath`
- 4.6 CDO（Class Default Object）机制
- 4.7 对象构造：`NewObject`、`StaticConstructObject_Internal`
- 4.8 `FObjectInitializer` 与组件子对象注册
- 4.9 蓝图虚拟机：字节码格式、`ProcessEvent`、`UFunction` 调用链

### 第5章 Engine 模块 (`Runtime/Engine`)
- 5.1 `UEngine` / `UGameEngine` / `UEditorEngine` 层级
- 5.2 主循环：`FEngineLoop::Tick()` 逐帧分析
- 5.3 `UWorld`：关卡（`ULevel`）管理与 World 类型
- 5.4 `AActor` 生命周期：`SpawnActor` → `BeginPlay` → `Tick` → `EndPlay` → `Destroy`
- 5.5 `UActorComponent` 组件系统：注册、Tick、依赖关系
- 5.6 `USceneComponent` 与空间变换层级
- 5.7 `UGameInstance`：跨关卡持久化对象
- 5.8 `AGameModeBase` / `AGameStateBase` / `APlayerController` / `APlayerState`
- 5.9 Level Streaming 与 World Partition（UE5）
- 5.10 定时器管理器 `FTimerManager`

---

## 第三部分：渲染系统

### 第6章 RHI 模块 (`Runtime/RHI`)
- 6.1 RHI（Render Hardware Interface）抽象层设计
- 6.2 各平台实现：D3D11、D3D12、Vulkan、Metal、OpenGL
- 6.3 `FRHICommandList` 与渲染命令提交
- 6.4 GPU 资源管理：纹理、Buffer、Shader、RenderTarget
- 6.5 Shader 编译管线：HLSL → 各平台 Shader
- 6.6 Pipeline State Object (PSO) 缓存

### 第7章 RenderCore 模块 (`Runtime/RenderCore`)
- 7.1 渲染线程与游戏线程通信模型
- 7.2 `FRenderCommandFence` 与帧同步
- 7.3 `FRDGBuilder`：Render Dependency Graph（RDG）
- 7.4 全局 Shader 类型与 Shader Permutation
- 7.5 Uniform Buffer 声明宏与自动绑定

### 第8章 Renderer 模块 (`Runtime/Renderer`)
- 8.1 `FSceneRenderer` / `FDeferredShadingSceneRenderer` 总览
- 8.2 可见性、遮挡与实例剔除：`FrustumCull`、`HLOD`、`Precomputed Visibility`、`HZB Occlusion`、`Instance Culling`
- 8.3 Mesh Drawing Pipeline：`FMeshPassProcessor`、`FMeshDrawCommand`
- 8.4 Base Pass 与 GBuffer 布局
- 8.5 光照系统：直接光、`FLightSceneProxy`
- 8.6 阴影系统：CSM、VSM、Shadow Depth Pass
- 8.7 全局光照：Lumen（UE5）
  - 8.7.1 Lumen Scene 与 SDF 表示
  - 8.7.2 Screen Space Probe GI
  - 8.7.3 Lumen Reflections
- 8.8 Nanite 虚拟几何体（UE5）
  - 8.8.1 Mesh Cluster 与 LOD 层级
  - 8.8.2 GPU 驱动的剔除与光栅化
  - 8.8.3 可见性 Buffer
- 8.9 Virtual Shadow Maps（UE5）
- 8.10 后处理管线：Bloom、Tone Mapping、TAA/TSR、DOF、Motion Blur
- 8.11 大气与天空：Sky Atmosphere、Volumetric Cloud、Fog
- 8.12 Lightmass 烘焙光照系统
- 8.13 Volumetric Lightmap 体积光照贴图
- 8.14 Ray Tracing（硬件光追）渲染流程
- 8.15 GPUScene 数据上传与渲染绑定

### 第9章 材质系统
- 9.1 `UMaterial` / `UMaterialInstance` / `UMaterialInterface` 层级
- 9.2 材质表达式节点图与编译流程
- 9.3 `FMaterialShaderMap` 与 Shader 排列组合
- 9.4 材质参数集合 (`MaterialParameterCollection`)
- 9.5 基于物理的渲染 (PBR) Shading Model 解析

---

## 第四部分：物理系统

### 第10章 物理引擎 (`Runtime/PhysicsCore` & `Chaos`)
- 10.1 物理引擎抽象层设计（PhysX → Chaos 迁移）
- 10.2 Chaos 物理引擎架构
  - 10.2.1 刚体模拟
  - 10.2.2 碰撞检测：Broad Phase / Narrow Phase
  - 10.2.3 约束与关节 (Constraints)
  - 10.2.4 物理场景与多线程调度
- 10.3 `UPrimitiveComponent` 的物理集成
- 10.4 物理材质与碰撞响应
- 10.5 Chaos Destruction（破碎系统）
- 10.6 Chaos Cloth（布料模拟）
- 10.7 Chaos Vehicle（载具物理）

---

## 第五部分：动画系统

### 第11章 动画框架 (`Runtime/Engine/Classes/Animation`)
- 11.1 `USkeletalMeshComponent` 与骨骼动画驱动
- 11.2 `USkeleton` / `USkeletalMesh` / `UAnimSequence` 数据结构
- 11.3 `UAnimInstance` 与 AnimGraph
- 11.4 动画蓝图编译流程
- 11.5 AnimNode 节点系统：`FAnimNode_Base` 与求值过程
- 11.6 状态机：`FAnimNode_StateMachine`
- 11.7 混合空间 (BlendSpace)
- 11.8 动画蒙太奇 (AnimMontage) 与动画通知 (AnimNotify)
- 11.9 IK 系统：FABRIK、Two Bone IK、Full Body IK
- 11.10 Control Rig（UE5 程序化骨骼操控）
- 11.11 动画压缩与流送

---

## 第六部分：AI 系统

### 第12章 AI 框架 (`Runtime/AIModule`)
- 12.1 `AAIController` 与 AI 感知 (`UAIPerceptionComponent`)
- 12.2 行为树 (Behavior Tree)：`UBTNode`、`UBTTask`、`UBTDecorator`、`UBTService`
- 12.3 黑板 (Blackboard)：`UBlackboardComponent`、`UBlackboardData`
- 12.4 环境查询系统 (EQS)
- 12.5 导航系统：NavMesh 生成与路径查找 (`Runtime/NavigationSystem`)
  - 12.5.1 `ANavigationData` / `ARecastNavMesh`
  - 12.5.2 `UPathFollowingComponent`
  - 12.5.3 动态导航网格更新
- 12.6 群体管理 (Crowd Manager)
- 12.7 MassAI（UE5 大规模 AI 框架）

---

## 第七部分：网络与多人游戏

### 第13章 网络系统 (`Runtime/Net` & `Runtime/Engine`)
- 13.1 网络架构总览：C/S 模型、`UNetDriver`
- 13.2 连接管理：`UNetConnection`、`UChannel`
- 13.3 Actor 复制 (Replication)
  - 13.3.1 属性复制：`DOREPLIFETIME`、`GetLifetimeReplicatedProps`
  - 13.3.2 RPC：`Server`/`Client`/`NetMulticast` 函数
  - 13.3.3 条件复制 (`COND_OwnerOnly` 等)
- 13.4 网络序列化：`FArchive` 与 `NetSerialize`
- 13.5 Actor 相关性与优先级 (`NetPriority`)
- 13.6 网络预测与回滚 (`CharacterMovement` 预测)
- 13.7 Iris Replication Graph（UE5 新复制系统）
- 13.8 Dedicated Server 架构

---

## 第八部分：UI 系统

### 第14章 Slate 框架 (`Runtime/SlateCore` & `Runtime/Slate`)
- 14.1 Slate 设计理念：即时模式 vs 保留模式混合
- 14.2 `SWidget` 基类与 Widget 层级
- 14.3 声明式语法宏：`SNew`、`SAssignNew`、`SLATE_ARGUMENT` 等
- 14.4 布局系统：`SBox`、`SOverlay`、`SHorizontalBox`、`SVerticalBox`、`SSplitter`
- 14.5 渲染流程：`OnPaint` → `FSlateDrawElement` → Batching → GPU
- 14.6 输入事件路由与 Focus 系统
- 14.7 Slate 样式 (`FSlateStyleSet`) 与主题
- 14.8 `SListView` / `STreeView` 虚拟化列表

### 第15章 UMG（Unreal Motion Graphics）(`Runtime/UMG`)
- 15.1 `UWidget` 与 `UUserWidget` 基础
- 15.2 UMG 与 Slate 的桥接关系
- 15.3 数据绑定：`PropertyBinding`、`FieldNotify`（UE5 MVVM）
- 15.4 `UWidgetComponent`：3D 世界空间 UI
- 15.5 动画系统：`UWidgetAnimation`
- 15.6 Rich Text 与本地化集成
- 15.7 CommonUI 插件（UE5 跨平台 UI 框架）

---

## 第九部分：音频系统

### 第16章 音频引擎 (`Runtime/AudioMixer`)
- 16.1 音频引擎架构：`FAudioDevice` 与音频线程
- 16.2 `USoundWave` / `USoundCue` / `UMetaSoundSource`（UE5）
- 16.3 音频混合器：`Audio::FMixerDevice`
- 16.4 空间化音频：衰减、HRTF
- 16.5 Sound Concurrency 与 Sound Class
- 16.6 MetaSound 节点图系统（UE5 程序化音频）
- 16.7 音频分析与可视化

---

## 第十部分：特效与粒子系统

### 第17章 Niagara 粒子系统 (Plugin)
- 17.1 Niagara 架构：System → Emitter → Module → Script
- 17.2 数据接口 (`NiagaraDataInterface`)
- 17.3 参数与绑定系统
- 17.4 GPU 模拟与 GPU 粒子
- 17.5 与渲染管线的集成
- 17.6 Niagara Fluids（流体模拟）

---

## 第十一部分：地形与世界构建

### 第18章 Landscape 系统 (`Runtime/Landscape`)
- 18.1 `ALandscapeProxy` 与高度图数据结构
- 18.2 地形 LOD 与分块渲染
- 18.3 地形材质与图层混合
- 18.4 植被系统 (`Runtime/Foliage`)：`FoliageInstancedStaticMeshComponent`
- 18.5 Procedural Foliage / PCG（UE5 程序化内容生成）

### 第19章 World Partition（UE5）
- 19.1 World Partition 替代 World Composition
- 19.2 Data Layer 与流送网格
- 19.3 HLOD (Hierarchical Level of Detail)
- 19.4 One File Per Actor (OFPA)

---

## 第十二部分：资产系统

### 第20章 资产管线
- 20.1 `UAssetManager` 与 `FAssetRegistry`
- 20.2 `.uasset` / `.umap` 文件格式
- 20.3 资产引用：硬引用 vs 软引用 (`FSoftObjectPath`)
- 20.4 异步资产加载：`FStreamableManager`、`LoadObject` vs `AsyncLoad`
- 20.5 `FPackageName` 路径解析
- 20.6 Cook 与打包流程
- 20.7 Derived Data Cache (DDC)
- 20.8 Shader Compilation 与 PSO 缓存

---

## 第十三部分：Gameplay 框架

### 第21章 Gameplay Ability System (GAS) (Plugin)
- 21.1 `UAbilitySystemComponent`
- 21.2 `UGameplayAbility` 生命周期
- 21.3 `FGameplayEffect` 与属性修改
- 21.4 `FGameplayAttribute` / `UAttributeSet`
- 21.5 Gameplay Tag 系统
- 21.6 Gameplay Cue：特效与声音反馈
- 21.7 预测与网络同步

### 第22章 增强输入系统 (Enhanced Input) (Plugin)
- 22.1 `UInputAction` / `UInputMappingContext`
- 22.2 输入修饰器 (Modifier) 与触发器 (Trigger)
- 22.3 与 PlayerController 的绑定

### 第23章 角色移动 (`UCharacterMovementComponent`)
- 23.1 移动模式：Walking、Flying、Swimming、Falling
- 23.2 客户端预测与服务器校正
- 23.3 Root Motion 集成
- 23.4 自定义移动模式扩展

---

## 第十四部分：编辑器架构

### 第24章 编辑器框架 (`Editor/UnrealEd`)
- 24.1 `UEditorEngine` 启动流程
- 24.2 编辑器模块加载与 Tab 管理
- 24.3 `FAssetEditorToolkit` 自定义资产编辑器
- 24.4 Details Panel：`IDetailCustomization` 与属性自定义
- 24.5 Editor Mode：`FEdMode` 与 Viewport 交互
- 24.6 编辑器命令：`IConsoleCommand` / Editor Console
- 24.7 Undo/Redo：`FScopedTransaction`

### 第25章 蓝图系统 (`Editor/BlueprintGraph` & `Editor/Kismet`)
- 25.1 蓝图编译器流程：节点图 → 中间表示 → 字节码
- 25.2 `UK2Node` 节点类型系统
- 25.3 `FKismetCompilerContext` 编译上下文
- 25.4 蓝图调试：断点、Watch、CallStack
- 25.5 蓝图 Nativization（C++ 代码生成）

---

## 第十五部分：平台与部署

### 第26章 平台抽象层
- 26.1 `FPlatformProcess` / `FPlatformMemory` / `FPlatformMisc`
- 26.2 各平台 RHI 后端选择
- 26.3 移动端渲染路径 (Mobile Forward Rendering)
- 26.4 主机平台特殊处理 (Console-specific)

### 第27章 打包与发布
- 27.1 Cook 流程详解
- 27.2 Pak 文件系统
- 27.3 Shader 编译与交叉编译
- 27.4 热修复与 Patching

---

## 第十六部分：调试与性能

### 第28章 调试与诊断工具
- 28.1 Unreal Insights：Trace 系统 (`Runtime/TraceLog`)
- 28.2 `stat` 命令族与性能计数器
- 28.3 控制台变量 (`IConsoleVariable`) 系统
- 28.4 Draw Debug 系列函数
- 28.5 Automation Testing 框架

### 第29章 性能优化要点
- 29.1 渲染线程与游戏线程的并行模型
- 29.2 GC 优化：簇引用、增量GC、GC 频率调优
- 29.3 内存优化：内存分析器、LLM (Low Level Memory Tracker)
- 29.4 CPU Profiling：TaskGraph 利用率、Tick 优化
- 29.5 GPU Profiling：RenderDoc 集成、GPU Stats

---

## 第十七部分：引擎内置插件

### 第30章 引擎内置插件总览 (`Engine/Plugins/`)
- 30.1 Online 与网络服务插件
  - OnlineSubsystem（传统）vs OnlineServices（现代 UE 5.1+）
  - OnlineSubsystemSteam / OnlineSubsystemEOS
  - OnlineFramework（Lobby、Party、QoS）
- 30.2 虚拟制片插件
  - nDisplay（多屏/LED 墙/ICVFX）
  - Composure（实时合成）
  - Live Link（动捕/面捕/摄像机追踪）
  - Take Recorder / Virtual Camera / DMX / Remote Control
  - Switchboard / Stage Monitor / Camera Calibration
- 30.3 媒体与流送插件
  - Media Framework / ElectraPlayer
  - 平台媒体后端（WmfMedia / AvfMedia / AndroidMedia）
  - ImgMedia（EXR 图像序列）
  - Pixel Streaming（WebRTC 云渲染）
- 30.4 数据交换与导入导出插件
  - Interchange Framework（新一代统一导入导出）
  - Datasmith（CAD/BIM 导入）
  - USD Importer / glTF Exporter / Alembic Importer
- 30.5 Gameplay 框架插件
  - GameFeatures & ModularGameplay（模块化游戏功能）
  - StateTree（层级状态机）
  - SmartObjects（世界交互点）
  - SignificanceManager（对象重要性 LOD）
  - ReplicationGraph（空间分区网络复制）
- 30.6 几何建模与程序化生成插件
  - GeometryScripting / MeshModelingToolset / GeometryProcessing
  - ProceduralMeshComponent
  - Water（水体系统）/ Text3D / Paper2D
- 30.7 开发者工具插件
  - PythonScriptPlugin / EditorScriptingUtilities
  - Multi-User Editing（Concert 协作）
  - Asset Validation / Functional Testing
  - OSC / AudioModulation / Dataflow / ChaosCaching
- 30.8 Sequencer 与过场动画插件
  - MovieScene（Sequencer 运行时）
  - Movie Render Queue（MRQ 高品质离线渲染）
  - SequencerScripting

---

## 第十八部分：独立工具程序

### 第31章 独立工具程序总览 (`Engine/Source/Programs/`)
- 31.1 着色器与光照工具
  - ShaderCompileWorker（多进程并行 Shader 编译）
  - UnrealLightmass（Swarm 分布式光照烘焙）
  - TextureFormatOodle（Oodle 纹理压缩）
- 31.2 打包与分发工具
  - UnrealPak（.pak 创建/解压/加密）
  - BuildPatchTool（增量补丁/CDN 上传）
  - BootstrapPackagedGame（Windows 引导安装）
- 31.3 构建自动化与 CI/CD
  - AutomationTool / UAT（构建/Cook/打包/测试自动化）
  - Horde Server & Agent（Epic 原生 CI/CD）
  - UBA（UnrealBuildAccelerator 分布式编译加速）
  - Turnkey（平台 SDK 自动管理）
- 31.4 崩溃报告与诊断
  - CrashReportClient / CrashReportClientEditor
  - MinidumpDiagnostics / SymbolDebugger
  - UnrealWatchdog
- 31.5 性能分析工具
  - UnrealInsights（Trace 分析 GUI 前端）
  - UnrealTraceServer（后台 Trace 录制守护进程）
- 31.6 协作与虚拟制片工具
  - UnrealMultiUserServer / UnrealMultiUserSlateServer（Concert 服务器）
  - UnrealRecoverySvc / SwitchboardListener
- 31.7 编辑器辅助工具
  - LiveCodingConsole / EpicWebHelper / UnrealCEFSubProcess
  - UnrealFrontend / SlateViewer / SlateUGS / UnrealVersionSelector
- 31.8 资产管线与其他工具
  - InterchangeWorker / Datasmith Exporters
  - UnrealFileServer / UnrealSwarm / HeadlessChaos / BlankProgram

---

## 附录

### 附录A UE 模块全索引表

| 分类 | 模块名 | 路径 | 核心职责 |
|------|--------|------|----------|
| **核心** | Core | Runtime/Core | 基础类型、容器、数学、HAL、线程、日志 |
| **核心** | CoreUObject | Runtime/CoreUObject | UObject、反射、GC、序列化 |
| **核心** | Engine | Runtime/Engine | World、Actor、Component、主循环 |
| **核心** | ApplicationCore | Runtime/ApplicationCore | 应用程序窗口与平台入口 |
| **渲染** | RHI | Runtime/RHI | 渲染硬件接口抽象 |
| **渲染** | RenderCore | Runtime/RenderCore | 渲染线程、RDG、Shader 基础 |
| **渲染** | Renderer | Runtime/Renderer | 延迟渲染、光照、后处理 |
| **渲染** | D3D12RHI | Runtime/D3D12RHI | Direct3D 12 后端实现 |
| **渲染** | VulkanRHI | Runtime/VulkanRHI | Vulkan 后端实现 |
| **渲染** | NaniteCore | Runtime/NaniteCore | Nanite 虚拟几何体核心 |
| **物理** | PhysicsCore | Runtime/PhysicsCore | 物理引擎抽象接口 |
| **物理** | Chaos | Runtime/Experimental/Chaos | Chaos 物理引擎 |
| **动画** | AnimationCore | Runtime/AnimationCore | 骨骼动画核心数据结构 |
| **动画** | AnimGraphRuntime | Runtime/AnimGraphRuntime | 动画图节点运行时 |
| **AI** | AIModule | Runtime/AIModule | 行为树、黑板、EQS |
| **AI** | NavigationSystem | Runtime/NavigationSystem | 导航网格与寻路 |
| **网络** | Net | Runtime/Net (Sockets) | 底层网络传输 |
| **网络** | NetCore | Runtime/NetCore | 网络核心抽象 |
| **UI** | SlateCore | Runtime/SlateCore | Slate 核心类型与渲染 |
| **UI** | Slate | Runtime/Slate | Slate Widget 库 |
| **UI** | UMG | Runtime/UMG | UMG Widget 与蓝图 UI |
| **音频** | AudioMixer | Runtime/AudioMixer | 音频混合器 |
| **音频** | AudioMixerCore | Runtime/AudioMixerCore | 音频混合器核心 |
| **地形** | Landscape | Runtime/Landscape | 地形系统 |
| **地形** | Foliage | Runtime/Foliage | 植被系统 |
| **资产** | AssetRegistry | Runtime/AssetRegistry | 资产索引与查找 |
| **Sequencer** | MovieScene | Runtime/MovieScene | 过场动画运行时 |
| **输入** | InputCore | Runtime/InputCore | 输入类型定义 |
| **在线** | OnlineSubsystem | Plugins/Online | 在线服务抽象 |
| **编辑器** | UnrealEd | Editor/UnrealEd | 编辑器主模块 |
| **编辑器** | BlueprintGraph | Editor/BlueprintGraph | 蓝图节点图 |
| **编辑器** | Kismet | Editor/Kismet | 蓝图编辑器与编译器 |
| **编辑器** | LevelEditor | Editor/LevelEditor | 关卡编辑器 |
| **编辑器** | PropertyEditor | Editor/PropertyEditor | 属性面板 |
| **编辑器** | ContentBrowser | Editor/ContentBrowser | 内容浏览器 |
| **工具** | UnrealBuildTool | Programs/UnrealBuildTool | 构建系统 (C#) |
| **工具** | UnrealHeaderTool | Programs/UnrealHeaderTool | 反射代码生成 |

### 附录B UE 主循环一帧流程图

```
FEngineLoop::Tick()
│
├── 1. FApp::Tick()                          // 平台消息泵
├── 2. GEngine->Tick()                       // 引擎 Tick
│   ├── World->Tick()                        // 世界 Tick
│   │   ├── Actor->Tick()                    // 逐 Actor Tick
│   │   ├── Component->TickComponent()       // 逐 Component Tick
│   │   └── TimerManager->Tick()             // 定时器
│   ├── NetworkDriver->TickDispatch()        // 网络收包
│   └── NetworkDriver->TickFlush()           // 网络发包
├── 3. FTaskGraphInterface::ProcessUntilIdle()  // 处理 TaskGraph 任务
├── 4. FSlateApplication::Tick()             // UI 更新
├── 5. RHITick()                             // RHI Tick
├── 6. FrameSync()                           // 帧同步
├── 7. FRendererModule::BeginRenderingViewFamily()  // 提交渲染
│   └── ENQUEUE_RENDER_COMMAND                // 渲染命令入队
│       └── [渲染线程]
│           ├── FSceneRenderer::Render()
│           │   ├── InitViews (可见性)
│           │   ├── BasePass (GBuffer)
│           │   ├── Lighting
│           │   ├── Translucency
│           │   └── PostProcess
│           └── RHISubmitCommandLists()       // GPU 提交
└── 8. GC (条件触发)                          // 垃圾回收
```

### 附录C 渲染管线流程图（延迟渲染）

```
┌─────────────┐
│ Scene Setup  │  收集场景代理、灯光、视图信息
└──────┬──────┘
       ▼
┌─────────────┐
│ Visibility  │  视锥剔除 → HZB 遮挡剔除
└──────┬──────┘
       ▼
┌─────────────┐
│ Nanite Cull │  Cluster 剔除 → GPU 光栅化（UE5）
│ & Rasterize │
└──────┬──────┘
       ▼
┌─────────────┐
│ Base Pass   │  输出 GBuffer (Albedo, Normal, Roughness, Metallic...)
└──────┬──────┘
       ▼
┌─────────────┐
│ Shadow Maps │  CSM / Virtual Shadow Maps
└──────┬──────┘
       ▼
┌─────────────┐
│ Lighting    │  直接光 + Lumen GI + Lumen Reflections
└──────┬──────┘
       ▼
┌─────────────┐
│ Translucency│  半透明物体渲染
└──────┬──────┘
       ▼
┌─────────────┐
│ Post Process│  TSR/TAA → Bloom → Tone Map → UI Composite
└──────┬──────┘
       ▼
┌─────────────┐
│ Present     │  最终输出到屏幕
└─────────────┘
```

### 附录D UObject 类层级关系

```
UObjectBase
└── UObjectBaseUtility
    └── UObject
        ├── UField
        │   ├── UStruct
        │   │   ├── UClass          // 类元数据
        │   │   ├── UScriptStruct   // 结构体元数据
        │   │   └── UFunction       // 函数元数据
        │   └── UEnum               // 枚举元数据
        ├── UPackage                 // 资产包
        ├── USubsystem              // 子系统
        ├── UGameInstance
        ├── UWorld
        ├── ULevel
        ├── AActor
        │   ├── APawn
        │   │   └── ACharacter
        │   ├── AController
        │   │   ├── APlayerController
        │   │   └── AAIController
        │   ├── AGameModeBase
        │   ├── AGameStateBase
        │   ├── APlayerState
        │   └── AInfo
        │       ├── AWorldSettings
        │       └── AGameSession
        └── UActorComponent
            ├── USceneComponent
            │   ├── UPrimitiveComponent
            │   │   ├── UStaticMeshComponent
            │   │   ├── USkeletalMeshComponent
            │   │   └── ...
            │   ├── UCameraComponent
            │   └── UAudioComponent
            ├── UMovementComponent
            │   └── UCharacterMovementComponent
            └── UInputComponent
```

---

> **说明**：本大纲基于 UE5 源码结构编写，同时标注了 UE5 新增特性（如 Nanite、Lumen、World Partition、MetaSound、MassAI 等）。各章节将结合关键源码文件进行逐行/逐函数级分析。
