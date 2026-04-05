# 第3.12节 序列化：FArchive

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/Serialization/Archive.h`
> - `Engine/Source/Runtime/Core/Public/Serialization/MemoryWriter.h` / `MemoryReader.h`
> - `Engine/Source/Runtime/Core/Public/Serialization/BufferArchive.h`
> - `Engine/Source/Runtime/Core/Public/Serialization/ArrayWriter.h` / `ArrayReader.h`
> - `Engine/Source/Runtime/Core/Public/Serialization/ArchiveProxy.h`
> - `Engine/Source/Runtime/Core/Private/Serialization/Archive.cpp`

## 3.12.1 概述

FArchive 是 UE5 序列化系统的基石。它抽象了数据的读写操作，使同一段序列化代码既可以保存（Save）也可以加载（Load），方向由 Archive 的模式决定。

```
FArchive 设计核心理念:
+-----------------------------------+
|  operator<< 是双向的               |
|  Ar << Value;                     |
|                                   |
|  当 Ar.IsLoading()  -> 读取 Value |
|  当 Ar.IsSaving()   -> 写入 Value |
+-----------------------------------+

同一份代码:
void Serialize(FArchive& Ar)
{
    Ar << Health;      // Loading: 从 Ar 读取到 Health
    Ar << Position;    // Saving:  将 Position 写入 Ar
    Ar << Name;
}
```

## 3.12.2 FArchive 基类

```cpp
class FArchive : public FArchiveState
{
public:
    // 核心序列化方法 - 原始字节读写
    virtual void Serialize(void* V, int64 Length);

    // operator<< 重载 - 类型安全的序列化
    virtual FArchive& operator<<(FName& Value);
    virtual FArchive& operator<<(FText& Value);
    virtual FArchive& operator<<(UObject*& Value);

    // 原始类型通过模板处理
    friend FArchive& operator<<(FArchive& Ar, int32& Value)
    {
        Ar.Serialize(&Value, sizeof(Value));
        return Ar;
    }

    // 位置控制
    virtual int64 Tell();               // 当前位置
    virtual int64 TotalSize();          // 总大小
    virtual void  Seek(int64 InPos);    // 跳转到指定位置

    // 模式查询
    bool IsLoading() const;    // 是否在加载（反序列化）
    bool IsSaving() const;     // 是否在保存（序列化）
    bool IsError() const;      // 是否发生错误

    // 版本号
    int32 UEVer() const;                        // 引擎版本
    int32 CustomVer(const FGuid& Key) const;    // 自定义版本号
};
```

### FArchiveState 状态标志

```cpp
struct FArchiveState
{
    // 读写方向
    bool ArIsLoading;
    bool ArIsSaving;

    // 功能标志
    bool ArIsPersistent;        // 是否持久化存储
    bool ArIsTransacting;       // 是否 Undo/Redo 事务
    bool ArIsTextFormat;        // 是否文本格式
    bool ArWantBinaryPropertySerialization;  // 二进制属性序列化

    // 版本信息
    int32 ArUE4Ver;             // 引擎版本号
    int32 ArLicenseeUE4Ver;     // 授权版本号
    FEngineVersionBase ArEngineVer;

    // 字节序
    bool ArForceByteSwapping;   // 是否需要字节序转换

    // 压缩
    FName ArCompressionName;    // 压缩算法名

    // 平台目标
    ITargetPlatform* CookingTarget;
};
```

## 3.12.3 operator<< 双向序列化

### 原始类型

```cpp
// 整数、浮点数通过 Serialize(void*, int64) 读写
FArchive& operator<<(FArchive& Ar, int32& Value)
{
    Ar.Serialize(&Value, sizeof(Value));
    return Ar;
}

FArchive& operator<<(FArchive& Ar, float& Value)
{
    Ar.Serialize(&Value, sizeof(Value));
    return Ar;
}

