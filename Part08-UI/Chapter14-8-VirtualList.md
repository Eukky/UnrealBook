# 第14.8节 虚拟化列表：SListView / STreeView

> **源码路径**：
> - `Engine/Source/Runtime/Slate/Public/Widgets/Views/SListView.h`
> - `Engine/Source/Runtime/Slate/Public/Widgets/Views/STreeView.h`
> - `Engine/Source/Runtime/Slate/Public/Widgets/Views/STableViewBase.h`
> - `Engine/Source/Runtime/Slate/Public/Widgets/Views/STableRow.h`
> - `Engine/Source/Runtime/Slate/Public/Widgets/Views/ITableRow.h`

## 14.8.1 虚拟化的必要性

当列表数据量大（成百上千项）时，为每项创建 SWidget 会导致严重的内存和性能问题。Slate 的 `SListView<T>` 采用**虚拟化**（Virtualization）策略：只为当前可见区域内的项创建 Widget，滚动时回收不可见的 Widget 并复用。

```
┌─────────────────────────────────────────┐
│  数据源 (1000 项)                        │
│  [Item 0] [Item 1] ... [Item 999]       │
│                                          │
│  实际 Widget 树 (只有约 20 个 Widget)     │
│  ┌── STableViewBase ────────────────┐   │
│  │  ┌── SScrollBar ──┐              │   │
│  │  │                 │  可见区域     │   │
│  │  │  ╔═══════════╗ │  ┌─────────┐ │   │
│  │  │  ║ Row 45    ║ │  │ Widget  │ │   │
│  │  │  ║ Row 46    ║ │  │ Widget  │ │   │
│  │  │  ║ Row 47    ║ │  │ Widget  │ │   │
│  │  │  ║ ...       ║ │  │ ...     │ │   │
│  │  │  ║ Row 63    ║ │  │ Widget  │ │   │
│  │  │  ╚═══════════╝ │  └─────────┘ │   │
│  │  └─────────────────┘              │   │
│  └───────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

## 14.8.2 SListView\<T\> 类模板

```cpp
// Engine/Source/Runtime/Slate/Public/Widgets/Views/SListView.h
template <typename ItemType>
class SListView : public STableViewBase
{
    SLATE_BEGIN_ARGS(SListView<ItemType>)
    {}
        // 数据源
        SLATE_ARGUMENT(const TArray<ItemType>*, ListItemsSource)

        // 行生成委托（核心回调）
        SLATE_EVENT(FOnGenerateRow, OnGenerateRow)

        // 选择变更
        SLATE_EVENT(FOnSelectionChanged, OnSelectionChanged)

        // 双击
        SLATE_EVENT(FOnMouseButtonDoubleClick, OnMouseButtonDoubleClick)

        // 选择模式
        SLATE_ATTRIBUTE(ESelectionMode::Type, SelectionMode)

        // 是否允许 OverScroll
        SLATE_ARGUMENT(EAllowOverscroll, AllowOverscroll)

        // 行高（固定行高可优化性能）
        SLATE_ATTRIBUTE(float, ItemHeight)
    SLATE_END_ARGS()
};
```

### OnGenerateRow 委托

这是 `SListView` 最核心的接口 —— 当需要显示一项时，调用此委托生成对应的行 Widget：

```cpp
// 委托签名
typedef TSharedRef<ITableRow> FOnGenerateRow::FDelegate(
    ItemType InItem,
    const TSharedRef<STableViewBase>& OwnerTable
);

// 使用示例
SNew(SListView<TSharedPtr<FMyData>>)
.ListItemsSource(&MyDataArray)
.OnGenerateRow_Lambda([](TSharedPtr<FMyData> Item,
                          const TSharedRef<STableViewBase>& Owner)
{
    return SNew(STableRow<TSharedPtr<FMyData>>, Owner)
    [
        SNew(STextBlock).Text(FText::FromString(Item->Name))
    ];
})
```

## 14.8.3 ITableRow 接口

所有行 Widget 必须实现 `ITableRow`：

```cpp
// Engine/Source/Runtime/Slate/Public/Widgets/Views/ITableRow.h
class ITableRow
{
public:
    // 行的状态管理
    virtual void InitializeRow() = 0;
    virtual void ResetRow() = 0;

