# 第15.5节 动画系统：UWidgetAnimation

> **源码路径**：
> - `Engine/Source/Runtime/UMG/Public/Animation/WidgetAnimation.h`
> - `Engine/Source/Runtime/UMG/Public/Animation/UMGSequencePlayer.h`
> - `Engine/Source/Runtime/UMG/Public/Animation/WidgetAnimationBinding.h`
> - `Engine/Source/Runtime/UMG/Public/Blueprint/UserWidget.h` — 动画播放 API

## 15.5.1 概述

UMG 的动画系统基于 Sequencer 技术，允许在 Widget Blueprint Editor 中通过时间轴编辑动画，然后在运行时通过 `PlayAnimation()` 播放。

```
┌─────────────────────────────────────────────────┐
│          UWidgetAnimation 架构                    │
│                                                  │
│  UWidgetAnimation                                │
│  ├── UMovieScene (Sequencer 数据)                 │
│  │   ├── Track 0: Widget A → Transform           │
│  │   ├── Track 1: Widget A → Opacity             │
│  │   ├── Track 2: Widget B → Color               │
│  │   └── Track 3: Widget B → Visibility          │
│  └── AnimationBindings                           │
│      └── 将 Track 绑定到具体 UWidget 实例         │
│                                                  │
│  UUMGSequencePlayer (运行时播放器)                │
│  ├── 管理播放状态 (Play/Pause/Stop)               │
│  ├── 更新 Sequencer 时间                          │
│  └── 将动画值应用到 Widget 属性                    │
│                                                  │
└─────────────────────────────────────────────────┘
```

## 15.5.2 UWidgetAnimation

```cpp
// Engine/Source/Runtime/UMG/Public/Animation/WidgetAnimation.h
UCLASS(BlueprintType, MinimalAPI)
class UWidgetAnimation : public UMovieSceneSequence
{
    GENERATED_UCLASS_BODY()

public:
    // 获取动画时长
    UFUNCTION(BlueprintCallable, Category = "Animation")
    float GetStartTime() const;

    UFUNCTION(BlueprintCallable, Category = "Animation")
    float GetEndTime() const;

    // 绑定信息（哪些 Widget 被动画控制）
    UPROPERTY()
    TArray<FWidgetAnimationBinding> AnimationBindings;

    // Sequencer Movie Scene 数据
    UPROPERTY()
    TObjectPtr<UMovieScene> MovieScene;

    // 绑定动画事件
    void BindToAnimationStarted(UUserWidget* Widget,
                                 FWidgetAnimationDynamicEvent Delegate);
    void BindToAnimationFinished(UUserWidget* Widget,
                                  FWidgetAnimationDynamicEvent Delegate);
};
```

### FWidgetAnimationBinding

```cpp
// Engine/Source/Runtime/UMG/Public/Animation/WidgetAnimationBinding.h
USTRUCT()
struct FWidgetAnimationBinding
{
    GENERATED_BODY()

    UPROPERTY()
    FName WidgetName;           // 目标 Widget 名称

    UPROPERTY()
    FName SlotWidgetName;       // Slot Widget 名称（如果动画目标是 Slot）

    UPROPERTY()
    FGuid AnimationGuid;        // Sequencer Binding GUID

    UPROPERTY()
    bool bIsRootWidget;         // 是否是根 Widget
};
```

## 15.5.3 动画轨道类型

UWidgetAnimation 支持以下 Sequencer 轨道类型：

```
┌─────────────────────────────────────────────┐
│            可动画的 Widget 属性               │
├─────────────────────────────────────────────┤
│                                              │
│ 变换 (Render Transform)                      │
│ ├── Translation (X, Y)                       │
│ ├── Rotation (Angle)                         │
│ ├── Scale (X, Y)                             │
│ └── Shear (X, Y)                             │
│                                              │
│ 外观                                         │
│ ├── Opacity (透明度)                          │
│ ├── Color and Opacity (颜色+透明度)           │
│ └── Render Transform Pivot                   │
│                                              │
│ 布局                                         │
│ ├── Padding (边距)                            │
│ ├── Size (尺寸)                               │
│ └── Alignment (对齐)                          │
│                                              │
│ 材质                                         │
│ ├── Material Parameter (标量)                 │
│ └── Material Parameter (颜色)                 │
│                                              │
│ 可见性                                        │
│ └── Visibility                                │
│                                              │
│ 事件                                         │
│ └── Event Track (触发蓝图事件)                 │
│                                              │
└─────────────────────────────────────────────┘
```

