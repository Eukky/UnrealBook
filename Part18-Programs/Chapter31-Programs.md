# 第31章 独立工具程序总览

> **源码路径**：`Engine/Source/Programs/`

UE5 在 `Engine/Source/Programs/` 目录下提供了大量独立可执行工具程序，涵盖着色器编译、光照烘焙、打包分发、构建自动化、崩溃诊断、性能分析、协作工具和编辑器辅助等方面。这些程序作为独立进程运行，与编辑器/游戏解耦，可在 CI/CD 管线或命令行中单独调用。已在前文章节中深入分析的工具（UBT、UHT）此处仅做索引交叉引用。

---

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 31.1 | [Chapter31-1-ShaderLighting.md](Chapter31-1-ShaderLighting.md) | 着色器与光照工具 |
| 31.2 | [Chapter31-2-Packaging.md](Chapter31-2-Packaging.md) | 打包与分发工具 |
| 31.3 | [Chapter31-3-BuildAutomation.md](Chapter31-3-BuildAutomation.md) | 构建自动化与 CI/CD |
| 31.4 | [Chapter31-4-CrashDiagnostics.md](Chapter31-4-CrashDiagnostics.md) | 崩溃报告与诊断 |
| 31.5 | [Chapter31-5-Profiling.md](Chapter31-5-Profiling.md) | 性能分析工具 |
| 31.6 | [Chapter31-6-Collaboration.md](Chapter31-6-Collaboration.md) | 协作与虚拟制片工具 |
| 31.7 | [Chapter31-7-EditorSupport.md](Chapter31-7-EditorSupport.md) | 编辑器辅助工具 |
| 31.8 | [Chapter31-8-PipelineMisc.md](Chapter31-8-PipelineMisc.md) | 资产管线与其他工具 |

---

## 31.1 着色器与光照工具

| 程序 | 路径 | 语言 | 说明 |
|------|------|------|------|
| **ShaderCompileWorker** | `Programs/ShaderCompileWorker/` | C++ | 独立进程并行编译 Shader，编辑器按 CPU 核数启动多个 SCW 实例；XGE 模式下支持 Incredibuild 分布式编译 |
| **UnrealLightmass** | `Programs/UnrealLightmass/` | C++ | CPU 烘焙光照贴图程序，由 Swarm Agent/Coordinator 分布式调度；支持 GI、AO、Volumetric Lightmap |
| **TextureFormatOodle** | `Programs/TextureFormatOodle/` | C++ | Oodle 纹理压缩：BC1-BC7 RDO 优化压缩，配合 Kraken 可减小 PAK 体积约 50% |

### ShaderCompileWorker 工作模型

```
Editor / Cook 进程
    │
    ├── SCW #1 ──→ 编译一批 Shader Permutation
    ├── SCW #2 ──→ 编译一批 Shader Permutation
    ├── SCW #3 ──→ ...
    └── SCW #N ──→ ...（N = CPU 核数）
         │
    XGE 模式 ──→ XGEControlWorker.exe (SCW 副本) ──→ Incredibuild 远程分发
```

### UnrealLightmass 分布式架构

```
编辑器 ──→ Swarm Coordinator ──→ Swarm Agent #1 ──→ UnrealLightmass.exe (本地)
                                 Swarm Agent #2 ──→ UnrealLightmass.exe (远程)
                                 Swarm Agent #N ──→ ...
                                       │
                                  结果合并回编辑器
```

---

## 31.2 打包与分发工具

| 程序 | 路径 | 语言 | 说明 |
|------|------|------|------|
| **UnrealPak** | `Programs/UnrealPak/` | C++ | 创建/解压/管理 `.pak` 文件：压缩、索引加密、数字签名、补丁 PAK |
| **BuildPatchTool** | `Programs/BuildPatchTool/` | C++ | Epic Games Store 分块补丁工具：增量更新、上传构建产物 |
| **BootstrapPackagedGame** | `Programs/Windows/BootstrapPackagedGame/` | C++ | Windows 打包游戏引导程序：自动安装 DirectX/C++ 运行时，启动游戏主程序 |

