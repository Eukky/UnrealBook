# 第22.1节 UInputAction / UInputMappingContext

## 源码位置

```
Engine/Plugins/EnhancedInput/Source/EnhancedInput/Public/InputAction.h
Engine/Plugins/EnhancedInput/Source/EnhancedInput/Private/InputAction.cpp
Engine/Plugins/EnhancedInput/Source/EnhancedInput/Public/InputMappingContext.h
Engine/Plugins/EnhancedInput/Source/EnhancedInput/Private/InputMappingContext.cpp
Engine/Plugins/EnhancedInput/Source/EnhancedInput/Public/PlayerMappableInputConfig.h
Engine/Plugins/EnhancedInput/Source/EnhancedInput/Public/EnhancedActionKeyMapping.h
```

## 概述

Enhanced Input System 是 UE5 中取代旧版 Input System 的新一代输入框架。它通过 `UInputAction`（抽象输入动作）和 `UInputMappingContext`（映射上下文）实现了输入逻辑与物理按键的彻底解耦。输入动作定义了"做什么"，映射上下文定义了"哪个键做这件事"，二者可以独立配置和动态切换。

## UInputAction：抽象输入动作

`UInputAction` 是一个 `UDataAsset`，代表一个逻辑上的输入动作，如"跳跃"、"移动"、"瞄准"：

```cpp
// InputAction.h
UCLASS(MinimalAPI, BlueprintType)
class UInputAction : public UDataAsset
{
    GENERATED_BODY()

public:
    // 动作描述（本地化文本）
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Description")
    FText ActionDescription;

    // 游戏暂停时是否仍触发
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = Action)
    bool bTriggerWhenPaused = false;

    // 是否消耗输入（阻止低优先级映射）
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Input Consumption")
    bool bConsumeInput = true;

    // 值类型：Bool、Axis1D、Axis2D、Axis3D
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = Action)
    EInputActionValueType ValueType = EInputActionValueType::Boolean;

    // 当多个映射同时激活时的累积行为
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = Action)
    EInputActionAccumulationBehavior AccumulationBehavior =
        EInputActionAccumulationBehavior::TakeHighestAbsoluteValue;

    // Action 级别的修饰器（所有映射共享）
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = Action)
    TArray<TObjectPtr<UInputModifier>> Modifiers;

    // Action 级别的触发器
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = Action)
    TArray<TObjectPtr<UInputTrigger>> Triggers;
};
```

### 值类型

```cpp
UENUM(BlueprintType)
enum class EInputActionValueType : uint8
{
    Boolean,   // 布尔值（按下/释放）  -> FInputActionValue::Get<bool>()
    Axis1D,    // 一维轴（如扳机）    -> FInputActionValue::Get<float>()
    Axis2D,    // 二维轴（如摇杆）    -> FInputActionValue::Get<FVector2D>()
    Axis3D,    // 三维轴（如陀螺仪）  -> FInputActionValue::Get<FVector>()
};
```

### 累积行为

```cpp
enum class EInputActionAccumulationBehavior : uint8
{
    TakeHighestAbsoluteValue,  // 取最大绝对值（默认）
    Cumulative,                // 累加所有输入
};
```

```
示例 - WASD 移动 (Axis2D):

TakeHighestAbsoluteValue:
  W(+Y=1.0) + S(-Y=1.0) -> Y = 1.0  (取最大绝对值)

Cumulative:
  W(+Y=1.0) + S(-Y=1.0) -> Y = 0.0  (相互抵消)
```

## UInputMappingContext：映射上下文

`UInputMappingContext`（IMC）定义了一组从物理按键到 InputAction 的映射关系：

```cpp
// InputMappingContext.h
UCLASS(MinimalAPI, BlueprintType, config = Input)
class UInputMappingContext : public UDataAsset
{
    GENERATED_BODY()

protected:
    // 默认按键映射数据
    UPROPERTY(config, BlueprintReadOnly, EditAnywhere, Category = "Mappings")
    FInputMappingContextMappingData DefaultKeyMappings;

    // 可选的备用映射数据（如手柄映射）
    UPROPERTY(config, BlueprintReadOnly, EditAnywhere, Category = "Mappings")
    TMap<FGameplayTag, FInputMappingContextMappingData> AlternateKeyMappings;

public:
    // 获取所有映射
    const TArray<FEnhancedActionKeyMapping>& GetMappings() const;

    // 映射重建（添加/移除映射）
    FEnhancedActionKeyMapping& MapKey(const UInputAction* Action, FKey Key);
    void UnmapKey(const UInputAction* Action, FKey Key);
    void UnmapAction(const UInputAction* Action);
    void UnmapAll();
};
```

### FEnhancedActionKeyMapping：单个按键映射

