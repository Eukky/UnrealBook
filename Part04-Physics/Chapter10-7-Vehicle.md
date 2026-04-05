# 第10.7节 Chaos Vehicle（载具物理）

## 源码路径
```
Engine/Source/Runtime/Experimental/ChaosVehicles/ChaosVehiclesCore/Public/  - 核心模拟系统
Engine/Plugins/Experimental/ChaosVehiclesPlugin/Source/ChaosVehicles/Public/ - 插件组件层
Engine/Source/Runtime/Experimental/ChaosVehicles/ChaosVehiclesCore/Public/SimModule/ - 模块化模拟
```

## 概述

Chaos Vehicle 是 UE5 的载具物理系统，取代了 UE4 的 PhysX Vehicle。它与 Chaos 物理引擎深度集成，采用模块化设计，将轮胎、悬挂、引擎、传动等子系统分离为独立的模拟模块（SimModule），支持轮式车辆、履带车辆甚至飞行器等多种载具类型。

## 1. Chaos Vehicle 架构

```
+================================================================+
|                   Chaos Vehicle 架构                             |
+================================================================+
|                                                                  |
|  Actor 层:                                                       |
|  +---------------------------+                                   |
|  | AWheeledVehiclePawn       |  ← 载具 Actor                    |
|  |  └─ USkeletalMeshComp    |  ← 车身骨骼网格                   |
|  +---------------------------+                                   |
|                                                                  |
|  组件层:                                                         |
|  +------------------------------------+                          |
|  | UChaosVehicleMovementComponent     |  ← 运动组件基类          |
|  |  └─ UChaosWheeledVehicleMovement  |  ← 轮式载具运动组件      |
|  |      ├─ 轮胎配置 (UChaosVehicleWheel[])                      |
|  |      ├─ 引擎配置                                              |
|  |      └─ 传动配置                                              |
|  +------------------------------------+                          |
|                                                                  |
|  模拟核心层 (ChaosVehiclesCore):                                 |
|  +------------------------------------+                          |
|  | SimModule 树                        |                          |
|  | ├─ FEngineModule     (引擎)         |                          |
|  | ├─ FTransmissionModule (变速箱)     |                          |
|  | ├─ FClutchModule     (离合器)       |                          |
|  | ├─ FAxleModule       (车轴)         |                          |
|  | ├─ FWheelModule      (车轮)         |                          |
|  | ├─ FSuspensionModule (悬挂)         |                          |
|  | └─ FAerofoilModule   (气动翼面)     |                          |
|  +------------------------------------+                          |
|                                                                  |
|  Chaos 物理层:                                                   |
|  +------------------------------------+                          |
|  | FPBDRigidsSolver                    |                          |
|  |  └─ FPBDSuspensionConstraints     |  ← 悬挂约束              |
|  +------------------------------------+                          |
+================================================================+
```

## 2. UChaosVehicleMovementComponent

```cpp
// Engine/Plugins/Experimental/ChaosVehiclesPlugin/Source/ChaosVehicles/Public/
//   ChaosVehicleMovementComponent.h

UCLASS(Abstract)
class UChaosVehicleMovementComponent : public UPawnMovementComponent
{
    // ===== 输入 =====
    // 来自玩家或 AI 的控制输入
    float ThrottleInput;   // 油门 [0, 1]
    float BrakeInput;      // 刹车 [0, 1]
    float SteeringInput;   // 转向 [-1, 1]
    float HandbrakeInput;  // 手刹 [0, 1]

    // ===== 物理集成 =====
    // 通过 Chaos SuspensionConstraint 与 Solver 交互
    // 每个车轮一个悬挂约束

    // ===== 模拟更新 =====
    virtual void UpdateState(float DeltaTime);
    // 1. 读取输入
    // 2. 更新引擎转速
    // 3. 计算传动比
    // 4. 施加驱动力到车轮
    // 5. 更新悬挂
    // 6. 施加空气动力

    // ===== 网络同步 =====
    // 支持载具状态的网络同步和预测
};
```

## 3. 轮胎模型 (Tire Model)

```cpp
// Engine/Source/Runtime/Experimental/ChaosVehicles/ChaosVehiclesCore/Public/TireSystem.h
namespace Chaos
{
    struct FSimpleTireConfig
    {
        float Radius;                    // 轮胎半径 (cm)
        float Width;                     // 轮胎宽度
        float Depth;                     // 胎面深度
        float StaticFrictionCoefficient; // 静摩擦系数
        float KineticFrictionCoefficient;// 动摩擦系数
        float InitialTirePressure;       // 初始胎压
        float InitialTireWear;           // 初始磨损
    };

    class FSimpleTireSim : public TVehicleSystem<FSimpleTireConfig>
    {
    private:
        float TirePressure;     // 当前胎压
        float TireTemperature;  // 轮胎温度
        float TireWear;         // 磨损程度 [0-1]
    };
}
```

