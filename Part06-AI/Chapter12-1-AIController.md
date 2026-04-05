# 第12.1节 AAIController 与 AI 感知

> **源码路径**：
> - `Engine/Source/Runtime/AIModule/Classes/AIController.h`
> - `Engine/Source/Runtime/AIModule/Classes/Perception/AIPerceptionComponent.h`
> **核心类**：`AAIController`、`UAIPerceptionComponent`、`UAISense`、`UAISenseConfig`

---

## 1. AAIController 概述

`AAIController` 是 AI 控制的 Pawn 的控制器基类，继承自 `AController`。它是 AI 决策系统（行为树、EQS 等）与 Pawn 之间的桥梁。

```cpp
// Engine/Source/Runtime/AIModule/Classes/AIController.h
UCLASS(ClassGroup = AI, BlueprintType, Blueprintable)
class AAIController : public AController,
                      public IAIPerceptionListenerInterface,
                      public IGameplayTaskOwnerInterface,
                      public IGenericTeamAgentInterface
{
    GENERATED_BODY()

protected:
    // Pawn Possess 时自动启动 AI 逻辑
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = AI)
    uint32 bStartAILogicOnPossess : 1;

    // Pawn UnPossess 时停止 AI 逻辑
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = AI)
    uint32 bStopAILogicOnUnpossess : 1;

public:
    // 大脑组件（行为树/状态机等）
    UPROPERTY(BlueprintReadWrite)
    TObjectPtr<UBrainComponent> BrainComponent;

    // AI 感知组件
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly)
    TObjectPtr<UAIPerceptionComponent> PerceptionComponent;

    // 黑板组件
    UPROPERTY(BlueprintReadOnly)
    TObjectPtr<UBlackboardComponent> Blackboard;

    // 路径跟随组件
    UPROPERTY(BlueprintReadOnly)
    TObjectPtr<UPathFollowingComponent> PathFollowingComponent;

    // 运行行为树
    UFUNCTION(BlueprintCallable)
    bool RunBehaviorTree(UBehaviorTree* BTAsset);

    // 移动到位置
    UFUNCTION(BlueprintCallable)
    FPathFollowingRequestResult MoveTo(const FAIMoveRequest& MoveRequest);

    // 移动到 Actor
    UFUNCTION(BlueprintCallable)
    FPathFollowingRequestResult MoveToActor(AActor* Goal, ...);

    // 移动到位置
    UFUNCTION(BlueprintCallable)
    FPathFollowingRequestResult MoveToLocation(FVector Dest, ...);
};
```

---

## 2. AIController 核心组件架构

```
AAIController
    ├── UBrainComponent (行为驱动)
    │       └── UBehaviorTreeComponent (行为树)
    │
    ├── UAIPerceptionComponent (感知系统)
    │       ├── UAISense_Sight (视觉)
    │       ├── UAISense_Hearing (听觉)
    │       ├── UAISense_Damage (伤害)
    │       ├── UAISense_Touch (触觉)
    │       └── UAISense_Team (队伍感知)
    │
    ├── UBlackboardComponent (数据黑板)
    │       └── 存储 AI 决策数据
    │
    └── UPathFollowingComponent (路径跟随)
            └── 执行导航移动
```

---

## 3. UAIPerceptionComponent — 感知系统

感知组件管理 AI 对世界的感知能力：

```cpp
UCLASS(ClassGroup = AI, meta = (BlueprintSpawnableComponent))
class UAIPerceptionComponent : public UActorComponent
{
public:
    // 配置的感知通道
    UPROPERTY(EditAnywhere)
    TArray<TObjectPtr<UAISenseConfig>> SensesConfig;

    // 感知事件回调
    UPROPERTY(BlueprintAssignable)
    FActorPerceptionUpdatedDelegate OnTargetPerceptionUpdated;

    // 获取已感知的 Actor
    void GetCurrentlyPerceivedActors(
        TSubclassOf<UAISense> SenseToUse,
        TArray<AActor*>& OutActors) const;

    // 获取指定 Actor 的感知信息
    bool GetActorsPerception(AActor* Actor,
                             FActorPerceptionBlueprintInfo& Info) const;
};
```

---

## 4. UAISense — 感知通道

### 4.1 视觉感知 (Sight)

```cpp
// 配置视觉感知
UAISenseConfig_Sight* SightConfig = NewObject<UAISenseConfig_Sight>();
SightConfig->SightRadius = 3000.f;           // 视野距离
SightConfig->LoseSightRadius = 3500.f;       // 失去视野距离
SightConfig->PeripheralVisionAngleDegrees = 90.f; // 视野角度（半角）
SightConfig->SetMaxAge(5.f);                 // 记忆持续时间

SightConfig->DetectionByAffiliation.bDetectEnemies = true;
SightConfig->DetectionByAffiliation.bDetectFriendlies = false;
SightConfig->DetectionByAffiliation.bDetectNeutrals = true;
```

