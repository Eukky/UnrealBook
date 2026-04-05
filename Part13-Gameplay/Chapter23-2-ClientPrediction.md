# 第23.2节 客户端预测与服务器校正

## 源码位置

```
Engine/Source/Runtime/Engine/Classes/GameFramework/CharacterMovementComponent.h
Engine/Source/Runtime/Engine/Private/Components/CharacterMovementComponent.cpp
Engine/Source/Runtime/Engine/Classes/GameFramework/CharacterMovementReplication.h
Engine/Source/Runtime/Engine/Private/CharacterMovementReplication.cpp
```

## 概述

`UCharacterMovementComponent` 内置了完整的客户端预测与服务器校正机制。客户端先行执行移动（预测），同时将输入发送给服务器。服务器独立模拟后将权威位置返回客户端。如果客户端预测与服务器结果不一致，系统会进行校正和平滑插值，使玩家感受尽可能流畅。

## 网络角色分类

```
+---------------------+---------------------------+
| 网络角色            | 移动处理方式              |
+---------------------+---------------------------+
| Autonomous Proxy    | 客户端预测 + 服务器校正   |
| (本地控制的角色)    |                           |
+---------------------+---------------------------+
| Authority           | 服务器权威模拟            |
| (服务器上的角色)    |                           |
+---------------------+---------------------------+
| Simulated Proxy     | 接收服务器位置 + 本地平滑 |
| (其他玩家的角色)    |                           |
+---------------------+---------------------------+
```

## FSavedMove_Character：保存的移动

客户端每帧的移动被保存为 `FSavedMove_Character`，用于服务器校正后的重新模拟：

```cpp
class FSavedMove_Character
{
public:
    // --- 输入数据 ---
    FVector Acceleration;                // 加速度输入
    uint32 bPressedJump : 1;             // 是否按了跳跃
    uint32 bWantsToCrouch : 1;           // 是否想蹲下
    uint8 CompressedFlags;               // 压缩标志位
    float AnalogInputModifier;           // 模拟输入修饰

    // --- 移动结果（保存用于校验） ---
    FVector StartLocation;               // 移动开始位置
    FVector SavedLocation;               // 移动结束位置
    FRotator SavedRotation;              // 移动结束旋转
    FVector SavedVelocity;               // 移动结束速度
    FVector SavedRelativeLocation;       // 基底相对位置
    TEnumAsByte<EMovementMode> StartMovementMode;  // 起始移动模式
    TEnumAsByte<EMovementMode> EndMovementMode;    // 结束移动模式

    // --- 时间信息 ---
    float TimeStamp;                     // 时间戳
    float DeltaTime;                     // 帧时间

    // --- 核心方法 ---
    virtual void Clear();
    virtual void SetMoveFor(ACharacter* C, float InDeltaTime, FVector const& NewAccel,
                            class FNetworkPredictionData_Client_Character& ClientData);
    virtual void PostUpdate(ACharacter* C, EPostUpdateMode PostUpdateMode);
    virtual bool CanCombineWith(const FSavedMovePtr& NewMove, ACharacter* Character,
                                float MaxDelta) const;
    virtual bool IsImportantMove(const FSavedMovePtr& LastAckedMove) const;
};
```

## 核心流程：预测-发送-校正

```
客户端 (Autonomous Proxy)              服务器 (Authority)
  |                                       |
  | [每帧 Tick]                           |
  |  1. 收集输入 (Acceleration, Jump)     |
  |  2. PerformMovement() [本地执行]      |
  |  3. 保存 FSavedMove                   |
  |  4. ReplicateMoveToServer()           |
  |     └── ServerMove() RPC ------------>|
  |         (发送: TimeStamp, Accel,      |--- 5. 服务器执行 PerformMovement()
  |          Location, Flags)             |       (使用客户端输入)
  |                                       |--- 6. 比较结果
  |                                       |       if (位置偏差 > 阈值):
  |  <--- ClientAdjustPosition() ---------|         发送校正
  |       (ServerLocation, ServerVelocity,|       else:
  |        ServerMovementMode)            |         发送确认
  |                                       |
  | 7. ClientAdjustPosition 处理:         |
  |    a. 将位置设置为服务器值            |
  |    b. 丢弃已确认的 SavedMoves         |
  |    c. 重新执行未确认的 SavedMoves     |
  |       (Replay)                        |
```

