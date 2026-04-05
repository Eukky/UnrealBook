# 第22.3节 与 PlayerController 的绑定

## 源码位置

```
Engine/Plugins/EnhancedInput/Source/EnhancedInput/Public/EnhancedInputComponent.h
Engine/Plugins/EnhancedInput/Source/EnhancedInput/Private/EnhancedInputComponent.cpp
Engine/Plugins/EnhancedInput/Source/EnhancedInput/Public/EnhancedInputSubsystems.h
Engine/Plugins/EnhancedInput/Source/EnhancedInput/Public/EnhancedInputSubsystemInterface.h
Engine/Plugins/EnhancedInput/Source/EnhancedInput/Public/EnhancedPlayerInput.h
```

## 概述

Enhanced Input 系统通过 `UEnhancedInputComponent` 和 `UEnhancedInputLocalPlayerSubsystem` 与 `APlayerController` 建立连接。`UEnhancedInputComponent` 负责将输入事件绑定到游戏逻辑回调，而 Subsystem 管理 MappingContext 的注册与切换。本节分析从物理输入到游戏回调的完整绑定链路。

## UEnhancedInputComponent：增强输入组件

`UEnhancedInputComponent` 继承自 `UInputComponent`，提供了针对 Enhanced Input 的 Action 绑定 API：

```cpp
// EnhancedInputComponent.h
UCLASS(MinimalAPI)
class UEnhancedInputComponent : public UInputComponent
{
    GENERATED_BODY()

public:
    // --- BindAction 系列重载 ---

    // 基础绑定（无参数回调）
    template<class UserClass>
    FEnhancedInputActionEventBinding& BindAction(
        const UInputAction* Action,
        ETriggerEvent TriggerEvent,
        UserClass* Object,
        typename FEnhancedInputActionHandlerSignature::TMethodPtr<UserClass> Func);

    // 带值回调（接收 FInputActionValue）
    template<class UserClass>
    FEnhancedInputActionEventBinding& BindAction(
        const UInputAction* Action,
        ETriggerEvent TriggerEvent,
        UserClass* Object,
        typename FEnhancedInputActionHandlerValueSignature::TMethodPtr<UserClass> Func);

    // 带完整实例回调（接收 FInputActionInstance）
    template<class UserClass>
    FEnhancedInputActionEventBinding& BindAction(
        const UInputAction* Action,
        ETriggerEvent TriggerEvent,
        UserClass* Object,
        typename FEnhancedInputActionHandlerInstanceSignature::TMethodPtr<UserClass> Func);
};
```

### 委托签名类型

```cpp
// 无参数
DECLARE_DELEGATE(FEnhancedInputActionHandlerSignature);

// 带值
DECLARE_DELEGATE_OneParam(FEnhancedInputActionHandlerValueSignature,
                          const FInputActionValue&);

// 带完整实例信息
DECLARE_DELEGATE_OneParam(FEnhancedInputActionHandlerInstanceSignature,
                          const FInputActionInstance&);

// 动态委托（蓝图兼容）
DECLARE_DYNAMIC_DELEGATE_FourParams(FEnhancedInputActionHandlerDynamicSignature,
    FInputActionValue, ActionValue,
    float, ElapsedTime,
    float, TriggeredTime,
    const UInputAction*, SourceAction);
```

### 绑定示例

```cpp
void AMyCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
    Super::SetupPlayerInputComponent(PlayerInputComponent);

    if (UEnhancedInputComponent* EIC = Cast<UEnhancedInputComponent>(PlayerInputComponent))
    {
        // 移动：每帧触发时接收 Axis2D 值
        EIC->BindAction(IA_Move, ETriggerEvent::Triggered, this, &AMyCharacter::OnMove);

        // 跳跃：按下瞬间触发
        EIC->BindAction(IA_Jump, ETriggerEvent::Started, this, &AMyCharacter::OnJump);

        // 冲刺：长按触发
        EIC->BindAction(IA_Sprint, ETriggerEvent::Triggered, this, &AMyCharacter::OnSprint);
        EIC->BindAction(IA_Sprint, ETriggerEvent::Completed, this, &AMyCharacter::OnSprintEnd);

        // 交互：完整信息回调
        EIC->BindAction(IA_Interact, ETriggerEvent::Triggered, this, &AMyCharacter::OnInteract);
    }
}

void AMyCharacter::OnMove(const FInputActionValue& Value)
{
    FVector2D MoveInput = Value.Get<FVector2D>();
    AddMovementInput(GetActorForwardVector(), MoveInput.X);
    AddMovementInput(GetActorRightVector(), MoveInput.Y);
}

void AMyCharacter::OnJump()
{
    Jump();
}
```

