# 第16.5节 Sound Concurrency 与 Sound Class

> **源码路径**：
> - `Engine/Source/Runtime/Engine/Classes/Sound/SoundConcurrency.h`
> - `Engine/Source/Runtime/Engine/Classes/Sound/SoundClass.h`
> **核心类**：`USoundConcurrency`、`USoundClass`、`USoundMix`

---

## 1. USoundConcurrency — 并发限制

Sound Concurrency 限制同一类型音效的同时播放数量，防止音频混乱和性能问题：

```cpp
UCLASS(BlueprintType, editinlinenew)
class USoundConcurrency : public UObject
{
    UPROPERTY(EditAnywhere)
    FSoundConcurrencySettings Concurrency;
};

struct FSoundConcurrencySettings
{
    // 最大并发数
    UPROPERTY(EditAnywhere)
    int32 MaxCount = 16;

    // 超出限制时的决议策略
    UPROPERTY(EditAnywhere)
    EMaxConcurrentResolutionRule ResolutionRule;
    // PreventNew      → 阻止新音效播放
    // StopOldest      → 停止最旧的音效
    // StopFarthestThenPreventNew → 停止最远的，都近则阻止新
    // StopFarthestThenOldest     → 停止最远的，都近则停最旧
    // StopLowestPriority         → 停止最低优先级
    // StopQuietest               → 停止最安静的
    // StopLowestPriorityThenPreventNew → 优先级策略 + 阻止

    // 每个 Owner 独立计数
    UPROPERTY(EditAnywhere)
    uint8 bLimitToOwner : 1;

    // 淡出时间
    UPROPERTY(EditAnywhere)
    float VolumeScaleTime;

    // 音量缩放模式
    UPROPERTY(EditAnywhere)
    EConcurrencyVolumeScaleMode VolumeScaleMode;
};
```

---

## 2. 并发管理示例

```
场景: 10 个敌人同时开枪
USoundConcurrency "Gunfire": MaxCount = 5, Rule = StopFarthestThenOldest

结果:
    近处 5 个 → 正常播放
    远处 5 个 → 被停止/不播放

另一场景: 脚步声
USoundConcurrency "Footsteps": MaxCount = 3, bLimitToOwner = true

结果:
    每个角色最多 3 个脚步声同时播放
    不同角色互不影响
```

---

## 3. USoundClass — 音频分类

Sound Class 将音效分类管理，控制整组音效的音量、Pitch 和优先级：

```cpp
UCLASS(BlueprintType, editinlinenew)
class USoundClass : public UObject
{
    UPROPERTY(EditAnywhere)
    FSoundClassProperties Properties;

    // 子 Sound Class（树形结构）
    UPROPERTY(EditAnywhere)
    TArray<FSoundClassEditorData> ChildClasses;

    // 父 Sound Class
    UPROPERTY()
    TObjectPtr<USoundClass> ParentClass;
};

struct FSoundClassProperties
{
    // 基础音量 (0-1)
    UPROPERTY(EditAnywhere)
    float Volume = 1.0f;

    // 基础 Pitch
    UPROPERTY(EditAnywhere)
    float Pitch = 1.0f;

    // 低通滤波频率
    UPROPERTY(EditAnywhere)
    float LowPassFilterFrequency = MAX_FILTER_FREQUENCY;

    // 虚拟化时的音量阈值
    UPROPERTY(EditAnywhere)
    float LFEBleed = 0.0f;

    // 优先级
    UPROPERTY(EditAnywhere)
    float VoiceCenterChannelVolume = 0.0f;

    // 加载行为
    UPROPERTY(EditAnywhere)
    ESoundWaveLoadingBehavior LoadingBehavior;
};
```

---

## 4. Sound Class 层级结构

```
Master (根)
    ├── Music (音乐)
    │       ├── Music_Combat
    │       ├── Music_Ambient
    │       └── Music_Menu
    │
    ├── SFX (音效)
    │       ├── SFX_Weapons
    │       ├── SFX_Footsteps
    │       ├── SFX_Environment
    │       └── SFX_UI
    │
    ├── Voice (语音)
    │       ├── Voice_Dialogue
    │       └── Voice_VO
    │
    └── Ambient (环境音)

音量继承: 子类音量 = 自身音量 × 父类音量
    Master: 1.0
    └── Music: 0.8
        └── Music_Combat: 0.7
            实际音量 = 0.7 × 0.8 × 1.0 = 0.56
```

---

## 5. USoundMix — 音频混音

Sound Mix 允许临时修改 Sound Class 的属性：

```cpp
UCLASS(BlueprintType, editinlinenew)
class USoundMix : public UObject
{
    // EQ 设置
    UPROPERTY(EditAnywhere)
    TObjectPtr<USoundEffectSourcePresetChain> EQSettings;

    // 对各 Sound Class 的修改
    UPROPERTY(EditAnywhere)
    TArray<FSoundClassAdjuster> SoundClassEffects;

    // 淡入/淡出
    UPROPERTY(EditAnywhere)
    float FadeInTime;

    UPROPERTY(EditAnywhere)
    float FadeOutTime;

    // 持续时间 (-1 = 永久)
    UPROPERTY(EditAnywhere)
    float Duration;
};

struct FSoundClassAdjuster
{
    UPROPERTY(EditAnywhere)
    TObjectPtr<USoundClass> SoundClassObject;

    UPROPERTY(EditAnywhere)
    float VolumeAdjuster;    // 音量乘数

    UPROPERTY(EditAnywhere)
    float PitchAdjuster;     // Pitch 乘数

    UPROPERTY(EditAnywhere)
    float LowPassFilterFrequency;

    UPROPERTY(EditAnywhere)
    uint8 bApplyToChildren : 1;  // 应用到子 Class
};
```

### Sound Mix 使用场景

```
正常游戏:
    All Classes: Volume = 1.0

进入水下 (Push SoundMix: "Underwater"):
    SFX: Volume = 0.3, LPF = 800 Hz
    Music: Volume = 0.5, LPF = 2000 Hz
    Voice: Volume = 0.2

暂停菜单 (Push SoundMix: "Paused"):
    SFX: Volume = 0.0
    Music: Volume = 0.3
    Voice: Volume = 0.0
    UI: Volume = 1.0

Sound Mix 使用栈: 可叠加多个 Mix
```

---

## 6. 优先级管理

```
音源优先级计算:
    Priority = BasePriority
             × SoundClass.Priority
             × DistanceFactor
             × VolumeFactor

用途:
    ├── 并发限制时决定停止哪个音源
    ├── 音频虚拟化时决定实化顺序
    └── 混音通道不足时决定丢弃顺序

典型优先级:
    对话:  1.0 (最高)
    武器:  0.8
    脚步:  0.5
    环境:  0.3
    UI:    0.9
```

---

## 7. 运行时控制

```cpp
// 设置 Sound Class 音量
AudioDevice->SetSoundClassVolume(SoundClass_Music, 0.5f);

// Push/Pop Sound Mix
AudioDevice->PushSoundMixModifier(UnderwaterMix);
AudioDevice->PopSoundMixModifier(UnderwaterMix);

// 设置全局 Pitch
AudioDevice->SetGlobalPitchModulation(0.5f); // 慢动作效果
```

---

## 8. 小结

`USoundConcurrency` 控制同类音效的并发数量，防止音频溢出和性能问题。`USoundClass` 提供树形分类管理，实现分组音量控制。`USoundMix` 通过栈式修改器实现情境化的音频混音变化（如水下、暂停、战斗等场景）。三者共同构成了 UE5 音频系统的分类、限制和混音管理体系。
