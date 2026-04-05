# 第22.2节 输入修饰器与触发器

## 源码位置

```
Engine/Plugins/EnhancedInput/Source/EnhancedInput/Public/InputModifiers.h
Engine/Plugins/EnhancedInput/Source/EnhancedInput/Private/InputModifiers.cpp
Engine/Plugins/EnhancedInput/Source/EnhancedInput/Public/InputTriggers.h
Engine/Plugins/EnhancedInput/Source/EnhancedInput/Private/InputTriggers.cpp
Engine/Plugins/EnhancedInput/Source/EnhancedInput/Public/InputActionValue.h
```

## 概述

Enhanced Input 的数据处理流水线由两个核心组件构成：**Modifier**（修饰器）负责变换输入值，**Trigger**（触发器）负责决定何时触发事件。两者组成链式流水线，将原始设备输入转化为游戏逻辑可消费的事件。

## UInputModifier：输入修饰器

### 基类定义

```cpp
// InputModifiers.h
UCLASS(Abstract, Blueprintable, EditInlineNew, CollapseCategories, Config = Input)
class UInputModifier : public UObject
{
    GENERATED_BODY()

protected:
    // 子类重写此函数实现修饰逻辑
    virtual FInputActionValue ModifyRaw_Implementation(
        const UEnhancedPlayerInput* PlayerInput,
        FInputActionValue CurrentValue,
        float DeltaTime)
    {
        return CurrentValue;  // 默认不修改
    }

public:
    // 链中调用的公共接口
    UFUNCTION(BlueprintCallable, BlueprintNativeEvent)
    FInputActionValue ModifyRaw(
        const UEnhancedPlayerInput* PlayerInput,
        FInputActionValue CurrentValue,
        float DeltaTime) const;
};
```

### 修饰器链处理顺序

```
原始输入值 (Raw Value)
     |
     v
[Modifier 1] -- Dead Zone
     |
     v
[Modifier 2] -- Scalar
     |
     v
[Modifier 3] -- Negate
     |
     v
最终值 (Modified Value) -> 传递给 Trigger
```

### 内置修饰器一览

#### UInputModifierDeadZone（死区）

```cpp
UCLASS(NotBlueprintable, meta = (DisplayName = "Dead Zone"))
class UInputModifierDeadZone : public UInputModifier
{
    UPROPERTY(EditInstanceOnly, BlueprintReadWrite, Category = Settings)
    float LowerThreshold = 0.2f;     // 低于此值视为 0

    UPROPERTY(EditInstanceOnly, BlueprintReadWrite, Category = Settings)
    float UpperThreshold = 1.0f;     // 高于此值截断为 1

    UPROPERTY(EditInstanceOnly, BlueprintReadWrite, Category = Settings)
    EDeadZoneType Type = EDeadZoneType::Radial;  // 死区类型
};
```

```
死区类型:
  Axial:           各轴独立处理（矩形死区）
  Radial (Smooth):  所有轴统一处理（圆形死区，平滑过渡）
  UnscaledRadial:   圆形死区但无平滑（可能有"跳跃感"）

输入值与输出值关系 (Radial):
  Input   Output
  0.0     0.0    (在死区内)
  0.1     0.0    (在死区内, LowerThreshold=0.2)
  0.2     0.0    (刚好在边界)
  0.3     0.125  (线性映射: (0.3-0.2)/(1.0-0.2))
  0.6     0.5
  1.0     1.0
```

#### UInputModifierScalar（标量缩放）

```cpp
UCLASS(NotBlueprintable, meta = (DisplayName = "Scalar"))
class UInputModifierScalar : public UInputModifier
{
    UPROPERTY(EditInstanceOnly, BlueprintReadWrite, Category = Settings)
    FVector Scalar = FVector::OneVector;  // 各轴缩放因子
};
```

#### UInputModifierNegate（取反）

