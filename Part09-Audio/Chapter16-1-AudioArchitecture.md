# 第16.1节 音频引擎架构

> **源码路径**：
> - `Engine/Source/Runtime/Engine/Public/AudioDevice.h`
> - `Engine/Source/Runtime/AudioMixer/Public/AudioMixerDevice.h`
> **核心类**：`FAudioDevice`、`Audio::FMixerDevice`

---

## 1. 音频引擎总览

UE5 音频引擎采用分层架构，从高层逻辑到底层混音：

```
┌─────────────────────────────────────────────┐
│ Gameplay 层                                  │
│   UAudioComponent / USoundBase / Blueprint   │
├─────────────────────────────────────────────┤
│ FAudioDevice (音频设备管理器)                 │
│   ├── 音源管理 (Active Sounds)               │
│   ├── 衰减计算                               │
│   ├── 并发管理                               │
│   └── 音频资产调度                           │
├─────────────────────────────────────────────┤
│ Audio::FMixerDevice (混音器)                 │
│   ├── FMixerSourceManager (音源混音)         │
│   ├── FMixerSubmix (Submix 效果链)           │
│   └── 空间化处理 (HRTF / Panning)           │
├─────────────────────────────────────────────┤
│ IAudioMixerPlatformInterface (平台后端)      │
│   ├── XAudio2 (Windows)                     │
│   ├── CoreAudio (macOS/iOS)                 │
│   ├── ALSA/PulseAudio (Linux)              │
│   └── AAudio/OpenSL ES (Android)            │
└─────────────────────────────────────────────┘
```

---

## 2. FAudioDevice — 音频设备管理器

```cpp
// Engine/Source/Runtime/Engine/Public/AudioDevice.h
class FAudioDevice
{
public:
    // 设备 ID
    uint32 DeviceID;

    // 活跃音源列表
    TArray<FActiveSound*> ActiveSounds;

    // 听者信息
    TArray<FListener> Listeners;

    // Sound Class 管理
    TMap<USoundClass*, FSoundClassProperties> SoundClasses;

    // 音频线程 Tick
    void Update(bool bGameTicking);

    // 播放音源
    void PlaySound(const FActiveSound& NewActiveSound);

    // 停止音源
    void StopActiveSound(FActiveSound* ActiveSound);

    // 获取听者位置
    FVector GetListenerPosition(int32 ListenerIndex) const;

    // Sound Mix 管理
    void PushSoundMixModifier(USoundMix* SoundMix);
    void PopSoundMixModifier(USoundMix* SoundMix);
};
```

---

## 3. 音频线程

UE5 音频系统使用独立的音频线程：

```
游戏线程                    音频线程                     渲染线程
    │                          │                            │
    │ PlaySound()              │                            │
    │ ─────命令──────────────▶ │                            │
    │                          │ Update()                   │
    │                          │   ├── 更新活跃音源         │
    │                          │   ├── 计算衰减             │
    │                          │   ├── 并发管理             │
    │                          │   └── 提交到 MixerDevice   │
    │                          │                            │
    │                          │ MixerDevice::RenderAudio() │
    │                          │   ├── 混音                 │
    │                          │   ├── Submix 处理          │
    │                          │   └── 写入输出缓冲区       │
    │                          │         │                  │
    │                          │         ▼                  │
    │                          │   [平台音频后端]           │
    │                          │   XAudio2/CoreAudio/...    │
```

---

## 4. 音频管线流程

```
音频管线 (每帧):
    │
    ├── 1. 命令处理
    │       处理游戏线程发来的 Play/Stop/参数更新
    │
    ├── 2. 活跃音源更新
    │       对每个 Active Sound:
    │       ├── 计算音量（基于 Sound Class、Sound Mix、衰减）
    │       ├── 计算空间化参数（Panning、HRTF）
    │       ├── 计算 Pitch
    │       └── 更新播放位置
    │
    ├── 3. 并发管理
    │       ├── 检查每个 Sound Concurrency 组
    │       ├── 超出并发限制的音源 → 按优先级停止
    │       └── 应用淡入淡出
    │
    ├── 4. 音源解码
    │       ├── PCM: 直接读取
    │       ├── Vorbis: 解码为 PCM
    │       └── Opus: 解码为 PCM
    │
    ├── 5. 混音
    │       ├── 应用音量、Pitch
    │       ├── 空间化 (Panning / HRTF)
    │       ├── 路由到 Submix
    │       └── Submix 效果链处理 (Reverb, EQ, Dynamics)
    │
    └── 6. 输出
            ├── Master Submix → 最终混音
            └── 写入平台音频缓冲区
```

---

## 5. FActiveSound — 活跃音源

```cpp
struct FActiveSound
{
    // 音频资产引用
    USoundBase* Sound;

    // 播放状态
    float PlaybackTime;
    float RequestedStartTime;
    float Volume;
    float Pitch;

    // 空间化
    FTransform Transform;
    USoundAttenuation* AttenuationSettings;

    // Sound Class / Concurrency
    USoundClass* SoundClass;
    TArray<USoundConcurrency*> ConcurrencySet;

    // Owner
    TWeakObjectPtr<AActor> OwnerActor;
    TWeakObjectPtr<UAudioComponent> AudioComponent;

    // 状态标志
    uint8 bIsPlaying : 1;
    uint8 bIsStopping : 1;
    uint8 bIsVirtualized : 1;  // 被虚拟化（不实际解码混音）
};
```

---

## 6. 音频虚拟化

当活跃音源数量超过硬件混音通道限制时，低优先级音源会被"虚拟化"：

```
虚拟化策略:
    ├── 不解码音频数据
    ├── 不参与混音
    ├── 仅追踪播放位置
    ├── 当条件满足时恢复播放
    │       ├── 更高优先级音源停止
    │       └── 听者靠近
    └── 节省 CPU 和内存

音源优先级 = 基础优先级 × 音量 × 距离衰减
    低优先级 → 虚拟化候选
```

---

## 7. 多世界音频

```cpp
// 每个 UWorld 可以有独立的 FAudioDevice
UWorld* World = GetWorld();
FAudioDeviceHandle AudioDevice = World->GetAudioDevice();

// PIE 中多个 World 各自独立音频设备
// 编辑器 World 和游戏 World 互不干扰
```

---

## 8. 小结

UE5 音频引擎以 `FAudioDevice` 为核心管理器，`Audio::FMixerDevice` 负责实际混音处理。独立的音频线程确保音频处理不阻塞游戏逻辑。从音源管理、衰减计算、并发控制到解码混音、Submix 效果处理，形成了完整的音频管线。虚拟化机制在音源数量超限时优雅降级，确保音频系统的稳定性。
