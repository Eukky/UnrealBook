# 第23章 角色移动

> **源码路径**：`Engine/Source/Runtime/Engine/Private/Components/CharacterMovementComponent.cpp`

UCharacterMovementComponent 是 UE5 角色移动的核心组件，支持多种移动模式、客户端预测与服务器校正、Root Motion 集成等功能。本章从移动模式出发，深入分析网络同步和自定义扩展的实现机制。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 23.1 | [Chapter23-1-MovementModes.md](Chapter23-1-MovementModes.md) | 移动模式：Walking、Flying、Swimming、Falling |
| 23.2 | [Chapter23-2-ClientPrediction.md](Chapter23-2-ClientPrediction.md) | 客户端预测与服务器校正 |
| 23.3 | [Chapter23-3-RootMotion.md](Chapter23-3-RootMotion.md) | Root Motion 集成 |
| 23.4 | [Chapter23-4-CustomMovement.md](Chapter23-4-CustomMovement.md) | 自定义移动模式扩展 |