```cpp
UCLASS(NotBlueprintable, meta = (DisplayName = "Negate"))
class UInputModifierNegate : public UInputModifier
{
    UPROPERTY(EditInstanceOnly, BlueprintReadWrite, Category = Settings)
    bool bX = true;
    bool bY = true;
    bool bZ = true;
    // 选择性取反各轴
};
```

#### UInputModifierSwizzle（轴交换）

```cpp
UENUM(BlueprintType)
enum class EInputAxisSwizzle : uint8
{
    YXZ,   // 交换 X 和 Y
    ZYX,   // 交换 X 和 Z
    XZY,   // 交换 Y 和 Z
    YZX,
    ZXY,
};

UCLASS(NotBlueprintable, meta = (DisplayName = "Swizzle Input Axis Values"))
class UInputModifierSwizzleAxis : public UInputModifier
{
    UPROPERTY(EditInstanceOnly, BlueprintReadWrite, Category = Settings)
    EInputAxisSwizzle Order = EInputAxisSwizzle::YXZ;
};
```

#### UInputModifierSmoothDelta（平滑增量）

```cpp
UCLASS(NotBlueprintable, meta = (DisplayName = "Smooth Delta"))
class UInputModifierSmoothDelta : public UInputModifier
{
    UPROPERTY(EditInstanceOnly, BlueprintReadWrite, Category = Settings)
    ENormalizeInputSmoothingType SmoothingMethod = ENormalizeInputSmoothingType::Lerp;

    UPROPERTY(EditInstanceOnly, BlueprintReadWrite, Category = Settings)
    float Speed = 0.5f;
};
```

#### 其他内置修饰器

```
+---------------------------+--------------------------------------------+
| 修饰器                    | 功能                                       |
+---------------------------+--------------------------------------------+
| UInputModifierFOVScaling  | 根据 FOV 缩放输入（瞄准时降低灵敏度）     |
| UInputModifierToWorldSpace| 将输入从屏幕空间转换为世界空间             |
| UInputModifierResponseCurve| 应用响应曲线（线性/S曲线等）              |
+---------------------------+--------------------------------------------+
```

### WASD 移动的修饰器配置示例

```
IMC "OnFoot":
  W -> IA_Move [Modifiers: Swizzle(YXZ)]              // W = +Y -> 映射到 +X (前进)
  S -> IA_Move [Modifiers: Swizzle(YXZ), Negate(X)]   // S = +Y -> -X (后退)
  A -> IA_Move [Modifiers: Negate(X)]                  // A = +X -> -X (左移)
  D -> IA_Move [Modifiers: (none)]                     // D = +X (右移)

IA_Move (Action-level):
  Modifiers: [DeadZone(0.1)]
  ValueType: Axis2D
```

## UInputTrigger：输入触发器

### 基类定义

```cpp
// InputTriggers.h
UCLASS(Abstract, Blueprintable, EditInlineNew, CollapseCategories, Config = Input)
class UInputTrigger : public UObject
{
    GENERATED_BODY()

protected:
    // 返回触发器的类型（Explicit/Implicit/Blocker）
    virtual ETriggerType GetTriggerType_Implementation() const
    { return ETriggerType::Explicit; }

    // 每帧更新触发状态
    virtual ETriggerState UpdateState_Implementation(
        const UEnhancedPlayerInput* PlayerInput,
        FInputActionValue ModifiedValue,
        float DeltaTime);

public:
    // 激活阈值（输入值超过此值视为"有输入"）
    UPROPERTY(EditAnywhere, Config, BlueprintReadWrite, Category = "Trigger Settings")
    float ActuationThreshold = 0.5f;

    // 前一帧的值
    UPROPERTY(BlueprintReadOnly)
    FInputActionValue LastValue;
};
```

### ETriggerState 与 ETriggerEvent