### Sequencer 集成

```cpp
// UWidgetAnimation 继承自 UMovieSceneSequence
// UMovieSceneSequence 是 Sequencer 的核心序列类

// UMG 专用的 Sequencer Section 类:
UMovieScene2DTransformSection    // 2D 变换动画段
UMovieSceneMarginSection         // Margin 动画段
UMovieSceneWidgetMaterialTrack   // Widget 材质动画轨道
```

## 15.5.4 UUMGSequencePlayer — 运行时播放器

```cpp
// Engine/Source/Runtime/UMG/Public/Animation/UMGSequencePlayer.h
UCLASS(Transient, MinimalAPI)
class UUMGSequencePlayer : public UObject, public IMovieScenePlayer
{
    GENERATED_BODY()

public:
    // 初始化
    void InitSequencePlayer(UWidgetAnimation& InAnimation,
                            UUserWidget& InUserWidget);

    // 播放控制
    void Play(float StartAtTime, int32 NumLoopsToPlay,
              EUMGSequencePlayMode::Type PlayMode,
              float PlaybackSpeed, bool bRestoreState);
    void PlayTo(float StartAtTime, float EndAtTime, ...);
    void Pause();
    void Stop();
    void Reverse();

    // 状态查询
    bool IsPlaying() const;
    float GetCurrentTime() const;
    EMovieScenePlayerStatus::Type GetPlaybackStatus() const;

    // IMovieScenePlayer 接口
    virtual void SetPlaybackStatus(EMovieScenePlayerStatus::Type InStatus) override;
    virtual void UpdateMovieSceneInstance(...) override;

private:
    UPROPERTY()
    TObjectPtr<UWidgetAnimation> Animation;

    UPROPERTY()
    TWeakObjectPtr<UUserWidget> UserWidget;

    // Sequencer 实例
    FMovieSceneRootEvaluationTemplateInstance RootTemplateInstance;

    float TimeCursorPosition;     // 当前播放位置
    float PlaybackSpeed;          // 播放速率
    int32 CurrentNumLoops;        // 当前循环次数
    EUMGSequencePlayMode::Type PlayMode;
};
```

## 15.5.5 播放 API

```cpp
// UUserWidget 中的动画播放方法

// 播放动画
UFUNCTION(BlueprintCallable, Category = "User Interface|Animation")
void PlayAnimation(
    UWidgetAnimation* InAnimation,       // 要播放的动画
    float StartAtTime = 0.0f,            // 起始时间
    int32 NumLoopsToPlay = 1,            // 循环次数 (0=无限)
    EUMGSequencePlayMode::Type PlayMode
        = EUMGSequencePlayMode::Forward, // 播放方向
    float PlaybackSpeed = 1.0f,          // 播放速度
    bool bRestoreState = false           // 停止后是否恢复初始状态
);

// 播放到指定时间
UFUNCTION(BlueprintCallable, Category = "User Interface|Animation")
void PlayAnimationTo(
    UWidgetAnimation* InAnimation,
    float StartAtTime,
    float EndAtTime,
    int32 NumLoopsToPlay = 1,
    EUMGSequencePlayMode::Type PlayMode = EUMGSequencePlayMode::Forward,
    float PlaybackSpeed = 1.0f,
    bool bRestoreState = false
);

// 停止动画
UFUNCTION(BlueprintCallable, Category = "User Interface|Animation")
void StopAnimation(UWidgetAnimation* InAnimation);

// 暂停动画
UFUNCTION(BlueprintCallable, Category = "User Interface|Animation")
void PauseAnimation(UWidgetAnimation* InAnimation);

// 查询动画状态
UFUNCTION(BlueprintPure, Category = "User Interface|Animation")
bool IsAnimationPlaying(UWidgetAnimation* InAnimation) const;

UFUNCTION(BlueprintPure, Category = "User Interface|Animation")
bool IsAnyAnimationPlaying() const;

// 获取动画当前时间
UFUNCTION(BlueprintPure, Category = "User Interface|Animation")
float GetAnimationCurrentTime(UWidgetAnimation* InAnimation) const;

// 设置动画当前时间（跳转）
UFUNCTION(BlueprintCallable, Category = "User Interface|Animation")
void SetAnimationCurrentTime(UWidgetAnimation* InAnimation, float InTime);
```

