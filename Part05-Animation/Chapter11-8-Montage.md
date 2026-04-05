# 第11.8节 动画蒙太奇与动画通知

> **源码路径**：
> - `Engine/Source/Runtime/Engine/Classes/Animation/AnimMontage.h`
> - `Engine/Source/Runtime/Engine/Private/Animation/AnimMontage.cpp`
> - `Engine/Source/Runtime/Engine/Classes/Animation/AnimNotifies/AnimNotify.h`
> - `Engine/Source/Runtime/AnimGraphRuntime/Public/AnimNodes/AnimNode_Slot.h`

## 1. 概述

动画蒙太奇（Animation Montage）是 UE5 中用于程序化控制动画播放的高级系统。与 AnimGraph 中的状态机/混合空间不同，Montage 允许从 Gameplay 代码直接触发动画播放、跳转 Section、控制混合权重。同时，Montage 也是动画通知（AnimNotify）的主要载体。

## 2. UAnimMontage 数据结构

```cpp
UCLASS()
class UAnimMontage : public UAnimCompositeBase
{
    // Slot 轨道列表（每个轨道对应一个 Slot 名称）
    UPROPERTY()
    TArray<FSlotAnimationTrack> SlotAnimTracks;

    // Section 列表（用于跳转和循环控制）
    UPROPERTY()
    TArray<FCompositeSection> CompositeSections;

    // 混入/混出设置
    UPROPERTY()
    FAlphaBlend BlendIn;
    UPROPERTY()
    FAlphaBlend BlendOut;

    // 混出触发时间（从结尾倒数）
    UPROPERTY()
    float BlendOutTriggerTime;

    // Blend Profile（per-bone 混合权重）
    UPROPERTY()
    TObjectPtr<UBlendProfile> BlendProfileIn;
    UPROPERTY()
    TObjectPtr<UBlendProfile> BlendProfileOut;

    // Sync Group 名称
    UPROPERTY()
    FName SyncGroup;

    // Time Stretch Curve（时间拉伸曲线）
    UPROPERTY()
    FTimeStretchCurve TimeStretchCurve;
};
```

## 3. Section 与 Slot

### 3.1 Section —— 段落控制

```
UAnimMontage 时间线
├─────────┬───────────┬──────────┬─────────┤
│ Default │  Loop     │  Attack  │  End    │
│  0.0s   │  0.5s     │  1.2s    │  2.0s   │
├─────────┴───────────┴──────────┴─────────┤

Section 跳转规则:
  Default.NextSection = "Loop"
  Loop.NextSection = "Loop"      // 循环
  Attack.NextSection = "End"
  End.NextSection = NAME_None    // 播放结束

代码控制:
  Montage_JumpToSection("Attack") // 从任意位置跳到 Attack
  Montage_SetNextSection("Loop", "Attack") // 修改 Loop 的下一段
```

### 3.2 Slot —— 插槽系统

```
AnimGraph
├─ 状态机输出 (BaseLayer)
│   │
│   └─ FAnimNode_Slot (SlotName = "DefaultSlot")
│       ├─ Source: 状态机输出的姿势
│       ├─ Montage 权重 > 0 时: 混合 Montage 姿势
│       └─ Montage 权重 = 0 时: 直通 Source 姿势
│
├─ 上半身层
│   └─ FAnimNode_Slot (SlotName = "UpperBody")
│       └─ 仅混合上半身骨骼
│
└─ 面部层
    └─ FAnimNode_Slot (SlotName = "FaceFX")
```

## 4. FAnimMontageInstance —— 运行时实例

```cpp
struct FAnimMontageInstance
{
    // 引用的 Montage 资产
    TObjectPtr<UAnimMontage> Montage;

    // 当前播放位置
    float Position;

    // 播放速率
    float PlayRate;

    // 当前混合权重
    float Weight;

    // 目标混合权重（用于 BlendIn/BlendOut）
    float DesiredWeight;

    // 是否活跃
    bool bPlaying;

    // 当前所在的 Section
    int32 CurrentSection;

    // 回调委托
    FOnMontageEnded OnMontageEnded;
    FOnMontageBlendingOutStarted OnMontageBlendingOut;

    // 推进播放位置
    void Advance(float DeltaTime,
                 FRootMotionMovementParams* OutRootMotionParams);
};
```

## 5. Montage 播放流程

```
[Gameplay Code]
AnimInstance->Montage_Play(AttackMontage, 1.0f)
│
├─ [1] 创建 FAnimMontageInstance
│   ├─ 设置 Montage 引用
│   ├─ 设置初始位置 / 播放速率
│   ├─ 启动 BlendIn
│   └─ 添加到 AnimInstance.MontageInstances[]
│
├─ [2] 每帧 Update
│   ├─ FAnimMontageInstance::Advance(DeltaTime)
│   │   ├─ Position += DeltaTime * PlayRate
│   │   ├─ 检查 Section 边界 → 自动跳转
│   │   ├─ 检查 BlendOut 触发时间
│   │   └─ 处理 Root Motion 提取
│   │
│   └─ FAnimNode_Slot::Update()
│       └─ 收集该 Slot 的 Montage 权重
│
├─ [3] 每帧 Evaluate
│   └─ FAnimNode_Slot::Evaluate()
│       ├─ Source.Evaluate() → BasePose
│       ├─ Montage.Evaluate() → MontagePose
│       └─ Blend(BasePose, MontagePose, MontageWeight)
│
└─ [4] 播放结束
    ├─ 触发 BlendOut
    ├─ BlendOut 完成后触发 OnMontageEnded
    └─ 移除 FAnimMontageInstance
```