    // 获取行的 SWidget
    virtual TSharedRef<SWidget> AsWidget() = 0;

    // 获取行的 Widget 路径
    virtual const FTableRowStyle* GetTableRowStyle() const = 0;

    // 内容区域
    virtual TSharedPtr<SWidget> GetContent() = 0;
    virtual void SetContent(TSharedRef<SWidget> InContent) = 0;

    // 展开箭头（树形视图用）
    virtual void SetExpanderArrowVisibility(EVisibility InVisibility) = 0;

    // 选中/高亮状态
    virtual void SetIndexInList(int32 InIndex) = 0;
    virtual bool IsItemSelected() const = 0;
};
```

## 14.8.4 STableRow\<T\>

`STableRow<T>` 是 `ITableRow` 的标准实现：

```cpp
template<typename ItemType>
class STableRow : public SCompoundWidget, public ITableRow
{
    SLATE_BEGIN_ARGS(STableRow<ItemType>) {}
        SLATE_DEFAULT_SLOT(FArguments, Content)
        SLATE_STYLE_ARGUMENT(FTableRowStyle, Style)
        SLATE_ARGUMENT(bool, ShowSelection)
    SLATE_END_ARGS()

    void Construct(const FArguments& InArgs,
                   const TSharedRef<STableViewBase>& InOwnerTableView)
    {
        OwnerTablePtr = InOwnerTableView;
        // 构建行内容：展开箭头 + 用户内容
        ChildSlot
        [
            SNew(SHorizontalBox)
            + SHorizontalBox::Slot().AutoWidth()
            [
                SNew(SExpanderArrow, SharedThis(this))
            ]
            + SHorizontalBox::Slot()
            [
                InArgs._Content.Widget
            ]
        ];
    }

    // ITableRow 实现
    virtual void InitializeRow() override;
    virtual void ResetRow() override;
    virtual TSharedRef<SWidget> AsWidget() override { return SharedThis(this); }
};
```

## 14.8.5 可见范围计算

`STableViewBase` 核心逻辑 —— 确定哪些项在可见区域内：

```
┌─────────────────────────────────────────┐
│  ScrollOffset = 2400.0                   │
│  ViewportHeight = 500.0                  │
│  ItemHeight = 24.0 (固定行高模式)         │
│                                          │
│  FirstVisibleIndex = floor(2400/24) = 100│
│  LastVisibleIndex = ceil((2400+500)/24)  │
│                    = 121                  │
│                                          │
│  → 需要为 Item[100] ~ Item[121] 生成行   │
│  → 总共约 22 个 Widget                    │
└─────────────────────────────────────────┘
```

关键方法（概念性）：

```cpp
void STableViewBase::ScrollTo(float InScrollOffset)
{
    ScrollOffset = InScrollOffset;

    // 计算可见范围
    int32 FirstVisible = GetFirstVisibleItemIndex();
    int32 LastVisible = GetLastVisibleItemIndex();

    // 回收不在可见范围内的行
    for (auto& Row : WidgetRows)
    {
        if (Row.Index < FirstVisible || Row.Index > LastVisible)
        {
            Row.Widget->ResetRow();
            RecycledRows.Add(Row.Widget); // 放入回收池
        }
    }

    // 为新进入可见范围的项生成行
    for (int32 i = FirstVisible; i <= LastVisible; ++i)
    {
        if (!HasWidgetForIndex(i))
        {
            // 调用 OnGenerateRow 委托
            TSharedRef<ITableRow> NewRow =
                OnGenerateRow.Execute(Items[i], SharedThis(this));
            AddWidgetForItem(i, NewRow);
        }
    }
}
```

## 14.8.6 STreeView\<T\>

`STreeView` 继承自 `SListView`，增加了层级结构支持：

```cpp
template <typename ItemType>
class STreeView : public SListView<ItemType>
{
    SLATE_BEGIN_ARGS(STreeView<ItemType>) {}
        SLATE_EVENT(FOnGetChildren, OnGetChildren)  // 获取子项
        SLATE_EVENT(FOnExpansionChanged, OnExpansionChanged)
        SLATE_EVENT(FOnGenerateRow, OnGenerateRow)
    SLATE_END_ARGS()

