# 第3.1节 基础类型系统：FString、FName、FText

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/Containers/UnrealString.h`（FString）
> - `Engine/Source/Runtime/Core/Public/UObject/NameTypes.h`（FName）
> - `Engine/Source/Runtime/Core/Public/Internationalization/Text.h`（FText）

## 3.1.1 概述

UE5 定义了三种核心字符串类型，各自面向不同的使用场景：

| 类型 | 底层存储 | 可变性 | 典型用途 |
|------|---------|--------|---------|
| **FString** | `TArray<TCHAR>` | 可变 | 通用字符串操作、路径拼接、格式化 |
| **FName** | 全局名称表索引 | 不可变 | 资产名、属性名、大小写不敏感的快速比较 |
| **FText** | 本地化文本数据 | 不可变 | UI 显示文本、需要翻译的用户可见文本 |

## 3.1.2 FString：通用可变字符串

### 内存布局

FString 本质上是 `TArray<TCHAR>` 的轻量包装。在 Windows 平台上 `TCHAR` 为 `wchar_t`（2 字节），在大多数其他平台为 `char16_t` 或 UTF-32：

```
FString 内存布局
+----------------------------+
| TArray<TCHAR> Data         |
|   +-- TCHAR* AllocatorData |  --> 堆上分配的字符缓冲区
|   +-- int32  ArrayNum      |  --> 当前字符数（含 \0）
|   +-- int32  ArrayMax      |  --> 已分配容量
+----------------------------+
        sizeof = 16 bytes (64-bit)
```

### 核心实现

FString 通过宏注入方式定义在 `UnrealString.h.inl` 中：

```cpp
// UnrealString.h
#define UE_STRING_CLASS          FString
#define UE_STRING_CHARTYPE       TCHAR
#include "Containers/UnrealString.h.inl"
```

关键操作与性能特征：

```cpp
// 构造 - O(n) 复制
FString Str = TEXT("Hello World");

// 拼接 - 可能触发 realloc
Str += TEXT(" UE5");

// Printf 风格格式化
FString Formatted = FString::Printf(TEXT("Value: %d"), 42);

// 查找 - O(n)
int32 Index;
Str.FindChar(TEXT('W'), Index);

// 大小写转换 - 就地修改
Str.ToUpperInline();
```

### 分配器策略

FString 内部的 TArray 使用 `TSizedDefaultAllocator<32>` 作为默认分配器，这意味着小字符串也需要堆分配。UE5 没有类似 std::string 的 SSO（Small String Optimization）。

## 3.1.3 FName：全局名称表与快速比较

### 设计目标

FName 用于需要频繁比较但很少修改的场景。它将字符串存入**全局名称表**（Global Name Table），后续比较仅需对比索引值而非逐字符比较。

### 内存布局

```
FName 内存布局 (运行时, WITH_CASE_PRESERVING_NAME=0)
+-----------------------------+
| FNameEntryId ComparisonIndex|  --> 名称表中的索引 (uint32)
| uint32       Number         |  --> 数字后缀 (e.g. "Weapon_3" 中的 3)
+-----------------------------+
        sizeof = 8 bytes

FName 内存布局 (编辑器, WITH_CASE_PRESERVING_NAME=1)
+-----------------------------+
| FNameEntryId ComparisonIndex|  --> 大小写不敏感索引
| FNameEntryId DisplayIndex   |  --> 保留大小写的索引
| uint32       Number         |  --> 数字后缀
+-----------------------------+
        sizeof = 12 bytes
```

### 全局名称表架构

```
                   FNamePool (全局单例)
                   +-----------------------+
                   | FNameEntryAllocator   |
                   |   +-- Blocks[]        | --> 预分配的内存块
                   | Entries (Shards)      |
                   |   +-- Shard[0]        | --> FNamePoolShard (带锁)
                   |   +-- Shard[1]        |
                   |   +-- ...             |
                   |   +-- Shard[N]        |  (默认 256 个分片以减少锁竞争)
                   +-----------------------+

FNameEntry 结构:
+---------------------------+
| FNameEntryHeader          |
|   +-- uint16 Len     : 10 | --> 字符串长度 (最大 NAME_SIZE=1024)
|   +-- uint16 bIsWide :  1 | --> 是否为宽字符
| char/WIDECHAR AnsiName[]  | --> 实际字符数据
+---------------------------+
```

### 关键特性

```cpp
// 创建 FName - 查找或插入全局表, O(1) 平均
FName WeaponName(TEXT("AK47"));

// 比较 - 仅比较索引, O(1)
if (WeaponName == FName(TEXT("AK47"))) { ... }

// 大小写不敏感
FName A(TEXT("Weapon"));
FName B(TEXT("WEAPON"));
check(A == B);  // true - 比较索引相同

// 数字后缀自动解析
FName Inst(TEXT("Actor_5"));
// ComparisonIndex -> "Actor_", Number -> 5

// 预定义名称 (避免运行时查找)
// 定义在 UnrealNames.h / UnrealNames.inl
NAME_None, NAME_True, NAME_False, ...
```

### 线程安全

FName 的创建通过分片锁（Sharded Lock）实现线程安全。名称表按哈希值分配到不同的 Shard，每个 Shard 有独立的 `FRWLock`，大幅减少多线程竞争。

## 3.1.4 FText：本地化文本

### 设计目标

FText 专为需要本地化的用户可见文本设计。它不仅存储字符串值，还记录文本的**来源信息**（FTextHistory），以便在语言切换时重新生成正确的翻译。

### 内存布局

```
FText
+-------------------------------+
| TSharedRef<ITextData> TextData|  --> 引用计数的文本数据
| uint32 Flags                  |  --> ETextFlag (Transient, Immutable 等)
+-------------------------------+

