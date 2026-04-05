# 第12.5节 导航系统

> **源码路径**：
> - `Engine/Source/Runtime/NavigationSystem/Public/NavigationSystem.h`
> - `Engine/Source/Runtime/NavigationSystem/Public/NavMesh/RecastNavMesh.h`
> **核心类**：`UNavigationSystemV1`、`ARecastNavMesh`、`UPathFollowingComponent`

---

## 1. 导航系统架构

```
UNavigationSystemV1 (导航系统单例)
    │
    ├── ARecastNavMesh (NavMesh 数据)
    │       └── Recast/Detour 库
    │           ├── 体素化 → Compact Heightfield
    │           ├── 区域分割 → Contour
    │           └── 三角化 → DetailMesh → NavMesh Tile
    │
    ├── FNavigationPath (路径数据)
    │
    └── UPathFollowingComponent (路径跟随)
            └── AI 移动执行
```

---

## 2. UNavigationSystemV1

```cpp
UCLASS(config=Engine, defaultconfig)
class UNavigationSystemV1 : public UNavigationSystemBase
{
public:
    // 同步路径查找
    FPathFindingResult FindPathSync(
        const FPathFindingQuery& Query);

    // 异步路径查找
    uint32 FindPathAsync(
        const FNavAgentProperties& AgentProperties,
        const FPathFindingQuery& Query,
        const FNavPathQueryDelegate& Delegate);

    // 获取 NavMesh 数据
    ANavigationData* GetNavDataForAgentName(FName AgentName) const;

    // 测试点是否可导航
    bool ProjectPointToNavigation(
        FVector Point,
        FNavLocation& OutLocation,
        const FVector QueryExtent = FVector::ZeroVector) const;

    // 射线测试
    bool NavigationRaycast(
        FVector Origin, FVector End,
        FVector& HitLocation,
        TSubclassOf<UNavigationQueryFilter> FilterClass = nullptr) const;
};
```

---

## 3. ARecastNavMesh — NavMesh 实现

基于 Recast/Detour 开源库的 NavMesh 实现：

```cpp
UCLASS(config=Engine)
class ARecastNavMesh : public ANavigationData
{
public:
    // NavMesh 参数
    UPROPERTY(EditAnywhere)
    float CellSize;            // 体素格子大小 (XY)

    UPROPERTY(EditAnywhere)
    float CellHeight;          // 体素高度 (Z)

    UPROPERTY(EditAnywhere)
    float AgentRadius;         // AI Agent 半径

    UPROPERTY(EditAnywhere)
    float AgentHeight;         // AI Agent 高度

    UPROPERTY(EditAnywhere)
    float AgentMaxSlope;       // 最大可行走坡度

    UPROPERTY(EditAnywhere)
    float AgentMaxStepHeight;  // 最大可攀爬台阶高度

    UPROPERTY(EditAnywhere)
    int32 TilePoolSize;        // Tile 池大小

    UPROPERTY(EditAnywhere)
    float TileSizeUU;          // Tile 尺寸 (Unreal Units)
};
```

---

## 4. NavMesh 生成流程

```
场景几何体
    │
    ▼
1. 体素化 (Voxelization)
    │  将三角面转换为体素场 (Heightfield)
    │  考虑 CellSize 和 CellHeight
    │
    ▼
2. 区域标记 (Region Building)
    │  标记可行走区域
    │  处理坡度、台阶、障碍物
    │
    ▼
3. 轮廓提取 (Contour Building)
    │  从区域边界提取简化轮廓
    │
    ▼
4. 多边形网格 (Poly Mesh)
    │  将轮廓三角化为凸多边形
    │
    ▼
5. Detail Mesh
    │  添加高度细节
    │
    ▼
6. NavMesh Tile
    存储到 dtNavMesh 数据结构

    整个过程按 Tile 并行执行
```

---

## 5. 路径查找

### 5.1 同步查找