    // 展开/折叠
    void SetItemExpansion(ItemType InItem, bool bExpanded);
    bool IsItemExpanded(const ItemType& InItem) const;

    // 子项查询委托
    // void OnGetChildren(ItemType Parent, TArray<ItemType>& OutChildren)
};
```

### 树形数据扁平化

STreeView 将树形数据**扁平化**为线性列表供 SListView 处理：

```
原始树:
Root
├── A
│   ├── A1
│   └── A2
├── B (折叠)
│   └── B1
└── C

扁平化后的线性列表（只包含展开的项）:
[Root, A, A1, A2, B, C]
 ↑     ↑  ↑   ↑   ↑  ↑
 depth=0  1  2   2  1  1

B1 因为 B 折叠而不在列表中
```

## 14.8.7 数据源接口

### IItemsSource (UE5.4+)

```cpp
// Engine/Source/Runtime/Slate/Public/Widgets/Views/IItemsSource.h
template<typename ItemType>
class IItemsSource
{
public:
    virtual int32 Num() const = 0;
    virtual ItemType GetItem(int32 Index) const = 0;
    virtual int32 GetIndex(const ItemType& Item) const = 0;
};
```

### TObservableArray

`SListView` 也支持 `TObservableArray`，当数据变化时自动通知列表刷新：

```cpp
TObservableArray<TSharedPtr<FMyData>> MyObservableData;
MyObservableData.OnChanged().AddLambda([&ListView]() {
    ListView->RequestListRefresh();
});
```

## 14.8.8 Pinned Rows (固定行)

UE5 的 `SListView` 支持固定行（Pinned Rows），不随滚动移动：

```cpp
// UE::Slate::Private::SListViewPinnedRowWidget
// 固定行渲染在列表顶部，始终可见
// 用于表头、固定项等场景
```

## 14.8.9 性能优化建议

| 优化策略 | 说明 |
|---------|------|
| 固定行高 | 设置 `ItemHeight` 避免逐项测量 |
| 数据源引用 | `ListItemsSource` 传指针，避免拷贝 |
| 轻量行 Widget | OnGenerateRow 中创建简单 Widget |
| 批量更新 | 数据变化后调用 `RequestListRefresh()` 而非逐项更新 |
| 延迟生成 | `STreeView` 只在展开时生成子项 Widget |

## 14.8.10 使用示例

```cpp
// 完整的 SListView 使用示例
class SMyListWidget : public SCompoundWidget
{
    SLATE_BEGIN_ARGS(SMyListWidget) {}
    SLATE_END_ARGS()

    TArray<TSharedPtr<FString>> Items;
    TSharedPtr<SListView<TSharedPtr<FString>>> ListView;

    void Construct(const FArguments& InArgs)
    {
        // 填充数据
        for (int32 i = 0; i < 10000; ++i)
        {
            Items.Add(MakeShared<FString>(FString::Printf(TEXT("Item %d"), i)));
        }

        ChildSlot
        [
            SAssignNew(ListView, SListView<TSharedPtr<FString>>)
            .ListItemsSource(&Items)
            .ItemHeight(24.0f)
            .OnGenerateRow(this, &SMyListWidget::GenerateRow)
            .SelectionMode(ESelectionMode::Single)
        ];
    }

    TSharedRef<ITableRow> GenerateRow(
        TSharedPtr<FString> Item,
        const TSharedRef<STableViewBase>& OwnerTable)
    {
        return SNew(STableRow<TSharedPtr<FString>>, OwnerTable)
        [
            SNew(STextBlock).Text(FText::FromString(*Item))
        ];
    }
};
```

即使数据源有 10000 项，实际创建的 Widget 只有可见区域的约 20-30 个，内存和性能开销保持恒定。