### 4.2 听觉感知 (Hearing)

```cpp
// 发出声音事件
UAISense_Hearing::ReportNoiseEvent(
    GetWorld(),
    FAINoiseEvent(
        NoiseLocation,      // 声音位置
        Loudness,           // 音量 (0-1)
        NoiseInstigator,    // 制造声音的 Actor
        MaxRange,           // 最大传播距离
        Tag                 // 标签 (用于过滤)
    )
);
```

### 4.3 伤害感知 (Damage)

```cpp
// 报告伤害事件
UAISense_Damage::ReportDamageEvent(
    GetWorld(),
    FAIDamageEvent(
        DamagedActor,       // 受伤者
        Instigator,         // 施害者
        DamageAmount,       // 伤害量
        EventLocation,      // 事件位置
        HitLocation         // 命中位置
    )
);
```

---

## 5. 感知事件处理流程

```
世界事件 (可见/声音/伤害)
    │
    ▼
UAISense::Update()
    │ 检测所有已注册的 Stimulus 源
    │
    ▼
UAIPerceptionSystem::ProcessStimuli()
    │ 对每个已注册的 AIController
    │ 评估 Stimulus 是否被感知
    │
    ▼
UAIPerceptionComponent::ProcessStimuli()
    │
    ├── 更新已感知 Actor 列表
    │
    ├── 触发 OnTargetPerceptionUpdated 委托
    │       参数: Actor, FAIStimulus
    │
    └── 更新 Blackboard (如果配置)
            SetValueAsObject("TargetActor", PerceivedActor)
```

### FAIStimulus 结构

```cpp
struct FAIStimulus
{
    float Age;                    // 感知年龄
    float ExpirationAge;          // 过期时间
    float Strength;               // 信号强度
    FVector StimulusLocation;     // 信号位置
    FVector ReceiverLocation;     // 接收者位置
    bool bSuccessfullySensed;     // 是否成功感知
    TSubclassOf<UAISense> Type;   // 感知类型
};
```

---

## 6. 感知系统配置示例

```cpp
// 在 AIController 构造函数中配置
AAIController::AMyAIController()
{
    // 创建感知组件
    PerceptionComponent = CreateDefaultSubobject<UAIPerceptionComponent>(
        TEXT("PerceptionComp"));

    // 视觉
    UAISenseConfig_Sight* Sight = NewObject<UAISenseConfig_Sight>();
    Sight->SightRadius = 2000.f;
    Sight->PeripheralVisionAngleDegrees = 60.f;
    PerceptionComponent->ConfigureSense(*Sight);

    // 听觉
    UAISenseConfig_Hearing* Hearing = NewObject<UAISenseConfig_Hearing>();
    Hearing->HearingRange = 1500.f;
    PerceptionComponent->ConfigureSense(*Hearing);

    // 设置主导感知
    PerceptionComponent->SetDominantSense(UAISense_Sight::StaticClass());
}
```

---

## 7. AIController 生命周期

```
Possess(Pawn)
    │
    ├── OnPossess()
    │
    ├── if (bStartAILogicOnPossess)
    │       RunBehaviorTree(DefaultBT)
    │
    ├── 感知系统开始更新
    │
    └── PathFollowing 准备就绪

UnPossess()
    │
    ├── if (bStopAILogicOnUnpossess)
    │       StopBehaviorTree()
    │
    └── 清理感知数据
```

---

## 8. Team Agent 接口

```cpp
// 队伍关系查询
class IGenericTeamAgentInterface
{
    virtual FGenericTeamId GetGenericTeamId() const;
    virtual ETeamAttitude::Type GetTeamAttitudeTowards(const AActor& Other) const;
};

enum ETeamAttitude
{
    Friendly,   // 友方
    Neutral,    // 中立
    Hostile     // 敌对
};
```

感知系统使用 Team Agent 接口决定是否感知特定 Actor。

---

## 9. 小结

`AAIController` 是 UE5 AI 系统的中枢，整合了行为决策（BrainComponent）、环境感知（PerceptionComponent）、数据存储（Blackboard）和移动执行（PathFollowing）。感知系统通过 `UAISense` 的多通道设计（视觉、听觉、伤害等）提供了灵活的世界感知能力，并通过事件驱动模式将感知结果传递给决策系统。