### 打包流程中的工具链

```
Cook (UAT 驱动)
    │
    ▼
UnrealPak  ──→  .pak 文件（压缩 + 可选加密）
    │
    ▼
BootstrapPackagedGame.exe (Windows)  ──→  安装前置依赖 → 启动游戏
    │
    ▼
BuildPatchTool  ──→  生成分块补丁上传至 CDN
```

---

## 31.3 构建自动化与 CI/CD

| 程序 | 路径 | 语言 | 说明 |
|------|------|------|------|
| **AutomationTool (UAT)** | `Programs/AutomationTool/` | C# | 自动化脚本宿主：构建、Cook、打包、测试、部署的统一入口（`RunUAT.bat`） |
| **Horde** | `Programs/Horde/` | C# | Epic 原生 CI/CD 平台：Job 调度、分布式构建、产物存储（UE 5.4+） |
| ├ Horde.Server | `Programs/Horde/Horde.Server/` | C# | 调度服务器：Job 管理、内容寻址存储 |
| └ Horde.Agent | `Programs/Horde/Horde.Agent/` | C# | 构建代理：执行 Horde 分配的 Job |
| **UBA (UnrealBuildAccelerator)** | `Programs/UnrealBuildAccelerator/` | C++ | 分布式编译加速：虚拟化编译器进程远程执行，类似 Incredibuild（UE 5.4+） |
| ├ UbaCli | `Programs/UnrealBuildAccelerator/UbaCli/` | C++ | 命令行客户端 |
| ├ UbaHost | `Programs/UnrealBuildAccelerator/UbaHost/` | C++ | 远程执行宿主守护进程 |
| └ UbaVisualizer | `Programs/UnrealBuildAccelerator/UbaVisualizer/` | C++ | 分布式构建可视化监控 |
| **Turnkey** | `Programs/AutomationTool/Turnkey/` | C# (UAT 脚本) | 平台 SDK 自动安装与管理，设备控制 |

### 构建自动化全景

```
开发者 / CI 服务器
    │
    ▼
RunUAT.bat ──→ AutomationTool
    │
    ├── BuildCookRun  ──→ UBT (编译) → Cook (烹饪资产) → Stage → Package
    ├── BuildGraph    ──→ 声明式构建图，多步骤并行调度
    └── Turnkey       ──→ 平台 SDK 下载与安装
         │
    Horde Server ──→ 分配 Job 至多个 Horde Agent
         │
    UBA ──→ 编译器进程远程分发（加速 C++ 编译 & Shader 编译）
```

---

## 31.4 崩溃报告与诊断

| 程序 | 路径 | 语言 | 说明 |
|------|------|------|------|
| **CrashReportClient** | `Programs/CrashReportClient/` | C++ | 崩溃上报客户端：捕获崩溃、显示用户对话框、提交至配置服务器（支持 BugSplat/Sentry 重定向） |
| **CrashReportClientEditor** | 同上（不同 Build Target） | C++ | 编辑器专用崩溃报告变体 |
| **MinidumpDiagnostics** | `Programs/CrashReporter/MinidumpDiagnostics/` | C++ | Windows Minidump 分析：从 .dmp 提取调用栈与符号信息 |
| **SymbolDebugger** | `Programs/SymbolDebugger/` | C++ | PDB 符号匹配验证工具，诊断崩溃报告符号化问题 |
| **UnrealWatchdog** | `Programs/UnrealWatchdog/` | C++ | 进程监控守护程序：检测编辑器无响应/挂起，触发崩溃报告或强制终止 |

### 崩溃处理流程

```
UE5 进程崩溃
    │
    ▼
CrashReportClient ──→ 收集 Minidump + 日志 + 用户注释
    │
    ▼
DataRouter (服务器) ──→ 存储崩溃数据
    │
    ▼
MinidumpDiagnostics ──→ 离线符号化分析（PDB 匹配）
```

---

## 31.5 性能分析工具

