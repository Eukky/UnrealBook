# 第20.8节 Shader Compilation 与 PSO 缓存

## 源码路径
```
Engine/Source/Runtime/RenderCore/Public/ShaderCompiler.h
Engine/Source/Runtime/RenderCore/Public/PipelineFileCache.h
Engine/Source/Runtime/RHI/Public/PipelineStateCache.h
Engine/Source/Runtime/Engine/Classes/Engine/ShaderCompiler/
Engine/Source/Developer/DerivedDataCache/ (Shader DDC 集成)
```

## 概述

Shader 编译是 UE5 资产管线中最耗时的环节之一。从材质编辑器中的节点图到 GPU 可执行的着色器字节码，需要经过多个编译阶段。同时，为了避免运行时的 Shader 编译卡顿（hitching），UE5 提供了 PSO (Pipeline State Object) 预缓存机制，可以在启动时或后台预编译所有需要的图形管线状态。

## 1. Shader 编译管线架构

```
+================================================================+
|              Shader 编译管线                                     |
+================================================================+
|                                                                  |
|  材质编辑器:                                                     |
|  ┌──────────────────────────┐                                   |
|  │ Material Graph (节点图)   │                                   |
|  │ ├─ BaseColor 连接         │                                   |
|  │ ├─ Normal 连接            │                                   |
|  │ └─ Roughness 连接         │                                   |
|  └────────────┬─────────────┘                                   |
|               │ Material Compiler                                |
|               v                                                  |
|  ┌──────────────────────────┐                                   |
|  │ HLSL 代码生成             │                                   |
|  │ (UE 材质模板 + 用户节点)  │                                   |
|  └────────────┬─────────────┘                                   |
|               │                                                  |
|               v                                                  |
|  ┌──────────────────────────┐                                   |
|  │ Shader Compiler Worker    │                                   |
|  │ ├─ DXC (DirectX Compiler)│  → DXIL (D3D12)                  |
|  │ ├─ SPIRV-Cross           │  → SPIRV (Vulkan)                |
|  │ ├─ Metal Compiler        │  → Metal IR (Apple)               |
|  │ └─ GLSL Compiler         │  → GLSL (OpenGL)                  |
|  └────────────┬─────────────┘                                   |
|               │                                                  |
|               v                                                  |
|  ┌──────────────────────────┐                                   |
|  │ DDC 缓存                  │                                   |
|  │ Key = Hash(HLSL + 平台 + 设置)                               |
|  │ 缓存编译后的字节码         │                                   |
|  └──────────────────────────┘                                   |
+================================================================+
```

## 2. Shader 变体 (Permutation)

```
Shader 变体爆炸问题：

  一个材质可能产生数百个 Shader 变体

  变体来源:
  ┌──────────────────────────────────────────┐
  │ 维度 1: 着色模型 (Shading Model)         │
  │   DefaultLit / Subsurface / Unlit / ...  │
  │                                          │
  │ 维度 2: 顶点工厂 (Vertex Factory)        │
  │   LocalVF / ISMVF / LandscapeVF / ...   │
  │                                          │
  │ 维度 3: 功能开关 (Feature Switches)      │
  │   USE_NORMAL_MAP / USE_EMISSIVE / ...    │
  │                                          │
  │ 维度 4: 质量级别 (Quality Level)         │
  │   Low / Medium / High / Epic             │
  │                                          │
  │ 维度 5: 渲染通道 (Render Pass)           │
  │   BasePass / ShadowDepth / Velocity / ...│
  └──────────────────────────────────────────┘

  变体数量 = Π(每个维度的选项数)
  例如: 4 * 5 * 8 * 4 * 6 = 3840 个变体

  优化: 使用 Shared Permutation 减少组合
  静态分支 (BRANCH_IF) 替代完整变体
```

## 3. Shader Compiler Worker

```
Shader 编译的并行架构：

  编辑器进程:
  ┌──────────────────────────────────────┐
  │ FShaderCompilerManager                │
  │ ├─ 收集待编译 Shader 任务             │
  │ ├─ 分发到 Worker 进程                 │
  │ └─ 收集编译结果                       │
  └────────────┬─────────────────────────┘
               │
     ┌─────────┼─────────┬─────────┐
     v         v         v         v
  [Worker 0] [Worker 1] [Worker 2] [Worker N]
  ShaderCompileWorker.exe (独立进程)

  每个 Worker:
  ├─ 接收 HLSL 源码 + 编译选项
  ├─ 调用平台编译器 (DXC/SPIRV-Cross/...)
  ├─ 返回编译后的字节码
  └─ 可以在任意 CPU 核心上并行

  Worker 数量 = CPU 核心数 - 2 (留给编辑器和系统)
  编译速度与 CPU 核心数近线性增长
```

