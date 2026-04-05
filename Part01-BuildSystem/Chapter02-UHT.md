# 第2章 UnrealHeaderTool (UHT)

> **源码路径**：`Engine/Source/Programs/UnrealHeaderTool/`

UHT 负责解析 C++ 头文件中的 UE 反射宏（UCLASS、UPROPERTY 等），生成反射代码和序列化支持。本章分析从宏标记到 .generated.h 输出的完整流程。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 2.1 | [Chapter02-1-UHT-Overview.md](Chapter02-1-UHT-Overview.md) | UHT 的作用：从 UCLASS/UPROPERTY 到 .generated.h |
| 2.2 | [Chapter02-2-ReflectionCodeGen.md](Chapter02-2-ReflectionCodeGen.md) | 反射代码生成流程 |
| 2.3 | [Chapter02-3-GeneratedBody.md](Chapter02-3-GeneratedBody.md) | GENERATED_BODY() 宏展开分析 |
| 2.4 | [Chapter02-4-NewUHT.md](Chapter02-4-NewUHT.md) | 新版基于 C++ 的 UHT |
