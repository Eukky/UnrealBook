# 第16.7节 音频分析与可视化

> **源码路径**：
> - `Engine/Source/Runtime/AudioMixer/Public/AudioMixerBlueprintLibrary.h`
> - `Engine/Source/Runtime/AudioAnalyzer/`
> **核心概念**：频谱分析、音量检测、节拍检测

---

## 1. 音频分析概述

UE5 提供了音频分析工具，允许提取音频信号的特征数据，用于视觉效果同步、UI 响应和 Gameplay 驱动。

```
音频信号 → 分析器 → 特征数据 → 视觉效果/Gameplay
    │
    ├── 频谱分析 (FFT) → 频率分布
    ├── 音量检测 (RMS/Peak) → 响度
    ├── 节拍检测 → BPM / Beat 时刻
    └── 包络跟随 → 音量包络曲线
```

---

## 2. 频谱分析 (Spectrum Analysis)

### FFT 频谱

```cpp
// 使用 Audio Analyzer 获取频谱数据
UAudioAnalyzerSubsystem* Analyzer =
    GetWorld()->GetSubsystem<UAudioAnalyzerSubsystem>();

// 获取频谱数据
TArray<float> SpectrumData;
Analyzer->GetSpectrum(AudioComponent, SpectrumData,
    EFFTSize::Size_1024,
    EFFTWindowType::Hanning);

// SpectrumData 包含:
// Index 0:   DC (0 Hz)
// Index N/2: Nyquist (SampleRate/2)
// 每个 bin 的频率 = Index × SampleRate / FFTSize
```

### 频带提取

```
频谱 → 分频带:
    ┌──────────┬──────────┬──────────┬──────────┐
    │ Sub Bass │  Bass    │  Mid     │  Treble  │
    │ 20-60Hz  │ 60-250Hz │ 250-4kHz │ 4k-20kHz │
    │ ████     │ ██████   │ ████████ │ ██       │
    └──────────┴──────────┴──────────┴──────────┘

用途:
    Sub Bass → 控制地面震动效果
    Bass     → 控制光照闪烁强度
    Mid      → 驱动角色动画混合
    Treble   → 控制粒子发射率
```

### Blueprint API

```cpp
// Blueprint 中获取频谱
UFUNCTION(BlueprintCallable)
static TArray<float> GetMagnitudeForFrequencies(
    const UObject* WorldContextObject,
    const TArray<float>& Frequencies,  // 请求的频率列表
    USoundSubmix* SubmixToAnalyze = nullptr);

// 示例: 获取 Bass 频率能量
TArray<float> Freqs = { 60.f, 120.f, 250.f };
TArray<float> Magnitudes = GetMagnitudeForFrequencies(
    this, Freqs, MainSubmix);
float BassEnergy = (Magnitudes[0] + Magnitudes[1] + Magnitudes[2]) / 3.f;
```

---

## 3. 音量检测

### RMS 音量

```
RMS (Root Mean Square):
    计算一段音频缓冲区的有效音量

    RMS = sqrt( (1/N) × Σ(sample[i]^2) )

    ├── 0.0 = 静音
    ├── 0.1 = 安静
    ├── 0.5 = 中等
    └── 1.0 = 最大
```

### Peak 音量

```
Peak:
    缓冲区内的最大绝对值

    Peak = max(|sample[i]|) for all i

    用于检测瞬态峰值（如鼓点、枪声）
```

### Submix 级别音量

```cpp
// 获取 Submix 的输出音量
UFUNCTION(BlueprintCallable)
static float GetSubmixPeakLevel(
    const UObject* WorldContextObject,
    USoundSubmix* Submix);

// 获取包络值
UFUNCTION(BlueprintCallable)
static TArray<float> GetSubmixEnvelopeLevel(
    const UObject* WorldContextObject,
    USoundSubmix* Submix);
```

---

## 4. Submix 包络回调

```cpp
// 注册包络分析回调
UFUNCTION(BlueprintCallable)
static void AddSubmixEnvelopeAnalysisDelegate(
    const UObject* WorldContextObject,
    USoundSubmix* Submix,
    EAudioSpectrumType SpectrumType,
    const FOnSubmixEnvelopeBP& OnSubmixEnvelope);

// 回调签名
DECLARE_DYNAMIC_DELEGATE_OneParam(FOnSubmixEnvelopeBP,
    const TArray<float>&, Envelope);

// 使用
void UMyVisualizer::OnEnvelopeUpdate(const TArray<float>& Envelope)
{
    // Envelope[0] = 左声道音量
    // Envelope[1] = 右声道音量
    float AverageLevel = (Envelope[0] + Envelope[1]) * 0.5f;
    UpdateVisualization(AverageLevel);
}
```

