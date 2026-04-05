# 第10.1节 物理引擎抽象层设计（PhysX → Chaos 迁移）

## 源码路径
```
Engine/Source/Runtime/PhysicsCore/          - 物理核心抽象层
Engine/Source/Runtime/Engine/Private/PhysicsEngine/  - 引擎侧物理集成
Engine/Source/Runtime/Experimental/Chaos/   - Chaos 物理引擎实现
```

## 概述

UE5 的物理系统经历了从 PhysX 到 Chaos 的重大架构迁移。为了支持这一迁移而不破坏上层 Gameplay 代码，Epic 设计了一套物理引擎抽象层（Physics Abstraction Layer），将具体的物理引擎实现与引擎上层逻辑解耦。本节深入分析这一抽象层的设计思路、关键接口以及迁移过程。

## 1. 物理引擎抽象层架构

```
+------------------------------------------------------+
|              Gameplay / Blueprint 层                   |
|  UPrimitiveComponent, ACharacter, UProjectileMovement |
+------------------------------------------------------+
|              物理接口抽象层 (PhysicsCore)               |
|  FBodyInstance, FCollisionShape, IPhysicsSimulation    |
|  FPhysInterface, FPhysScene                            |
+------------------------------------------------------+
|           具体物理引擎后端 (可替换)                     |
|  +-------------------+  +-------------------------+   |
|  | PhysX Backend     |  | Chaos Backend           |   |
|  | (UE4 默认, 已移除)|  | (UE5 默认)              |   |
|  +-------------------+  +-------------------------+   |
+------------------------------------------------------+
```

## 2. PhysicsCore 模块：引擎无关的核心定义

`PhysicsCore` 模块定义了与具体物理引擎无关的核心类型和接口：

### 2.1 FBodyInstanceCore —— 刚体实例基础

```cpp
// Engine/Source/Runtime/PhysicsCore/Public/BodyInstanceCore.h
USTRUCT(BlueprintType)
struct FBodyInstanceCore
{
    GENERATED_USTRUCT_BODY()

    // 指向初始化此实例的 BodySetup
    TWeakObjectPtr<UBodySetupCore> BodySetup;

    // 核心物理属性（引擎无关）
    uint8 bSimulatePhysics : 1;     // 是否启用物理模拟
    uint8 bOverrideMass : 1;        // 是否手动设置质量
    uint8 bEnableGravity : 1;       // 是否受重力影响
    uint8 bAutoWeld : 1;            // 是否自动焊接到父体
    uint8 bStartAwake : 1;          // 初始是否唤醒
    uint8 bGenerateWakeEvents : 1;  // 是否生成唤醒/休眠事件
    uint8 bUpdateMassWhenScaleChanges : 1;
};
```

这些属性定义在 `PhysicsCore` 模块中，不依赖任何具体物理引擎。

### 2.2 FCollisionShape —— 碰撞形状抽象

```cpp
// Engine/Source/Runtime/PhysicsCore/Public/CollisionShape.h
namespace ECollisionShape
{
    enum Type { Line, Box, Sphere, Capsule };
};

struct FCollisionShape
{
    ECollisionShape::Type ShapeType;

    union
    {
        struct { float HalfExtentX, HalfExtentY, HalfExtentZ; } Box;
        struct { float Radius; } Sphere;
        struct { float Radius; float HalfHeight; } Capsule;
    };

    // 工厂方法
    static FCollisionShape MakeBox(const FVector3f& HalfExtent);
    static FCollisionShape MakeSphere(float Radius);
    static FCollisionShape MakeCapsule(float Radius, float HalfHeight);
};
```

## 3. FPhysInterface —— 物理接口桥接

`FPhysInterface` 是连接引擎上层与具体物理后端的桥梁。通过条件编译或类型别名（typedef），引擎在编译期选择具体的物理后端：

```
编译期选择路径：
+------------------------------------------+
|  #if WITH_CHAOS                          |
|    typedef FPhysInterface_Chaos           |
|            FPhysInterface;               |
|  #elif WITH_PHYSX                        |
|    typedef FPhysInterface_PhysX           |
|            FPhysInterface;               |
|  #endif                                  |
+------------------------------------------+
```

### 3.1 关键接口方法

```cpp
// FPhysInterface 提供的核心静态方法（简化）
class FPhysInterface
{
public:
    // 场景管理
    static FPhysScene* CreatePhysScene(UWorld* World);
    static void DestroyPhysScene(FPhysScene* Scene);

    // 刚体操作
    static void AddBody(FPhysScene* Scene, FBodyInstance* Body);
    static void RemoveBody(FPhysScene* Scene, FBodyInstance* Body);

    // 场景查询 (Scene Query)
    static bool RaycastSingle(const FPhysScene& Scene,
        const FVector& Start, const FVector& End,
        FHitResult& OutHit, ...);
    static bool SweepSingle(const FPhysScene& Scene, ...);
    static bool OverlapMulti(const FPhysScene& Scene, ...);
};
```

## 4. PhysX 时代的架构回顾

在 UE4 中，PhysX 是默认物理引擎。其架构为：

```
UE4 PhysX 架构：
+---------------------------+
|  FBodyInstance            |
|  ├─ PxRigidActor*        |  ← 直接持有 PhysX 对象指针
|  ├─ PxShape*[]           |
|  └─ PxMaterial*          |
+---------------------------+
|  FPhysScene               |
|  ├─ PxScene*             |  ← 封装 PhysX Scene
|  ├─ PxSimulationCallback |
|  └─ SubStep 管理          |
+---------------------------+
|  NVIDIA PhysX SDK         |
+---------------------------+
```

