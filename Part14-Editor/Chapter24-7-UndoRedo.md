# 第24.7节 Undo/Redo：FScopedTransaction

## 源码位置

```
Engine/Source/Runtime/Engine/Public/ScopedTransaction.h
Engine/Source/Runtime/Engine/Private/ScopedTransaction.cpp
Engine/Source/Editor/UnrealEd/Public/Editor/TransBuffer.h
Engine/Source/Editor/UnrealEd/Private/Editor/TransBuffer.cpp
Engine/Source/Runtime/CoreUObject/Public/UObject/ObjectMacros.h (Modify)
```

## 概述

UE5 编辑器的 Undo/Redo（撤销/重做）系统基于事务（Transaction）模型。`FScopedTransaction` 是最常用的接口，它在构造时开启一个事务，在析构时结束事务。事务期间对 UObject 的所有修改（标记为 `Modify()`）都会被记录快照，供后续撤销和重做。

## 核心类关系

```
FScopedTransaction (RAII 事务作用域)
  └── 内部调用 GEditor->Trans (UTransBuffer)
        ├── FTransaction (单次事务)
        │     └── FObjectRecord[] (对象快照记录)
        │           ├── 修改前状态 (序列化快照)
        │           └── 修改后状态 (序列化快照)
        ├── UndoBuffer[] (撤销栈)
        └── RedoBuffer[] (重做栈)
```

## FScopedTransaction 使用

### 基本用法

```cpp
void MyEditorFunction()
{
    // 开启事务（构造函数开始事务）
    const FScopedTransaction Transaction(
        LOCTEXT("MoveActor", "Move Actor"));

    // 标记要修改的对象
    MyActor->Modify();

    // 执行修改
    MyActor->SetActorLocation(NewLocation);

    // 事务在 Transaction 析构时自动结束
    // 如果在作用域结束前发生异常，事务也会正确回滚
}
```

### 多对象事务

```cpp
void BatchModifyActors(TArray<AActor*>& Actors)
{
    const FScopedTransaction Transaction(
        LOCTEXT("BatchMove", "Batch Move Actors"));

    for (AActor* Actor : Actors)
    {
        // 每个要修改的对象都需要调用 Modify()
        Actor->Modify();
        Actor->SetActorLocation(Actor->GetActorLocation() + FVector(100, 0, 0));
    }
    // 所有修改作为一个原子事务，一次 Undo 全部回滚
}
```

### 条件事务（可取消）

```cpp
void ConditionalEdit()
{
    FScopedTransaction Transaction(
        LOCTEXT("ConditionalEdit", "Conditional Edit"));

    MyActor->Modify();
    MyActor->SetActorScale3D(FVector(2.0f));

    if (!ValidateChange())
    {
        // 取消事务，不记录到 Undo 栈
        Transaction.Cancel();
    }
}
```

## FScopedTransaction 实现

```cpp
class FScopedTransaction
{
public:
    FScopedTransaction(const FText& SessionName)
    {
        if (GEditor && GEditor->Trans)
        {
            Index = GEditor->BeginTransaction(SessionName);
        }
    }

    ~FScopedTransaction()
    {
        if (GEditor && GEditor->Trans && Index >= 0)
        {
            GEditor->EndTransaction();
        }
    }

    void Cancel()
    {
        if (GEditor && GEditor->Trans && Index >= 0)
        {
            GEditor->CancelTransaction(Index);
            Index = -1;
        }
    }

    bool IsOutstanding() const { return Index >= 0; }

private:
    int32 Index = -1;
};
```

## UTransBuffer：事务缓冲区

```cpp
UCLASS(transient)
class UTransBuffer : public UTransactor
{
    GENERATED_BODY()

public:
    // --- 事务管理 ---
    int32 Begin(const FText& SessionName);
    int32 End();
    void Cancel(int32 StartIndex);

    // --- Undo/Redo ---
    bool Undo(bool bCanRedo = true);
    bool Redo();

    // --- 栈管理 ---
    bool CanUndo(FText* Text = nullptr) const;
    bool CanRedo(FText* Text = nullptr) const;

    // --- 栈信息 ---
    int32 GetUndoCount() const;
    int32 GetRedoCount() const;
    FText GetUndoContext(bool bCheckWhetherUndoPossible = true) const;
    FText GetRedoContext() const;

    // --- 清理 ---
    void Reset(const FText& Reason);

private:
    // 撤销栈
    TArray<TSharedRef<FTransaction>> UndoBuffer;

    // 重做栈
    TArray<TSharedRef<FTransaction>> RedoBuffer;

    // 最大栈大小
    SIZE_T MaxMemory;

    // 活跃事务数（支持嵌套）
    int32 ActiveCount;
};
```

## FTransaction：单次事务

```cpp
class FTransaction
{
public:
    // 事务标题（显示在 Undo 菜单中）
    FText Title;

    // 事务中记录的对象修改
    TArray<TSharedPtr<FObjectRecord>> Records;

    // 应用事务（Undo 时反向应用，Redo 时正向应用）
    void Apply();

    // 保存/恢复
    void SaveObject(UObject* Object);
    void SaveArray(UObject* Object, FScriptArray* Array,
                    int32 Index, int32 Count,
                    int32 Oper, int32 ElementSize);
};
```

