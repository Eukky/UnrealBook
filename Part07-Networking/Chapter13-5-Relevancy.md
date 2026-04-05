# 第13.5节 Actor 相关性与优先级

> **源码路径**：`Engine/Source/Runtime/Engine/Classes/GameFramework/Actor.h`
> **核心函数**：`AActor::IsNetRelevantFor`、`NetPriority`、`NetUpdateFrequency`

---

## 1. 相关性概述

相关性（Relevancy）决定了一个 Actor 是否需要复制给特定客户端。不相关的 Actor 不会占用该客户端的带宽。

```
Server 视角:
    Actor A (相关) ──复制──▶ Client 1
    Actor B (不相关) ──跳过──▶ Client 1
    Actor C (相关) ──复制──▶ Client 1
```

---

## 2. IsNetRelevantFor — 相关性判断

```cpp
virtual bool AActor::IsNetRelevantFor(
    const AActor* RealViewer,      // 真实观察者 (PlayerController)
    const AActor* ViewTarget,      // 视角目标 (Camera 所在的 Pawn)
    const FVector& SrcLocation     // 观察者位置
) const;
```

默认判断逻辑：

```
IsNetRelevantFor():
    │
    ├── bAlwaysRelevant == true? → 相关 (总是复制)
    │
    ├── bOnlyRelevantToOwner && Owner != Viewer? → 不相关
    │
    ├── bNetUseOwnerRelevancy? → 使用 Owner 的相关性
    │
    ├── IsOwnedBy(Viewer)? → 相关 (自己拥有的)
    │
    ├── bHidden && !bReplicateHiddenActors? → 不相关
    │
    └── 距离检查:
            Distance = |ActorLocation - ViewerLocation|
            if (Distance > NetCullDistanceSquared)
                → 不相关
            else
                → 相关
```

---

## 3. NetPriority — 网络优先级

```cpp
class AActor
{
    // 基础优先级 (1.0 = 正常)
    UPROPERTY(EditDefaultsOnly)
    float NetPriority = 1.0f;

    // 计算实际优先级
    virtual float GetNetPriority(
        const FVector& ViewPos,
        const FVector& ViewDir,
        AActor* Viewer,
        UActorChannel* Channel,
        float Time,           // 距上次更新的时间
        bool bLowBandwidth
    ) const;
};
```

默认优先级计算：

```
ActualPriority = NetPriority
    × TimeSinceLastUpdate  // 时间衰减：越久未更新优先级越高
    × DistanceFactor       // 距离因子：越近优先级越高
    × ViewDotFactor        // 视角因子：在视野中优先级更高
```

---

## 4. NetUpdateFrequency — 更新频率

```cpp
class AActor
{
    // 每秒最大网络更新次数
    UPROPERTY(EditDefaultsOnly)
    float NetUpdateFrequency = 100.f;

    // 最低网络更新频率（自适应下限）
    UPROPERTY(EditDefaultsOnly)
    float MinNetUpdateFrequency = 2.f;
};
```

自适应更新频率：

```
频率调整策略:
    属性频繁变化 → 提高更新频率 (趋向 NetUpdateFrequency)
    属性稳定不变 → 降低更新频率 (趋向 MinNetUpdateFrequency)

    目的: 在带宽有限时，优先更新变化频繁的 Actor
```

---

## 5. 带宽分配算法

```
每帧可用带宽 (例: 64 KB/s)
    │
    ├── 1. 筛选相关 Actor (IsNetRelevantFor)
    │       → 过滤掉不相关的 Actor
    │
    ├── 2. 计算每个 Actor 的优先级 (GetNetPriority)
    │       → 考虑距离、时间、视角
    │
    ├── 3. 按优先级降序排列
    │       Actor_X (Priority: 5.0)
    │       Actor_Y (Priority: 3.2)
    │       Actor_Z (Priority: 1.8)
    │       ...
    │
    ├── 4. 从高到低依次复制
    │       ├── Actor_X → 序列化变更属性 → 消耗带宽
    │       ├── Actor_Y → 序列化变更属性 → 消耗带宽
    │       ├── Actor_Z → 带宽不足 → 跳过（下帧优先级提升）
    │       └── ...
    │
    └── 5. 未复制的 Actor 下帧优先级自动提升
            (Time 因子增大)
```

---

## 6. NetCullDistanceSquared — 裁剪距离

```cpp
UPROPERTY(EditDefaultsOnly)
float NetCullDistanceSquared = 225000000.f;  // 15000 UU ≈ 150m

// 超过此距离的 Actor 对客户端不相关
// 不会创建 ActorChannel
// 节省带宽和服务器 CPU
```

常见配置：

```
+------------------------+-------------------+
| Actor 类型             | 裁剪距离           |
+------------------------+-------------------+
| 角色 (Character)       | 15000 UU (150m)   |
| 载具                   | 30000 UU (300m)   |
| 投射物                 | 10000 UU (100m)   |
| 拾取物                 | 5000 UU (50m)     |
| 环境效果               | 8000 UU (80m)     |
+------------------------+-------------------+
```

---

## 7. Dormancy — 休眠机制

```cpp
enum ENetDormancy
{
    DORM_Never,          // 永不休眠
    DORM_Awake,          // 当前活跃
    DORM_DormantAll,     // 对所有连接休眠
    DORM_DormantPartial, // 对部分连接休眠
    DORM_Initial,        // 初始休眠（直到首次变化）
};
```

休眠的 Actor 不参与复制检查，大幅减少服务器开销：

```
场景中 10000 个 Actor:
    ├── 100 个活跃 (DORM_Awake)  → 参与每帧复制检查
    ├── 9800 个休眠 (DORM_DormantAll) → 跳过
    └── 实际复制检查的 Actor 从 10000 → 100
```

---

## 8. 小结

Actor 相关性和优先级系统是 UE5 网络带宽管理的核心。`IsNetRelevantFor` 通过距离、可见性和所有权过滤不需要复制的 Actor，`NetPriority` 和 `NetUpdateFrequency` 控制复制的优先顺序和频率，`NetCullDistanceSquared` 设置裁剪边界，Dormancy 机制让静态 Actor 完全退出复制循环。这些机制协同工作，确保有限带宽被高效分配给最需要更新的 Actor。