## 6. 动画通知系统

### 6.1 UAnimNotify —— 瞬时通知

```cpp
UCLASS(abstract, Blueprintable)
class UAnimNotify : public UObject
{
    // 通知触发时调用
    virtual void Notify(USkeletalMeshComponent* MeshComp,
                        UAnimSequenceBase* Animation,
                        const FAnimNotifyEventReference& EventReference);

    // 蓝图可覆写版本
    UFUNCTION(BlueprintImplementableEvent)
    bool Received_Notify(USkeletalMeshComponent* MeshComp,
                         UAnimSequenceBase* Animation,
                         const FAnimNotifyEventReference& EventReference);
};

// 内置通知示例
class UAnimNotify_PlaySound : public UAnimNotify { ... };
class UAnimNotify_PlayParticleEffect : public UAnimNotify { ... };
```

### 6.2 UAnimNotifyState —— 持续时间通知

```cpp
UCLASS(abstract, Blueprintable)
class UAnimNotifyState : public UObject
{
    // 通知开始
    virtual void NotifyBegin(USkeletalMeshComponent* MeshComp,
                             UAnimSequenceBase* Animation,
                             float TotalDuration,
                             const FAnimNotifyEventReference& EventReference);

    // 每帧 Tick
    virtual void NotifyTick(USkeletalMeshComponent* MeshComp,
                            UAnimSequenceBase* Animation,
                            float FrameDeltaTime,
                            const FAnimNotifyEventReference& EventReference);

    // 通知结束
    virtual void NotifyEnd(USkeletalMeshComponent* MeshComp,
                           UAnimSequenceBase* Animation,
                           const FAnimNotifyEventReference& EventReference);
};
```

### 6.3 通知时间线

```
Montage 时间线
0.0s        0.5s        1.0s        1.5s        2.0s
├───────────┼───────────┼───────────┼───────────┤
│           │           │           │           │
│     ▼ PlaySound      ▼ SpawnEffect           │
│           │           │           │           │
│     ├─────────────────────┤                   │
│     │  NotifyState:       │                   │
│     │  DisableRootMotion  │                   │
│     │  Begin    Tick  End │                   │
│           │           │           │           │
│                 ▼ Custom: ApplyDamage         │
```

## 7. 通知队列与触发

```cpp
// 通知队列管理
struct FAnimNotifyQueue
{
    // 待触发的通知列表
    TArray<FAnimNotifyEventReference> AnimNotifies;

    // 添加通知
    void AddAnimNotify(const FAnimNotifyEvent* Notify, float TriggerTime);

    // 触发所有到期通知
    void TriggerAnimNotifies(USkeletalMeshComponent* MeshComp,
                             float CurrentTime);
};
```

## 8. Montage 高级 API

```cpp
class UAnimInstance
{
    // 基础播放
    float Montage_Play(UAnimMontage* Montage,
                       float PlayRate = 1.f,
                       EMontagePlayReturnType ReturnType = ...,
                       float StartPosition = 0.f,
                       bool bStopAllMontages = true);

    // 停止
    void Montage_Stop(float BlendOutTime,
                      const UAnimMontage* Montage = nullptr);

    // 暂停/恢复
    void Montage_Pause(const UAnimMontage* Montage = nullptr);
    void Montage_Resume(const UAnimMontage* Montage = nullptr);

    // Section 控制
    void Montage_JumpToSection(FName SectionName, ...);
    void Montage_JumpToSectionsEnd(FName SectionName, ...);
    void Montage_SetNextSection(FName SectionNameToChange,
                                FName NextSection, ...);

    // 状态查询
    bool Montage_IsPlaying(const UAnimMontage* Montage) const;
    bool Montage_IsActive(const UAnimMontage* Montage) const;
    float Montage_GetPosition(const UAnimMontage* Montage) const;
    FName Montage_GetCurrentSection(const UAnimMontage* Montage) const;
};
```

## 9. Root Motion 与 Montage

Montage 是 Root Motion 的主要来源之一：

```
Montage 播放中:
├─ AnimMontageInstance::Advance()
│   └─ 提取 Root Motion Transform
│
├─ AnimInstance::ExtractRootMotionFromMontage()
│   └─ 收集所有活跃 Montage 的 Root Motion
│
└─ CharacterMovementComponent::PerformMovement()
    └─ 应用 Root Motion 到角色位移
```

## 10. 小结

Montage 和 AnimNotify 系统构成了 Gameplay 与动画系统之间的桥梁：

1. **程序化控制** —— 从代码直接驱动动画播放、Section 跳转
2. **Slot 混合** —— 通过 AnimGraph 中的 Slot 节点与底层动画混合
3. **Section 系统** —— 支持动画的分段、循环、跳转
4. **通知机制** —— 在动画时间线上精确触发 Gameplay 事件
5. **Time Stretch** —— 支持非线性时间缩放，适配 Gameplay 时序
