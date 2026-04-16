# 第30章 引擎内置插件总览

> **源码路径**：`Engine/Plugins/`

UE5 采用高度模块化的插件架构，大量引擎功能以插件形式提供，可按需启用/禁用。本章对 `Engine/Plugins/` 目录下的核心内置插件进行分类梳理，涵盖在线服务、虚拟制片、媒体流送、数据交换、Gameplay 框架、几何建模、开发者工具和过场动画等八大类别。已在前文章节中深入分析的插件（如 Niagara、GAS、Enhanced Input 等）此处仅做索引交叉引用。

---

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 30.1 | [Chapter30-1-OnlinePlugins.md](Chapter30-1-OnlinePlugins.md) | Online 与网络服务插件 |
| 30.2 | [Chapter30-2-VirtualProduction.md](Chapter30-2-VirtualProduction.md) | 虚拟制片插件 |
| 30.3 | [Chapter30-3-MediaStreaming.md](Chapter30-3-MediaStreaming.md) | 媒体与流送插件 |
| 30.4 | [Chapter30-4-DataExchange.md](Chapter30-4-DataExchange.md) | 数据交换与导入导出插件 |
| 30.5 | [Chapter30-5-GameplayPlugins.md](Chapter30-5-GameplayPlugins.md) | Gameplay 框架插件 |
| 30.6 | [Chapter30-6-GeometryProcedural.md](Chapter30-6-GeometryProcedural.md) | 几何建模与程序化生成插件 |
| 30.7 | [Chapter30-7-DeveloperTools.md](Chapter30-7-DeveloperTools.md) | 开发者工具插件 |
| 30.8 | [Chapter30-8-SequencerCinematics.md](Chapter30-8-SequencerCinematics.md) | Sequencer 与过场动画插件 |

---

## 30.1 Online 与网络服务插件

UE5 提供两套在线服务抽象：**传统 OnlineSubsystem** 和 **现代 OnlineServices**（UE 5.1+），覆盖会话管理、匹配、好友、成就、排行榜等功能。

| 插件 | 路径 | 说明 |
|------|------|------|
| **OnlineSubsystem** | `Plugins/Online/OnlineSubsystem/` | 传统在线服务抽象层，`IOnlineSubsystem` 统一接口 |
| **OnlineSubsystemNull** | `Plugins/Online/OnlineSubsystemNull/` | 空实现，用于 LAN 测试 |
| **OnlineSubsystemSteam** | `Plugins/Online/OnlineSubsystemSteam/` | Steamworks SDK 集成（会话、好友、成就、语音） |
| **OnlineSubsystemEOS** | `Plugins/Online/OnlineSubsystemEOS/` | Epic Online Services 集成（跨平台匹配、认证、反作弊） |
| **OnlineSubsystemUtils** | `Plugins/Online/OnlineSubsystemUtils/` | 蓝图工具节点、OnlineBeacon 轻量连接 |
| **OnlineServices** | `Plugins/Online/OnlineServices/` | **UE5 新一代在线服务框架**，`TOnlineResult<>` 异步 API，更清晰的错误处理 |
| OnlineServicesNull | `Plugins/Online/OnlineServicesNull/` | OnlineServices 空实现 |
| OnlineServicesEOS | `Plugins/Online/OnlineServicesEOS/` | OnlineServices 的 EOS 后端 |
| **OnlineFramework** | `Plugins/Online/OnlineFramework/` | 高级在线服务：HotFix、Lobby、Party、QoS、Rejoin 等 |

### 架构对比

```
传统 (Legacy):  Game → IOnlineSubsystem → OnlineSubsystemSteam / EOS / Null
新一代 (Modern): Game → IOnlineServices → OnlineServicesEOS / OnlineServicesNull
```

---

## 30.2 虚拟制片插件

UE5 是影视虚拟制片的核心引擎，提供了完整的 VP（Virtual Production）插件生态。