```cpp
// 触发器内部状态
enum class ETriggerState : uint8
{
    None,       // 无输入
    Ongoing,    // 正在监测（条件尚未满足）
    Triggered,  // 条件已满足
};

// 对外暴露的触发事件（Action 的整体解释）
enum class ETriggerEvent : uint8
{
    None       = 0x0,     // 无事件
    Triggered  = 1 << 0,  // 触发（最常用）
    Started    = 1 << 1,  // 开始（从 None 到 Ongoing/Triggered）
    Ongoing    = 1 << 2,  // 持续中（Ongoing -> Ongoing）
    Canceled   = 1 << 3,  // 取消（Ongoing -> None，未达到 Triggered）
    Completed  = 1 << 4,  // 完成（Triggered -> None）
};
```

### 状态转换图

```
        +------+
   +--->| None |<---+
   |    +------+    |
   |      |   ^     |
   |  Started |  Canceled
   |      |   |     |
   |      v   |     |
   |  +--------+   |
   |  | Ongoing |---+
   |  +--------+
   |      |
   |  Triggered
   |      |
   |      v
   |  +-----------+
   +--| Triggered |
Completed +-----------+
```

### 触发器类型

```cpp
enum class ETriggerType : uint8
{
    Explicit,  // 显式触发器：任一 Explicit 触发则 Action 触发
    Implicit,  // 隐式触发器：所有 Implicit 都触发时 Action 才触发
    Blocker    // 阻塞器：当 IsBlocking 返回 true 时阻止所有触发
};
```

### 内置触发器

#### UInputTriggerDown（按下）

```cpp
// 按键被按住时每帧触发 Triggered
// 这是没有指定任何触发器时的默认行为
UCLASS(NotBlueprintable, meta = (DisplayName = "Down"))
class UInputTriggerDown : public UInputTrigger
{
    // 只要值 > ActuationThreshold 就返回 Triggered
    virtual ETriggerState UpdateState_Implementation(...) override
    {
        return IsActuated(ModifiedValue) ? ETriggerState::Triggered : ETriggerState::None;
    }
};
```

#### UInputTriggerPressed（按下瞬间）

```cpp
// 仅在按下的那一帧触发
UCLASS(NotBlueprintable, meta = (DisplayName = "Pressed"))
class UInputTriggerPressed : public UInputTrigger
{
    virtual ETriggerState UpdateState_Implementation(...) override
    {
        if (IsActuated(ModifiedValue) && !IsActuated(LastValue))
            return ETriggerState::Triggered;  // 从无到有的瞬间
        return ETriggerState::None;
    }
};
```

#### UInputTriggerReleased（释放瞬间）

```cpp
// 仅在释放的那一帧触发
UCLASS(NotBlueprintable, meta = (DisplayName = "Released"))
class UInputTriggerReleased : public UInputTrigger
{
    virtual ETriggerState UpdateState_Implementation(...) override
    {
        if (!IsActuated(ModifiedValue) && IsActuated(LastValue))
            return ETriggerState::Triggered;  // 从有到无的瞬间
        return ETriggerState::None;
    }
};
```

#### UInputTriggerHold（长按）

```cpp
// 按住超过指定时间后触发
UCLASS(NotBlueprintable, meta = (DisplayName = "Hold"))
class UInputTriggerHold : public UInputTriggerTimedBase
{
    // 需要持续按住的时间
    UPROPERTY(EditInstanceOnly, BlueprintReadWrite, Category = "Trigger Settings")
    float HoldTimeThreshold = 1.0f;

    // 是否仅在到达阈值时触发一次
    UPROPERTY(EditInstanceOnly, BlueprintReadWrite, Category = "Trigger Settings")
    bool bIsOneShot = false;
};
```

```
Hold 时序 (HoldTimeThreshold = 0.5s):

时间:    0    0.1   0.2   0.3   0.4   0.5   0.6   释放
按键:    ↓────────────────────────────────────────↑
状态:    Started -> Ongoing -> Ongoing -> Triggered -> Triggered -> Completed
事件:    Started    Ongoing    Ongoing    Triggered    Triggered    Completed
```

