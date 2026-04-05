# 第16.6节 MetaSound 节点图系统

> **源码路径**：`Engine/Plugins/Runtime/Metasound/`
> **核心类**：`UMetaSoundSource`、`FMetaSoundOperator`、Metasound::FGraph

---

## 1. MetaSound 概述

MetaSound 是 UE5 引入的下一代音频编程系统，使用节点图进行实时音频合成和处理。与传统的 SoundCue 不同，MetaSound 提供了完整的 DSP（数字信号处理）能力。

```
SoundCue:
    预录音频 → 组合/随机化 → 输出
    (有限的实时控制)

MetaSound:
    振荡器/采样器/噪声 → DSP 节点链 → 输出
    (完全可编程的实时音频合成)
```

---

## 2. MetaSound 架构

```
┌─────────────────────────────────────┐
│ UMetaSoundSource (资产)              │
│   ├── MetaSound Graph (节点图)       │
│   │       ├── Input 节点             │
│   │       ├── DSP 节点              │
│   │       └── Output 节点           │
│   └── 参数接口 (Inputs/Outputs)     │
├─────────────────────────────────────┤
│ MetaSound Runtime                    │
│   ├── FMetaSoundOperator (执行单元)  │
│   ├── Audio Render Graph            │
│   └── 参数绑定                       │
├─────────────────────────────────────┤
│ Audio::FMixerDevice                 │
│   └── 混入标准音频管线              │
└─────────────────────────────────────┘
```

---

## 3. MetaSound 节点类型

### 3.1 生成器 (Generators)

```
+------------------------+----------------------------------+
| 节点                    | 功能                             |
+------------------------+----------------------------------+
| Sine Oscillator        | 正弦波振荡器                     |
| Saw Oscillator         | 锯齿波振荡器                     |
| Square Oscillator      | 方波振荡器                       |
| Triangle Oscillator    | 三角波振荡器                     |
| Noise Generator        | 白噪声/粉红噪声生成             |
| Wave Table Oscillator  | 波表合成                         |
| SoundWave Player       | 播放 USoundWave 资产             |
+------------------------+----------------------------------+
```

### 3.2 滤波器 (Filters)

```
+------------------------+----------------------------------+
| 节点                    | 功能                             |
+------------------------+----------------------------------+
| Biquad Filter          | 双二次滤波器 (LP/HP/BP/Notch)    |
| One Pole Filter        | 一阶滤波器                       |
| State Variable Filter  | 状态变量滤波器                   |
| Ladder Filter          | 梯形滤波器 (Moog 风格)          |
+------------------------+----------------------------------+
```

### 3.3 效果 (Effects)

```
+------------------------+----------------------------------+
| 节点                    | 功能                             |
+------------------------+----------------------------------+
| Delay                  | 延迟线                           |
| Reverb                 | 混响                             |
| Chorus                 | 合唱效果                         |
| Distortion             | 失真                             |
| Compressor             | 动态压缩                         |
| Envelope Follower      | 包络跟随                         |
+------------------------+----------------------------------+
```

### 3.4 调制 (Modulation)

```
+------------------------+----------------------------------+
| 节点                    | 功能                             |
+------------------------+----------------------------------+
| ADSR Envelope          | 攻击-衰减-保持-释放 包络         |
| LFO                    | 低频振荡器                       |
| Random                 | 随机值生成                       |
| Trigger                | 触发器                           |
+------------------------+----------------------------------+
```

### 3.5 数学/逻辑

```
+------------------------+----------------------------------+
| 节点                    | 功能                             |
+------------------------+----------------------------------+
| Add / Multiply / Mix   | 数学运算                         |
| Clamp / Map Range      | 范围映射                         |
| Trigger Counter        | 触发计数器                       |
| Gate / Select          | 路由选择                         |
+------------------------+----------------------------------+
```

---

## 4. MetaSound 示例：合成引擎声