| 插件 | 路径 | 说明 |
|------|------|------|
| **nDisplay** | `Plugins/Runtime/nDisplay/` | 多屏/LED 墙渲染，ICVFX（镜内视效），视锥追踪，Light Card |
| **Composure** | `Plugins/Compositing/Composure/` | 实时合成框架，Chroma Key、Garbage Matte、色彩校正 |
| **Live Link** | `Plugins/Animation/LiveLink/` | 实时数据流协议，连接动捕（OptiTrack/Vicon/Xsens）、面捕（ARKit）、摄像机追踪 |
| **Take Recorder** | `Plugins/VirtualProduction/Takes/` | 将 Live Link 数据、游戏操作录制为 Sequencer 序列 |
| **Virtual Camera (VCam)** | `Plugins/VirtualProduction/VirtualCamera/` | iPad/设备操控虚拟摄像机，Unreal Stage App |
| **DMX** | `Plugins/VirtualProduction/DMX/` | 灯光控制：sACN/Art-Net 协议，GDTF/MVR 合规 |
| **Remote Control** | `Plugins/VirtualProduction/RemoteControl/` | OSC/MIDI/DMX/HTTP/WebSocket 远程参数控制 |
| **Switchboard** | `Plugins/VirtualProduction/Switchboard/` | Python 多机中控：管理多 UE5 实例的启动、同步、录制 |
| **Stage Monitor** | `Plugins/VirtualProduction/StageMonitoring/` | 多机状态监控、时间码同步诊断 |
| **Camera Calibration** | `Plugins/VirtualProduction/CameraCalibration/` | 镜头畸变校准，CG/实拍镜头匹配 |

### nDisplay 核心工作流

```
多机渲染 ──→ nDisplay Cluster ──→ LED Wall / 投影
                │
                ├── Inner Frustum (镜内追踪摄像机)
                ├── Outer Frustum (LED 墙背景)
                ├── Light Cards (虚拟补光)
                └── Color Correction Volumes
```

---

## 30.3 媒体与流送插件

| 插件 | 路径 | 说明 |
|------|------|------|
| **Media Framework** | `Plugins/Media/` | 核心媒体框架：MediaSource、MediaPlayer、MediaTexture、MediaSoundComponent |
| **ElectraPlayer** | `Plugins/Media/ElectraPlayer/` | UE5 跨平台媒体播放器，支持 HLS 自适应码率流 |
| **WmfMedia** | `Plugins/Media/WmfMedia/` | Windows Media Foundation 后端 |
| **AvfMedia** | `Plugins/Media/AvfMedia/` | Apple AVFoundation 后端 |
| **AndroidMedia** | `Plugins/Media/AndroidMedia/` | Android MediaCodec 后端 |
| **ImgMedia** | `Plugins/Media/ImgMedia/` | EXR/PNG/JPG 图像序列播放器（虚拟制片 VFX 合板） |
| **Pixel Streaming** | `Plugins/Media/PixelStreaming/` | WebRTC 视频流推送至浏览器，支持云渲染 |

### Pixel Streaming 架构

```
UE5 应用 (Encoder) ──WebRTC──→ Signaling Server ──→ Web Browser (Decoder/Input)
                                     │
                               TURN/STUN Server
```

---

## 30.4 数据交换与导入导出插件

| 插件 | 路径 | 说明 |
|------|------|------|
| **Interchange Framework** | `Plugins/Interchange/` | UE5 新一代统一导入导出管线（替代 FBX Importer），支持 FBX/glTF/OBJ |
| **Datasmith** | `Plugins/Enterprise/DatasmithImporter/` | CAD/BIM 导入：STEP、CATIA、NX、SolidWorks、Revit、IFC 等 25+ 格式 |
| **USD Importer** | `Plugins/Importers/USDImporter/` | Pixar USD 支持：.usd/.usda/.usdc/.usdz，层级组合与变体 |
| **glTF Exporter** | `Plugins/Enterprise/GLTFExporter/` | 导出 UE5 场景为 glTF 2.0 格式（Web/AR 标准格式） |
| **Alembic Importer** | `Plugins/Importers/AlembicImporter/` | Alembic (.abc) 导入：顶点动画缓存、流体/布料模拟数据 |

### Interchange 管线流程