## FObjectRecord：对象快照

```cpp
struct FObjectRecord
{
    // 被记录的对象
    TWeakObjectPtr<UObject> Object;

    // 修改前的序列化数据
    TArray<uint8> SerializedObject;

    // 被修改的属性
    TArray<FPendingPropertyChange> PropertyChanges;

    // 保存对象状态
    void Save(UObject* Obj);

    // 恢复对象状态（撤销时调用）
    void Restore(UObject* Obj);
};
```

## UObject::Modify() 机制

```cpp
// UObject 中的 Modify 函数
bool UObject::Modify(bool bAlwaysMarkDirty)
{
    // 只有在事务中才有效
    if (!GUndo)
    {
        return false;
    }

    // 序列化当前状态作为快照
    // GUndo 是当前活跃的 FTransaction
    GUndo->SaveObject(this);

    // 标记 Package 为已修改
    if (bAlwaysMarkDirty)
    {
        MarkPackageDirty();
    }

    return true;
}
```

### Modify 调用时序

```
FScopedTransaction 构造
  └── GEditor->BeginTransaction()
        └── 设置 GUndo = 新的 FTransaction

Object->Modify()
  └── GUndo->SaveObject(Object)
        └── FObjectRecord::Save()
              └── 序列化对象当前状态到 TArray<uint8>

修改对象属性
  (修改后的状态在 EndTransaction 时自动记录)

FScopedTransaction 析构
  └── GEditor->EndTransaction()
        └── 将 FTransaction 压入 UndoBuffer
              └── 清空 RedoBuffer
```

## Undo/Redo 执行流程

```
Undo (Ctrl+Z):
  UTransBuffer::Undo()
    ├── 从 UndoBuffer 弹出最新的 FTransaction
    ├── 将其压入 RedoBuffer
    └── FTransaction::Apply() [反向]
          └── 对每个 FObjectRecord:
                Object->Modify()  // 记录当前状态用于 Redo
                FObjectRecord::Restore(Object)  // 恢复到修改前

Redo (Ctrl+Y):
  UTransBuffer::Redo()
    ├── 从 RedoBuffer 弹出最新的 FTransaction
    ├── 将其压入 UndoBuffer
    └── FTransaction::Apply() [正向]
          └── 恢复到修改后的状态

栈状态变化:
  初始: Undo[A, B, C]  Redo[]
  Undo: Undo[A, B]     Redo[C]
  Undo: Undo[A]        Redo[C, B]
  Redo: Undo[A, B]     Redo[C]
  新操作D: Undo[A, B, D]  Redo[]  (Redo 栈被清空)
```

## 嵌套事务

```cpp
{
    // 外层事务
    const FScopedTransaction OuterTransaction(LOCTEXT("Outer", "Outer Operation"));

    ActorA->Modify();
    ActorA->SetActorLocation(Location1);

    {
        // 内层事务（合并到外层）
        const FScopedTransaction InnerTransaction(LOCTEXT("Inner", "Inner Operation"));

        ActorB->Modify();
        ActorB->SetActorLocation(Location2);
    }
    // 内层事务结束，但因为外层仍然存在，不会立即提交
}
// 外层事务结束，ActorA 和 ActorB 的修改作为一个原子事务提交
```

## 特殊场景处理

### 对象创建/删除

```cpp
// 创建 Actor 的可撤销操作
{
    const FScopedTransaction Transaction(LOCTEXT("CreateActor", "Create Actor"));
    AActor* NewActor = GetWorld()->SpawnActor<AActor>(ActorClass, Transform);
    // SpawnActor 内部会自动调用相关的 Modify
}
// Undo 会删除这个 Actor

// 删除 Actor 的可撤销操作
{
    const FScopedTransaction Transaction(LOCTEXT("DeleteActor", "Delete Actor"));
    GEditor->GetEditorWorldContext().World()->DestroyActor(MyActor);
    // 内部记录足够的信息以便 Redo 时重建
}
```

### 属性编辑器中的自动事务

Details Panel 中的属性编辑自动包装在事务中：

```
用户修改 Details Panel 中的属性
  ├── PropertyEditor 自动创建 FScopedTransaction
  ├── 调用 Object->Modify()
  ├── 设置新属性值
  └── FScopedTransaction 析构，事务提交
```

## 小结

UE5 的 Undo/Redo 系统基于事务和对象快照提供了可靠的撤销/重做支持：

1. **FScopedTransaction**：RAII 风格的事务作用域，确保事务正确开始和结束
2. **FTransaction**：记录一次原子操作中所有受影响对象的快照
3. **FObjectRecord**：单个对象的序列化快照，存储修改前/后的完整状态
4. **UObject::Modify()**：标记对象即将被修改，触发状态快照
5. **UndoBuffer/RedoBuffer**：双栈结构支持多级撤销和重做
6. **嵌套事务**：内层事务合并到外层，保持原子性