ITextData (接口)
+-------------------------------+
| FTextDisplayStringRef Display | --> 当前语言的显示字符串
| FTextHistory History          | --> 文本来源历史记录
+-------------------------------+
```

### 常用模式

```cpp
// 本地化文本 - 通过 LOCTEXT / NSLOCTEXT 宏
#define LOCTEXT_NAMESPACE "MyNamespace"
FText Title = LOCTEXT("TitleKey", "Welcome to UE5");
#undef LOCTEXT_NAMESPACE

// 格式化 - 命名参数模式
FText Result = FText::Format(
    LOCTEXT("DamageMsg", "{Attacker} dealt {Damage} damage to {Target}"),
    FFormatNamedArguments{
        {TEXT("Attacker"), FText::FromString(AttackerName)},
        {TEXT("Damage"),   FText::AsNumber(DamageAmount)},
        {TEXT("Target"),   FText::FromString(TargetName)}
    }
);

// 数字/日期/货币本地化
FText Price = FText::AsCurrency(99.99, TEXT("USD"));
FText Date  = FText::AsDate(FDateTime::Now());

// 文化不变文本 (不参与翻译)
FText Invariant = FText::AsCultureInvariant(TEXT("SystemID_001"));
```

### ETextFlag 标志

```cpp
namespace ETextFlag
{
    enum Type
    {
        Transient            = (1 << 0),  // 临时文本，不序列化
        CultureInvariant     = (1 << 1),  // 文化不变，不需要翻译
        ConvertedProperty    = (1 << 2),  // 从属性转换而来
        Immutable            = (1 << 3),  // 不可变
        InitializedFromString = (1 << 4), // 从 FString 初始化
    };
}
```

## 3.1.5 三者之间的转换

```
         FString
        /      \
       /        \
      v          v
   FName -----> FText
      \          ^
       \        /
        +------+

转换方向与成本:
FString -> FName  : FName(MyString)           -- O(n) 哈希+查找
FName   -> FString: MyName.ToString()         -- O(n) 从名称表复制
FString -> FText  : FText::FromString(MyStr)  -- O(n) 复制，丢失本地化信息
FText   -> FString: MyText.ToString()         -- O(1) 返回内部显示字符串引用
FName   -> FText  : FText::FromName(MyName)   -- O(n) 名称表查找+包装
FText   -> FName  : 不推荐，需先 ToString() 再构造 FName
```

### 转换代码示例

```cpp
// FString <-> FName
FString Str = TEXT("MyActor");
FName   Name(Str);                    // FString -> FName
FString Back = Name.ToString();       // FName -> FString

// FString <-> FText
FText   Text = FText::FromString(Str); // FString -> FText (警告：丢失本地化)
FString Flat = Text.ToString();        // FText -> FString

// FName -> FText
FText   NameText = FText::FromName(Name);
```

## 3.1.6 性能对比与最佳实践

| 操作 | FString | FName | FText |
|------|---------|-------|-------|
| 创建 | O(n) | O(n) 首次 / O(1) 已存在 | O(n) |
| 比较 | O(n) | **O(1)** | O(n) |
| 拼接 | O(n) 支持 | 不支持 | 通过 Format |
| 内存占用 | 16B + 字符数据 | 8B (运行时) | 共享引用 |
| 线程安全 | 否 | 创建时有锁 | 引用计数线程安全 |

### 选择指南

```
需要字符串操作（拼接、查找、替换）？ --> FString
需要快速比较 / 做 Map 的 Key？       --> FName
需要显示给玩家 / 需要翻译？          --> FText
```

### 常见陷阱

1. **FName 大小写丢失**：FName 比较时大小写不敏感，`FName("Weapon")` 和 `FName("WEAPON")` 是同一个 FName。运行时构建中 `ToString()` 返回首次注册的大小写形式
2. **FName 长度限制**：`NAME_SIZE = 1024`，超出会被截断
3. **FText::FromString 丢失本地化**：直接从 FString 创建 FText 会产生不可翻译的文本
4. **FString 无 SSO**：即使很短的字符串也需要堆分配，在热路径中应考虑使用 `TStringBuilder<N>` 替代

## 3.1.7 TStringBuilder：栈上字符串构建器

UE5 提供了 `TStringBuilder<N>` 用于在栈上构建字符串，避免堆分配：

```cpp
// 栈上分配 256 字符的缓冲区
TStringBuilder<256> Builder;
Builder << TEXT("Player: ") << PlayerName << TEXT(" Score: ") << Score;

// 转换为 FString（仅在需要时才分配堆内存）
FString Result(Builder.ToString());

// 或直接用于日志输出
UE_LOG(LogTemp, Log, TEXT("%s"), Builder.ToString());
```

## 3.1.8 小结

UE5 的三种字符串类型形成了清晰的分工体系：FString 负责通用操作，FName 负责高性能标识比较，FText 负责面向用户的本地化文本。理解它们的内部实现和性能特征，是高效使用 UE5 的基础。
