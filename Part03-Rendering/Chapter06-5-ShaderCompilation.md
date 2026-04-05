# 第6.5节 Shader 编译管线

> **源码路径**：
> - `Engine/Source/Runtime/RenderCore/Public/ShaderCompilerCore.h`
> - `Engine/Source/Runtime/RenderCore/Public/ShaderCompilerJobTypes.h`
> - `Engine/Source/Runtime/Engine/Public/ShaderCompiler.h`
> - `Engine/Source/Runtime/RenderCore/Internal/ShaderCompilerDefinitions.h`
> **核心类**：`FShaderCompileJob`、`FShaderCompilerInput`、`FShaderCompilerOutput`、`FShaderCompilingManager`

---

## 1. Shader 编译总览

UE5 将 HLSL 作为统一的 Shader 源语言，通过跨编译器（Cross Compiler）转换为各平台的本地 Shader 格式：

```
HLSL 源代码 (.usf / .ush)
    │
    ▼
[预处理 + 宏展开]
    │
    ▼
[FShaderCompilerInput 封装]
    │
    ▼
┌─────────────────────────────────────────┐
│            Shader Compiler Worker        │
│                                          │
│  ┌──────────┐  ┌───────────┐  ┌───────┐│
│  │ DXC/FXC  │  │ SPIRV-    │  │ Metal ││
│  │ (D3D)    │  │ Cross/    │  │ Shader││
│  │          │  │ glslang   │  │ Conv. ││
│  └──────────┘  └───────────┘  └───────┘│
│           ShaderConductor               │
└─────────────────────────────────────────┘
    │
    ▼
[FShaderCompilerOutput]
    │
    ▼
平台特定字节码:
  - DXBC / DXIL (D3D11 / D3D12)
  - SPIR-V (Vulkan)
  - Metal Shading Language (Metal)
```

---

## 2. FShaderCompilerInput — 编译输入

```cpp
struct FShaderCompilerInput
{
    // Shader 源码
    FString SourceFilePrefix;
    FString SourceFilename;
    FString EntryPointName;            // 入口函数名

    // 编译目标
    EShaderPlatform ShaderPlatform;    // SP_PCD3D_SM5, SP_VULKAN_SM5 等
    EShaderFrequency ShaderFrequency;  // Vertex/Pixel/Compute/Mesh 等

    // 编译环境
    FShaderCompilerEnvironment Environment;  // 宏定义集合
    TArray<FString> IncludePaths;

    // 特性标志
    bool bCompilingForShaderPipeline;
    bool bGenerateDirectCompileFile;

    // Debug 信息
    FString DumpDebugInfoPath;
};
```

---

## 3. FShaderCompilerOutput — 编译输出

```cpp
struct FShaderCompilerOutput
{
    // 编译后字节码
    FShaderCode ShaderCode;

    // 参数绑定映射
    FShaderParameterMap ParameterMap;

    // 错误和警告
    TArray<FShaderCompilerError> Errors;

    // 编译统计
    uint32 NumInstructions;
    double CompileTime;

    // 是否成功
    bool bSucceeded;

    // Hash
    FSHAHash OutputHash;
};
```

---

## 4. Shader Platform 枚举

```cpp
// 各平台 Shader 目标
enum EShaderPlatform
{
    SP_PCD3D_SM5,       // D3D11 Shader Model 5
    SP_PCD3D_SM6,       // D3D12 Shader Model 6
    SP_VULKAN_SM5,      // Vulkan (SM5 等效)
    SP_METAL,           // Metal (macOS)
    SP_METAL_MRT,       // Metal MRT (iOS with tile memory)
    SP_VULKAN_ES3_1_ANDROID, // Vulkan ES3.1 (移动端)
    // ...
};
```

---

## 5. 跨编译工具链

### 5.1 DXC (DirectX Shader Compiler)

UE5 主要使用 DXC 作为 HLSL 前端编译器：

```
HLSL → DXC → DXIL (D3D12)
                 ↓
             SPIR-V (通过 DXC 的 -spirv 选项)
```

- **DXIL 输出**：直接用于 D3D12
- **SPIR-V 输出**：用于 Vulkan 后端
- **SM6 支持**：Wave Intrinsics、Mesh Shader、Ray Tracing Shader

### 5.2 ShaderConductor

ShaderConductor 是 UE5 使用的中间层，封装了多个编译器后端：

```
ShaderConductor
    ├── DXC (HLSL → DXIL / SPIR-V)
    ├── SPIRV-Cross (SPIR-V → GLSL / MSL)
    └── SPIRV-Tools (SPIR-V 优化)
```

### 5.3 Metal Shader 转换

```
HLSL → DXC → SPIR-V → SPIRV-Cross → Metal Shading Language
                                         ↓
                                    MTLLibrary (编译为 .metallib)
```