| 程序 | 路径 | 语言 | 说明 |
|------|------|------|------|
| **UnrealInsights** | `Programs/UnrealInsights/` | C++ | Trace 分析前端 GUI：Session Browser、Timing Insights、Asset Loading Insights、Cooking Insights |
| **UnrealTraceServer** | `Programs/UnrealTraceServer/` | C++ | 后台 Trace 录制守护进程：端口 1981 监听，自动随编辑器启动（UE 5.3+），存储 `.utrace` 文件 |

> **交叉引用**：→ **第28章 28.1** 详细分析了 Unreal Insights 的 Trace 系统设计。

### Insights 架构

```
UE5 进程 (Game/Editor)
    │
    ├── Trace Channel: CPU Timing
    ├── Trace Channel: GPU Timing
    ├── Trace Channel: Memory
    ├── Trace Channel: Asset Loading
    └── Trace Channel: ...
         │
         ▼ (Port 1981)
UnrealTraceServer ──→ .utrace 文件
         │
         ▼
UnrealInsights (GUI) ──→ 时间线分析、火焰图、统计面板
```

---

## 31.6 协作与虚拟制片工具

| 程序 | 路径 | 语言 | 说明 |
|------|------|------|------|
| **UnrealMultiUserServer** | `Programs/UnrealMultiUserServer/` | C++ | Concert 多人协作编辑服务器（命令行版） |
| **UnrealMultiUserSlateServer** | `Programs/UnrealMultiUserSlateServer/` | C++ | Concert 协作服务器（GUI 版，Slate 界面监控会话状态） |
| **UnrealRecoverySvc** | `Programs/UnrealRecoverySvc/` | C++ | Concert 会话恢复服务，处理协作编辑中断场景 |
| **SwitchboardListener** | `Programs/SwitchboardListener/` | C++ | TCP 设备监听：与 Switchboard (Python) 通信，远程启动 UE5、同步设备状态 |

### Multi-User Editing 架构

```
UE Editor #1 (Concert Client) ──┐
UE Editor #2 (Concert Client) ──┤──→ UnrealMultiUserServer (Concert Server)
UE Editor #3 (Concert Client) ──┘         │
                                    事务同步（Actor 修改、关卡编辑）
                                         │
                                    UnrealRecoverySvc ← 会话中断恢复
```

---

## 31.7 编辑器辅助工具

| 程序 | 路径 | 语言 | 说明 |
|------|------|------|------|
| **LiveCodingConsole** | `Programs/LiveCodingConsole/` | C++ | Live Coding 编译控制台：Ctrl+Alt+F11 触发 C++ 热重载时显示编译输出 |
| **EpicWebHelper** | `Programs/EpicWebHelper/` | C++ | 编辑器端 CEF（Chromium Embedded Framework）辅助进程 |
| **UnrealCEFSubProcess** | `Programs/UnrealCEFSubProcess/` | C++ | 运行时 CEF 子进程：WebBrowserWidget 渲染 |
| **UnrealFrontend** | `Programs/UnrealFrontend/` | C++ | 独立 GUI 前端：会话启动、Profiling、自动化、设备管理 |
| **SlateViewer** | `Programs/SlateViewer/` | C++ | Slate Widget 测试查看器，脱离编辑器调试 UI 控件 |
| **SlateUGS** | `Programs/SlateUGS/` | C# | UnrealGameSync：Perforce 同步管理工具（Slate 前端） |
| **UnrealVersionSelector** | `Programs/UnrealVersionSelector/` | C++ | 引擎版本关联：.uproject 文件注册、"Generate Project Files" 入口 |

---

## 31.8 资产管线与其他工具

