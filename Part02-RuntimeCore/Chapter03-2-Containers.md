# 第3.2节 容器：TArray、TMap、TSet、TSparseArray

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/Containers/Array.h`
> - `Engine/Source/Runtime/Core/Public/Containers/Map.h`
> - `Engine/Source/Runtime/Core/Public/Containers/Set.h`
> - `Engine/Source/Runtime/Core/Public/Containers/SparseArray.h`
> - `Engine/Source/Runtime/Core/Public/Containers/BitArray.h`

## 3.2.1 容器体系概览

UE5 实现了一套独立于 STL 的容器库，这些容器深度集成了引擎的内存分配器、序列化系统和反射系统：

```
UE5 核心容器层级
+---------------------+
| TArray<T>           | 动态数组 - 最基础的连续容器
+---------------------+
| TSparseArray<T>     | 稀疏数组 - 带空洞的数组，删除不移动元素
+---------------------+
| TSet<T>             | 集合 - 基于 TSparseArray + 哈希表
+---------------------+
| TMap<K,V>           | 映射 - 基于 TSet<TPair<K,V>>
+---------------------+
| TBitArray           | 位数组 - 紧凑的布尔值集合
+---------------------+
```

## 3.2.2 TArray：动态数组

### 模板签名

```cpp
template<typename InElementType, typename InAllocatorType = FDefaultAllocator>
class TArray;

// FDefaultAllocator = TSizedDefaultAllocator<32>
// 32 表示最小对齐字节数阈值
```

### 内存布局

```
TArray<T, Allocator>
+----------------------------------+
| AllocatorInstance                |
|   +-- T*    Data                 | --> 堆上连续内存
|   +-- int32 ArrayNum             | --> 当前元素数量
|   +-- int32 ArrayMax             | --> 已分配容量
+----------------------------------+
sizeof(TArray) = sizeof(指针) + 2 * sizeof(int32) = 16 bytes (64-bit)

内存示意:
Data ---> [  Elem0  |  Elem1  |  Elem2  |  ...  |  Elem(Num-1)  |  未使用空间  ]
          |<----------- ArrayNum ----------->|<--- slack --->|
          |<------------------ ArrayMax -------------------->|
```

### 增长策略

TArray 在容量不足时按照以下策略增长：

```cpp
// ContainerAllocationPolicies.h 中的增长计算
FORCEINLINE SizeType CalculateSlackGrow(SizeType NumElements, SizeType NumAllocatedElements, ...)
{
    // 小数组：直接分配请求量
    // 中等数组：约 1.5x 增长
    // 大数组：向 16KB 对齐
    const SizeType FirstGrow = 4;      // 首次分配 4 个元素
    const SizeType ConstantGrow = 16;  // 小数组常量增长
    // ... 之后按几何级数增长
}
```

### 关键操作复杂度

| 操作 | 复杂度 | 说明 |
|------|--------|------|
| `Add(Item)` | 均摊 O(1) | 尾部追加，可能触发 realloc |
| `Insert(Item, Index)` | O(n) | 需要移动后续元素 |
| `RemoveAt(Index)` | O(n) | 需要移动后续元素 |
| `RemoveAtSwap(Index)` | O(1) | 将最后一个元素交换到删除位置 |
| `Find(Item)` | O(n) | 线性查找 |
| `Sort()` | O(n log n) | IntroSort（快排+堆排混合） |
| `operator[]` | O(1) | 直接索引 |

### 分配器策略

```cpp
// 常用分配器
TArray<int32>                          // 默认堆分配器
TArray<int32, TInlineAllocator<16>>    // 前 16 个元素在栈上
TArray<int32, TFixedAllocator<64>>     // 固定 64 个元素，不可增长
TArray<int32, TMemStackAllocator>      // 从线程局部内存栈分配

// TInlineAllocator 布局:
// +------------------------------------------+
// | InlineData[N]  (栈上)                     |
// | SecondaryData  (溢出时堆分配)              |
// +------------------------------------------+
```

### 排序支持

```cpp
TArray<FString> Names;
// ...

// 默认升序排序 (IntroSort)
Names.Sort();

// 自定义比较
Names.Sort([](const FString& A, const FString& B) {
    return A.Len() < B.Len();
});

// 稳定排序
Names.StableSort();

