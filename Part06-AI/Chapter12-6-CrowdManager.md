# 第12.6节 群体管理

> **源码路径**：
> - `Engine/Source/Runtime/AIModule/Classes/DetourCrowdAIController.h`
> - `Engine/Source/Runtime/NavigationSystem/Public/CrowdManagerBase.h`
> **核心类**：`UCrowdManager`、`UCrowdFollowingComponent`、Detour Crowd

---

## 1. 群体管理概述

当大量 AI 同时移动时，单独的路径跟随会导致互相穿透和碰撞。UCrowdManager 基于 Detour Crowd 库提供群体避障和协调移动能力。

```
传统方式 (独立导航):             群体管理方式:
AI_1 ──路径A──▶ 目标          AI_1 ──路径A──▶ 目标
AI_2 ──路径B──▶ 目标            ↕ 避障协调
AI_3 ──路径C──▶ 目标          AI_2 ──路径B──▶ 目标
(可能互相穿透)                    ↕ 避障协调
                              AI_3 ──路径C──▶ 目标
                              (自动回避彼此)
```

---

## 2. UCrowdManager

```cpp
UCLASS()
class UCrowdManager : public UCrowdManagerBase
{
public:
    // 注册 Agent
    void RegisterAgent(ICrowdAgentInterface* Agent);
    void UnregisterAgent(ICrowdAgentInterface* Agent);

    // 每帧更新所有 Agent
    void Tick(float DeltaTime);

    // 配置参数
    UPROPERTY(EditAnywhere)
    int32 MaxAgentRadius;

    UPROPERTY(EditAnywhere)
    int32 MaxAvoidedAgents;       // 同时回避的最大 Agent 数

    UPROPERTY(EditAnywhere)
    int32 MaxAgentPathQueryResults;

    // Detour Crowd 实例
    dtCrowd* DetourCrowd;
};
```

---

## 3. Detour Crowd 算法

### RVO (Reciprocal Velocity Obstacle)

```
Agent A 的速度空间:
    ┌───────────────────┐
    │         VO_B       │  ← Agent B 的速度障碍区
    │       ┌─────┐      │
    │       │ xxx │      │
    │  ●───▶│ xxx │      │  ← 当前速度在障碍区内
    │  A    │ xxx │      │     需要调整
    │       └─────┘      │
    │                    │
    │    ● ← 选择最近的  │
    │       安全速度      │
    └───────────────────┘

RVO 原理:
    1. 对每个邻近 Agent 计算 Velocity Obstacle
    2. 在速度空间中找到不与任何 VO 相交的最优速度
    3. 两个 Agent 各承担一半回避责任（Reciprocal）
```

### Crowd Tick 流程

```
UCrowdManager::Tick(DeltaTime)
    │
    ├── 1. 更新 Agent 位置到 Detour
    │
    ├── 2. 为每个 Agent 计算局部导航
    │       ├── 查找当前 Poly
    │       ├── 计算到目标的期望速度
    │       └── 查找邻近 Agent
    │
    ├── 3. RVO 避障计算
    │       ├── 构建 Velocity Obstacle
    │       ├── 求解最优速度
    │       └── 约束到 NavMesh 边界
    │
    ├── 4. 积分移动
    │       NewPos = OldPos + OptimalVelocity * DeltaTime
    │
    └── 5. 将结果同步回 UE Actor
```

---

## 4. UCrowdFollowingComponent

替代标准 `UPathFollowingComponent`，集成 Crowd 系统：

```cpp
UCLASS()
class UCrowdFollowingComponent : public UPathFollowingComponent,
                                  public ICrowdAgentInterface
{
public:
    // Crowd 避障质量
    UPROPERTY(EditAnywhere)
    ECrowdAvoidanceQuality AvoidanceQuality;
    // Low / Medium / Good / High

    // 分离权重
    UPROPERTY(EditAnywhere)
    float SeparationWeight;

    // 碰撞查询范围
    UPROPERTY(EditAnywhere)
    float CollisionQueryRange;

    // 路径优化范围
    UPROPERTY(EditAnywhere)
    float PathOptimizationRange;

    // 是否启用避障
    UPROPERTY(EditAnywhere)
    bool bEnableAvoidance;

    // 是否启用路径平滑
    UPROPERTY(EditAnywhere)
    bool bEnableSlowdownAtGoal;
};
```

---

## 5. 编队 (Formation)

虽然 UE5 未内置完整编队系统，但可基于 Crowd 系统实现：

```
编队实现思路:
    1. 定义编队模板 (Formation Template)
       ├── 阵型位置: V 字形、一字形、圆形
       └── 相对于队长的偏移量

    2. 每个 AI 的目标位置 = 队长位置 + 编队偏移
       ┌─────────────────────┐
       │    ●                 │  ← 队长
       │   / \                │
       │  ●   ●              │  ← 队员 (V 字形)
       │ / \  / \             │
       │●   ●   ●            │
       └─────────────────────┘

    3. 使用 Crowd 避障确保编队内不碰撞
    4. 动态调整编队间距应对地形变化
```

---

## 6. 配置与优化

```ini
; DefaultEngine.ini
[/Script/AIModule.CrowdManager]
MaxAgents=150               ; 最大管理 Agent 数
MaxAgentRadius=100          ; Agent 最大半径
MaxAvoidedAgents=8          ; 同时回避的邻近 Agent 数
MaxPathQueryResults=256     ; 路径查询缓冲区大小
```

### 性能优化策略

```
+----------------------------------+-----------------------------+
| 策略                              | 说明                        |
+----------------------------------+-----------------------------+
| 减少避障质量                      | AvoidanceQuality = Low     |
| 限制邻近检测数                    | MaxAvoidedAgents = 4       |
| 距离分级                          | 远距 AI 降低更新频率        |
| LOD 切换                          | 远处 AI 禁用 Crowd         |
| 空间分区                          | Detour 内部八叉树加速       |
+----------------------------------+-----------------------------+
```

---

## 7. 小结

`UCrowdManager` 基于 Detour Crowd 的 RVO 避障算法，为大量 AI 提供了协调移动和碰撞回避能力。`UCrowdFollowingComponent` 替代标准路径跟随组件，将单个 AI 的移动纳入群体管理框架。通过调整避障质量和邻近检测参数，可以在质量和性能之间取得平衡。
