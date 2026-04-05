# 第5.2节 主循环：FEngineLoop::Tick() 逐帧分析

> **源码路径**：`Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp`
> **辅助文件**：`UnrealEngine.cpp`、`EngineLoop.h`

## 5.2.1 概述

`FEngineLoop::Tick()` 是 Unreal Engine 每帧执行的核心函数。它协调所有子系统的更新——从输入处理到物理模拟，从世界Tick到渲染提交。理解这个函数的执行顺序对游戏开发中的时序问题排查至关重要。

## 5.2.2 FEngineLoop 生命周期

```
程序入口 (main / WinMain)
  │
  ├── GEngineLoop.PreInit(CmdLine)
  │     低级初始化、模块加载、引擎创建
  │
  ├── GEngineLoop.Init()
  │     引擎启动、首地图加载
  │
  ├── while (!GIsRequestingExit)        ← 主循环
  │   {
  │       GEngineLoop.Tick();           ← 每帧调用
  │   }
  │
  └── GEngineLoop.Exit()
        清理与关闭
```

## 5.2.3 FEngineLoop::Tick() 逐步分解

```cpp
void FEngineLoop::Tick()
{
    // ===== 阶段0: 帧开始 =====
    // 更新时间、计算DeltaTime
    GEngine->UpdateTimeAndHandleMaxTickRate();
    float DeltaTime = FApp::GetDeltaTime();

    // ===== 阶段1: 输入处理 =====
    // 平台消息泵（Windows消息循环等）
    FPlatformApplicationMisc::PumpMessages(true);
    // Slate 输入处理
    FSlateApplication::Get().PollGameDeviceState();
    FSlateApplication::Get().TickPlatform(DeltaTime);

    // ===== 阶段2: 引擎Tick =====
    GEngine->Tick(DeltaTime, bIdleMode);

    // ===== 阶段3: Slate UI Tick =====
    FSlateApplication::Get().Tick();

    // ===== 阶段4: RHI帧结束 =====
    // 提交渲染命令到GPU
    FFrameEndSync::Sync();
    RHITick(DeltaTime);

    // ===== 阶段5: 帧结束处理 =====
    // 增量GC清理
    IncrementalPurgeGarbage(true, MaxPurgeTime);
    // 帧统计
    GEngine->SetAverageUnitTimes(DeltaTime);
}
```

## 5.2.4 GEngine->Tick() 内部详解

```
UEngine::Tick(DeltaTime, bIdleMode)
│
├── 1. 更新 Subsystems
│     GEngine->GetEngineSubsystemArray() → 各子系统Tick
│
├── 2. 遍历所有 WorldContext
│     for (FWorldContext& Context : WorldList)
│     {
│         UWorld* World = Context.World();
│
│         ├── 3. 处理待定地图切换
│         │     if (Context.TravelURL.Len() > 0)
│         │         Browse(Context, ...);
│         │
│         ├── 4. World Tick
│         │     World->Tick(LEVELTICK_All, DeltaTime);
│         │     │
│         │     ├── 4a. Tick Group: TG_PrePhysics
│         │     │     所有 bTickInPrePhysics 的Actor/Component
│         │     │
│         │     ├── 4b. 物理模拟
│         │     │     PhysicsScene->StartFrame()
│         │     │     PhysicsScene->EndFrame()
│         │     │
│         │     ├── 4c. Tick Group: TG_DuringPhysics
│         │     │
│         │     ├── 4d. Tick Group: TG_PostPhysics
│         │     │     所有 bTickInPostPhysics 的Actor/Component
│         │     │
│         │     ├── 4e. Tick Group: TG_PostUpdateWork
│         │     │     最终更新（相机、后处理等）
│         │     │
│         │     └── 4f. 延迟操作
│         │           处理 LatentActions、Timers
│         │
│         ├── 5. 更新关卡流送
│         │     World->UpdateLevelStreaming();
│         │
│         └── 6. 场景渲染
│               GameViewport->Draw();
│     }
│
└── 7. 网络Tick
      for (World : Worlds)
          World->GetNetDriver()->TickFlush(DeltaTime);
```

## 5.2.5 每帧时间线（完整版）

```
时间 ──────────────────────────────────────────────────────────►
│
├─ 帧开始                                                帧结束
│  │                                                      │
│  ├── 平台消息泵 (Windows/Mac/Linux事件)                    │
│  │                                                      │
│  ├── 输入更新 (键盘/鼠标/手柄)                             │
│  │                                                      │
│  ├── TG_PrePhysics Tick                                 │
│  │   ├── PlayerController::ProcessInput()               │
│  │   ├── MovementComponent::TickComponent()             │
│  │   └── AI/Behavior Tree Tick                         │
│  │                                                      │
│  ├── 物理模拟 (Chaos/PhysX)                              │
│  │   ├── 碰撞检测                                       │
│  │   ├── 约束求解                                       │
│  │   └── 刚体积分                                       │
│  │                                                      │
│  ├── TG_DuringPhysics Tick                              │
│  │                                                      │
│  ├── TG_PostPhysics Tick                                │
│  │   ├── 动画更新                                       │
│  │   └── 物理后处理                                     │
│  │                                                      │
│  ├── TG_PostUpdateWork                                  │
│  │   ├── 相机更新                                       │
│  │   ├── 粒子系统                                       │
│  │   └── HUD更新                                       │
│  │                                                      │
│  ├── Latent Actions / Timers                            │
│  │                                                      │
│  ├── 关卡流送更新                                       │
│  │                                                      │
│  ├── 渲染场景 → 提交到GPU                                │
│  │                                                      │
│  ├── Slate UI 渲染                                      │
│  │                                                      │
│  ├── 增量GC                                             │
│  │                                                      │
│  └── 帧同步 (等待GPU / VSync)                            │
│                                                         │
```