FArchive& operator<<(FArchive& Ar, double& Value)
{
    Ar.Serialize(&Value, sizeof(Value));
    return Ar;
}
```

### FString 序列化

```cpp
FArchive& operator<<(FArchive& Ar, FString& Value)
{
    if (Ar.IsSaving())
    {
        // 写入: 长度 + 字符数据
        int32 Len = Value.Len();
        Ar << Len;
        if (Len > 0)
        {
            Ar.Serialize((void*)*Value, Len * sizeof(TCHAR));
        }
    }
    else
    {
        // 读取: 先读长度，再读字符数据
        int32 Len;
        Ar << Len;
        Value.Empty(Len);
        if (Len > 0)
        {
            Value.AddUninitialized(Len);
            Ar.Serialize((void*)*Value, Len * sizeof(TCHAR));
        }
    }
    return Ar;
}
```

### TArray 序列化

```cpp
template<typename T>
FArchive& operator<<(FArchive& Ar, TArray<T>& A)
{
    int32 Num = A.Num();
    Ar << Num;

    if (Ar.IsLoading())
    {
        A.Empty(Num);
        A.AddUninitialized(Num);
    }

    // POD 类型可以 Bulk 序列化
    if constexpr (TCanBulkSerialize<T>::Value)
    {
        Ar.Serialize(A.GetData(), Num * sizeof(T));
    }
    else
    {
        for (int32 i = 0; i < Num; ++i)
        {
            Ar << A[i];
        }
    }
    return Ar;
}
```

## 3.12.4 常用 FArchive 子类

### FMemoryWriter / FMemoryReader

```cpp
// 序列化到内存缓冲区
TArray<uint8> Buffer;
FMemoryWriter Writer(Buffer);

int32 Value = 42;
FString Name = TEXT("Hello");
Writer << Value << Name;

// 从内存缓冲区反序列化
FMemoryReader Reader(Buffer);

int32 LoadedValue;
FString LoadedName;
Reader << LoadedValue << LoadedName;
// LoadedValue == 42, LoadedName == "Hello"
```

### FBufferArchive

```cpp
// FBufferArchive 是 FMemoryWriter 的便捷版本
// 内部自带 TArray<uint8>
FBufferArchive Ar;

Ar << SomeInt;
Ar << SomeString;
Ar << SomeStruct;

// 获取序列化后的字节
const TArray<uint8>& Bytes = Ar;
// 可以写入文件、网络传输等
```

### FArrayWriter / FArrayReader

```cpp
// 类似 FMemoryWriter/Reader，但提供更多控制
TArray<uint8> Data;
FArrayWriter Writer(Data);
Writer.SetByteSwapping(true);  // 启用字节序转换
Writer << Value;
```

## 3.12.5 自定义类型序列化

### 方式 1：operator<< 友元函数

```cpp
struct FMyStruct
{
    int32   Health;
    FVector Position;
    FString Name;

    friend FArchive& operator<<(FArchive& Ar, FMyStruct& S)
    {
        Ar << S.Health;
        Ar << S.Position;
        Ar << S.Name;
        return Ar;
    }
};

// 使用
FMyStruct Data;
Ar << Data;
```

### 方式 2：Serialize 成员函数

```cpp
struct FMyStruct
{
    int32   Health;
    FVector Position;
    TArray<FName> Tags;

    void Serialize(FArchive& Ar)
    {
        Ar << Health;
        Ar << Position;
        Ar << Tags;
    }
};

// 使用
FMyStruct Data;
Data.Serialize(Ar);
```

### 方式 3：UObject 序列化

```cpp
UCLASS()
class UMyObject : public UObject
{
    GENERATED_BODY()

    UPROPERTY()
    int32 Health;

    UPROPERTY()
    FVector Position;

    // UObject 使用反射系统自动序列化 UPROPERTY 标记的属性
    // 也可以重写 Serialize 进行自定义
    virtual void Serialize(FArchive& Ar) override
    {
        Super::Serialize(Ar);

        // 自定义的非 UPROPERTY 序列化
        Ar << CustomBinaryData;
    }
};
```

## 3.12.6 版本化序列化

处理数据格式的前后兼容：

```cpp
// 使用自定义版本号
const FGuid FMyCustomVersion::GUID(0x12345678, 0x9ABCDEF0, ...);

enum Type
{
    BeforeCustomVersionWasAdded = 0,
    AddedHealthRegen = 1,
    RenamedStaminaToEnergy = 2,
    LatestVersion = RenamedStaminaToEnergy
};