## ReplicateMoveToServer

```cpp
void UCharacterMovementComponent::ReplicateMoveToServer(float DeltaTime, ...)
{
    // 1. 创建新的 SavedMove
    FSavedMovePtr NewMove = CreateSavedMove();
    NewMove->SetMoveFor(CharacterOwner, DeltaTime, NewAccel, ClientData);

    // 2. 尝试合并移动（减少 RPC 调用）
    if (CanCombineMoves(NewMove, PendingMove))
    {
        CombineMoves(PendingMove, NewMove);
        return;  // 延迟发送
    }

    // 3. 发送到服务器
    CallServerMove(NewMove.Get(), PendingMove.Get(), OldMove.Get());

    // 4. 将 NewMove 加入待确认队列
    ClientData->SavedMoves.Add(NewMove);
}
```

### 移动合并优化

```
帧序列:  F1 -> F2 -> F3 -> F4

不合并: 每帧发送 RPC
  ServerMove(F1), ServerMove(F2), ServerMove(F3), ServerMove(F4)

合并后: 减少 RPC 数量
  F1 和 F2 合并 -> ServerMove(F1+F2), ServerMove(F3+F4)

合并条件 (CanCombineWith):
  - 加速度方向相近
  - 移动模式未变化
  - 跳跃状态未变化
  - 时间间隔在阈值内
```

## ServerMove：服务器处理

```cpp
void UCharacterMovementComponent::ServerMove_Implementation(
    float TimeStamp,
    FVector_NetQuantize ClientAccel,
    FVector_NetQuantize ClientLoc,
    uint8 CompressedMoveFlags,
    uint8 ClientRoll,
    uint32 View,
    uint8 ClientMovementMode)
{
    // 1. 验证时间戳（防作弊）
    if (!VerifyClientTimeStamp(TimeStamp, DeltaTime))
        return;

    // 2. 使用客户端输入执行移动
    MoveAutonomous(TimeStamp, DeltaTime, CompressedMoveFlags, ClientAccel);

    // 3. 比较服务器结果与客户端报告的位置
    FVector ServerLocation = CharacterOwner->GetActorLocation();
    float LocationError = (ServerLocation - ClientLoc).Size();

    // 4. 决定是否校正
    if (ServerShouldSendCorrection(LocationError))
    {
        ClientAdjustPosition(...);  // 发送校正 RPC
    }
    else
    {
        SendClientAckGoodMove(TimeStamp);  // 确认移动正确
    }
}
```

### 校正阈值

```cpp
// AGameNetworkManager 中的配置
float MAXPOSITIONERRORSQUARED = 3.0f;     // 位置误差平方阈值
float MAXNEARZEROVELOCITYSQUARED = 9.0f;  // 近零速度阈值
float ClientAuthorativePosition = false;   // 是否信任客户端位置
```

## 客户端校正处理

```cpp
void UCharacterMovementComponent::ClientAdjustPosition_Implementation(
    float TimeStamp,
    FVector NewLoc,
    FVector NewVel,
    UPrimitiveComponent* NewBase,
    FName NewBaseBoneName,
    bool bHasBase,
    bool bBaseRelativePosition,
    uint8 ServerMovementMode)
{
    // 1. 应用服务器位置
    CharacterOwner->SetActorLocation(NewLoc);
    Velocity = NewVel;
    SetMovementMode(EMovementMode(ServerMovementMode));

    // 2. 丢弃已确认的 SavedMoves
    ClientData->AckTimeStamp = TimeStamp;
    // 删除所有 TimeStamp <= AckTimeStamp 的 SavedMoves

    // 3. Replay：重新执行未确认的 SavedMoves
    ClientUpdatePositionAfterServerUpdate();
}

void UCharacterMovementComponent::ClientUpdatePositionAfterServerUpdate()
{
    // 从校正位置开始，重新执行所有未确认的移动
    for (FSavedMovePtr& SavedMove : ClientData->SavedMoves)
    {
        if (SavedMove->TimeStamp > ClientData->AckTimeStamp)
        {
            // 重新应用输入并执行移动
            MoveAutonomous(SavedMove->TimeStamp, SavedMove->DeltaTime,
                          SavedMove->CompressedFlags, SavedMove->Acceleration);
        }
    }
}
```