### 轮胎力学模型

```
轮胎力学简化模型：

  纵向力 (Longitudinal Force):
  ┌─────────────────────────────┐
  │ Fx                          │
  │ │     ╱──────               │  最大摩擦力
  │ │    ╱                      │  μ * Fz
  │ │   ╱                       │
  │ │  ╱                        │
  │ │ ╱                         │
  │ │╱                          │
  │ └──────────────── SlipRatio │
  │     0%   10%   20%          │
  └─────────────────────────────┘

  SlipRatio (滑移率):
    SR = (ωR - V) / max(ωR, V)
    ω = 车轮角速度
    R = 轮胎半径
    V = 车辆纵向速度

  侧向力 (Lateral Force):
  类似曲线，以 SlipAngle (侧偏角) 为自变量
    SA = atan2(Vy, |Vx|)
```

## 4. 悬挂系统 (Suspension System)

```cpp
// Engine/Source/Runtime/Experimental/ChaosVehicles/ChaosVehiclesCore/Public/SuspensionSystem.h
namespace Chaos
{
    struct FSimpleSuspensionConfig
    {
        FVector SuspensionAxis;       // 悬挂方向（局部坐标）
        FVector SuspensionForceOffset;// 力作用点偏移
        float SuspensionMaxRaise;     // 最大上行程 (cm)
        float SuspensionMaxDrop;      // 最大下行程 (cm)
        float MaxLength;              // 总行程长度

        float SpringRate;             // 弹簧刚度 (N/cm)
        float SpringPreload;          // 弹簧预载力
        float CompressionDamping;     // 压缩阻尼
        float ReboundDamping;         // 回弹阻尼
        float RestingForce;           // 静止力

        float Swaybar;                // 防倾杆刚度
        float DampingRatio;           // 阻尼比 [0-1]
        float WheelLoadRatio;         // 重量转移比
        float RaycastSafetyMargin;    // 射线安全边距
        int SuspensionSmoothing;      // 平滑采样数 [0-10]
    };
}
```

### 悬挂力计算

```
悬挂力学模型：

  弹簧力 (Spring Force):
    F_spring = -K * (x - x_rest) - C * v
    K = SpringRate (弹簧刚度)
    x = 当前压缩量
    x_rest = 预载位置
    C = 阻尼系数 (压缩/回弹不同)
    v = 压缩速度

  阻尼力 (Damping Force):
    if (v < 0)  // 压缩
      F_damp = CompressionDamping * v
    else        // 回弹
      F_damp = ReboundDamping * v

  防倾杆 (Anti-roll Bar):
    ΔF = Swaybar * (x_left - x_right)
    左轮力 += ΔF
    右轮力 -= ΔF

  悬挂行程示意：
       ↑ MaxRaise
  ─────┼───── 自由长度
       │
  ─────┼───── 静态平衡位置
       │
  ─────┼───── MaxDrop
       ↓
```

## 5. 传动系统 (Drivetrain)

```
传动系统模块连接：

  油门输入
     │
     v
  ┌──────────┐    ┌──────────┐    ┌──────────┐
  │ Engine   │───>│ Clutch   │───>│Transmission│
  │ (引擎)   │    │ (离合器)  │    │ (变速箱)  │
  └──────────┘    └──────────┘    └────┬─────┘
                                       │
                            ┌──────────┤
                            │          │
                      ┌─────v─┐  ┌─────v─┐
                      │ Axle  │  │ Axle  │
                      │ (前轴) │  │ (后轴) │
                      └──┬──┬─┘  └──┬──┬─┘
                         │  │       │  │
                      ┌──v┐┌v──┐ ┌──v┐┌v──┐
                      │FL ││FR │ │RL ││RR │
                      │轮 ││轮 │ │轮 ││轮 │
                      └───┘└───┘ └───┘└───┘
```

### 引擎模拟

```cpp
// SimModule/EngineModule.h
class FEngineModule : public FSimulationModuleBase
{
    // 引擎扭矩曲线 (RPM → Torque)
    FRuntimeFloatCurve TorqueCurve;

    // 关键参数
    float MaxRPM;           // 最大转速
    float IdleRPM;          // 怠速转速
    float EngineInertia;    // 引擎惯量
    float EngineBrakingEffect; // 引擎制动效果
};

// 引擎扭矩曲线示例：
//  Torque (Nm)
//  400 │      ╱────╲
//  300 │    ╱        ╲
//  200 │  ╱            ╲
//  100 │╱                ╲
//      └──────────────────── RPM
//      1000  3000  5000  7000
```

### 变速箱模拟

