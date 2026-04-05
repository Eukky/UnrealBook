# 第16.3节 音频混合器：Audio::FMixerDevice

> **源码路径**：
> - `Engine/Source/Runtime/AudioMixer/Public/AudioMixerDevice.h`
> - `Engine/Source/Runtime/AudioMixer/Private/AudioMixerSourceManager.h`
> - `Engine/Source/Runtime/AudioMixer/Public/AudioMixerSubmix.h`
> **核心类**：`Audio::FMixerDevice`、`Audio::FMixerSourceManager`、`Audio::FMixerSubmix`

---

## 1. FMixerDevice 概述

`Audio::FMixerDevice` 是 UE5 音频混合器的核心，负责音源管理、混音、效果处理和最终输出：

```cpp
// Engine/Source/Runtime/AudioMixer/Public/AudioMixerDevice.h
namespace Audio
{
    class FMixerDevice : public FAudioDevice
    {
    public:
        // 音源管理器
        FMixerSourceManager SourceManager;

        // Submix 系统
        TMap<uint32, FMixerSubmixPtr> Submixes;

        // 必需的 Submix
        FMixerSubmixPtr MainSubmix;        // 主输出
        FMixerSubmixPtr BaseDefaultSubmix;  // 默认路由
        FMixerSubmixPtr ReverbSubmix;       // 混响
        FMixerSubmixPtr EQSubmix;           // 均衡器

        // 渲染音频（音频线程回调）
        void OnRenderAudio(float* OutputBuffer, int32 NumFrames);

        // 平台接口
        IAudioMixerPlatformInterface* AudioMixerPlatform;
    };
}
```

---

## 2. 混音管线

```
音源 (Sources)
    ├── Source 1 (SoundWave: Gunshot)
    ├── Source 2 (SoundWave: Music)
    ├── Source 3 (SoundCue: Footsteps)
    └── Source N
         │
         ▼
FMixerSourceManager
    ├── 解码 PCM 数据
    ├── 应用音量/Pitch
    ├── 空间化 (Panning / HRTF)
    └── 路由到目标 Submix
         │
         ▼
Submix 效果链
    ├── BaseDefault Submix
    │       ├── [EQ Effect]
    │       └── 输出 → Main Submix
    │
    ├── Reverb Submix
    │       ├── [Reverb Effect]
    │       └── 输出 → Main Submix
    │
    ├── Custom Submix (游戏自定义)
    │       ├── [Dynamics Processor]
    │       ├── [Custom Effect]
    │       └── 输出 → Main Submix
    │
    └── Main Submix (主混音)
            ├── 混合所有子 Submix
            ├── [Master EQ]
            ├── [Master Dynamics]
            └── 输出 → 平台音频后端
```

---

## 3. FMixerSourceManager — 音源管理器

```cpp
namespace Audio
{
    class FMixerSourceManager
    {
    public:
        // 最大同时音源数
        static constexpr int32 MaxSources = 128;

        // 音源数组 (SOA 布局)
        TArray<FMixerSourceVoice> SourceVoices;

        // 每帧更新所有活跃音源
        void Update();

        // 混音所有音源到 Buffer
        void MixSourceBuffers(int32 NumFrames);

        // 分配/释放音源 Voice
        int32 GetFreeSourceId();
        void ReleaseSourceId(int32 SourceId);

    private:
        // 音源解码 Buffer
        TArray<FMixerSourceBuffer> SourceBuffers;

        // 空间化计算
        void ComputeSpatialization(int32 SourceId);

        // 音量/Pitch 计算
        void ComputeVolumeAndPitch(int32 SourceId);
    };
}
```

---

## 4. FMixerSubmix — Submix 效果链