## UEnhancedInputLocalPlayerSubsystem

每个 `ULocalPlayer` 实例拥有一个 Subsystem，管理该玩家的输入映射：

```cpp
// EnhancedInputSubsystems.h
UCLASS(MinimalAPI)
class UEnhancedInputLocalPlayerSubsystem : public ULocalPlayerSubsystem,
                                            public IEnhancedInputSubsystemInterface
{
    GENERATED_BODY()

public:
    // 添加映射上下文（指定优先级）
    virtual void AddMappingContext(
        const UInputMappingContext* MappingContext,
        int32 Priority,
        const FModifyContextOptions& Options = FModifyContextOptions()) override;

    // 移除映射上下文
    virtual void RemoveMappingContext(
        const UInputMappingContext* MappingContext,
        const FModifyContextOptions& Options = FModifyContextOptions()) override;

    // 获取 PlayerInput
    virtual UEnhancedPlayerInput* GetPlayerInput() const override;

    // 获取用户设置
    virtual UEnhancedInputUserSettings* GetUserSettings() const override;

    // 委托
    FOnControlMappingsRebuilt ControlMappingsRebuiltDelegate;
    FOnMappingContextAdded OnMappingContextAdded;
    FOnMappingContextRemoved OnMappingContextRemoved;
};
```

### 获取 Subsystem

```cpp
// 从 PlayerController 获取
if (APlayerController* PC = Cast<APlayerController>(GetController()))
{
    if (UEnhancedInputLocalPlayerSubsystem* Subsystem =
        ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(
            PC->GetLocalPlayer()))
    {
        Subsystem->AddMappingContext(DefaultMappingContext, 0);
    }
}
```

## 运行时 Context 切换

Context 切换是 Enhanced Input 的强大特性，允许在不同游戏状态之间无缝切换输入配置：

```cpp
// 场景：角色上车
void AMyCharacter::EnterVehicle(AVehicle* Vehicle)
{
    if (auto* Subsystem = GetEnhancedInputSubsystem())
    {
        // 方案1：直接替换
        Subsystem->RemoveMappingContext(CharacterContext);
        Subsystem->AddMappingContext(VehicleContext, 0);

        // 方案2：叠加（利用优先级）
        Subsystem->AddMappingContext(VehicleContext, 10);  // 高优先级覆盖
    }
}

// 场景：打开菜单
void AMyCharacter::OpenMenu()
{
    if (auto* Subsystem = GetEnhancedInputSubsystem())
    {
        // 添加 UI 上下文，阻止游戏输入
        Subsystem->AddMappingContext(MenuContext, 100);  // 最高优先级
    }
}
```

### Context 切换时序

```
初始状态:
  [Priority 0] CharacterContext -> IA_Move, IA_Jump, IA_Attack

打开菜单:
  [Priority 100] MenuContext    -> IA_MenuNavigate, IA_MenuSelect
  [Priority 0]   CharacterContext (被 Menu 消耗的键阻止)

关闭菜单:
  RemoveMappingContext(MenuContext)
  [Priority 0] CharacterContext -> 恢复正常

上车:
  RemoveMappingContext(CharacterContext)
  [Priority 0] VehicleContext -> IA_Steer, IA_Accelerate, IA_Brake
```

## UEnhancedPlayerInput

继承自 `UPlayerInput`，是 Enhanced Input 在 PlayerController 中的实际输入处理器：