## 15.5.6 动画事件绑定

```cpp
// 绑定动画开始/结束事件
USTRUCT()
struct FAnimationEventBinding
{
    UPROPERTY(Transient)
    TObjectPtr<UWidgetAnimation> Animation;

    UPROPERTY()
    FWidgetAnimationDynamicEvent Delegate;

    EWidgetAnimationEvent AnimationEvent;  // Started / Finished

    FName UserTag;  // 自定义标签
};

// C++ 使用
Widget->BindToAnimationFinished(FadeOutAnim,
    FWidgetAnimationDynamicEvent::CreateUFunction(
        this, GET_FUNCTION_NAME_CHECKED(UMyWidget, OnFadeOutComplete)));

// 蓝图使用
// Bind to Animation Started / Bind to Animation Finished 节点
```

## 15.5.7 UUMGSequenceTickManager

```cpp
// Engine/Source/Runtime/UMG/Public/Animation/UMGSequenceTickManager.h
// 管理所有 UMG 动画的全局 Tick
UCLASS()
class UUMGSequenceTickManager : public UObject
{
public:
    // 注册/注销动画播放器
    void AddLatentAction(FWidgetAnimationHandle Handle, UUMGSequencePlayer* Player);
    void RemoveLatentAction(FWidgetAnimationHandle Handle);

    // 统一 Tick 所有活跃的动画播放器
    void TickWidgetAnimations(float DeltaTime);

    // 队列化的动画转换
    TArray<FQueuedWidgetAnimationTransition> QueuedTransitions;
};
```

## 15.5.8 动画播放流程

```
PlayAnimation(FadeInAnim)
    │
    ├── 1. 查找或创建 UUMGSequencePlayer
    │   ActiveSequencePlayers.Add(Player)
    │
    ├── 2. Player->Play(StartTime, NumLoops, PlayMode, Speed)
    │   ├── 初始化 Sequencer RootTemplate
    │   └── 设置播放状态为 Playing
    │
    ├── 3. 每帧 Tick:
    │   UUMGSequenceTickManager::TickWidgetAnimations()
    │   └── Player->Update(DeltaTime)
    │       ├── TimeCursorPosition += DeltaTime * PlaybackSpeed
    │       ├── 评估 Sequencer Track 在当前时间的值
    │       └── 将值应用到 UWidget 属性
    │           ├── RenderTransform → SetRenderTransform()
    │           ├── Opacity → SetRenderOpacity()
    │           ├── Color → SetColorAndOpacity()
    │           └── Visibility → SetVisibility()
    │
    └── 4. 动画结束:
        ├── 触发 OnAnimationFinished 事件
        ├── if (bRestoreState) → 恢复初始属性值
        └── ActiveSequencePlayers.Remove(Player)
```

## 15.5.9 小结

| 组件 | 职责 |
|------|------|
| `UWidgetAnimation` | 动画资产，包含 Sequencer 数据和绑定 |
| `UMovieScene` | Sequencer 场景，存储轨道和关键帧 |
| `FWidgetAnimationBinding` | Widget 名称到 Sequencer Binding 的映射 |
| `UUMGSequencePlayer` | 运行时播放器，驱动动画求值 |
| `UUMGSequenceTickManager` | 全局动画 Tick 管理 |
| `PlayAnimation()` | UUserWidget 播放 API |
