# 第10章 物理引擎

> **源码路径**：`Engine/Source/Runtime/PhysicsCore/` & `Engine/Source/Runtime/Experimental/Chaos/`

UE5 的物理系统已从 PhysX 迁移到自研的 Chaos 引擎，涵盖刚体模拟、碰撞检测、约束、破碎、布料和载具等子系统。本章从物理抽象层设计出发，深入分析 Chaos 架构及各物理子系统的实现。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 10.1 | [Chapter10-1-PhysicsAbstraction.md](Chapter10-1-PhysicsAbstraction.md) | 物理引擎抽象层设计（PhysX → Chaos 迁移） |
| 10.2 | [Chapter10-2-ChaosArchitecture.md](Chapter10-2-ChaosArchitecture.md) | Chaos 物理引擎架构 |
| 10.3 | [Chapter10-3-PhysicsComponent.md](Chapter10-3-PhysicsComponent.md) | UPrimitiveComponent 的物理集成 |
| 10.4 | [Chapter10-4-PhysicsMaterial.md](Chapter10-4-PhysicsMaterial.md) | 物理材质与碰撞响应 |
| 10.5 | [Chapter10-5-Destruction.md](Chapter10-5-Destruction.md) | Chaos Destruction（破碎系统） |
| 10.6 | [Chapter10-6-Cloth.md](Chapter10-6-Cloth.md) | Chaos Cloth（布料模拟） |
| 10.7 | [Chapter10-7-Vehicle.md](Chapter10-7-Vehicle.md) | Chaos Vehicle（载具物理） |