### PhysX 架构的局限性

1. **闭源依赖**：PhysX 虽然开源但核心优化仍受 NVIDIA 控制
2. **破碎系统受限**：PhysX 的 APEX Destruction 功能有限且已停止维护
3. **布料性能**：NvCloth 在大规模场景下性能不佳
4. **多线程瓶颈**：PhysX 的线程模型不够灵活
5. **序列化不匹配**：PhysX 有自己的序列化格式，与 UE 的序列化体系不一致

## 5. 迁移到 Chaos 的原因

Epic 决定开发自有物理引擎 Chaos 的核心原因：

```
迁移动机：
+------------------------------------------------------------------+
| 完全控制权    | 不再依赖第三方 SDK 的更新周期和技术方向             |
| 深度集成      | 与 UE 的内存管理、序列化、多线程框架深度融合         |
| 破碎系统      | Chaos Destruction 提供远超 APEX 的破碎能力           |
| 大世界支持    | 原生支持 Large World Coordinates (LWC)               |
| 确定性模拟    | 内置确定性支持，适合网络同步和回放                    |
| 统一架构      | 刚体/布料/载具/破碎使用统一的粒子系统架构             |
+------------------------------------------------------------------+
```

## 6. 迁移过程的技术策略

### 6.1 渐进式替换

Epic 采用了渐进式替换策略，UE4.23-4.27 期间 PhysX 和 Chaos 共存：

```
UE4.23: Chaos 作为实验性功能引入
UE4.26: Chaos 可选为默认物理引擎
UE4.27: Chaos 成为推荐默认引擎
UE5.0:  Chaos 成为唯一默认引擎，PhysX 代码仍保留
UE5.1+: PhysX 相关代码逐步清理
```

### 6.2 抽象层的作用

```
                  上层代码无需修改
                       │
          ┌────────────┼────────────┐
          │    FBodyInstance         │
          │    FPhysScene            │
          │    碰撞查询接口          │
          └────────────┬────────────┘
                       │
              FPhysInterface 分发
                       │
          ┌────────────┼────────────┐
     PhysX Backend          Chaos Backend
     (条件编译移除)          (UE5 默认)
```

### 6.3 ChaosInterfaceWrapper

```cpp
// Engine/Source/Runtime/PhysicsCore/Public/ChaosInterfaceWrapperCore.h
// 将 Chaos 的类型映射到引擎期望的抽象类型

// Chaos 场景查询类型映射
using FPhysicsActorHandle = Chaos::FGeometryParticleHandle*;
using FPhysicsShapeHandle = Chaos::FPerShapeData*;
using FPhysicsConstraintHandle = Chaos::FJointConstraintPhysicsProxy*;
```

## 7. 物理场景与 World 的绑定

```cpp
// 每个 UWorld 持有一个物理场景
class UWorld
{
    // 物理场景（通过抽象接口访问）
    FPhysScene* PhysicsScene;

    // 物理场景在 World 初始化时创建
    void InitWorld(...)
    {
        PhysicsScene = new FPhysScene(this);
    }
};

// FPhysScene 内部持有 Chaos Solver
class FPhysScene
{
    // Chaos 求解器（核心模拟引擎）
    Chaos::FPBDRigidsSolver* Solver;

    // 模拟步进
    void Tick(float DeltaTime);

    // 场景查询加速结构
    Chaos::ISpatialAccelerationCollection* SpatialAcceleration;
};
```

## 8. 编译时物理引擎选择

在 `PhysicsCore.Build.cs` 中控制编译选项：

```
PhysicsCore.Build.cs 中的关键宏定义：
+---------------------------------------------+
| WITH_CHAOS = 1          (默认启用 Chaos)     |
| WITH_PHYSX = 0          (UE5 中默认关闭)     |
| PHYSICS_INTERFACE_PHYSX  (PhysX 接口)        |
| PHYSICS_INTERFACE_LLIMMEDIATE (低级接口)     |
+---------------------------------------------+
```

## 9. 迁移兼容性保证

为了确保从 UE4 到 UE5 的平滑过渡，抽象层提供以下保证：

1. **API 兼容**：`FBodyInstance`、碰撞查询等上层 API 保持不变
2. **蓝图兼容**：所有物理相关的蓝图节点（如 Add Force、Set Simulate Physics）行为一致
3. **碰撞配置兼容**：`ECollisionChannel`、碰撞预设（Collision Presets）定义不变
4. **物理材质兼容**：`UPhysicalMaterial` 属性含义不变

## 关键类总结

| 类/结构体 | 模块 | 职责 |
|-----------|------|------|
| `FBodyInstanceCore` | PhysicsCore | 引擎无关的刚体属性定义 |
| `FCollisionShape` | PhysicsCore | 碰撞形状抽象（Box/Sphere/Capsule） |
| `FPhysInterface` | PhysicsCore | 物理后端桥接（编译期选择） |
| `FPhysScene` | Engine | 物理场景封装，持有 Solver |
| `UPhysicalMaterial` | PhysicsCore | 物理材质（摩擦/弹性/密度） |
| `FBodyInstance` | Engine | 完整刚体实例（继承 FBodyInstanceCore） |
| `ChaosInterfaceWrapper` | PhysicsCore | Chaos 类型到抽象类型的映射 |