void FMyData::Serialize(FArchive& Ar)
{
    Ar.UsingCustomVersion(FMyCustomVersion::GUID);
    int32 Ver = Ar.CustomVer(FMyCustomVersion::GUID);

    Ar << Health;

    // 版本 1 新增字段
    if (Ver >= FMyCustomVersion::AddedHealthRegen)
    {
        Ar << HealthRegen;
    }
    else if (Ar.IsLoading())
    {
        HealthRegen = 0.f;  // 旧数据的默认值
    }

    // 版本 2 重命名
    if (Ver >= FMyCustomVersion::RenamedStaminaToEnergy)
    {
        Ar << Energy;
    }
    else if (Ar.IsLoading())
    {
        float OldStamina;
        Ar << OldStamina;
        Energy = OldStamina;  // 迁移旧数据
    }
}
```

## 3.12.7 FArchiveProxy

FArchiveProxy 用于包装另一个 FArchive 并添加额外行为：

```cpp
class FArchiveProxy : public FArchive
{
protected:
    FArchive& InnerArchive;

public:
    FArchiveProxy(FArchive& InInnerArchive)
        : InnerArchive(InInnerArchive)
    {
        // 复制所有状态标志
    }

    virtual void Serialize(void* V, int64 Length) override
    {
        InnerArchive.Serialize(V, Length);
    }
};

// 常用代理：FObjectAndNameAsStringProxyArchive
// 将 UObject* 引用序列化为 FString 路径，用于跨包序列化
class FObjectAndNameAsStringProxyArchive : public FArchiveProxy
{
    virtual FArchive& operator<<(UObject*& Obj) override
    {
        if (IsSaving())
        {
            FString Path = Obj ? Obj->GetPathName() : TEXT("None");
            InnerArchive << Path;
        }
        else
        {
            FString Path;
            InnerArchive << Path;
            Obj = FindObject<UObject>(nullptr, *Path);
        }
        return *this;
    }
};
```

## 3.12.8 序列化流程图

```
保存流程 (Saving):
+------------+     +----------------+     +-----------+
| C++ 对象    | --> | FArchive       | --> | 目标       |
| 结构体/类   |     | operator<<     |     | 文件/内存  |
|            |     | Serialize()    |     | /网络      |
+------------+     +----------------+     +-----------+

加载流程 (Loading):
+-----------+     +----------------+     +------------+
| 数据源     | --> | FArchive       | --> | C++ 对象    |
| 文件/内存  |     | operator<<     |     | 结构体/类   |
| /网络      |     | Serialize()    |     |            |
+-----------+     +----------------+     +------------+

关键: 同一个 operator<< 处理两个方向
方向由 Archive 的 IsLoading()/IsSaving() 决定
```

## 3.12.9 结构化序列化

UE5 还支持 FStructuredArchive 用于更有组织的序列化：

```cpp
// 结构化序列化允许命名字段，便于调试和格式转换
void FMyData::Serialize(FStructuredArchive::FRecord Record)
{
    Record.GetField(SA_FIELD_NAME(TEXT("Health"))) << Health;
    Record.GetField(SA_FIELD_NAME(TEXT("Position"))) << Position;

    // 数组
    FStructuredArchive::FArray Array = Record.EnterArray(SA_FIELD_NAME(TEXT("Items")));
    for (FItem& Item : Items)
    {
        FStructuredArchive::FRecord ItemRecord = Array.EnterElement();
        ItemRecord.GetField(SA_FIELD_NAME(TEXT("Name"))) << Item.Name;
        ItemRecord.GetField(SA_FIELD_NAME(TEXT("Count"))) << Item.Count;
    }
}
```

## 3.12.10 小结

FArchive 通过 operator<< 的双向设计，实现了"一份代码，两个方向"的序列化模式。从内存缓冲区（FMemoryWriter/Reader）到文件（FFileArchive）再到网络（FNetBitWriter），统一的接口简化了数据持久化和传输的实现。版本化机制确保了数据格式的前后兼容，FArchiveProxy 提供了灵活的序列化行为扩展能力。