#### UInputTriggerTap（轻点）

```cpp
// 快速按下并释放（在阈值时间内）时触发
UCLASS(NotBlueprintable, meta = (DisplayName = "Tap"))
class UInputTriggerTap : public UInputTriggerTimedBase
{
    UPROPERTY(EditInstanceOnly, BlueprintReadWrite, Category = "Trigger Settings")
    float TapReleaseTimeThreshold = 0.2f;  // 必须在此时间内释放
};
```

#### UInputTriggerChordAction（组合键）

```cpp
// 需要另一个 Action 同时处于 Triggered 状态
UCLASS(NotBlueprintable, meta = (DisplayName = "Chorded Action"))
class UInputTriggerChordAction : public UInputTrigger
{
    UPROPERTY(EditInstanceOnly, BlueprintReadWrite, Category = "Trigger Settings")
    TObjectPtr<const UInputAction> ChordAction;  // 前置 Action

    // 类型为 Implicit，所有 Implicit 触发器都满足时才触发
    virtual ETriggerType GetTriggerType_Implementation() const override
    { return ETriggerType::Implicit; }
};
```

组合键示例：
```
IA_Modifier (映射到 Ctrl):  [Down 触发器]
IA_Save (映射到 S):         [Chorded(IA_Modifier) 触发器]

效果: 只有 Ctrl+S 同时按下时才触发 IA_Save
```

## 触发器组合逻辑

```
一个 Action 上的多个触发器组合规则:

1. 所有 Implicit 触发器都返回 Triggered
   AND
2. 至少一个 Explicit 触发器返回 Triggered (如果有 Explicit)
   AND
3. 没有 Blocker 返回 IsBlocking = true

=> Action 最终触发

如果 Action 没有任何触发器:
  默认行为等同于 UInputTriggerDown (按住即触发)
```

## 自定义修饰器与触发器

### 自定义修饰器

```cpp
UCLASS(meta = (DisplayName = "My Custom Modifier"))
class UInputModifierCustomSensitivity : public UInputModifier
{
    GENERATED_BODY()

    UPROPERTY(EditInstanceOnly, Category = Settings)
    float SensitivityMultiplier = 1.0f;

protected:
    virtual FInputActionValue ModifyRaw_Implementation(
        const UEnhancedPlayerInput* PlayerInput,
        FInputActionValue CurrentValue,
        float DeltaTime) override
    {
        return CurrentValue.Get<FVector>() * SensitivityMultiplier;
    }
};
```

### 自定义触发器

```cpp
UCLASS(meta = (DisplayName = "Double Tap"))
class UInputTriggerDoubleTap : public UInputTrigger
{
    GENERATED_BODY()

    UPROPERTY(EditInstanceOnly, Category = "Trigger Settings")
    float MaxTimeBetweenTaps = 0.3f;

    float LastTapTime = -1.0f;
    bool bFirstTapCompleted = false;

protected:
    virtual ETriggerState UpdateState_Implementation(
        const UEnhancedPlayerInput* PlayerInput,
        FInputActionValue ModifiedValue,
        float DeltaTime) override;
};
```

## 小结

Enhanced Input 的修饰器和触发器构成了灵活的输入处理流水线：

1. **Modifier 链**：按顺序变换输入值（DeadZone -> Scalar -> Negate -> Swizzle 等）
2. **Trigger 组合**：Explicit（或逻辑）+ Implicit（与逻辑）+ Blocker（否决权）
3. **状态机驱动**：通过 ETriggerState（None/Ongoing/Triggered）驱动 ETriggerEvent 事件
4. **分层配置**：Mapping 级别和 Action 级别都可独立配置修饰器和触发器
5. **高度可扩展**：通过继承 `UInputModifier` / `UInputTrigger` 实现自定义逻辑