```cpp
UCLASS(MinimalAPI)
class UEnhancedPlayerInput : public UPlayerInput
{
    GENERATED_BODY()

public:
    // 当前所有活跃的 Action 实例
    TMap<TObjectPtr<const UInputAction>, FInputActionInstance> ActionInstanceData;

    // 已注册的映射上下文及优先级
    TArray<FEnhancedActionKeyMapping> EnhancedActionMappings;

    // 处理输入
    virtual void ProcessInputStack(const TArray<UInputComponent*>& InputComponentStack,
                                    float DeltaTime, bool bGamePaused) override;
};
```

## 完整输入处理流程

```
物理设备 (键盘/手柄/鼠标)
       |
       v
UPlayerInput::InputKey()
       |
       v
UEnhancedPlayerInput::ProcessInputStack()
       |
       v
遍历 EnhancedActionMappings:
  for each Mapping (按优先级从高到低):
    |
    v
    获取 Key 的原始值
    |
    v
    [Per-Mapping Modifiers]     // 映射级修饰器链
    |
    v
    (如果多个 Mapping 指向同一 Action)
    [Accumulation]              // 按累积策略合并
    |
    v
    [Per-Action Modifiers]      // Action 级修饰器链
    |
    v
    [Per-Mapping Triggers]      // 映射级触发器
    |
    v
    [Per-Action Triggers]       // Action 级触发器
    |
    v
    确定 ETriggerEvent
    |
    v
    [Input Consumption]         // 高优先级 Action 消耗输入
    |
    v
UEnhancedInputComponent::EvaluateActions()
    |
    v
触发绑定的回调函数
```

## 输入调试

Enhanced Input 提供了丰富的调试工具：

### 控制台命令

```
showdebug enhancedinput    // 显示当前所有输入状态的 HUD 覆盖
```

### 编程式调试

```cpp
// IEnhancedInputSubsystemInterface 提供的查询接口
TArray<FEnhancedActionKeyMapping> QueryMapableKeys(const UInputAction* Action);
bool HasMappingContext(const UInputMappingContext* Context) const;
TArray<FKey> QueryKeysMappedToAction(const UInputAction* Action) const;
```

### 调试 HUD 显示内容

```
Enhanced Input Debug:
+-------------------------------------------------+
| Context: DefaultCharacter (Priority: 0)         |
|   IA_Move      [W/A/S/D]  Value: (0.7, 0.3)    |
|   IA_Jump      [Space]    Triggered             |
|   IA_Attack    [LMB]      None                  |
+-------------------------------------------------+
| Context: Menu (Priority: 100) [INACTIVE]        |
+-------------------------------------------------+
| Action States:                                  |
|   IA_Move:    Triggered  Value=(0.7, 0.3)       |
|   IA_Jump:    Completed  Elapsed=0.15s          |
+-------------------------------------------------+
```

## 输入注入（用于测试）

Subsystem 支持注入虚拟输入，方便自动化测试：

```cpp
// 持续注入输入
Subsystem->InjectInputForAction(IA_Move, FInputActionValue(FVector2D(1.0f, 0.0f)));

// 清除注入
Subsystem->ClearAllInjectedInputs();
```

## 蓝图中的使用

在蓝图中，Enhanced Input 通过 `EnhancedInputAction` 事件节点绑定：

```
Event EnhancedInputAction IA_Move
  ├── Started    (exec pin)
  ├── Triggered  (exec pin)  -> 最常用
  ├── Ongoing    (exec pin)
  ├── Canceled   (exec pin)
  ├── Completed  (exec pin)
  ├── ActionValue (output pin): FInputActionValue
  ├── ElapsedTime (output pin): float
  └── TriggeredTime (output pin): float
```

## 小结

Enhanced Input 与 PlayerController 的绑定形成了清晰的三层架构：

1. **UEnhancedInputLocalPlayerSubsystem**：管理 IMC 的注册/注销/优先级，每个 LocalPlayer 一个实例
2. **UEnhancedInputComponent::BindAction**：将 InputAction 的触发事件绑定到 C++/蓝图回调
3. **UEnhancedPlayerInput**：执行输入处理流水线（Modifier 链 -> Trigger 组合 -> 事件分发）
4. **运行时 Context 切换**：通过 Add/Remove MappingContext 实现不同游戏状态的输入方案无缝切换
5. **调试支持**：`showdebug enhancedinput` 和编程式查询 API 便于排查输入问题