## 4. Shader DDC 集成

```
Shader 编译与 DDC 的集成：

  Shader DDC Key 计算:
  Key = Hash(
    HLSL 源码 Hash,
    目标平台 (D3D12/Vulkan/Metal),
    Shader 类型 (VS/PS/CS/...),
    编译器版本,
    编译选项 (优化级别等),
    引擎 Shader 版本
  )

  查找流程:
  编译请求 → DDC.Get(Key)
  ├─ 命中 → 直接使用缓存的字节码 (毫秒级)
  └─ 未命中 → 编译 → 存入 DDC (秒级)

  DDC 对 Shader 编译的影响:
  首次编译项目: 数千个 Shader，可能需要 30+ 分钟
  使用 DDC 缓存: 几乎所有 Shader 命中，1-2 分钟
  修改一个材质: 仅重编译该材质的变体
```

## 5. PSO (Pipeline State Object)

```
Pipeline State Object 概念：

  PSO = Shader + 渲染状态 的完整组合
  ┌──────────────────────────────────────┐
  │ PSO 包含:                            │
  │ ├─ Vertex Shader (字节码)             │
  │ ├─ Pixel Shader (字节码)              │
  │ ├─ 混合状态 (Blend State)             │
  │ ├─ 深度模板状态 (Depth Stencil State) │
  │ ├─ 光栅化状态 (Rasterizer State)      │
  │ ├─ 顶点输入布局 (Input Layout)        │
  │ ├─ 渲染目标格式 (RT Format)           │
  │ └─ 采样器状态 (Sample State)          │
  └──────────────────────────────────────┘

  PSO 编译的代价:
  ├─ D3D12: CreateGraphicsPipelineState() ~1-50ms
  ├─ Vulkan: vkCreateGraphicsPipelines() ~1-100ms
  └─ Metal: 通常较快

  运行时首次遇到新 PSO → 编译 → 帧率卡顿 (Hitching)
  这就是为什么需要 PSO 预缓存
```

## 6. PSO 缓存机制

```
PSO 预缓存流水线：

  1. 收集阶段 (Cook 时或运行时):
     ┌──────────────────────────────┐
     │ 记录所有使用过的 PSO 组合     │
     │ 存储到 PipelineFileCache     │
     │ 文件: {Game}/PipelineCache.upipelinecache │
     └──────────────────────────────┘

  2. 启动阶段:
     ┌──────────────────────────────┐
     │ 加载 PSO 缓存文件             │
     │ 在启动/加载画面时预编译       │
     │ 创建所有缓存中的 PSO          │
     └──────────────────────────────┘

  3. 运行时:
     ┌──────────────────────────────┐
     │ 遇到已缓存的 PSO → 直接使用  │
     │ 遇到未缓存的 PSO → 编译      │
     │   (希望这种情况很少发生)      │
     │ 新遇到的 PSO 存入缓存         │
     └──────────────────────────────┘
```

## 7. FPipelineFileCache

```cpp
// Pipeline State Cache 文件管理
class FPipelineFileCache
{
public:
    // 加载缓存文件
    static bool OpenPipelineFileCache(
        const FString& CacheFilename);

    // 保存缓存文件
    static bool SavePipelineFileCache(
        const FString& CacheFilename);

    // 记录新的 PSO
    static void RegisterPSO(
        const FGraphicsPipelineStateInitializer& Initializer);

    // 预编译所有缓存的 PSO
    static void PreCompilePSOs();
};
```

### PSO 缓存文件格式

```
.upipelinecache 文件内容：

  ┌──────────────────────────────────────┐
  │ Header                                │
  │ ├─ Magic Number                      │
  │ ├─ Version                           │
  │ └─ Platform                          │
  ├──────────────────────────────────────┤
  │ PSO Entry [0]                        │
  │ ├─ Shader Hash (VS)                  │
  │ ├─ Shader Hash (PS)                  │
  │ ├─ Blend State Hash                  │
  │ ├─ Depth Stencil State Hash          │
  │ ├─ Rasterizer State Hash             │
  │ └─ RT Format Hash                    │
  ├──────────────────────────────────────┤
  │ PSO Entry [1]                        │
  │ ...                                  │
  ├──────────────────────────────────────┤
  │ PSO Entry [N]                        │
  └──────────────────────────────────────┘
```

