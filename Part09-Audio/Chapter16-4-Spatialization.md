# 第16.4节 空间化音频

> **源码路径**：`Engine/Source/Runtime/Engine/Classes/Sound/SoundAttenuation.h`
> **核心类**：`USoundAttenuation`、`FSoundAttenuationSettings`

---

## 1. 空间化概述

空间化音频（Spatialization）使音源在 3D 空间中具有位置感。UE5 通过衰减模型和空间化算法实现这一效果。

```
音源 (Source)                    听者 (Listener)
    ●──────────距离──────────●
    │                         │
    │  衰减 (Attenuation)     │  空间化 (Spatialization)
    │  → 音量随距离变化        │  → 声音来自正确方向
    │                         │
    │  遮挡 (Occlusion)       │  混响 (Reverb)
    │  → 障碍物阻隔           │  → 环境反射
```

---

## 2. USoundAttenuation — 衰减设置

```cpp
UCLASS(BlueprintType, editinlinenew)
class USoundAttenuation : public UObject
{
    UPROPERTY(EditAnywhere)
    FSoundAttenuationSettings Attenuation;
};

struct FSoundAttenuationSettings
{
    // 衰减形状
    EAttenuationShape AttenuationShape;
    // Sphere / Capsule / Box / Cone

    // 距离算法
    EAttenuationDistanceModel DistanceAlgorithm;
    // Linear / Logarithmic / Inverse / LogReverse / NaturalSound / Custom

    // 距离范围
    float InnerRadius;      // 内半径（满音量）
    float FalloffDistance;   // 衰减距离

    // 空间化方法
    ESoundSpatializationAlgorithm SpatializationAlgorithm;
    // Default (Panning) / Binaural (HRTF)

    // 遮挡
    uint8 bEnableOcclusion : 1;
    float OcclusionLowPassFilterFrequency;
    float OcclusionVolumeAttenuation;

    // 空气吸收
    uint8 bAttenuateWithLPF : 1;
    float LPFRadiusMin;
    float LPFRadiusMax;
    float LPFFrequencyAtMin;
    float LPFFrequencyAtMax;

    // 聚焦 (Focus)
    float FocusAzimuth;     // 聚焦角度
    float NonFocusAzimuth;  // 非聚焦角度
    float FocusDistanceScale;
    float FocusPriorityScale;
    float FocusVolumeAttenuation;
};
```

---

## 3. 距离衰减模型

```
Linear:
    Vol = 1 - (Distance - Inner) / Falloff
    ┌────┐
    │    ╲
    │     ╲
    │      ╲
    └───────────
    Inner  FalloffEnd

Logarithmic:
    Vol = 1 / (1 + (Distance/Inner)^2)
    ┌────╮
    │    │╲
    │    │  ╲___
    │    │
    └────┴──────
    Inner

NaturalSound (物理衰减):
    Vol = 1 / Distance^2
    ┌────╮
    │    │╲
    │    │ ╲____
    └────┴──────
    (平方反比衰减)

Custom Curve:
    用户定义的衰减曲线
    FRuntimeFloatCurve CustomAttenuationCurve;
```

---

## 4. 空间化算法

### 4.1 Panning (声像定位)

```
Speaker Layout (Stereo):
    L ● ───────── ● R

音源在正前方:
    L = 0.707, R = 0.707 (等声压)

音源在左侧:
    L = 1.0,   R = 0.0

音源在右侧:
    L = 0.0,   R = 1.0

5.1 Surround:
         FL ● ──── ● FR
            │  FC  │
            │  ●   │
            │      │
         SL ● ──── ● SR
              LFE ●

根据音源方位角分配到最近的两个扬声器
```

### 4.2 HRTF (头部相关传递函数)

```
双耳空间化:
    ┌─────────────────────┐
    │      ●  音源         │
    │    ╱   ╲             │
    │  ╱       ╲           │
    │ L耳      R耳         │
    │  ●         ●         │
    │  │  头部   │         │
    │  │  阴影   │         │
    └─────────────────────┘

HRTF 处理:
    1. 根据音源方位查找 HRTF 滤波器
    2. 左耳 = 音源 * HRTF_L(方位角, 仰角)
    3. 右耳 = 音源 * HRTF_R(方位角, 仰角)
    4. 应用 ITD (耳间时间差)
    5. 应用 ILD (耳间音量差)

结果: 耳机上也能感知 3D 位置
```

---

## 5. 源/听者模型

```cpp
// 听者
struct FListener
{
    FTransform Transform;     // 位置 + 旋转
    FVector Velocity;         // 用于多普勒效应

    // 听者通常绑定到 Camera 或 PlayerController
};

// 更新听者 (每帧)
AudioDevice->SetListener(
    ListenerIndex,
    ListenerTransform,
    DeltaSeconds);
```

---

## 6. 遮挡 (Occlusion)

```
遮挡检测:
    Source ──── 射线检测 ──── Listener
              │
              ├── 无遮挡 → 正常播放
              │
              └── 被遮挡 → 应用:
                      ├── 低通滤波器 (模拟墙壁阻隔高频)
                      │   LPFFrequency = OcclusionLowPassFilterFrequency
                      │
                      └── 音量衰减
                          Volume *= OcclusionVolumeAttenuation

多重遮挡:
    穿过多面墙 → 更强的衰减和滤波
```

---

## 7. Reverb (混响)

### Audio Volume 混响

```
场景中放置 Audio Volume:
    ├── 室内房间 → ReverbEffect: SmallRoom
    │       Settings: DecayTime=0.5, Density=0.8
    │
    ├── 大厅 → ReverbEffect: Hall
    │       Settings: DecayTime=2.0, Density=0.5
    │
    └── 室外 → ReverbEffect: None 或轻微

听者进入不同 Volume → 自动切换混响参数
可配置淡入淡出时间
```

### Reverb Send

```
音源可以单独控制混响发送量:
    DirectSound → BaseDefault Submix (干声)
    ReverbSend  → Reverb Submix (湿声)

    Send Amount = Distance-based:
        近距离 → 低 Reverb Send
        远距离 → 高 Reverb Send
```

---

## 8. 多普勒效应

```cpp
// 基于源和听者的相对速度
float DopplerPitchShift = CalculateDopplerPitchShift(
    SourceVelocity,
    ListenerVelocity,
    SourceToListenerDirection,
    SpeedOfSound);

// 物理公式:
// f' = f × (v + v_listener) / (v + v_source)
// v = 声速 (约 343 m/s)
```

---

## 9. 小结

UE5 空间化音频系统通过 `USoundAttenuation` 配置距离衰减、空间化算法、遮挡和空气吸收等参数。支持从简单的声像定位（Panning）到高级的 HRTF 双耳空间化。遮挡系统通过射线检测模拟物理阻隔，Audio Volume 提供基于位置的混响切换。这些机制共同营造了沉浸式的 3D 音频体验。