// 堆操作
Names.Heapify();
Names.HeapPush(NewName);
FString Top;
Names.HeapPop(Top);
```

## 3.2.3 TSet：开放寻址哈希集合

### 内部结构

TSet 由 **TSparseArray**（存储元素）和**哈希桶数组**（存储索引）组成：

```
TSet<ElementType> 内部结构
+------------------------------------------+
| TSparseArray<TSetElement> Elements       |
|   +-- TArray<ElementOrLink> Data         |  实际元素存储
|   +-- TBitArray AllocationFlags          |  标记哪些槽位被占用
|   +-- int32 FirstFreeIndex               |  空闲链表头
|   +-- int32 NumFreeIndices               |
+------------------------------------------+
| TInlineAllocator<1>::ForElementType<     |
|     FSetElementId>::ContainerType Hash   |  哈希桶数组
+------------------------------------------+
| int32 HashSize                           |  哈希桶数量
+------------------------------------------+

哈希查找流程:
1. hash = GetTypeHash(Element) & (HashSize - 1)
2. Index = Hash[hash]           // 获取元素在 TSparseArray 中的索引
3. 跟随 HashNextId 链解决冲突   // 开放寻址/链式混合
```

### TSetElement 结构

```cpp
template<typename InElementType>
class TSetElement
{
    InElementType Value;          // 实际存储的值
    mutable FSetElementId HashNextId;  // 同一哈希桶的下一个元素
    mutable int32 HashIndex;           // 所在的哈希桶索引
};
```

### 关键操作

```cpp
TSet<FName> NameSet;

// 添加 - O(1) 均摊
NameSet.Add(FName("Actor"));

// 查找 - O(1) 均摊
bool bExists = NameSet.Contains(FName("Actor"));

// 删除 - O(1) 均摊
NameSet.Remove(FName("Actor"));

// 集合运算
TSet<FName> Union       = SetA.Union(SetB);
TSet<FName> Intersection = SetA.Intersect(SetB);
TSet<FName> Difference  = SetA.Difference(SetB);
```

## 3.2.4 TMap：键值映射

### 内部结构

TMap 是对 `TSet<TPair<KeyType, ValueType>>` 的包装：

```
TMap<KeyType, ValueType>
+---------------------------------------------------+
| typedef TPair<KeyType, ValueType> ElementType     |
|                                                    |
| TSet<ElementType, TDefaultMapKeyFuncs<...>>  Pairs |
|   (所有 TSet 的内部结构)                            |
+---------------------------------------------------+

TPair<K, V>:
+------------------+
| KeyType   Key    |
| ValueType Value  |
+------------------+
```

### 关键操作

```cpp
TMap<FName, int32> ScoreMap;

// 添加/更新 - O(1) 均摊
ScoreMap.Add(FName("Player1"), 100);
ScoreMap.Emplace(FName("Player2"), 200);

// 查找 - O(1) 均摊
int32* Score = ScoreMap.Find(FName("Player1"));
if (Score) { /* 使用 *Score */ }

// FindOrAdd - 查找或插入默认值
int32& Val = ScoreMap.FindOrAdd(FName("Player3"));

// 迭代
for (auto& Pair : ScoreMap)
{
    UE_LOG(LogTemp, Log, TEXT("%s: %d"), *Pair.Key.ToString(), Pair.Value);
}

// 键/值数组
TArray<FName>  Keys;
TArray<int32>  Values;
ScoreMap.GenerateKeyArray(Keys);
ScoreMap.GenerateValueArray(Values);
```

### TMap vs TSortedMap

```cpp
// TMap - 哈希表实现，O(1) 查找
TMap<FString, int32> HashMap;

// TSortedMap - 红黑树实现，O(log n) 查找，按键排序
TSortedMap<FString, int32> TreeMap;

// 选择指南：
// - 需要快速查找    -> TMap
// - 需要有序遍历    -> TSortedMap
// - 需要确定性遍历  -> TSortedMap
```

## 3.2.5 TSparseArray：稀疏数组

### 设计动机

普通 TArray 删除元素需要移动后续元素，TSparseArray 通过**空洞标记**和**空闲链表**实现 O(1) 删除，同时保持元素地址稳定。

### 内存布局

```
TSparseArray<T>
+------------------------------------------+
| TArray<FElementOrFreeListLink> Data      |  元素或空闲链表节点
| TBitArray<>  AllocationFlags             |  每位标记对应槽是否被占用
| int32 FirstFreeIndex                     |  空闲链表头索引
| int32 NumFreeIndices                     |  空闲槽数量
+------------------------------------------+

Data 数组中每个槽位是一个 union:
+------------------------------------+
| ElementData (已分配时)              |  实际元素数据
|   -- 或 --                         |
| PrevFreeIndex + NextFreeIndex      |  空闲时的双向链表指针
+------------------------------------+