```
源文件 (FBX/glTF/OBJ)
    │
    ▼
Interchange Translator  ← 可扩展的格式解析器
    │
    ▼
Interchange Node Graph  ← 中间表示（与格式无关）
    │
    ▼
Interchange Factory     ← 创建 UE5 资产（UStaticMesh/UTexture/...）
    │
    ▼
UAsset
```

---

## 30.5 Gameplay 框架插件

| 插件 | 路径 | 说明 | 交叉引用 |
|------|------|------|----------|
| **GameplayAbilities (GAS)** | `Plugins/Runtime/GameplayAbilities/` | 技能与属性系统 | → **第21章** |
| **Enhanced Input** | `Plugins/EnhancedInput/` | 增强输入系统 | → **第22章** |
| **GameFeatures** | `Plugins/Runtime/GameFeatures/` | **模块化游戏功能加载框架**，运行时启用/禁用功能模块 |  |
| **ModularGameplay** | `Plugins/Runtime/ModularGameplay/` | 模块化角色基类，支持组件注入 |  |
| **StateTree** | `Plugins/Runtime/StateTree/` | **层级状态机**：结合行为树选择器与状态机转换，Epic 推荐 |  |
| **SmartObjects** | `Plugins/Runtime/SmartObjects/` | 世界交互点：座椅、掩体、工作台等可被 AI 发现与占用 |  |
| **MassGameplay** | `Plugins/Runtime/MassGameplay/` | MassEntity 上层 Gameplay：运动/表示/信号/生成 | → **第12章 12.7** |
| **ReplicationGraph** | `Plugins/Runtime/ReplicationGraph/` | 空间分区网络复制优化（Fortnite 使用） | → **第13章 13.7** |
| **SignificanceManager** | `Plugins/Runtime/SignificanceManager/` | 对象重要性评估框架，用于 LOD/Tick 频率优化 |  |
| **CommonUI** | `Plugins/Runtime/CommonUI/` | 跨平台 UI 框架 | → **第15章 15.7** |

### GameFeatures 架构

```
GameFeatureData (资产)
    │
    ├── GameFeatureAction_AddComponents     → 向 Actor 注入组件
    ├── GameFeatureAction_AddAbilities      → 注入 GAS 能力
    ├── GameFeatureAction_AddInputMapping   → 注入输入映射
    ├── GameFeatureAction_AddWorldSystem    → 注入 World Subsystem
    └── GameFeatureAction_AddSpawnedActors  → 注入关卡 Actor

运行时可加载/卸载 → DLC、赛季内容、游戏模式热插拔
```

### StateTree vs 行为树

```
行为树 (BT)：自顶向下选择器/序列，适合复杂 AI 决策
StateTree：  层级状态机 + 选择器混合，轻量高性能，适合通用状态逻辑
             └── 支持 MassEntity 大规模 AI、Gameplay 逻辑、UI 状态
```

---

## 30.6 几何建模与程序化生成插件

| 插件 | 路径 | 说明 | 交叉引用 |
|------|------|------|----------|
| **PCG Framework** | `Plugins/PCG/` | 程序化内容生成（散布、规则、子图） | → **第18章 18.5** |
| **Niagara** | `Plugins/FX/Niagara/` | 粒子系统 | → **第17章** |
| **GeometryScripting** | `Plugins/Runtime/GeometryScripting/` | 蓝图/Python 可访问的网格生成与操作库（UDynamicMesh） |  |
| **MeshModelingToolset** | `Plugins/Runtime/MeshModelingToolset/` | 编辑器内建模模式：PolyEdit、布尔运算、雕刻、UV |  |
| **GeometryProcessing** | `Plugins/Runtime/GeometryProcessing/` | 底层网格算法库：布尔、重网格化、简化、参数化 |  |
| **ProceduralMeshComponent** | `Plugins/Runtime/ProceduralMeshComponent/` | 轻量运行时程序化网格组件 |  |
| **Water** | `Plugins/Runtime/Water/` | 水体系统：海洋/湖泊/河流、样条水面、浮力、地形雕刻 |  |
| **Text3D** | `Plugins/Runtime/Text3D/` | 从 TrueType/OpenType 字体生成 3D 文字网格 |  |
| **Paper2D** | `Plugins/2D/Paper2D/` | 2D 游戏框架：Sprite、Flipbook、TileMap |  |

