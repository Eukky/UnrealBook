# 第9.3节 FMaterialShaderMap 与 Shader 排列组合

> **源码路径**：
> - `Engine/Source/Runtime/Engine/Public/MaterialShared.h`
> - `Engine/Source/Runtime/Engine/Private/Materials/MaterialShaderMapLayout.h`
> **核心类**：`FMaterialShaderMap`、`FMeshMaterialShaderMap`、`FMaterialShaderType`

---

## 1. FMaterialShaderMap 概述

`FMaterialShaderMap` 是一个材质编译后所有 Shader 变体（Permutation）的集合。每个材质对于每个 Feature Level 都有一个 ShaderMap：

```
UMaterial / UMaterialInstance
    │
    └── FMaterialResource (per Feature Level)
            │
            └── FMaterialShaderMap
                    │
                    ├── 材质 Shader (FMaterialShader)
                    │   ├── BasePassPS (Permutation 0)
                    │   ├── BasePassPS (Permutation 1)
                    │   ├── DepthOnlyPS
                    │   ├── VelocityPS
                    │   └── ...
                    │
                    └── 网格材质 Shader (FMeshMaterialShaderMap)
                        ├── [LocalVertexFactory]
                        │   ├── BasePassVS (Perm 0)
                        │   ├── BasePassVS (Perm 1)
                        │   └── ...
                        ├── [GpuSkinVertexFactory]
                        │   └── ...
                        └── [NaniteVertexFactory]
                            └── ...
```

---

## 2. Shader 类型矩阵

材质 Shader 的排列组合由三个维度决定：

```
Shader 变体 = Shader Type × Vertex Factory Type × Permutation

维度 1: Shader Type (渲染 Pass)
    ├── TBasePassPS          ← Base Pass Pixel Shader
    ├── TBasePassVS          ← Base Pass Vertex Shader
    ├── FDepthOnlyPS         ← 深度预 Pass
    ├── FVelocityPS          ← 速度缓冲
    ├── FShadowDepthPS       ← 阴影深度
    ├── FLightMapPS          ← 光照贴图
    └── ...

维度 2: Vertex Factory Type (顶点数据格式)
    ├── FLocalVertexFactory          ← 静态网格
    ├── FGPUSkinVertexFactory        ← 骨骼网格
    ├── FNaniteVertexFactory         ← Nanite
    ├── FLandscapeVertexFactory      ← 地形
    ├── FParticleSpriteVertexFactory ← 粒子
    └── ...

维度 3: Permutation (宏定义组合)
    ├── USE_LIGHTMAP (0/1)
    ├── NUM_DYNAMIC_LIGHTS (0-4)
    ├── MATERIAL_SHADINGMODEL_DEFAULT_LIT
    └── ...
```

---

## 3. FMeshMaterialShaderMap

按 Vertex Factory 类型组织的 Shader 子集：

```cpp
class FMeshMaterialShaderMap
{
    // Vertex Factory 类型标识
    FVertexFactoryType* VertexFactoryType;

    // 此 VF 类型下的所有 Shader
    TMap<FShaderType*, TRefCountPtr<FShader>> Shaders;

    // Shader Pipeline (VS+PS 组合)
    TMap<FShaderPipelineType*, TShaderPipeline*> ShaderPipelines;
};
```

---

## 4. 编译触发与缓存

### 4.1 编译触发条件

```
触发条件:
    ├── 材质保存时（编辑器中）
    ├── Static Parameter 修改时
    ├── Cook 资产时
    └── 目标平台变更时
```

### 4.2 缓存键生成

```
ShaderMap Cache Key = Hash(
    Material Properties,      // Blend Mode, Shading Model, Domain
    Material Source Code,      // 节点图编译后的 HLSL
    Static Parameters,         // 静态开关值
    Shader Type,               // BasePass, Shadow, ...
    Vertex Factory Type,       // Local, GPUSkin, ...
    Permutation ID,            // 排列索引
    Platform,                  // D3D12, Vulkan, ...
    Compiler Version           // Shader 编译器版本
)
```