## 5.2.6 帧率控制

### MaxFPS 与 VSync

```cpp
void UEngine::UpdateTimeAndHandleMaxTickRate()
{
    // 计算目标帧时间
    float MaxTickRate = GetMaxTickRate(DeltaTime, bAllowFrameRateSmoothing);

    if (MaxTickRate > 0)
    {
        float TargetFrameTime = 1.0f / MaxTickRate;
        float CurrentFrameTime = FPlatformTime::Seconds() - LastTickTime;

        // 如果当前帧太快，等待
        if (CurrentFrameTime < TargetFrameTime)
        {
            float WaitTime = TargetFrameTime - CurrentFrameTime;
            FPlatformProcess::Sleep(WaitTime);
        }
    }

    // 更新 DeltaTime
    double CurrentTime = FPlatformTime::Seconds();
    FApp::SetDeltaTime(CurrentTime - LastTickTime);
    LastTickTime = CurrentTime;
}
```

### FixedTimeStep vs VariableTimeStep

```
Variable TimeStep (默认):
  帧1: DeltaTime = 0.016s (60fps)
  帧2: DeltaTime = 0.020s (50fps)
  帧3: DeltaTime = 0.033s (30fps)
  每帧DeltaTime不同，物理和逻辑需要处理可变时间步长

Fixed TimeStep:
  帧1: DeltaTime = 0.016s (固定)
  帧2: DeltaTime = 0.016s (固定)
  帧3: DeltaTime = 0.016s (固定)
  如果实际帧时间 > 固定步长，可能"欠帧"
  如果实际帧时间 < 固定步长，会等待
```

```cpp
// 配置固定帧率
// DefaultEngine.ini
[/Script/Engine.Engine]
bUseFixedFrameRate=true
FixedFrameRate=60.0

// 或运行时设置
GEngine->bUseFixedFrameRate = true;
GEngine->FixedFrameRate = 60.0f;

// 物理子步进（独立于渲染帧率）
[/Script/Engine.PhysicsSettings]
bSubstepping=true
MaxSubstepDeltaTime=0.016667   // 60Hz物理
MaxSubsteps=6
```

## 5.2.7 FEngineLoop::PreInit 详解

```
FEngineLoop::PreInit(CmdLine)
│
├── 低级初始化
│   ├── FPlatformMisc::PlatformPreInit()
│   ├── FMemory::GCreateMalloc()             // 内存分配器
│   ├── FPlatformTime::InitTiming()          // 高精度计时器
│   └── FTaskGraphInterface::Startup()       // 任务图线程池
│
├── 文件系统
│   ├── FPlatformFileManager 初始化
│   └── 挂载 Pak 文件
│
├── 配置加载
│   ├── GConfig 初始化
│   └── 读取 DefaultEngine.ini 等
│
├── 模块加载
│   ├── "Core" 模块
│   ├── "CoreUObject" 模块
│   ├── "Engine" 模块
│   ├── "Renderer" 模块
│   └── 项目/插件模块
│
├── RHI 初始化
│   └── 创建渲染设备 (D3D12/Vulkan/Metal)
│
├── 引擎对象创建
│   ├── GEngine = NewObject<UEngine>(EngineClass)
│   └── GEngine->Init(this)
│
└── 全局对象处理
      ProcessNewlyLoadedUObjects()
```

## 5.2.8 DeltaTime 的传播

```cpp
// DeltaTime 从引擎传递到各个子系统:

FApp::SetDeltaTime(RealDelta);

// World Tick 使用可能被修改的 DeltaTime
UWorld::Tick(LEVELTICK_All, DeltaTime)
{
    // 应用时间膨胀
    float AdjustedDelta = DeltaTime * WorldSettings->TimeDilation;

    // Actor Tick 接收调整后的 DeltaTime
    for (AActor* Actor : TickableActors)
    {
        // 再应用 Actor 级别的 TimeDilation
        float ActorDelta = AdjustedDelta * Actor->CustomTimeDilation;
        Actor->Tick(ActorDelta);
    }
}
```

## 5.2.9 帧调试与性能分析

```cpp
// 控制台命令
// stat fps           - 显示帧率
// stat unit          - 显示各阶段耗时
// stat unitgraph     - 图形化显示帧时间
// stat game          - 游戏线程详细
// stat scenerendering - 渲染线程详细
// dumpticks          - 输出所有Tick注册信息

// 代码中的帧时间测量
{
    SCOPE_CYCLE_COUNTER(STAT_MyCustomWork);
    // ... 需要测量的代码 ...
}

// Unreal Insights 集成
TRACE_CPUPROFILER_EVENT_SCOPE(MyFunction);
```

## 5.2.10 小结

`FEngineLoop::Tick()` 是引擎的心跳，每帧协调输入、物理、游戏逻辑、渲染和GC等子系统的执行。`UWorld::Tick()` 内部按 Tick Group 顺序（PrePhysics → Physics → PostPhysics → PostUpdateWork）更新所有 Actor 和 Component。帧率控制通过 MaxFPS 和 VSync 实现，DeltaTime 通过 TimeDilation 机制在传播过程中可被缩放。理解帧内时序是排查游戏逻辑时序Bug的关键。