```cpp
FPathFindingQuery Query;
Query.StartLocation = AILocation;
Query.EndLocation = TargetLocation;
Query.NavData = NavMesh;
Query.QueryFilter = DefaultFilter;

FPathFindingResult Result = NavSys->FindPathSync(Query);

if (Result.IsSuccessful())
{
    // Result.Path 包含路径点
    TArray<FNavPathPoint>& PathPoints = Result.Path->GetPathPoints();
}
```

### 5.2 异步查找

```cpp
NavSys->FindPathAsync(
    AgentProperties,
    Query,
    FNavPathQueryDelegate::CreateUObject(this, &AMyAI::OnPathFound)
);

void AMyAI::OnPathFound(uint32 QueryID,
                          ENavigationQueryResult::Type ResultType,
                          FNavPathSharedPtr Path)
{
    if (ResultType == ENavigationQueryResult::Success)
    {
        // 使用路径
    }
}
```

### 5.3 Detour 寻路算法

```
Detour A* 寻路:
    1. 起点所在 Poly → 开始搜索
    2. 扩展相邻 Poly，计算 G + H 开销
    3. 到达终点 Poly
    4. 回溯 Poly 路径
    5. String Pulling (Funnel 算法) → 简化路径

    ┌─────────────────────────────┐
    │  Start                      │
    │   ●─ ─ ─ ─ ─ ─ ─ ─ ●      │
    │   │ Funnel 简化       │     │
    │   ●─────────────────── ●End │
    │                             │
    └─────────────────────────────┘
```

---

## 6. UPathFollowingComponent — 路径跟随

```cpp
UCLASS(ClassGroup = AI, meta = (BlueprintSpawnableComponent))
class UPathFollowingComponent : public UActorComponent
{
public:
    // 请求沿路径移动
    FAIRequestID RequestMove(
        const FAIMoveRequest& RequestData,
        const FNavPathSharedPtr& InPath);

    // 暂停/恢复
    void PauseMove(FAIRequestID RequestID);
    void ResumeMove(FAIRequestID RequestID);

    // 中止移动
    void AbortMove(const UObject& Instigator,
                   FPathFollowingResultFlags::Type AbortFlags);

    // 完成回调
    UPROPERTY(BlueprintAssignable)
    FMoveCompletedSignature OnRequestFinished;

    // 移动状态
    EPathFollowingStatus::Type GetStatus() const;

protected:
    // 每帧更新路径跟随
    virtual void FollowPathSegment(float DeltaTime);

    // 到达路径点检测
    virtual bool HasReachedCurrentTarget(const FVector& CurrentLocation) const;
};
```

---

## 7. 动态 NavMesh 更新

```
动态障碍物变化
    │
    ├── NavMesh Modifier Volume 标记 Dirty Tiles
    │
    ├── UNavigationSystemV1::AddDirtyArea(Bounds)
    │
    └── 后台线程重新生成受影响的 Tile
            │
            ├── 增量更新（只重建 Dirty Tiles）
            │
            └── 异步完成后替换旧 Tile 数据

Nav Mesh Bounds Volume:
    定义 NavMesh 生成范围

Nav Modifier Volume:
    标记区域属性（不可行走、高开销等）

Nav Link Proxy:
    定义跳跃/特殊移动连接
```

---

## 8. 导航过滤器

```cpp
UCLASS()
class UNavigationQueryFilter : public UObject
{
public:
    // 区域开销
    TArray<FNavigationFilterArea> Areas;
    // 例: Water 区域开销 = 5.0 (高开销，AI 尽量避免)
    // 例: Road 区域开销 = 0.5 (低开销，AI 偏好)
};
```

---

## 9. 小结

UE5 导航系统以 Recast/Detour 为核心，提供了完整的 NavMesh 生成、路径查找和路径跟随能力。`UNavigationSystemV1` 作为系统入口提供同步/异步路径查找接口，`ARecastNavMesh` 管理 NavMesh 数据和参数，`UPathFollowingComponent` 执行 AI 的实际移动。动态 NavMesh 更新和导航过滤器进一步增强了系统的灵活性。