### GeometryScript 工作流

```
Blueprint / Python
    │
    ▼
UDynamicMesh API  ← 布尔运算、Remesh、简化、UV 生成
    │
    ▼
AGeneratedDynamicMeshActor  ← 编辑器内实时预览
    │
    ▼
StaticMesh / ProceduralMesh  ← 最终输出
```

---

## 30.7 开发者工具插件

| 插件 | 路径 | 说明 |
|------|------|------|
| **PythonScriptPlugin** | `Plugins/Scripting/PythonScriptPlugin/` | 内嵌 Python 3 解释器，`unreal` 模块访问引擎 API |
| **EditorScriptingUtilities** | `Plugins/Scripting/EditorScriptingUtilities/` | 便捷蓝图/Python 编辑器操作 API |
| **Multi-User Editing (Concert)** | `Plugins/Developer/Concert/` | 多人协作编辑：实时同步关卡修改 |
| **Asset Validation** | `Plugins/Editor/AssetValidation/` | 资产质量校验规则框架（命名、材质复杂度、纹理尺寸） |
| **Functional Testing** | `Plugins/Tests/FunctionalTestingEditor/` | 关卡级功能测试（AFunctionalTest Actor） |
| **GeoReferencing** | `Plugins/Runtime/GeoReferencing/` | UE5 坐标 ↔ 地理坐标（WGS84/UTM）转换 |
| **OSC** | `Plugins/Runtime/OSC/` | Open Sound Control 协议，与外部应用双向通信 |
| **AudioModulation** | `Plugins/Runtime/AudioModulation/` | 音频控制总线与运行时混音参数 |
| **Dataflow** | `Plugins/Experimental/Dataflow/` | Chaos 物理节点图编辑框架（破碎图案、布料配置） |
| **ChaosCaching** | `Plugins/Experimental/ChaosCaching/` | 物理模拟录制与回放（确定性破坏重播） |

---

## 30.8 Sequencer 与过场动画插件

| 插件 | 路径 | 说明 |
|------|------|------|
| **MovieScene (Sequencer Runtime)** | `Plugins/MovieScene/` | Sequencer 核心运行时：UMovieScene、Track、Section、EvaluationTemplate |
| **LevelSequenceEditor** | `Plugins/MovieScene/LevelSequenceEditor/` | Sequencer 编辑器界面 |
| **Movie Render Queue (MRQ)** | `Plugins/MovieScene/MovieRenderPipeline/` | 高品质离线渲染管线：多采样抗锯齿、分 Pass 输出、EXR/PNG |
| **SequencerScripting** | `Plugins/MovieScene/SequencerScripting/` | 蓝图/Python API 程序化创建与编辑 Sequencer 序列 |

### Movie Render Queue 管线

```
Sequencer Sequence
    │
    ▼
MRQ Job ──→ 逐帧渲染
    │         ├── 多采样累积（抗锯齿/运动模糊/降噪）
    │         ├── 分 Pass 输出（Beauty/Depth/Normal/ObjectID）
    │         └── CVar 覆盖（每镜头独立画质设置）
    ▼
输出格式：EXR / PNG / AVI / ProRes
```

---

## 附录：已在其他章节详细分析的插件交叉索引

| 插件 | 详细分析章节 |
|------|-------------|
| Niagara | 第17章（Part10-VFX） |
| Gameplay Abilities (GAS) | 第21章（Part13-Gameplay） |
| Enhanced Input | 第22章（Part13-Gameplay） |
| CommonUI | 第15章 15.7（Part08-UI） |
| Chaos Physics 核心 | 第10章（Part04-Physics） |
| Control Rig | 第11章 11.10（Part05-Animation） |
| PCG | 第18章 18.5（Part11-WorldBuilding） |
| MassAI / MassEntity | 第12章 12.7（Part06-AI） |
| MetaSound | 第16章 16.6（Part09-Audio） |
| Automation Testing | 第28章 28.5（Part16-DebugPerf） |