示意图 (X=已分配, O=空闲):
Index:    0    1    2    3    4    5    6
Data:   [ X ][ O ][ X ][ X ][ O ][ X ][ O ]
Flags:  [ 1 ][ 0 ][ 1 ][ 1 ][ 0 ][ 1 ][ 0 ]
              |                |         |
              +--- FreeList ---+-------- +
```

### 关键操作

```cpp
TSparseArray<FMyStruct> Sparse;

// 添加 - 复用空闲槽或追加
FSparseArrayAllocationInfo Alloc = Sparse.AddUninitialized();
new (Alloc) FMyStruct(...);

// 更简洁的方式
int32 Index = Sparse.Add(FMyStruct{...});

// 删除 - O(1)，不移动其他元素
Sparse.RemoveAt(Index);

// 检查是否有效
if (Sparse.IsValidIndex(Index)) { ... }

// 迭代（自动跳过空洞）
for (auto It = Sparse.CreateIterator(); It; ++It)
{
    FMyStruct& Elem = *It;
    int32 Idx = It.GetIndex();
}
```

## 3.2.6 TBitArray：位数组

```cpp
TBitArray<> Flags;
Flags.Init(false, 1024);   // 1024 位，全部设为 false

Flags[42] = true;           // 设置第 42 位

// 位运算
TBitArray<> A, B;
TBitArray<> Result = TBitArray<>::BitwiseOR(A, B, EBitwiseOperatorFlags::MinSize);

// 用于 TSparseArray 的 AllocationFlags
// 每个元素仅占 1 bit，非常节省内存
```

## 3.2.7 容器迭代器

UE5 容器支持多种迭代方式：

```cpp
TArray<int32> Arr = {1, 2, 3, 4, 5};

// 1. 范围 for（推荐）
for (int32 Val : Arr) { ... }

// 2. 索引 for
for (int32 i = 0; i < Arr.Num(); ++i) { Arr[i]; }

// 3. 显式迭代器
for (auto It = Arr.CreateIterator(); It; ++It) { *It; }

// 4. 常量迭代器
for (auto It = Arr.CreateConstIterator(); It; ++It) { *It; }

// TMap 迭代
TMap<FName, int32> Map;
for (auto It = Map.CreateIterator(); It; ++It)
{
    It.Key();    // FName
    It.Value();  // int32
    It.RemoveCurrent();  // 安全删除
}
```

### 安全删除模式

```cpp
// TArray - 反向迭代删除
for (int32 i = Arr.Num() - 1; i >= 0; --i)
{
    if (ShouldRemove(Arr[i]))
    {
        Arr.RemoveAt(i);
    }
}

// TArray - RemoveAll (更高效)
Arr.RemoveAll([](const int32& Val) { return Val < 0; });

// TMap/TSet - 迭代器删除
for (auto It = Map.CreateIterator(); It; ++It)
{
    if (ShouldRemove(It.Value()))
    {
        It.RemoveCurrent();
    }
}
```

## 3.2.8 容器与序列化

所有核心容器都支持通过 `FArchive` 序列化：

```cpp
FArchive& operator<<(FArchive& Ar, TArray<T>& A);
FArchive& operator<<(FArchive& Ar, TMap<K,V>& M);
FArchive& operator<<(FArchive& Ar, TSet<T>& S);

// TArray 对 POD 类型使用 BulkSerialize 优化
template<typename T>
struct TCanBulkSerialize
{
    static constexpr bool Value = std::is_arithmetic_v<T>;
};
```

## 3.2.9 性能对比与选择指南

```
需要有序、连续内存、随机访问？ -------> TArray
需要 O(1) 查找/存在性检查？   -------> TSet
需要键值映射？               -------> TMap
需要稳定的元素地址 + 快速删除？------> TSparseArray
需要紧凑的布尔值集合？       -------> TBitArray
需要有序的键值映射？         -------> TSortedMap
```

| 容器 | 添加 | 删除 | 查找 | 内存连续 | 迭代顺序 |
|------|------|------|------|---------|---------|
| TArray | O(1)* | O(n) / O(1)Swap | O(n) | 是 | 插入顺序 |
| TSet | O(1)* | O(1)* | O(1)* | 否 | 不确定 |
| TMap | O(1)* | O(1)* | O(1)* | 否 | 不确定 |
| TSparseArray | O(1)* | O(1) | O(1)索引 | 是(含空洞) | 索引顺序 |

*均摊复杂度

## 3.2.10 小结

UE5 的容器库虽然不依赖 STL，但提供了同等甚至更强的功能。其独特之处在于：深度集成分配器策略（TInlineAllocator、TFixedAllocator）、支持 FArchive 序列化、以及 TSparseArray 这种为游戏场景优化的稀疏容器。理解这些容器的内部实现，对于编写高性能的引擎代码至关重要。
