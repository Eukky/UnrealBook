# 第16.2节 USoundWave / USoundCue / UMetaSoundSource

> **源码路径**：
> - `Engine/Source/Runtime/Engine/Classes/Sound/SoundWave.h`
> - `Engine/Source/Runtime/Engine/Classes/Sound/SoundCue.h`
> **核心类**：`USoundWave`、`USoundCue`、`UMetaSoundSource`、`USoundBase`

---

## 1. 音频资产层级

```
USoundBase (抽象基类)
    │
    ├── USoundWave            ← 原始音频数据 (PCM/压缩)
    │
    ├── USoundCue             ← 节点图组合音频
    │       └── SoundNode 树
    │
    └── UMetaSoundSource      ← 程序化音频 (UE5 新系统)
            └── MetaSound 节点图
```

---

## 2. USoundWave — 原始音频数据

```cpp
UCLASS(hidecategories=Object, editinlinenew, BlueprintType)
class USoundWave : public USoundBase
{
    GENERATED_BODY()

public:
    // 音频格式
    int32 NumChannels;          // 声道数 (1=Mono, 2=Stereo, 6=5.1)
    int32 SampleRate;           // 采样率 (44100, 48000, etc.)
    float Duration;             // 时长 (秒)

    // 压缩数据
    TArray<uint8> CompressedData;   // 平台特定压缩格式

    // PCM 数据（运行时解码）
    TArray<uint8> RawPCMData;

    // 加载行为
    ESoundWaveLoadingBehavior LoadingBehavior;
    // Inherited / RetainOnLoad / PrimeOnLoad / LoadOnDemand / ForceInline

    // 循环
    UPROPERTY(EditAnywhere)
    uint8 bLooping : 1;

    // 字幕
    UPROPERTY(EditAnywhere)
    TArray<FSubtitleCue> Subtitles;

    // 流式加载
    UPROPERTY(EditAnywhere)
    uint8 bStreaming : 1;

    // 获取 PCM 数据
    const uint8* GetRawPCMData() const;
};
```

### 音频压缩格式

```
+------------------+----------------------------+
| 平台             | 压缩格式                    |
+------------------+----------------------------+
| Windows/Linux    | OGG Vorbis / Opus          |
| PlayStation      | ATRAC9                     |
| Xbox             | XMA2                       |
| Switch           | ADPCM / Opus               |
| iOS/macOS        | AAC                        |
| Android          | OGG Vorbis                 |
+------------------+----------------------------+
```

---

## 3. USoundCue — 节点图音频

SoundCue 使用可视化节点图组合和修改音频：

```
[SoundWave: Footstep_01] ──┐
[SoundWave: Footstep_02] ──┤
[SoundWave: Footstep_03] ──┼──▶ [Random] ──▶ [Modulator] ──▶ [Output]
[SoundWave: Footstep_04] ──┤                 Pitch: 0.9-1.1
[SoundWave: Footstep_05] ──┘                 Volume: 0.8-1.0
```

### 常见 SoundNode 类型

```
+-----------------------------+----------------------------------+
| 节点                         | 功能                             |
+-----------------------------+----------------------------------+
| USoundNodeWavePlayer        | 播放 SoundWave                  |
| USoundNodeRandom            | 随机选择子节点                  |
| USoundNodeConcatenator      | 顺序播放                        |
| USoundNodeMixer             | 混合多个输入                    |
| USoundNodeModulator         | 随机化 Pitch/Volume             |
| USoundNodeLooping           | 循环播放                        |
| USoundNodeAttenuation       | 距离衰减                        |
| USoundNodeSwitch            | 根据参数切换                    |
| USoundNodeBranch            | 条件分支                        |
| USoundNodeDelay             | 延迟播放                        |
| USoundNodeDialoguePlayer    | 对话播放（按说话者选择）        |
+-----------------------------+----------------------------------+
```

### SoundCue 运行时

```cpp
UCLASS(hidecategories=object, BlueprintType)
class USoundCue : public USoundBase
{
public:
    // 根节点
    UPROPERTY()
    TObjectPtr<USoundNode> FirstNode;

    // 所有节点
    UPROPERTY()
    TArray<TObjectPtr<USoundNode>> AllNodes;

    // 音量/Pitch 乘数
    UPROPERTY(EditAnywhere)
    float VolumeMultiplier;

    UPROPERTY(EditAnywhere)
    float PitchMultiplier;

    // 衰减设置
    UPROPERTY(EditAnywhere)
    TObjectPtr<USoundAttenuation> AttenuationSettings;

    // Sound Class
    UPROPERTY(EditAnywhere)
    TObjectPtr<USoundClass> SoundClassObject;
};
```

---

## 4. UMetaSoundSource — 程序化音频

MetaSound 是 UE5 引入的新一代程序化音频系统，基于节点图的实时音频合成：

```
MetaSound 特性:
    ├── 实时音频合成（不依赖预录音频）
    ├── DSP 节点图（振荡器、滤波器、包络等）
    ├── 参数化控制（运行时修改参数）
    ├── 与 Gameplay 深度集成
    └── 替代 SoundCue 的下一代方案
```

MetaSound 节点图示例：

```
[Oscillator]──┐
    Freq=440  │
              ├──▶[Filter]──▶[Envelope]──▶[Output]
[Noise]──────┘    Type=LP     Attack=0.01
                  Cutoff=2000  Release=0.5
```

### MetaSound vs SoundCue

```
+--------------------+------------------+--------------------+
| 特性               | SoundCue         | MetaSound          |
+--------------------+------------------+--------------------+
| 音频来源           | 预录 SoundWave   | 实时合成 + 预录    |
| DSP 处理           | 有限             | 完整 DSP 节点图    |
| 运行时参数         | 有限             | 全面支持           |
| 性能               | 低开销           | 中等开销           |
| 灵活度             | 中等             | 极高               |
| 适用场景           | 简单音效组合     | 程序化/交互式音频  |
+--------------------+------------------+--------------------+
```

---

## 5. 音频资产选择指南

```
简单音效 (脚步、UI点击)      → USoundWave
随机化/组合音效 (武器、环境)  → USoundCue
程序化交互音效 (引擎、音乐)  → UMetaSoundSource

也可组合使用:
    MetaSound 内部引用 SoundWave 作为音频源
    SoundCue 作为 MetaSound 的输入
```

---

## 6. 小结

UE5 音频资产体系以 `USoundBase` 为基类，`USoundWave` 承载原始音频数据，`USoundCue` 通过节点图提供音频组合和变化，`UMetaSoundSource` 以程序化节点图实现实时音频合成。三者满足了从简单音效到复杂交互式音频的全部需求。
