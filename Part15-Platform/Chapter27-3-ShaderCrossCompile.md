# 第27.3节 Shader 编译与交叉编译

> **源码路径**：
> - `Engine/Source/Runtime/RenderCore/Public/ShaderCompiler.h`
> - `Engine/Source/Runtime/RenderCore/Private/ShaderCompiler.cpp`
> - `Engine/Source/Runtime/RHI/Public/RHIShaderFormatDefinitions.h`
> - `Engine/Source/Developer/ShaderCompilerCommon/`

## 1. 概述

UE5 的 Shader 编译系统负责将引擎的材质图（Material Graph）和手写 Shader 代码编译为目标平台的 GPU 可执行二进制。由于 UE5 支持多个图形 API（DX11/DX12/Vulkan/Metal/OpenGL），需要将统一的 HLSL 源码交叉编译（Cross-Compile）为各平台原生的 Shader 语言。这是 Cook 流程中耗时最长的环节之一。

## 2. Shader 编译全景

```
材质编辑器 / USF 文件
│
├─ [1] Material Graph → HLSL 代码生成
│   ├─ UMaterialExpression 节点遍历
│   ├─ 生成 MaterialTemplate.ush 填充代码
│   └─ 输出: 平台无关的 HLSL 源码
│
├─ [2] Shader Permutation 排列组合
│   ├─ 每个材质可产生数十到数百个 Permutation
│   ├─ 基于: 光照模型、阴影类型、LOD、功能开关
│   └─ 输出: FShaderCompileJob 列表
│
├─ [3] 交叉编译
│   ├─ DX11/DX12 → DXBC/DXIL (DirectXShaderCompiler)
│   ├─ Vulkan   → SPIR-V (DXC → SPIRV-Cross)
│   ├─ Metal    → MSL (DXC → SPIRV-Cross → Metal)
│   ├─ OpenGL   → GLSL (hlslcc)
│   └─ 输出: 平台特定的 Shader 二进制
│
├─ [4] 优化与压缩
│   ├─ 死代码消除
│   ├─ 常量折叠
│   └─ Shader 二进制压缩
│
└─ [5] DDC 缓存
    └─ Key = Hash(HLSL + Platform + Defines + CompilerVersion)
```

## 3. FShaderCompileJob

```cpp
class FShaderCompileJob
{
    // Shader 类型
    FShaderType* ShaderType;

    // 顶点工厂类型
    FVertexFactoryType* VFType;

    // 输入
    FShaderCompilerInput Input;
    // ├─ SourceFilename (USH/USF 文件路径)
    // ├─ EntryPointName ("MainVS", "MainPS" 等)
    // ├─ Target (SF_PS5, SF_VULKAN_SM5, SF_METAL_SM5, ...)
    // ├─ Environment (预处理宏定义)
    // └─ SharedEnvironment (共享宏)

    // 输出
    FShaderCompilerOutput Output;
    // ├─ OutputHash
    // ├─ ShaderCode (编译后的二进制)
    // ├─ ParameterMap (参数绑定信息)
    // ├─ Errors[] (编译错误)
    // └─ NumInstructions (指令数统计)
};
```

## 4. 交叉编译流程

### 4.1 HLSL → DXBC/DXIL (DirectX)

```
HLSL 源码
    │
    ├─ DX11: fxc.exe → DXBC (Shader Model 5.0)
    │
    └─ DX12: dxc.exe → DXIL (Shader Model 6.x)
              DirectXShaderCompiler (开源)
```

### 4.2 HLSL → SPIR-V (Vulkan)

```
HLSL 源码
    │
    ├─ dxc.exe -spirv → SPIR-V
    │   (DirectXShaderCompiler with SPIR-V backend)
    │
    ├─ spirv-opt → SPIR-V 优化
    │
    └─ 输出: SPIR-V 二进制模块
```

### 4.3 HLSL → Metal Shading Language

```
HLSL 源码
    │
    ├─ dxc.exe -spirv → SPIR-V
    │
    ├─ SPIRV-Cross → Metal Shading Language (MSL)
    │   ├─ 类型映射 (float4 → float4)
    │   ├─ 资源绑定转换 (register → [[buffer(N)]])
    │   └─ 语义差异处理
    │
    └─ metallib → Metal 库 (最终二进制)
```

### 4.4 HLSL → GLSL (OpenGL ES)

```
HLSL 源码
    │
    ├─ hlslcc (UE 内部编译器)
    │   ├─ HLSL → 内部 IR
    │   ├─ 优化 Pass
    │   └─ IR → GLSL ES 输出
    │
    └─ 输出: GLSL ES 文本
```