### 4.3 DDC 缓存流程

```
请求编译 ShaderMap
    │
    ├── 计算 Cache Key
    │
    ├── 查询 DDC (Derived Data Cache)
    │   ├── 命中 → 反序列化 ShaderMap
    │   │          跳过编译
    │   │
    │   └── 未命中 → 提交编译任务
    │                  │
    │                  ├── 编译所有需要的 Shader 变体
    │                  │
    │                  ├── 组装 FMaterialShaderMap
    │                  │
    │                  └── 写入 DDC 供后续使用
    │
    └── 返回 FMaterialShaderMap
```

---

## 5. Shader 排列过滤

并非所有排列组合都需要编译。UE5 通过多级过滤减少不必要的编译：

### 5.1 ShouldCompilePermutation

```cpp
// Shader Type 级别过滤
static bool ShouldCompilePermutation(
    const FMaterialShaderPermutationParameters& Parameters)
{
    // 例：透明材质不需要深度预 Pass
    if (Parameters.MaterialParameters.bIsTranslucent)
        return false;

    // 例：只有 SM5+ 才支持此功能
    if (!IsFeatureLevelSupported(Parameters.Platform, ERHIFeatureLevel::SM5))
        return false;

    return true;
}
```

### 5.2 Vertex Factory 级别过滤

```cpp
// Vertex Factory 可以声明不支持某些材质特性
bool FMyVertexFactory::ShouldCompilePermutation(
    const FVertexFactoryShaderPermutationParameters& Parameters)
{
    // 此 VF 不支持 Tessellation
    if (Parameters.MaterialParameters.TessellationMode != MTM_NoTessellation)
        return false;

    return true;
}
```

### 5.3 过滤效果示例

```
理论排列数:
    20 Shader Types × 8 VF Types × 16 Permutations = 2560

过滤后实际编译:
    材质属性过滤: -60%  → 1024
    平台不支持:   -30%  → 717
    VF 兼容性:    -40%  → 430

实际编译约 430 个 Shader 变体
```

---

## 6. Shader Pipeline（Shader 管线组合）

某些 VS+PS 组合可以预先配对，以优化编译和运行时绑定：

```cpp
struct FShaderPipelineType
{
    FShaderType* Stages[SF_NumFrequencies];
    // 例：BasePassVS + BasePassPS 作为一个 Pipeline
};
```

---

## 7. ShaderMap 序列化与加载

### Cook 阶段

```
材质 Cook 流程:
    UMaterial → FMaterialShaderMap → 序列化到 .uasset
    │
    ├── 所有编译后的 Shader 字节码
    ├── 参数绑定映射
    └── ShaderMap 元数据
```

### 运行时加载

```
加载 .uasset
    │
    ├── 反序列化 FMaterialShaderMap
    │
    ├── 从 Shader Library 查找字节码
    │   (而非内联在 uasset 中)
    │
    ├── 创建 FRHIShader 对象
    │
    └── ShaderMap 就绪
```

---

## 8. 热重载 (Hot Reload)

编辑器中修改材质后的快速更新流程：

```
材质修改
    │
    ├── 异步编译新 ShaderMap
    │
    ├── 编译完成后原子替换旧 ShaderMap
    │   FMaterialResource::SetShaderMap(NewShaderMap)
    │
    ├── 通知渲染线程更新缓存
    │
    └── 下一帧使用新 Shader
```

---

## 9. 小结

`FMaterialShaderMap` 管理了一个材质在特定 Feature Level 下的全部 Shader 变体。通过 Shader Type × Vertex Factory × Permutation 三维矩阵，它覆盖了材质在各种渲染场景下的所有需求。多级过滤机制（`ShouldCompilePermutation`）有效控制了编译量，DDC 缓存避免了重复编译。这套系统是 UE5 材质系统从可视化编辑到 GPU 执行的关键桥梁。
