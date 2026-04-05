# 第5章 Engine 模块

> **源码路径**：`Engine/Source/Runtime/Engine/`

Engine 模块是 UE5 运行时的核心，承载了引擎主循环、World 管理、Actor-Component 框架和游戏逻辑基础设施。本章从引擎类层级出发，逐帧分析主循环并深入 Actor 生命周期与组件系统。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 5.1 | [Chapter05-1-EngineClass.md](Chapter05-1-EngineClass.md) | UEngine / UGameEngine / UEditorEngine 层级 |
| 5.2 | [Chapter05-2-MainLoop.md](Chapter05-2-MainLoop.md) | 主循环：FEngineLoop::Tick() 逐帧分析 |
| 5.3 | [Chapter05-3-World.md](Chapter05-3-World.md) | UWorld：关卡管理与 World 类型 |
| 5.4 | [Chapter05-4-Actor.md](Chapter05-4-Actor.md) | AActor 生命周期 |
| 5.5 | [Chapter05-5-Component.md](Chapter05-5-Component.md) | UActorComponent 组件系统 |
| 5.6 | [Chapter05-6-SceneComponent.md](Chapter05-6-SceneComponent.md) | USceneComponent 与空间变换层级 |
| 5.7 | [Chapter05-7-GameInstance.md](Chapter05-7-GameInstance.md) | UGameInstance：跨关卡持久化对象 |
| 5.8 | [Chapter05-8-GameFramework.md](Chapter05-8-GameFramework.md) | GameMode / GameState / PlayerController / PlayerState |
| 5.9 | [Chapter05-9-LevelStreaming.md](Chapter05-9-LevelStreaming.md) | Level Streaming 与 World Partition |
| 5.10 | [Chapter05-10-TimerManager.md](Chapter05-10-TimerManager.md) | 定时器管理器 FTimerManager |
