# 第16章 音频引擎

> **源码路径**：`Engine/Source/Runtime/AudioMixer/`

UE5 的音频引擎提供了从底层混合器到高层 MetaSound 节点图的完整音频管线，支持空间化音频、并发控制和音频分析等功能。本章从音频架构出发，深入分析各音频子系统的设计与实现。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 16.1 | [Chapter16-1-AudioArchitecture.md](Chapter16-1-AudioArchitecture.md) | 音频引擎架构 |
| 16.2 | [Chapter16-2-SoundAssets.md](Chapter16-2-SoundAssets.md) | USoundWave / USoundCue / UMetaSoundSource |
| 16.3 | [Chapter16-3-AudioMixer.md](Chapter16-3-AudioMixer.md) | 音频混合器：Audio::FMixerDevice |
| 16.4 | [Chapter16-4-Spatialization.md](Chapter16-4-Spatialization.md) | 空间化音频 |
| 16.5 | [Chapter16-5-Concurrency.md](Chapter16-5-Concurrency.md) | Sound Concurrency 与 Sound Class |
| 16.6 | [Chapter16-6-MetaSound.md](Chapter16-6-MetaSound.md) | MetaSound 节点图系统 |
| 16.7 | [Chapter16-7-AudioAnalysis.md](Chapter16-7-AudioAnalysis.md) | 音频分析与可视化 |