---

## 5. 频谱分析可视化

```cpp
// 注册频谱分析回调
UFUNCTION(BlueprintCallable)
static void AddSpectralAnalysisDelegate(
    const UObject* WorldContextObject,
    USoundSubmix* Submix,
    FFTSize FFTSize,
    EAudioSpectrumType SpectrumType,
    const FOnSubmixSpectralAnalysisBP& OnSpectralAnalysis);

// 回调中获取频谱数据
void UMyVisualizer::OnSpectralAnalysis(
    const TArray<float>& Magnitudes)
{
    // Magnitudes 包含各频率 bin 的能量
    for (int32 i = 0; i < NumBars; ++i)
    {
        float Frequency = i * BinWidth;
        float Magnitude = Magnitudes[i];
        // 更新可视化柱状图
        VisualizerBars[i]->SetScale(FVector(1, 1, Magnitude * MaxHeight));
    }
}
```

---

## 6. 音频可视化接口

### Niagara 集成

```
MetaSound/Audio Analysis → Niagara 参数
    │
    ├── 频谱能量 → 粒子发射率
    ├── Bass → 粒子大小
    ├── 音量 → 粒子速度
    └── Beat → 触发粒子爆发

实现:
    通过 Blueprint 或 C++ 将分析数据传入 Niagara 参数
```

### Material 集成

```
音频数据 → Material Parameter Collection
    │
    ├── BassLevel → 控制 Emissive 强度
    ├── MidLevel → 控制 UV 动画速度
    └── 频谱纹理 → 控制 Displacement

// 每帧更新 MPC
MPC->SetScalarParameterValue("BassLevel", BassEnergy);
MPC->SetScalarParameterValue("TrebleLevel", TrebleEnergy);
```

---

## 7. 节拍检测

```
简单节拍检测算法:
    1. 计算当前缓冲区的能量
    2. 与滑动窗口平均能量比较
    3. 如果当前能量 > 平均 × 阈值
       → 检测到一个 Beat

    Energy[frame] > Average[window] × Threshold
        → OnBeat()

高级方法:
    ├── 频带分离的节拍检测（低频/中频分别检测）
    ├── 自相关分析提取 BPM
    └── 基于 Onset Detection 的方法
```

---

## 8. Audio Capture

```cpp
// 麦克风输入捕获
UFUNCTION(BlueprintCallable)
static UAudioCapture* CreateAudioCapture();

class UAudioCapture : public UAudioGenerator
{
    // 开始捕获
    bool OpenDefaultAudioStream(
        const FAudioCaptureStreamParam& StreamParams);

    // 获取音频数据
    bool GetAudioData(TArray<float>& OutAudioData);

    // 停止
    bool CloseStream();
};

// 用途:
// ├── 语音聊天
// ├── 麦克风输入驱动视觉效果
// └── 音频分析实时反馈
```

---

## 9. 性能考虑

```
+----------------------------+------------------+
| 操作                        | CPU 开销         |
+----------------------------+------------------+
| FFT 1024                   | ~0.05ms          |
| FFT 4096                   | ~0.2ms           |
| RMS 计算                   | ~0.01ms          |
| 包络跟随                   | ~0.02ms          |
| 频谱回调 (Blueprint)       | ~0.1ms           |
+----------------------------+------------------+

建议:
    - 使用最小够用的 FFT Size
    - 分析回调频率不超过音频缓冲区回调频率
    - 在音频线程而非游戏线程做分析
    - 缓存分析结果，避免重复计算
```

---

## 10. 小结

UE5 提供了丰富的音频分析工具，从基础的 RMS/Peak 音量检测到完整的 FFT 频谱分析。通过 Submix 包络回调和频谱回调，分析数据可以驱动 Niagara 粒子、材质参数和 Gameplay 逻辑。音频捕获接口支持麦克风输入的实时分析。这些工具使得音频与视觉效果的深度同步成为可能。