### Replay 流程图

```
校正前状态:
  SavedMoves: [M1, M2, M3, M4, M5]   (M1 最旧)
  服务器确认到: M2 (TimeStamp)
  服务器校正位置: P_server

校正过程:
  1. 丢弃 M1, M2 (已确认)
  2. 将位置设为 P_server
  3. Replay M3: P_server + M3.Input -> P3'
  4. Replay M4: P3' + M4.Input -> P4'
  5. Replay M5: P4' + M5.Input -> P5' (当前位置)

  时间轴:
  M1---M2---M3---M4---M5
        ^
    Server确认点
        |
  P_server -> Replay M3 -> Replay M4 -> Replay M5 -> 新位置
```

## 网络平滑（Smoothing）

即使校正正确，直接跳转到新位置也会造成视觉跳跃。CMC 提供了平滑机制：

```cpp
UENUM(BlueprintType)
enum class ENetworkSmoothingMode : uint8
{
    Disabled,       // 禁用平滑
    Linear,         // 线性插值
    Exponential,    // 指数插值（默认）
    Replay,         // 完整 Replay（最精确但最重）
};
```

### 平滑实现原理

```
校正瞬间:
  实际位置 (碰撞体): 跳转到校正位置 P_correct
  视觉位置 (Mesh):   保持在 P_visual (旧位置)

后续帧:
  视觉位置逐渐插值到实际位置

  帧 N:   P_visual ---- gap ---- P_correct
  帧 N+1: P_visual ------ gap -- P_correct
  帧 N+2: P_visual -------- gap  P_correct
  帧 N+3: P_visual ≈ P_correct  (平滑完成)
```

```cpp
// SmoothClientPosition 核心逻辑
void UCharacterMovementComponent::SmoothClientPosition(float DeltaSeconds)
{
    if (NetworkSmoothingMode == ENetworkSmoothingMode::Exponential)
    {
        // 指数衰减平滑
        ClientData->MeshTranslationOffset *= (1.f - FMath::Min(
            1.f, DeltaSeconds * NetworkSmoothingClientCorrectionTime));
        ClientData->MeshRotationOffset = FQuat::FastLerp(
            ClientData->MeshRotationOffset, FQuat::Identity,
            FMath::Min(1.0f, DeltaSeconds * NetworkSmoothingClientCorrectionTime));
    }
}
```

## Simulated Proxy 的处理

对于其他玩家的角色（SimulatedProxy），位置直接从服务器复制，本地进行插值平滑：

```
服务器位置复制到客户端:
  ├── RepMovement.Location    // 位置
  ├── RepMovement.Rotation    // 旋转
  ├── RepMovement.LinearVelocity  // 速度
  └── RepMovement.bSimulatedPhysicsSleep

客户端处理:
  SimulatedTick()
    ├── 使用复制的速度模拟移动
    ├── 插值到复制的位置
    └── 网络平滑避免卡顿
```

## 时间戳与防作弊

```cpp
// 服务器端时间戳验证
bool UCharacterMovementComponent::VerifyClientTimeStamp(
    float TimeStamp, float& DeltaTime)
{
    // 拒绝过旧的时间戳
    if (TimeStamp <= ClientData->CurrentTimeStamp)
        return false;

    // 限制过大的 DeltaTime（防加速外挂）
    DeltaTime = FMath::Min(DeltaTime, MaxMoveDeltaTime);

    // 检测速度异常
    if (Velocity.Size() > MaxSpeedForAntiCheat)
    {
        // 标记可疑
    }

    return true;
}
```

## 小结

CMC 的网络同步系统实现了"预测-发送-校正-重播"的经典网络移动模型：

1. **FSavedMove_Character**：保存每帧移动的输入和结果，支持校正后 Replay
2. **移动合并**：减少 RPC 频率，优化带宽
3. **服务器权威**：服务器独立模拟，超过阈值时发送位置校正
4. **Replay 机制**：校正后从服务器位置重新执行未确认的移动
5. **网络平滑**：指数衰减插值消除视觉跳跃
6. **Simulated Proxy**：其他玩家角色通过位置复制 + 本地插值处理