## 8. PSO 预热策略

```
PSO 预热 (Warmup) 策略：

  策略 1: 启动时预编译
  ┌──────────────────────────────────┐
  │ 游戏启动 → Loading Screen       │
  │ 同时在后台预编译所有缓存 PSO    │
  │ 完成后进入主菜单                │
  │                                  │
  │ 优势: 进入游戏后无卡顿          │
  │ 劣势: 增加启动时间              │
  └──────────────────────────────────┘

  策略 2: 场景加载时预编译
  ┌──────────────────────────────────┐
  │ 加载新场景 → Loading Screen     │
  │ 预编译该场景需要的 PSO          │
  │                                  │
  │ 优势: 更细粒度的预热            │
  │ 劣势: 每次加载都要预热          │
  └──────────────────────────────────┘

  策略 3: 后台异步编译
  ┌──────────────────────────────────┐
  │ 遇到新 PSO 时不阻塞             │
  │ 使用 Fallback Shader 显示        │
  │ 后台编译完成后切换到正确 Shader  │
  │                                  │
  │ 优势: 无卡顿                    │
  │ 劣势: 可能出现闪烁/材质切换     │
  └──────────────────────────────────┘

  配置:
  r.ShaderPipelineCache.Enabled=1
  r.ShaderPipelineCache.StartupMode=0  (0=启动时, 1=首帧后)
  r.ShaderPipelineCache.BatchSize=50   (每帧预编译数量)
```

## 9. Shader 编译优化

```
Shader 编译性能优化：

  1. 减少变体数量
     ├─ 使用静态分支替代完整变体
     ├─ 合理使用 Feature Level 开关
     ├─ 禁用不需要的功能
     └─ 使用 Shader Permutation 域

  2. DDC 利用
     ├─ 部署 Shared DDC
     ├─ CI/CD 预热 DDC
     └─ 避免不必要的 Shader 版本变更

  3. 分布式编译
     ├─ Unreal Build Accelerator (UBA)
     ├─ XGE / IncrediBuild
     └─ 将编译任务分发到多台机器

  4. PSO 缓存管理
     ├─ 收集完整的 PSO 集
     │   运行所有场景/功能路径
     ├─ 版本控制 PSO 缓存文件
     │   CI 自动更新
     └─ 分平台/分场景管理

  5. Shader 开发提效
     ├─ Hot Reload: Ctrl+Shift+. 重编译
     ├─ 仅重编译修改的 Shader
     └─ 材质预览使用低变体模式
```

## 10. 调试工具

```
Shader 编译调试：

  控制台命令:
    r.ShaderCompiler.DumpStats    输出编译统计
    r.ShaderCompiler.MaxWorkers   设置最大 Worker 数
    r.ShaderCompiler.FlushOldJobs 清除旧任务

  日志类别:
    LogShaderCompilers    编译器日志
    LogMaterial           材质编译日志
    LogShaders            Shader 系统日志

  常见问题排查:
  ├─ 编译时间过长
  │   → 检查变体数量 (DumpShaderStats)
  │   → 增加 Worker 数
  │   → 使用 DDC
  │
  ├─ 运行时 PSO 卡顿
  │   → 收集更完整的 PSO 缓存
  │   → 启用异步 PSO 编译
  │   → 增加预热阶段
  │
  └─ Shader 编译错误
      → 检查 Saved/ShaderDebugInfo/
      → 查看 HLSL 中间代码
      → 平台特定编译器版本检查
```

## 关键类总结

| 类 | 职责 |
|---|------|
| `FShaderCompilerManager` | Shader 编译管理器（任务分发） |
| `FShaderCompileWorker` | Shader 编译工作进程 |
| `FPipelineFileCache` | PSO 缓存文件管理 |
| `FGraphicsPipelineStateInitializer` | 图形管线状态初始化数据 |
| `FPipelineStateCache` | 运行时 PSO 缓存（内存中） |
| `FMaterialShaderMap` | 材质 Shader 映射（变体集合） |
| `FGlobalShaderMap` | 全局 Shader 映射 |
| `FDerivedDataCacheInterface` | DDC 接口（Shader 缓存后端） |
