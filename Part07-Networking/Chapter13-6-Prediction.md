# 第13.6节 网络预测与回滚

> **源码路径**：`Engine/Source/Runtime/Engine/Classes/GameFramework/CharacterMovementComponent.h`
> **核心类**：`UCharacterMovementComponent`、`FNetworkPredictionData_Client`、`FSavedMove`

---

## 1. 客户端预测概述

在网络游戏中，等待服务器确认再移动会导致明显的操作延迟。客户端预测（Client-Side Prediction）允许客户端立即执行操作，同时等待服务器验证：

```
无预测:
    Client 按键 → 发送到 Server → Server 计算 → 发回结果 → Client 显示
    延迟: RTT (例: 100ms)

有预测:
    Client 按键 → 本地立即移动 + 发送到 Server
    Server 计算 → 发回确认/校正
    延迟: 0ms (本地立即响应)
```

---

## 2. CharacterMovement 预测流程

```
Client:                                Server:
    │                                      │
    │ 输入 → PerformMovement()             │
    │ 本地立即应用移动结果                  │
    │ 保存到 SavedMoves 列表               │
    │                                      │
    │ ─── ServerMove(输入+时间戳) ─────────▶│
    │                                      │ PerformMovement() (权威)
    │                                      │ 比较结果
    │                                      │
    │ ◀── ClientAdjustPosition ─────────── │ (如果不一致)
    │                                      │
    │ 收到校正:                             │
    │ 1. 回退到 Server 位置                 │
    │ 2. 重新播放 SavedMoves               │
    │ 3. 平滑过渡到新位置                   │
```

---

## 3. FSavedMove — 保存的移动

```cpp
class FSavedMove_Character
{
public:
    // 输入数据
    FVector Acceleration;
    uint8 CompressedFlags;  // 跳跃、蹲伏等标志

    // 时间信息
    float TimeStamp;
    float DeltaTime;

    // 移动前状态
    FVector StartLocation;
    FRotator StartRotation;
    FVector StartVelocity;

    // 移动后状态（预测结果）
    FVector SavedLocation;
    FRotator SavedRotation;
    FVector SavedVelocity;
    uint8 SavedMovementMode;

    // 是否可以合并（减少网络发送）
    virtual bool CanCombineWith(const FSavedMovePtr& NewMove,
                                ACharacter* Character,
                                float MaxDelta) const;

    // 重放此移动
    virtual void PrepMoveFor(ACharacter* Character);
};
```

---

## 4. SavedMoves 列表管理

```
SavedMoves 队列:
    [Move_T1] [Move_T2] [Move_T3] [Move_T4] [Move_T5]
                                              ↑ 当前

Server 确认 T3:
    收到 ClientAdjustment(T3)
    [Move_T1] [Move_T2] [Move_T3] ← 已确认，可以删除
    [Move_T4] [Move_T5]           ← 需要重放

    1. 位置回退到 Server T3 的权威状态
    2. 重新执行 Move_T4
    3. 重新执行 Move_T5
    4. 当前位置 = 校正后的预测位置
```

---

## 5. 服务器校正 (ClientAdjustment)

```cpp
// Server 发送校正到 Client
struct FClientAdjustment
{
    float TimeStamp;           // 校正对应的时间戳
    FVector NewLocation;       // 权威位置
    FVector NewVelocity;       // 权威速度
    FRotator NewRotation;      // 权威旋转
    uint8 MovementMode;        // 权威移动模式
    bool bAckGoodMove;         // true = 预测正确，无需校正
    UPrimitiveComponent* NewBase; // 站立平台
};
```

### 校正触发条件

```
Server 执行 PerformMovement(ClientInput)
    │
    ├── 计算权威结果
    │
    ├── 比较 Server 结果与 Client 报告的结果
    │   if |ServerPos - ClientPos| > ErrorTolerance
    │       → 发送 ClientAdjustPosition (校正)
    │   else
    │       → 发送 ClientAckGoodMove (确认)
    │
    └── ErrorTolerance 通常 = 1-10 cm
```

---

## 6. 平滑校正 (Smoothing)

校正时不直接跳到正确位置，而是平滑过渡：

```
校正前:  Client 预测位置 ●──────────● Server 权威位置
                          ↑差距

校正后:  ●─────●─────●─────●  平滑插值过渡
         T0    T1    T2    T3  (约 0.1-0.5 秒)

// 平滑模式
enum class ENetworkSmoothingMode : uint8
{
    Disabled,      // 无平滑（跳变）
    Linear,        // 线性插值
    Exponential,   // 指数衰减
    Replay,        // 重放平滑
};
```

---

## 7. Move 合并优化

```cpp
// 相似的连续移动可以合并，减少网络发送
bool FSavedMove_Character::CanCombineWith(
    const FSavedMovePtr& NewMove, ...) const
{
    // 如果加速度方向相同
    // 且移动模式相同
    // 且时间间隔较短
    // → 合并为一个 Move
    return bSameAcceleration && bSameMode && bShortInterval;
}

// 合并前: 发送 60 个 Move/秒
// 合并后: 发送 ~20-30 个 Move/秒
```

---

## 8. 非角色移动的预测

### Gameplay Ability 预测

```cpp
// GAS (Gameplay Ability System) 预测框架
FPredictionKey PredictionKey = AbilitySystemComponent->CreateNewPredictionKey();

// 客户端预测执行 Ability
ActivateAbility(PredictionKey);

// 服务器验证
if (!bServerConfirmed)
{
    // 回滚 Ability 效果
    UndoPredictedAbility(PredictionKey);
}
```

### 通用预测模式

```
预测原则:
    1. Client 预测执行 → 保存预测状态
    2. Server 权威执行 → 发送结果
    3. Client 收到结果:
       a. 一致 → 继续
       b. 不一致 → 回滚到 Server 状态 + 重放后续操作
```

---

## 9. 常见问题与调试

### 抖动 (Jitter)

```
原因: 频繁的位置校正
解决:
    - 增大 ErrorTolerance
    - 确保 Client 和 Server 使用相同的物理参数
    - 检查 DeltaTime 一致性
```

### 回弹 (Rubber Banding)

```
原因: 大幅校正导致角色回弹
解决:
    - 检查网络延迟
    - 优化平滑参数
    - 验证碰撞检测一致性
```

### 调试命令

```
p.NetShowCorrections=1       // 显示校正可视化
p.NetCorrectionLifetime=3    // 校正显示持续时间
p.NetEnableMoveCombining=1   // 启用 Move 合并
```

---

## 10. 小结

UE5 的网络预测与回滚系统以 `UCharacterMovementComponent` 为核心实现。客户端通过 `SavedMoves` 保存预测历史，服务器通过 `ClientAdjustment` 发送权威校正，客户端收到校正后通过重放机制恢复一致状态。平滑过渡和 Move 合并优化确保了良好的玩家体验和带宽效率。