| 程序 | 路径 | 语言 | 说明 |
|------|------|------|------|
| **InterchangeWorker** | `Programs/InterchangeWorker/` | C++ | Interchange 导入导出外部进程 Worker，避免阻塞编辑器主线程 |
| **Datasmith Exporters** | `Programs/Enterprise/Datasmith/` | C++ | DCC 工具导出器源码：SketchUp Ruby/SolidWorks 各版本 |
| **UnrealFileServer** | `Programs/UnrealFileServer/` | C++ | 开发用网络文件服务器：向主机/移动端设备流送 Cook 内容 |
| **UnrealSwarm** | `Programs/UnrealSwarm/` | C# | Lightmass 分布式烘焙的 Agent/Coordinator |
| **UnrealObjectPtrTool** | `Programs/UnrealObjectPtrTool/` | C++ | UE4→UE5 迁移工具：UObject 原始指针批量转换为 `TObjectPtr<>` |
| **UnrealLaunchDaemon** | `Programs/UnrealLaunchDaemon/` | C++ | iOS 部署辅助守护进程 |
| **HeadlessChaos** | `Programs/HeadlessChaos/` | C++ | Chaos 物理无头测试器（gtest），脱离编辑器测试物理系统 |
| **BlankProgram** | `Programs/BlankProgram/` | C++ | 最小模板程序，创建自定义独立工具的起点 |
| **TestPAL** | `Programs/TestPAL/` | C++ | 平台抽象层测试程序 |
| **DotNETCommon** | `Programs/DotNETCommon/` | C# | 共享 .NET 工具库（UBT、UAT、Horde 等公用） |

---

## 附录：已在其他章节详细分析的程序交叉索引

| 程序 | 详细分析章节 |
|------|-------------|
| UnrealBuildTool (UBT) | 第1章（Part01-BuildSystem） |
| UnrealHeaderTool (UHT) | 第2章（Part01-BuildSystem） |
| Unreal Insights (Trace 系统设计) | 第28章 28.1（Part16-DebugPerf） |

---

## 附录：Programs 目录分类总览

```
Engine/Source/Programs/
├── 构建系统
│   ├── UnrealBuildTool/        (C#)  → 第1章
│   ├── UnrealHeaderTool/       (C++) → 第2章
│   ├── AutomationTool/         (C#)  含 Turnkey、BuildGraph
│   ├── Horde/                  (C#)  Server + Agent
│   └── UnrealBuildAccelerator/ (C++) 分布式编译
│
├── 着色器与光照
│   ├── ShaderCompileWorker/    (C++)
│   ├── UnrealLightmass/        (C++)
│   └── TextureFormatOodle/     (C++)
│
├── 打包与分发
│   ├── UnrealPak/              (C++)
│   ├── BuildPatchTool/         (C++)
│   └── BootstrapPackagedGame/  (C++) Windows 专用
│
├── 崩溃与监控
│   ├── CrashReportClient/      (C++)
│   ├── MinidumpDiagnostics/    (C++)
│   ├── SymbolDebugger/         (C++)
│   └── UnrealWatchdog/         (C++)
│
├── 性能分析
│   ├── UnrealInsights/         (C++) → 第28章
│   └── UnrealTraceServer/      (C++)
│
├── 协作与虚拟制片
│   ├── UnrealMultiUserServer/  (C++)
│   ├── UnrealMultiUserSlateServer/ (C++)
│   ├── UnrealRecoverySvc/      (C++)
│   └── SwitchboardListener/    (C++)
│
├── 编辑器辅助
│   ├── LiveCodingConsole/      (C++)
│   ├── EpicWebHelper/          (C++)
│   ├── UnrealCEFSubProcess/    (C++)
│   ├── UnrealFrontend/         (C++)
│   ├── SlateViewer/            (C++)
│   ├── SlateUGS/               (C#)
│   └── UnrealVersionSelector/  (C++)
│
├── 资产管线
│   ├── InterchangeWorker/      (C++)
│   ├── Enterprise/Datasmith/   (C++) 各 DCC 导出器
│   └── UnrealFileServer/       (C++)
│
├── 测试
│   ├── HeadlessChaos/          (C++)
│   ├── TestPAL/                (C++)
│   └── BlankProgram/           (C++) 模板
│
├── 迁移工具
│   └── UnrealObjectPtrTool/    (C++)
│
├── 平台工具
│   └── UnrealLaunchDaemon/     (C++) iOS
│
└── 共享基础设施
    ├── DotNETCommon/            (C#)
    ├── Shared/EpicGames.*/     (C#)
    └── UnrealSwarm/            (C#) Lightmass 分布式
```