```cpp
USTRUCT(BlueprintType)
struct FEnhancedActionKeyMapping
{
    GENERATED_BODY()

    // 映射到的 InputAction
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Input")
    TObjectPtr<const UInputAction> Action;

    // 物理按键
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Input")
    FKey Key;

    // 此映射的修饰器链（在 Action 级别修饰器之前执行）
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Input")
    TArray<TObjectPtr<UInputModifier>> Modifiers;

    // 此映射的触发器（与 Action 级别触发器组合）
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Input")
    TArray<TObjectPtr<UInputTrigger>> Triggers;

    // 是否自动为此映射配置默认触发器
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Input")
    bool bIsPlayerMappable = false;
};
```

### 映射架构图

```
UInputMappingContext ("Combat")
  ├── Mapping: [LMB] -> IA_Attack
  │     ├── Modifiers: (none)
  │     └── Triggers: [Pressed]
  ├── Mapping: [RMB] -> IA_Block
  │     ├── Modifiers: (none)
  │     └── Triggers: [Hold, Threshold=0.3s]
  ├── Mapping: [WASD] -> IA_Move
  │     ├── Modifiers: [Swizzle(YXZ), Negate(Y)]
  │     └── Triggers: (default)
  └── Mapping: [Space] -> IA_Jump
        └── Triggers: [Pressed]

UInputMappingContext ("Vehicle")
  ├── Mapping: [WASD] -> IA_Steer
  ├── Mapping: [LShift] -> IA_Boost
  └── Mapping: [Space] -> IA_Brake
```

## 映射优先级

多个 IMC 可以同时激活，通过优先级（Priority）决定冲突解析：

```cpp
// 添加映射上下文时指定优先级
Subsystem->AddMappingContext(CombatContext, Priority = 1);
Subsystem->AddMappingContext(VehicleContext, Priority = 2);  // 更高优先级
```

```
优先级解析:
  高优先级 Context 的映射优先被处理
  如果高优先级 Context 的 Action 设置了 bConsumeInput = true，
  则低优先级 Context 中相同按键的映射不会触发

+----------+------+----------+-----------+
| 优先级   | IMC  | 按键     | Action    |
+----------+------+----------+-----------+
| 2 (高)   | 车辆 | Space    | IA_Brake  | <- 优先响应
| 1 (低)   | 战斗 | Space    | IA_Jump   | <- 被消耗，不触发
+----------+------+----------+-----------+
```

## UPlayerMappableInputConfig

为玩家自定义按键映射提供支持：

```cpp
UCLASS(BlueprintType)
class UPlayerMappableInputConfig : public UPrimaryDataAsset
{
    GENERATED_BODY()

public:
    // 此配置包含的映射上下文列表
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Input")
    TArray<FMappableConfigPair> Contexts;

    // 是否在设置中强制注册所有映射上下文
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Input")
    bool bForceRegisterWithSettings = true;
};
```

## FInputActionInstance：运行时实例

每个玩家对每个 InputAction 持有一个运行时实例：

```cpp
struct FInputActionInstance
{
    // 当前处理后的值
    FInputActionValue Value;

    // 当前触发事件
    ETriggerEvent TriggerEvent;

    // 已持续时间（从开始处理输入起）
    float ElapsedProcessedTime;

    // 已触发时间（处于 Triggered 状态的时间）
    float ElapsedTriggeredTime;

    // 此 Instance 关联的 Action
    const UInputAction* SourceAction;

    // 修饰器和触发器实例
    TArray<UInputModifier*> Modifiers;
    TArray<UInputTrigger*> Triggers;
};
```

## 输入处理流水线

```
物理设备输入 (FKey Value)
       |
       v
  [Per-Mapping Modifiers]        // 映射级修饰器
       |
       v
  [Per-Action Modifiers]         // Action 级修饰器
       |
       v
  修改后的 FInputActionValue
       |
       v
  [Per-Mapping Triggers]         // 映射级触发器
       |
       v
  [Per-Action Triggers]          // Action 级触发器
       |
       v
  ETriggerEvent (Started/Ongoing/Triggered/Completed/Canceled)
       |
       v
  绑定的回调函数
```

## 运行时 Context 切换

```cpp
// 典型使用场景: 上车/下车
void AMyCharacter::EnterVehicle()
{
    if (auto* Subsystem = ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(
            GetController<APlayerController>()->GetLocalPlayer()))
    {
        // 移除步行映射
        Subsystem->RemoveMappingContext(OnFootContext);
        // 添加载具映射
        Subsystem->AddMappingContext(VehicleContext, 1);
    }
}
```

## 小结

Enhanced Input 的核心架构设计实现了三层解耦：

1. **UInputAction**：定义抽象的输入意图（"跳跃"），与具体按键无关
2. **UInputMappingContext**：建立物理按键到 Action 的映射，可运行时动态切换
3. **优先级系统**：多个 Context 共存时通过优先级和 Input Consumption 机制解决冲突
4. **UPlayerMappableInputConfig**：支持玩家自定义按键配置
5. **值类型系统**：Bool/Axis1D/Axis2D/Axis3D 覆盖从数字按键到模拟摇杆的全部输入场景
