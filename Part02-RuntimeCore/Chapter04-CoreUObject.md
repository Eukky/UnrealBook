# 第4章 CoreUObject 模块

> **源码路径**：`Engine/Source/Runtime/CoreUObject/`

CoreUObject 模块定义了 UObject 基类及其反射系统、垃圾回收、包管理和蓝图虚拟机等核心子系统。本章从 UObject 基类出发，逐层剖析反射、GC、对象构造与蓝图执行的内部机制。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 4.1 | [Chapter04-1-UObject.md](Chapter04-1-UObject.md) | UObject 基类全解析 |
| 4.2 | [Chapter04-2-Reflection.md](Chapter04-2-Reflection.md) | 反射系统：UClass、FProperty、UFunction、UField |
| 4.3 | [Chapter04-3-Package.md](Chapter04-3-Package.md) | UPackage 与资产序列化 |
| 4.4 | [Chapter04-4-GarbageCollection.md](Chapter04-4-GarbageCollection.md) | 垃圾回收 (GC)：标记-清除、簇引用、增量 GC |
| 4.5 | [Chapter04-5-ObjectFind.md](Chapter04-5-ObjectFind.md) | 对象查找与路径解析 |
| 4.6 | [Chapter04-6-CDO.md](Chapter04-6-CDO.md) | CDO（Class Default Object）机制 |
| 4.7 | [Chapter04-7-ObjectConstruction.md](Chapter04-7-ObjectConstruction.md) | 对象构造：NewObject、StaticConstructObject_Internal |
| 4.8 | [Chapter04-8-ObjectInitializer.md](Chapter04-8-ObjectInitializer.md) | FObjectInitializer 与组件子对象注册 |
| 4.9 | [Chapter04-9-BlueprintVM.md](Chapter04-9-BlueprintVM.md) | 蓝图虚拟机：字节码格式、ProcessEvent |