```
[RPM Input] ──▶ [Map Range] ──▶ [Saw Osc] ──┐
                 0-8000RPM       Freq         │
                 → 80-400 Hz                  │
                                              ├──▶ [Mix] ──▶ [Filter] ──▶ [Output]
[RPM Input] ──▶ [Map Range] ──▶ [Noise] ────┘    LP
                                  Volume          Cutoff ◀── [Map Range]
                                                              RPM → Cutoff
                                                              Freq
```

- RPM 输入控制基频振荡器的频率
- 高 RPM 时混入更多噪声
- 低通滤波器 Cutoff 随 RPM 变化
- 实时响应 Gameplay 参数

---

## 5. 参数接口

```cpp
// MetaSound 暴露的输入参数
UMetaSoundSource* MetaSound = ...;

// 运行时设置参数
AudioComponent->SetFloatParameter("RPM", 5000.f);
AudioComponent->SetFloatParameter("Throttle", 0.8f);
AudioComponent->SetBoolParameter("IsPlaying", true);

// 触发器参数
AudioComponent->SetTriggerParameter("OnHit");
```

### 参数类型

```
+------------------+---------------------------+
| 类型             | 用途                       |
+------------------+---------------------------+
| Float            | 连续值 (频率、音量等)      |
| Int              | 整数值                    |
| Bool             | 开关                      |
| Trigger          | 触发事件（无数据）         |
| String           | 字符串                    |
| Audio            | 音频缓冲区               |
| Time             | 时间值                    |
+------------------+---------------------------+
```

---

## 6. FMetaSoundOperator — 执行单元

```cpp
// 每个 MetaSound 节点编译为一个 Operator
class FMetaSoundOperator
{
public:
    // 音频渲染回调（每个缓冲区调用一次）
    virtual void Execute();

    // 绑定输入/输出
    virtual void BindInputs(FInputVertexInterfaceData& InVertexData);
    virtual void BindOutputs(FOutputVertexInterfaceData& OutVertexData);

    // 重置状态
    virtual void Reset(const FResetParams& ResetParams);
};
```

### 执行流程

```
MetaSound Graph 编译:
    节点图 → 拓扑排序 → Operator 链

每个音频缓冲区回调:
    for each Operator (按依赖顺序):
        Operator.Execute()
        // 读取输入缓冲区
        // 处理 DSP
        // 写入输出缓冲区
```

---

## 7. 节点注册

```cpp
// 自定义 MetaSound 节点注册
class FMyCustomNode : public FMetaSoundOperator
{
public:
    // 节点元数据
    static FNodeClassMetadata GetNodeInfo();

    // 输入/输出定义
    static FVertexInterface DeclareVertexInterface();

    // 工厂方法
    static TUniquePtr<IOperator> CreateOperator(
        const FCreateOperatorParams& Params,
        FBuildErrorArray& OutErrors);

    // 执行
    virtual void Execute() override;
};

// 注册
METASOUND_REGISTER_NODE(FMyCustomNode)
```

---

## 8. 与 SoundCue 的对比

```
+----------------------+--------------------+--------------------+
| 维度                 | SoundCue           | MetaSound          |
+----------------------+--------------------+--------------------+
| 编辑器               | Sound Cue Editor   | MetaSound Editor   |
| 音频源               | 仅 SoundWave      | 合成 + SoundWave   |
| DSP 能力             | 无                 | 完整               |
| 实时参数             | 有限 (几个参数)    | 完整 (任意参数)    |
| Gameplay 集成        | 弱                 | 强                 |
| 学习曲线             | 低                 | 中-高              |
| 性能开销             | 低                 | 中                 |
| 适用场景             | 简单音效           | 复杂交互音频       |
+----------------------+--------------------+--------------------+
```

---

## 9. 小结

MetaSound 是 UE5 音频系统的未来方向，通过完整的 DSP 节点图提供了前所未有的实时音频合成能力。开发者可以使用振荡器、滤波器、包络等基础 DSP 模块构建复杂的程序化音效，并通过参数接口与 Gameplay 深度集成。自定义节点注册机制允许扩展 DSP 能力。MetaSound 与标准混音管线无缝集成，代表了游戏音频从预录回放向程序化合成的演进。