---

## 6. FShaderCompilingManager — 编译管理器

```cpp
// Engine/Source/Runtime/Engine/Public/ShaderCompiler.h
class FShaderCompilingManager
{
public:
    // 提交编译任务
    void AddJobs(TArray<FShaderCommonCompileJobPtr>& NewJobs,
                 bool bOptimizeForLowLatency);

    // 完成等待
    void FinishAllCompilation();

    // 查询进度
    int32 GetNumRemainingJobs() const;
    bool IsCompiling() const;

    // 并行编译控制
    int32 NumShaderCompilingThreads;
    bool bAllowAsynchronousShaderCompiling;

private:
    // Worker 进程管理
    TArray<FShaderCompileWorkerInfo> WorkerInfos;

    // 任务队列
    TQueue<FShaderCommonCompileJobPtr> PendingJobs;
    TQueue<FShaderCommonCompileJobPtr> FinishedJobs;
};
```

### 编译并行化

```
FShaderCompilingManager
    │
    ├── ShaderCompileWorker 进程 1 (SCW.exe)
    │       └── 处理 Job 批次 A
    │
    ├── ShaderCompileWorker 进程 2
    │       └── 处理 Job 批次 B
    │
    ├── ShaderCompileWorker 进程 3
    │       └── 处理 Job 批次 C
    │
    └── ... (根据 CPU 核心数动态扩展)
```

- **进程隔离**：编译在独立的 ShaderCompileWorker (SCW) 进程中运行，崩溃不影响编辑器
- **多进程并行**：根据 CPU 核心数启动多个 SCW 进程
- **异步模式**：编辑器中默认异步编译，不阻塞主线程

---

## 7. Shader 缓存体系

### 7.1 Derived Data Cache (DDC)

```
Shader 源码 + 编译环境 → Hash → DDC Key
    │
    ├── DDC 命中 → 直接加载已编译字节码
    │
    └── DDC 未命中 → 触发编译 → 结果写入 DDC
```

### 7.2 Shader Library

```
ShaderLibrary:
    ├── Global Shader Library     ← 全局 Shader
    ├── Material Shader Library   ← 材质 Shader
    └── 按平台打包为 .ushaderbytecode 文件
```

Cook 阶段将所有 Shader 编译并打包到 Shader Library 中，运行时直接加载而无需编译。

### 7.3 Pipeline State Cache (PSO Cache)

编译好的 Shader 还需要与 Pipeline State Object 配合使用。PSO Cache 在首次创建后持久化到磁盘，加速后续启动（详见 6.6 节）。

---

## 8. 编译流程时序

```
编辑器/Cook 触发编译:
    │
    ├─ 材质保存 / Shader 修改
    │
    ▼
FMaterial::BeginCompileShaderMap()
    │
    ├── 遍历所有 Shader Type × Vertex Factory × Permutation
    │
    ├── 为每个排列组合创建 FShaderCompileJob
    │       ├── FShaderCompilerInput (源码 + 宏 + 平台)
    │       └── 加入 FShaderCompilingManager
    │
    ▼
FShaderCompilingManager::AddJobs()
    │
    ├── 分发到 SCW 进程
    │
    ├── SCW: 预处理 → DXC/ShaderConductor → 字节码
    │
    ├── FShaderCompilerOutput → 写入 DDC
    │
    ▼
FMaterial::FinishCompilation()
    │
    ├── 创建 FRHIShader 对象
    │
    └── 组装到 FMaterialShaderMap
```

---

## 9. Debug 与诊断

### Shader 编译错误

```
LogShaderCompilers: Error: /Engine/Private/BasePassPixelShader.usf(234):
    error X3004: undeclared identifier 'MyVariable'
    Shader: MaterialDomain=Surface, MaterialShadingModel=DefaultLit
    Platform: PCD3D_SM5, PermutationId: 42
```

### Shader 导出调试

```cpp
// 导出预处理后的 HLSL 源码
r.Shaders.DumpDebugInfo=1

// 导出路径
// Saved/ShaderDebugInfo/PCD3D_SM5/MaterialName/
//   ├── PreprocessedShader.usf   ← 预处理后的完整 HLSL
//   ├── CompilerInput.txt        ← 编译参数
//   └── CompilerOutput.txt       ← 编译结果
```

---

## 10. 小结

UE5 的 Shader 编译管线以 HLSL 为统一输入语言，通过 DXC、ShaderConductor、SPIRV-Cross 等工具链转换为各平台原生字节码。FShaderCompilingManager 实现了多进程并行编译和异步编译机制。DDC 和 Shader Library 的多级缓存策略确保了运行时的高效加载。整个管线从源码到 GPU 可执行字节码，形成了完整的自动化工作流。