```cpp
namespace Audio
{
    class FMixerSubmix
    {
    public:
        // 效果链
        TArray<FSoundEffectSubmixPtr> EffectChain;

        // 子 Submix 列表
        TArray<FMixerSubmixWeakPtr> ChildSubmixes;

        // 父 Submix
        FMixerSubmixWeakPtr ParentSubmix;

        // 混音 Buffer
        FAlignedFloatBuffer MixBuffer;

        // 处理音频
        void ProcessAudio(FAlignedFloatBuffer& OutBuffer);

        // 添加/移除效果
        void AddSoundEffectSubmix(FSoundEffectSubmixPtr Effect);
        void RemoveSoundEffectSubmix(FSoundEffectSubmixPtr Effect);
    };
}
```

### 内置 Submix 效果

```
+----------------------------------------+-----------------------------+
| 效果类                                  | 功能                        |
+----------------------------------------+-----------------------------+
| FSubmixEffectReverb                    | 混响 (算法混响)             |
| FSubmixEffectEQ                        | 参数均衡器                  |
| FSubmixEffectDynamicsProcessor         | 动态处理 (压缩/限制/门控)   |
| FSubmixEffectDelay                     | 延迟效果                    |
| FSubmixEffectFilter                    | 滤波器 (LP/HP/BP)          |
| FSubmixEffectFlexiverb                 | 灵活混响                    |
| FSubmixEffectStereoDelay               | 立体声延迟                  |
+----------------------------------------+-----------------------------+
```

---

## 5. 渲染回调

```
平台音频后端回调:
    IAudioMixerPlatformInterface::OnBufferEnd()
        │
        ├── FMixerDevice::OnRenderAudio(OutputBuffer, NumFrames)
        │       │
        │       ├── SourceManager.MixSourceBuffers(NumFrames)
        │       │       遍历所有活跃音源，混音到各 Submix
        │       │
        │       ├── 处理 Submix 树
        │       │       for each Submix (叶到根):
        │       │           Submix->ProcessAudio()
        │       │           应用效果链
        │       │           混合到父 Submix
        │       │
        │       └── MainSubmix → 最终输出
        │
        └── 写入平台输出 Buffer
                → XAudio2 / CoreAudio / ALSA
```

### 缓冲区大小

```
典型配置:
    采样率: 48000 Hz
    缓冲区: 1024 samples (≈21ms)
    声道数: 2 (Stereo) 或 6 (5.1) 或 8 (7.1)

    回调频率: 48000 / 1024 ≈ 47 次/秒
    延迟: 1024 / 48000 × 2 ≈ 42ms (双缓冲)
```

---

## 6. Audio Bus

Audio Bus 提供了跨 Submix 的音频路由机制：

```cpp
// Audio Bus 允许音源发送到多个目标
UCLASS(BlueprintType)
class UAudioBus : public UObject
{
    UPROPERTY(EditAnywhere)
    EAudioBusChannels AudioBusChannels;  // Mono / Stereo
};

// 使用: 音源可以同时发送到
// 1. 默认 Submix (正常输出)
// 2. Audio Bus (用于分析/副效果)
```

---

## 7. 音频线程同步

```
游戏线程               音频线程
    │                      │
    │ PlaySound()          │
    │ ──命令队列──────────▶│
    │                      │ 创建 Source Voice
    │                      │
    │ SetVolume(0.5)       │
    │ ──命令队列──────────▶│
    │                      │ 更新音量
    │                      │
    │ StopSound()          │
    │ ──命令队列──────────▶│
    │                      │ 淡出 + 释放

命令队列使用 MPSC (Multi-Producer Single-Consumer) 队列
确保音频线程无锁消费命令
```

---

## 8. 小结

`Audio::FMixerDevice` 是 UE5 音频混合的核心引擎。`FMixerSourceManager` 管理所有活跃音源的解码、空间化和混音，`FMixerSubmix` 提供灵活的效果链和路由拓扑。音频渲染通过平台回调驱动，以低延迟的缓冲区机制确保实时输出。整个混音管线从音源到最终输出形成了清晰的数据流。