## 5. Shader Format 定义

```cpp
// Shader Platform 枚举 (部分)
enum EShaderPlatform : uint16
{
    SP_PCD3D_SM5,           // PC DirectX 11 SM5
    SP_PCD3D_SM6,           // PC DirectX 12 SM6
    SP_VULKAN_SM5,          // Vulkan SM5
    SP_VULKAN_SM6,          // Vulkan SM6
    SP_METAL_SM5,           // Metal (macOS/iOS)
    SP_OPENGL_ES3_1_ANDROID,// OpenGL ES 3.1
    SP_D3D_ES3_1,           // D3D ES3.1 模拟
    // ...
};

// Shader Frequency
enum EShaderFrequency
{
    SF_Vertex,              // 顶点着色器
    SF_Hull,                // 外壳着色器
    SF_Domain,              // 域着色器
    SF_Geometry,            // 几何着色器
    SF_Pixel,               // 像素着色器
    SF_Compute,             // 计算着色器
    SF_Mesh,                // Mesh Shader (UE5)
    SF_Amplification,       // Amplification Shader
    SF_RayGen,              // 光线追踪: 光线生成
    SF_RayMiss,             // 光线追踪: 未命中
    SF_RayHitGroup,         // 光线追踪: 命中组
    SF_RayCallable          // 光线追踪: 可调用
};
```

## 6. 分布式 Shader 编译

由于单个项目可能有数万到数十万个 Shader Permutation，UE5 支持分布式编译加速：

```
分布式编译架构:
┌─────────────────────────────────────────────┐
│  Cook 主机 (调度器)                          │
│  ├─ 生成所有 FShaderCompileJob              │
│  ├─ 将 Job 分发到编译 Worker                │
│  └─ 收集编译结果                            │
└──────────┬──────────────────────────────────┘
           │
     ┌─────┼─────┬─────┐
     │     │     │     │
     ▼     ▼     ▼     ▼
   Worker Worker Worker Worker
     1     2     3     4
   (本地   (本地  (远程  (远程
   线程)   线程)  XGE)  FASTBuild)

支持的分布式系统:
├─ XGE (Incredibuild)   - 商业分布式编译
├─ FASTBuild             - 开源分布式编译
├─ SN-DBS                - PlayStation 编译系统
└─ UE Shader Compiler Worker (本地多进程)
```

### 本地并行编译

```cpp
class FShaderCompileThreadRunnable : public FRunnable
{
    // 每个 Worker 线程独立的编译器进程
    FProcHandle WorkerProcess;

    // 工作队列
    TArray<FShaderCompileJob*> PendingJobs;

    // 编译循环
    virtual uint32 Run() override
    {
        while (!bTerminated)
        {
            // 从队列取出 Job
            // 启动外部编译器进程
            // 收集结果
        }
    }
};
```

## 7. Shader 缓存策略

```
Pipeline State Object (PSO) 缓存:
├─ 运行时收集使用过的 PSO 组合
├─ 保存为 .upipelinecache 文件
└─ 下次启动时预编译（避免运行时卡顿）

Shader DDC 缓存:
├─ Key = Hash(HLSL + Defines + Platform + CompilerVersion)
├─ 命中率直接影响 Cook 时间
└─ 团队共享缓存可减少 80%+ 的编译工作

Shader Library:
├─ 将同一平台的所有 Shader 打包为单个库
├─ .ushaderbytecode 文件
└─ 运行时按需加载
```

## 8. 编译优化策略

| 策略 | 说明 | 效果 |
|------|------|------|
| **DDC 共享** | 团队共享 DDC 缓存 | 减少 70-90% 编译 |
| **分布式编译** | XGE/FASTBuild | 加速 5-20x |
| **Permutation 裁剪** | 禁用不需要的功能排列 | 减少 30-60% Job |
| **PSO 预缓存** | 运行时收集 + 预编译 | 消除运行时卡顿 |
| **增量编译** | 仅重编译修改的材质 | Cook 迭代加速 |

## 9. 小结

UE5 的 Shader 编译系统是一个复杂而高效的交叉编译管线：

1. **统一 HLSL 源码** —— 材质系统生成平台无关的 HLSL
2. **多后端编译** —— DXC/hlslcc/SPIRV-Cross 支持所有主流图形 API
3. **海量 Permutation** —— Permutation 系统确保功能组合的完备性
4. **分布式加速** —— XGE/FASTBuild 将编译扩展到集群
5. **多级缓存** —— DDC + PSO Cache + Shader Library 最小化重复工作