```cpp
// SimModule/TransmissionModule.h
class FTransmissionModule : public FSimulationModuleBase
{
    // 齿比 (Gear Ratios)
    // 负值 = 倒档
    // GearRatios[0] = 倒档
    // GearRatios[1] = 1档
    // GearRatios[2] = 2档 ...
    TArray<float> GearRatios;

    float FinalDriveRatio;    // 终传比
    float TransmissionType;   // 手动/自动

    // 自动换挡逻辑
    float UpShiftRPM;         // 升挡转速
    float DownShiftRPM;       // 降挡转速
    float ShiftTime;          // 换挡时间
};
```

## 6. 模块化模拟树 (SimModuleTree)

```cpp
// Engine/Source/Runtime/Experimental/ChaosVehicles/ChaosVehiclesCore/
//   Public/SimModule/SimModuleTree.h

class FSimModuleTree
{
    // 所有模拟模块组成树形结构
    // 父模块的输出扭矩传递给子模块
    TArray<FSimulationModuleBase*> Modules;

    // 模块间的连接关系
    struct FModuleConnection
    {
        int32 ParentIndex;
        int32 ChildIndex;
        float TorqueRatio;  // 扭矩分配比
    };

    // 每帧更新
    void Simulate(float DeltaTime)
    {
        // 从根模块(Engine)开始
        // 扭矩沿树向下传递
        // 反作用力沿树向上传递
    }
};
```

## 7. 车轮射线检测

```
每个车轮使用射线检测(Raycast)确定地面接触：

  车身
  ────────────────────────
     │ 悬挂弹簧
     │
     ○ 车轮中心
     │
     │ Raycast (向下)
     │
  ───v─────────── 地面
     接触点

  Raycast 参数：
  - 起点: 车轮中心 + RaycastSafetyMargin
  - 方向: SuspensionAxis (通常为向下)
  - 长度: MaxLength + 轮胎半径
  - 碰撞通道: Vehicle 专用通道

  接触结果：
  - 接触法线 → 计算法向力
  - 接触距离 → 计算悬挂压缩量
  - 表面材质 → 轮胎摩擦系数调整
  - 接触Actor → 可交互物体
```

## 8. 空气动力学

```cpp
// Engine/Source/Runtime/Experimental/ChaosVehicles/ChaosVehiclesCore/
//   Public/AerodynamicsSystem.h

struct FAerodynamicsConfig
{
    float DragCoefficient;    // 阻力系数 Cd
    float DownforceCoefficient; // 下压力系数
    FVector DragArea;         // 迎风面积
    FVector ReferencePoint;   // 空气动力作用点
};

// 空气动力计算：
// F_drag = 0.5 * ρ * V^2 * Cd * A
// F_downforce = 0.5 * ρ * V^2 * Cl * A
// ρ = 空气密度 (≈1.225 kg/m^3)
// V = 车速
// A = 迎风面积
```

## 9. 网络同步与预测

```
载具网络同步策略：

  Client (预测):
    ├─ 本地输入 → 本地模拟（即时反馈）
    ├─ 发送输入到 Server
    └─ 收到 Server 校正时进行调和

  Server (权威):
    ├─ 接收 Client 输入
    ├─ 运行物理模拟（权威结果）
    └─ 广播状态给所有 Client

  状态同步数据：
    - 位置/旋转
    - 线速度/角速度
    - 引擎转速
    - 当前档位
    - 各车轮悬挂压缩量
```

## 10. Chaos Vehicle Manager

```cpp
// Engine/Plugins/Experimental/ChaosVehiclesPlugin/Source/ChaosVehicles/Public/
//   ChaosVehicleManager.h

class FChaosVehicleManager
{
    // 管理场景中所有载具的更新
    TArray<UChaosVehicleMovementComponent*> Vehicles;

    // 批量更新所有载具
    void Update(float DeltaTime)
    {
        // 1. 收集所有载具输入
        // 2. 批量执行射线检测（车轮接地检测）
        // 3. 更新各载具子系统
        // 4. 施加力/扭矩到 Chaos 刚体
    }

    // 使用异步回调与 Chaos Solver 交互
    // FChaosVehicleManagerAsyncCallback
};
```

## 关键类总结

| 类 | 模块 | 职责 |
|---|------|------|
| `AWheeledVehiclePawn` | Plugin | 轮式载具 Actor |
| `UChaosVehicleMovementComponent` | Plugin | 载具运动组件基类 |
| `UChaosWheeledVehicleMovementComponent` | Plugin | 轮式载具运动组件 |
| `UChaosVehicleWheel` | Plugin | 车轮配置 |
| `FSimpleTireSim` | Core | 轮胎力学模拟 |
| `FSimpleSuspensionSim` | Core | 悬挂力学模拟 |
| `FEngineModule` | Core/SimModule | 引擎模拟模块 |
| `FTransmissionModule` | Core/SimModule | 变速箱模拟模块 |
| `FSimModuleTree` | Core/SimModule | 模块化模拟树 |
| `FChaosVehicleManager` | Plugin | 载具管理器（批量更新） |
