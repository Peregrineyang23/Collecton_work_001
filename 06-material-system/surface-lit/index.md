# Surface Lit 着色器

## 概述

Surface Lit 着色器是 HMIRP 的核心 PBR 着色器，提供基于物理的渲染管线，支持三种材质类型（Standard / Car Paint / Anisotropic）和 ClearCoat 双层光照模型。Surface Lit 着色器基于 Cook-Torrance 微面元理论，使用 GGX 分布函数和 Smith 相关性可见性函数实现能量守恒的高光计算，包含 GGX 能量守恒着色模型、三种材质类型切换、ClearCoat 双层 BRDF（支持 Tint 吸收和 IOR 粗糙度修正）、Burley 漫反射、几何抗锯齿（Specular AA）、Flake 物理正确性、Fresnel 遮蔽、表面瑕疵系统和 URP 兼容模式。

### 核心特性

| 特性 | 说明 |
|------|------|
| **三种材质类型** | Standard（常规 PBR）、CarPaint（车漆，三阶喷漆工艺）、Anisotropic（各向异性，拉丝金属/丝绸） |
| **ClearCoat 双层 BRDF** | 支持 Tint 吸收色、IOR 粗糙度修正、物理厚度参数 |
| **Flake 系统** | 车漆铝粉/云母片特效，基于折射视差 UV、Mip 偏移、双 Tint 混色 |
| **Chameleon 变色龙** | 基于菲涅尔的角度变色效果 |
| **几何抗锯齿** | Geometric Normal Filtering 减少高光锯齿 |
| **表面瑕疵** | 灰尘、指纹、污渍叠加，影响粗糙度与反照率 |
| **天气系统** | 雨/雪效果集成，支持局部遮罩与积雪偏移 |
| **GDRP 支持** | GPU Driven Rendering Pipeline，Visibility Buffer + GBuffer Splat |
| **SSPR 采样** | 屏幕空间平面反射采样开关 |
| **DOTS Instancing** | 支持 ECS 实例化渲染，属性缓存优化（Meta Quest 2 性能提升约 10%） |
| **URP 兼容模式** | `_COMPATIBLE_URP_SHADING_MODEL` 关键字降级为标准 URP 着色 |
| **Triplanar UV** | 三平面投影 UV，适用于无 UV 的物体 |
| **Decal (DBuffer)** | 支持 DBuffer 贴花修改表面数据 |
| **Area Light** | 支持矩形/管状区域光 |
| **Light Layers** | 支持渲染层遮罩 |

## 如何使用

1. 创建材质：在 Project 窗口右键选择 Create > Material，Shader 选择 **HMI RP/Material/Surface Lit**
2. 在 Material Type 中选择材质类型：Standard（常规 PBR 物体）、CarPaint（车漆、三阶喷漆工艺）、Anisotropic（拉丝金属、丝绸）
3. 配置基础参数：Surface Type 为 Opaque（不透明物体）或 Transparent（透明物体），设置 Base Map（基础颜色贴图）和 Base Color（基础颜色乘数）
4. 配置 PBR 属性：设置 Metallic（金属度，范围 0.0-1.0）、Smoothness Min/Max（光滑度范围，范围 0.0-1.0）、Occlusion Strength（遮蔽强度，范围 0.0-1.0）
5. 可选功能：根据需求启用 ClearCoat（双层涂层）、Flake（车漆特效）、Chameleon（变色龙效果）、Specular AA（几何抗锯齿）、Imperfections（表面瑕疵）

## 材质类型

Surface Lit 支持三种材质类型，通过 Shader Keyword `_MATERIAL_STANDARD`、`_MATERIAL_CARPAINT`、`_MATERIAL_ANISOTROPIC` 互斥切换：

### Standard（常规 PBR）

适用于常规金属/非金属物体。使用 Metallic 工作流，金属度由 MaskMap.r 通道 × `_Metallic` 参数计算。支持各向异性参数 `_Anisotropy` 用于 BRDF 各向异性计算。


<img src="../../images/06-material-system/02-surface-lit-pbr.gif" alt="Standard 材质"  width="700" />

### CarPaint（车漆）


适用于汽车外壳漆面，模拟三阶喷漆工艺（底漆 + 色漆含 Flake + 清漆）。CarPaint 模式下：
- 金属度固定为 `1 - _BinderOpacity`（忽略 MaskMap.r 和 `_Metallic` 参数）
- 支持 Flake 铝粉/云母片特效
- 支持 Chameleon 变色龙效果
- 支持 Orange Peel 橘皮纹理（属性已定义，Toggle 当前注释）
- 支持 Iridescence 虹彩效果（属性已定义，Toggle 当前注释）

<img src="../../images/06-material-system/01-surface-lit-carpaint.gif" alt="CarPaint 材质"  width="700" />

### Anisotropic（各向异性）

适用于拉丝金属、丝绸等各向异性材质。通过 `_Anisotropy` 参数（范围 -1.0 到 1.0）控制各向异性方向与强度，正值和负值产生不同方向的高光拉丝效果。需要网格切线（Tangent）数据。

<img src="../../images/06-material-system/03-surface-lit-aniso.gif" alt="Anisotropic 材质"  width="700" />

## 属性

### 表面类型与混合

| 属性 | 描述 | 默认值 | 范围/类型 | Shader 属性名 |
|------|------|--------|-----------|---------------|
| Surface Type | 表面类型。Opaque（不透明）或 Transparent（透明） | Opaque | Enum: Opaque=0, Transparent=1 | `_Surface` |
| Blend Mode | 混合模式。Alpha、Premultiply、Multiply、Additive | Alpha | Enum | `_Blend` |
| Cull | 面剔除模式。Off（不剔除）、Front（剔除正面）、Back（剔除背面） | Back | Enum: Off=0, Front=1, Back=2 | `_Cull` |
| Alpha Clip | Alpha 裁剪开关。启用后低于 Cutoff 阈值的像素将被丢弃 | false | Toggle | `_AlphaClip` |
| Alpha Cutoff | Alpha 裁剪阈值。当 Alpha 值低于此阈值时像素被丢弃 | 0.5 | 0.0 - 1.0 | `_Cutoff` |
| Enable Fog | 透明物体雾效开关。仅在 Surface Type 为 Transparent 时有效 | true | Toggle | `_EnableFogOnTransparent` |
| ZWrite | 深度写入开关。Opaque 默认 On，Transparent 默认 Off | On | Toggle | `_ZWrite` |
| ZWrite Control | 深度写入控制模式。Auto=1（根据 Surface Type 自动），Never=0 | Auto | Enum | `_ZWriteControl` |
| Blend Mode Preserve Specular | 透明模式下是否保留高光（防止高光被透明度衰减） | true | Float | `_BlendModePreserveSpecular` |
| Alpha To Mask | AlphaToMask 开关。启用后写入 Alpha 到模板遮罩 | false | Float | `_AlphaToMask` |
| Queue Offset | 渲染队列偏移量。正值延后渲染，负值提前渲染 | 0 | Float | `_QueueOffset` |
| Queue Control | 渲染队列控制。0=Auto，-2=基于 Map | Auto | Float | `_QueueControl` |

> **SrcBlend / DstBlend / SrcBlendAlpha / DstBlendAlpha**：由 Blend Mode 自动设置，通常不需要手动调整。属性名分别为 `_SrcBlend`、`_DstBlend`、`_SrcBlendAlpha`、`_DstBlendAlpha`。

### 材质类型

| 属性 | 描述 | 默认值 | 范围/类型 | Shader 属性名 |
|------|------|--------|-----------|---------------|
| Material Type | 材质类型。Standard / CarPaint / Anisotropic | Standard | Enum: Standard=0, CarPaint=1, Anisotropic=2 | `_MaterialType` |

### 基础颜色与纹理

| 属性 | 描述 | 默认值 | 范围/类型 | Shader 属性名 |
|------|------|--------|-----------|---------------|
| Base Map | 基础颜色贴图（Albedo）。RGBA：RGB 为漫反射颜色，A 为 Alpha | white | 2D Texture | `_BaseMap` |
| Base Color | 基础颜色乘数。与 Base Map RGB 相乘得到最终漫反射颜色 | (1,1,1,1) | Color | `_BaseColor` |
| UV Tiling | UV 平铺系数。缩放 UV 坐标，影响所有贴图采样 | 1.0 | Float | `_UVTiling` |
| Use Triplanar UV | 三平面投影 UV 开关。启用后使用世界空间三平面投影替代 UV0 | false | Toggle | `_USETRIPLANARUV` |

> **Triplanar UV**：当 `_USETRIPLANARUV` 启用时，UV 由世界空间位置和法线通过三平面投影计算，适用于无 UV 展开的物体。`_UVTiling` 控制投影缩放。

### MaskMap 与 PBR 参数

| 属性 | 描述 | 默认值 | 范围/类型 | Shader 属性名 |
|------|------|--------|-----------|---------------|
| MaskMap | PBR 掩码贴图。R=Metallic、G=Occlusion、A=Smoothness | white | 2D Texture | `_MaskMap` |
| Metallic | 金属度乘数。最终金属度 = MaskMap.r × `_Metallic`（CarPaint 模式忽略此项） | 0.0 | 0.0 - 1.0 | `_Metallic` |
| Binder Opacity | Binder（树脂粘合剂）透明度。仅 CarPaint 模式有效，最终金属度 = 1 - `_BinderOpacity` | 0.02 | 0.0 - 1.0 | `_BinderOpacity` |
| Smoothness Min | 光滑度下限。最终光滑度 = lerp(Min, Max, MaskMap.a) | 0.0 | 0.0 - 1.0 | `_SmoothnessMin` |
| Smoothness Max | 光滑度上限。最终光滑度 = lerp(Min, Max, MaskMap.a) | 0.5 | 0.0 - 1.0 | `_SmoothnessMax` |
| Occlusion Strength | 遮蔽强度。控制 MaskMap.g 通道对遮蔽的影响 | 1.0 | 0.0 - 1.0 | `_OcclusionStrength` |
| Fresnel Occlusion | 菲涅尔遮蔽指数。控制掠射角遮蔽衰减曲线 | 4.0 | 0.01 - 4.0 | `_FresnelOcclusion` |
| Fresnel Occlusion Strength | 菲涅尔遮蔽混合强度。0=完全关闭，1=完全替换 | 0.0 | 0.0 - 1.0 | `_FresnelOcclusionStrength` |
| Anisotropy | 各向异性强度。仅 Anisotropic 模式有效，正值/负值控制拉丝方向 | 0.0 | -1.0 - 1.0 | `_Anisotropy` |

> **MaskMap 通道映射**：
> - **R 通道 → Metallic**：Standard 模式下 `metallic = MaskMap.r × _Metallic`；CarPaint 模式下 `metallic = 1 - _BinderOpacity`（忽略 R 通道）
> - **G 通道 → Occlusion**：`occlusion = LerpWhiteTo(MaskMap.g, _OcclusionStrength)`
> - **A 通道 → Smoothness**：`smoothness = lerp(_SmoothnessMin, _SmoothnessMax, MaskMap.a)`

> **Fresnel Occlusion**：当 `_FresnelOcclusionStrength` > 0 时，遮蔽值会与菲涅尔遮蔽混合。菲涅尔遮蔽基于 `FresnelEffect(normalWS, viewDirWS, _FresnelOcclusion)` 计算，在掠射角（Grazing Angle）处增强遮蔽，模拟环境光在边缘的遮挡。

### 法线贴图

| 属性 | 描述 | 默认值 | 范围/类型 | Shader 属性名 |
|------|------|--------|-----------|---------------|
| Normal Map | 切线空间法线贴图 | bump | 2D Texture | `_BumpMap` |
| Scale | 法线强度缩放。控制法线贴图对凹凸细节的影响强度 | 1.0 | Float | `_BumpScale` |

### 自发光

| 属性 | 描述 | 默认值 | 范围/类型 | Shader 属性名 |
|------|------|--------|-----------|---------------|
| Emission | 自发光颜色贴图。RGB 通道为自发光颜色 | white | 2D Texture | `_EmissionMap` |
| Emission Color | 自发光颜色乘数（HDR）。与 Emission Map RGB 相乘得到最终自发光 | (0,0,0) | HDR Color | `_EmissionColor` |

> 自发光仅在 `_EMISSION` 关键字启用时计算。最终自发光 = `EmissionMap.rgb × _EmissionColor.rgb`。

### ClearCoat（清漆层）

| 属性 | 描述 | 默认值 | 范围/类型 | Shader 属性名 |
|------|------|--------|-----------|---------------|
| Clear Coat | ClearCoat 开关。启用双层涂层光照模型 | false | Toggle | `_ClearCoat` |
| Clear Coat Mask | 涂层遮罩强度。控制 ClearCoat 在表面的覆盖比例 | 0.0 | 0.0 - 1.0 | `_ClearCoatMask` |
| Coat Tint | 涂层吸收色。RGB 为吸收色（Beer-Lambert 定律），A 未使用 | (1,1,1,0) | Color | `_ClearCoatTint` |
| Clear Coat Smoothness | 涂层光滑度。控制 ClearCoat 层的镜面反射锐度 | 0.9 | 0.0 - 1.0 | `_ClearCoatSmoothness` |
| Clear Coat Thickness | 涂层厚度。用于计算吸收强度，影响 Coat Tint 的吸收程度 | 0.01 | 0.0 - 0.1 | `_ClearCoatThickness` |

> **ClearCoat 吸收计算**：涂层吸收遵循 Beer-Lambert 定律。吸收预计算值 `clearCoatPreAbsorption = -log(max(_ClearCoatTint.rgb, 0.001)) × _ClearCoatThickness`，在 BRDF 中根据光线路径长度衰减透射光。
>
> **ClearCoat 光照模型**：启用后，表面使用双层 BRDF。外层（ClearCoat）使用独立的光滑度和遮罩，内层为基底材质 BRDF。ClearCoat 的法线使用几何法线（非法线贴图），避免双层法线导致的性能开销。

### Flake（车漆铝粉/云母片特效）

> 仅 CarPaint 材质类型有效，需启用 `_FLAKE` 关键字。

| 属性 | 描述 | 默认值 | 范围/类型 | Shader 属性名 |
|------|------|--------|-----------|---------------|
| Enable Flake | Flake 开关 | false | Toggle | `_FLAKE` |
| Flake UV Scale | Flake 贴图 UV 缩放。控制铝粉/云母片密度 | 1.0 | Float | `_FlakeUVScale` |
| Flakes Data Map | Flake 数据贴图。R=Normal X、A=Normal Y（重构法线 Z）、G=Flake 密度遮罩、B=Tint 混合权重 | white | 2D Texture | `_FlakesDataMap` |
| Flake Orientation | Flake 法线混合强度。控制 Flake 法线对最终法线的影响 | 0.5 | 0.0 - 1.0 | `_FlakeOrientation` |
| Flake Density | Flake 密度阈值。值越大可见 Flake 越少（阈值过滤） | 0.25 | 0.0 - 1.0 | `_FlakeDensity` |
| Flake Tint A | Flake 着色 A。当 Flake Data.b 较低时使用 | (1,1,1,0) | Color | `_FlakeTintA` |
| Flake Tint B | Flake 着色 B。当 Flake Data.b 较高时使用 | (1,0.898,0.620,0) | Color | `_FlakeTintB` |
| Flake Tint Weight | Flake 着色混合权重。控制 Flake 颜色对基底色的影响 | 0.1 | 0.0 - 1.0 | `_FlakeTintWeight` |
| Mip Bias | Flake 贴图 Mip 偏移。正值模糊（远处）、负值锐化（近处） | 0.0 | -4.0 - 4.0 | `_MipBias` |

> **Flake 视差折射**：Flake UV 基于折射视差偏移计算。通过 `_ClearCoatThickness` 模拟 ClearCoat 层的折射，视线穿过清漆层后偏移到 Flake 所在层：
> ```
> refractedViewDirTS = refract(-viewDirTS, float3(0,0,1), 1.0/1.5)
> parallaxOffset = refractedViewDirTS.xy / (refractedViewDirTS.z + 0.001) × _ClearCoatThickness
> flakeUV = _FlakeUVScale × uv + parallaxOffset × 0.1
> ```
>
> **Flake 法线重构**：从 Flake Data Map 的 R/A 通道重建 Flake 法线：`NormalReconstructZ(flakeData.ra × 2 - 1)`。
>
> **Flake 密度过滤**：`flakeWeight = saturate(((flakeData.g - 1) / _FlakeDensity) + 1)`，`_FlakeDensity` 越大，可见 Flake 越少。
>
> **Flake 对表面数据的影响**：
> - 法线：`finalNormalTS = lerp(normalTS, flakeBump, (1 - _BinderOpacity) × _FlakeOrientation)`
> - 光滑度：可见 Flake 区域 smoothness → 0.85
> - 金属度：可见 Flake 区域 metallic → 1.0
> - 颜色：`lerp(albedo, lerp(_FlakeTintA, _FlakeTintB, flakeData.b), flakeWeight × _FlakeTintWeight)`

### Chameleon（变色龙效果）

> 仅 CarPaint 材质类型有效，需启用 `_USECHAMELEON` 关键字。

| 属性 | 描述 | 默认值 | 范围/类型 | Shader 属性名 |
|------|------|--------|-----------|---------------|
| Enable Chameleon | 变色龙效果开关 | false | Toggle | `_CHAMELEON` |
| Chameleon Intensity | 变色龙强度。控制变色效果的总体强度 | 1.0 | 0.0 - 4.0 | `_ChameleonIntensity` |
| Chameleon Pow | 变色龙菲涅尔指数。控制变色随角度变化的曲线锐度 | 2.0 | 0.5 - 10.0 | `_ChameleonPow` |
| Chameleon Color | 变色龙颜色。在掠射角处混合到此颜色 | (0.5,0.5,0.5,0) | Color | `_ChameleonColor` |

> **变色龙计算**：基于菲涅尔效应，在掠射角（Grazing Angle）处将基底色渐变为 `_ChameleonColor`：
> ```
> chameleon = FresnelEffect(normalWS, viewDirWS, _ChameleonPow) × _ChameleonIntensity
> chameleon = saturate(chameleon × (1 - _BinderOpacity))
> albedo = lerp(albedo, _ChameleonColor.rgb, chameleon)
> ```

### Orange Peel（橘皮纹理）

> 属性已定义于 Shader Properties，Toggle 关键字 `_ORANGEPEEL` 当前注释（未启用）。用于模拟车漆表面的橘皮微观纹理。

| 属性 | 描述 | 默认值 | 范围/类型 | Shader 属性名 |
|------|------|--------|-----------|---------------|
| Enable Orange Peel | 橘皮效果开关（当前未启用） | false | Toggle | `_ORANGEPEEL` |
| Orange Peel Normal Map | 橘皮法线贴图 | bump | 2D Texture | `_OrangePeelNormalMap` |
| Orange Peel Scale | 橘皮 UV 缩放 | 1.0 | 0.0 - 10.0 | `_OrangePeelScale` |
| Orange Peel Intensity | 橘皮强度 | 0.1 | 0.0 - 1.0 | `_OrangePeelIntensity` |

### 表面瑕疵（Imperfections）

> 属性已定义于 Shader Properties，Toggle 关键字 `_IMPERFECTIONS` 当前注释（未启用）。表面瑕疵通过 `_ImperfectionsMap` 贴图的 RGBA 通道分别控制灰尘、指纹、污渍和细节粗糙度。

| 属性 | 描述 | 默认值 | 范围/类型 | Shader 属性名 |
|------|------|--------|-----------|---------------|
| Imperfections Map | 瑕疵贴图。R=灰尘、G=指纹、B=污渍、A=细节粗糙度 | white | 2D Texture | `_ImperfectionsMap` |
| Imperfection Scale | 瑕疵贴图 UV 缩放 | 1.0 | 0.0 - 10.0 | `_ImperfectionScale` |
| Dust Intensity | 灰尘强度。灰尘仅在朝上表面（normal · up > 0）累积 | 0.2 | 0.0 - 1.0 | `_DustIntenstiy` |
| Fingerprints Intensity | 指纹强度。负值反转指纹效果 | 0.2 | -1.0 - 1.0 | `_Fingerprints_Intensity` |
| Stains Intensity | 污渍强度 | 0.2 | 0.0 - 1.0 | `_Stains_Intensity` |

> **瑕疵对表面数据的影响**（基于 `InitializeSurfaceLitData` 中的实现）：
> - **灰尘遮罩**：`dustMask = saturate(dot(normalWS, up)) × imperfectionColor.r × _DustIntenstiy`
> - **总瑕疵粗糙度**：`totalRoughness = saturate(dustMask + fingerPrintMask + stainsMask)`
> - **粗糙度修改**：`smoothness = saturate(smoothness - totalRoughness)`，ClearCoat smoothness 同步降低
> - **颜色修改**：灰尘区域朝 (0.85, 0.75, 0.7) 混合，金属度朝 0 降低
>
> **Baidu 变体实现差异**：`SurfaceLitInput_Baidu.hlsl` 中的瑕疵实现使用细节通道 A（`imperfectionColor.a`）作为 ClearCoat 粗糙度修正，且灰尘直接加到 albedo 而非 lerp。

### 几何抗锯齿（Specular AA）

| 属性 | 描述 | 默认值 | 范围/类型 | Shader 属性名 |
|------|------|--------|-----------|---------------|
| Enable Geometric Specular AA | Specular AA 开关。启用 Geometric Normal Filtering 减少高光锯齿 | false | ToggleUI | `_ENABLE_GEOMETRIC_SPECULAR_AA` |
| Specular AA Threshold | 过滤阈值。控制法线变化多大时开始降低光滑度 | 0.1 | 0.0 - 1.0 | `_SpecularAAThreshold` |
| Specular AA Screen Space Variance | 屏幕空间方差。控制抗锯齿在屏幕空间的影响范围 | 0.2 | 0.0 - 1.0 | `_SpecularAAScreenSpaceVariance` |

> **Geometric Normal Filtering**：通过分析像素邻域的法线变化率，在法线变化剧烈的区域降低光滑度（增加粗糙度），从而消除高光走样（Aliasing）。同时应用于基底光滑度和 ClearCoat 光滑度：
> ```
> smoothness = GeometricNormalFiltering(smoothness, normalWS, _SpecularAAScreenSpaceVariance, _SpecularAAThreshold)
> clearCoatSmoothness = GeometricNormalFiltering(clearCoatSmoothness, normalWS, _SpecularAAScreenSpaceVariance, _SpecularAAThreshold)
> ```

### 高光与环境反射

| 属性 | 描述 | 默认值 | 范围/类型 | Shader 属性名 |
|------|------|--------|-----------|---------------|
| Specular Highlights | 高光开关。关闭后不计算直接光照高光 | true | ToggleOff | `_SpecularHighlights` |
| Environment Reflections | 环境反射开关。关闭后不计算 IBL 反射 | true | ToggleOff | `_EnvironmentReflections` |

> 这两个属性使用 `[ToggleOff]` 特性，默认值为 1.0（开启）。当设置为 0.0 时分别触发 `_SPECULARHIGHLIGHTS_OFF` 和 `_ENVIRONMENTREFLECTIONS_OFF` 关键字。

### 天气系统

| 属性 | 描述 | 默认值 | 范围/类型 | Shader 属性名 |
|------|------|--------|-----------|---------------|
| Receive Shadows | 接收阴影开关 | true | ToggleUI | `_ReceiveShadows` |
| Receive Weather | 接收天气效果开关。需全局 `_GLOBAL_WEATHER` 关键字同时启用 | true | ToggleUI | `_ReceiveWeather` |
| Weather Feature Mask | 天气功能遮罩。(x=雨, y=雨备用, z=雪, w=未使用) | (1,0,0,0) | Vector | `_WeatherFeatureMask` |
| Weather Mask | 全局天气遮罩强度 | 0.0 | Float | `_WeatherMask` |
| Weather Local Mask | 局部天气遮罩贴图。控制天气效果在物体表面的分布 | white | 2D Texture | `_WeatherLocalMaskTex` |
| Snow Intensity Bias | 积雪强度偏移。正值增加积雪、负值减少积雪 | 0.0 | Float | `_SnowIntensityBias` |
| Sample SSPR | 屏幕空间平面反射采样开关。启用后从 SSPR 纹理采样反射 | false | Toggle | `_SSPR_SAMPLE` |

> **天气效果集成**：当 `_GLOBAL_WEATHER` 全局关键字和 `_RECEIVE_WEATHER` 材质关键字同时启用时，`ApplyUnifiedWeather` 函数会修改表面数据：
> - **雨效果**：法线偏向雨水法线、光滑度提升（湿滑）、ClearCoat 模式下增强 clearCoatMask/Smoothness
> - **雪效果**：法线偏向积雪法线、漫反射偏向雪色、金属度→0.02、ClearCoat 被积雪覆盖（mask→0）

### GDRP 相关

> GDRP（GPU Driven Rendering Pipeline）相关的渲染状态属性，通常由管线自动设置。

| 属性 | 描述 | 默认值 | 范围/类型 | Shader 属性名 |
|------|------|--------|-----------|---------------|
| Map Queue Control | 贴图渲染队列控制 | -2 | Float | `_MapQueueControl` |

## Pass 列表

Surface Lit 着色器包含以下 Pass：

| Pass 名称 | LightMode | 说明 |
|-----------|-----------|------|
| **ForwardLit** | `UniversalForward` | 前向渲染主 Pass。计算 GI + 直接光照 + 附加光 + 雾效，单 Pass 完成所有光照 |
| **GBuffer** | `UniversalGBuffer` | 延迟渲染 GBuffer Pass。写入 GBuffer（Albedo、Normal、Smoothness、Emission、Occlusion），不支持 GLES3/GLCore |
| **FacetGBuffer** | `UniversalFacetGBuffer` | Tuanjie GI Facet GBuffer Pass，用于 GI 烘焙 |
| **GBufferSplat** | `UniversalGBufferSplat` | GDRP GBuffer Splat Pass。Visibility Buffer 驱动的 GBuffer 填充，ZTest Equal、ZWrite Off |
| **VBuffer** | `VBufferAlphaClip` | GDRP Visibility Buffer Pass。写入可见性信息，仅 Alpha Clip 变体 |
| **VBufferAlphaClipWithMultiView** | `VBufferAlphaClipWithMultiView` | GDRP Multi-View Visibility Buffer Pass |
| **MeshSelection** | `AlphaMeshSelection` | GDRP 网格选择 Pass。Cull Off、ZTest Off |
| **VGShadowMapSingleView** | `VGShadowMapAlphaClip` | GDRP 单视图阴影深度 Pass。ColorMask 0 |
| **VGShadowMapMultiView** | `VGShadowMapAlphaClip` | GDRP 多视图阴影深度 Pass |
| **VGFacetGBuffer** | `UniversalVGFacetGBuffer` | GDRP VG Facet GBuffer Pass。ZTest Equal、ZWrite Off |
| **ShadowCaster** | `ShadowCaster` | 阴影投射 Pass。写入深度，ColorMask 0 |
| **DepthOnly** | `DepthOnly` | 深度 Only Pass。写入深度 R 通道 |
| **DepthNormals** | `DepthNormals` | 深度法线 Pass。写入深度和法线 |
| **Meta** | `Meta` | 光照贴图烘焙 Pass。用于 Progressive Lightmapper 烘焙反照率和自发光 |

## Shader Keywords

### 材质类型关键字（互斥）

| 关键字 | 说明 |
|--------|------|
| `_MATERIAL_STANDARD` | Standard 材质类型 |
| `_MATERIAL_CARPAINT` | CarPaint 材质类型 |
| `_MATERIAL_ANISOTROPIC` | Anisotropic 材质类型 |

### 功能开关关键字

| 关键字 | 说明 | 对应属性 |
|--------|------|----------|
| `_NORMALMAP` | 法线贴图开关 | 由 Normal Map 属性自动控制 |
| `_CLEARCOAT` | ClearCoat 双层涂层开关 | `_ClearCoat` |
| `_FLAKE` | Flake 车漆特效开关 | `_FLAKE` |
| `_USECHAMELEON` | 变色龙效果开关 | `_CHAMELEON` |
| `_USETRIPLANARUV` | 三平面 UV 投影开关 | `_USETRIPLANARUV` |
| `_ENABLE_GEOMETRIC_SPECULAR_AA` | 几何抗锯齿开关 | `_ENABLE_GEOMETRIC_SPECULAR_AA` |
| `_ENABLE_FOG_ON_TRANSPARENT` | 透明物体雾效开关 | `_EnableFogOnTransparent` |
| `_RECEIVE_WEATHER` | 天气效果接收开关 | `_ReceiveWeather` |
| `_SSPR_SAMPLE` | SSPR 反射采样开关 | `_SSPR_SAMPLE` |
| `_EMISSION` | 自发光开关 | 由 Emission 属性自动控制 |
| `_SPECULARHIGHLIGHTS_OFF` | 关闭高光 | `_SpecularHighlights` |
| `_ENVIRONMENTREFLECTIONS_OFF` | 关闭环境反射 | `_EnvironmentReflections` |
| `_RECEIVE_SHADOWS_OFF` | 关闭接收阴影 | `_ReceiveShadows` |

### 表面类型关键字

| 关键字 | 说明 |
|--------|------|
| `_SURFACE_TYPE_TRANSPARENT` | 透明表面类型 |
| `_ALPHATEST_ON` | Alpha 裁剪启用 |
| `_ALPHAPREMULTIPLY_ON` | 预乘 Alpha 混合 |
| `_ALPHAMODULATE_ON` | 调制 Alpha 混合 |

### 管线级 Multi-Compile 关键字

| 关键字 | 说明 |
|--------|------|
| `_COMPATIBLE_URP_SHADING_MODEL` | URP 兼容着色模型（降级为标准 URP BRDF） |
| `_GLOBAL_WEATHER` | 全局天气效果开关 |
| `_MAIN_LIGHT_SHADOWS` / `_MAIN_LIGHT_SHADOWS_CASCADE` / `_MAIN_LIGHT_SHADOWS_SCREEN` | 主光阴影模式 |
| `_ADDITIONAL_LIGHTS_VERTEX` / `_ADDITIONAL_LIGHTS` | 附加光源计算位置 |
| `_ADDITIONAL_LIGHT_SHADOWS` | 附加光源阴影 |
| `_REFLECTION_PROBE_BLENDING` | 反射探针混合 |
| `_REFLECTION_PROBE_BOX_PROJECTION` | 反射探针 Box Projection |
| `_REFLECTION_PROBE_ROTATED` | 旋转反射探针 |
| `_SHADOWS_SOFT` / `_SHADOWS_SOFT_LOW` / `_SHADOWS_SOFT_MEDIUM` / `_SHADOWS_SOFT_HIGH` | 软阴影质量等级 |
| `_SCREEN_SPACE_OCCLUSION` | 屏幕空间环境光遮蔽（SSAO） |
| `_DBUFFER_MRT1` / `_DBUFFER_MRT2` / `_DBUFFER_MRT3` | DBuffer 贴花 MRT 通道数 |
| `_LIGHT_COOKIES` | 光照 Cookie |
| `_AREA_LIGHT` | 区域光 |
| `_LIGHT_LAYERS` | 渲染层 |
| `_CLUSTERED_LIGHTING` | 簇聚光源 |
| `_RENDER_PASS_ENABLED` | Render Pass API |
| `_GBUFFER_NORMALS_OCT` | GBuffer 八面体法线编码 |

## Surface Data 结构

### SurfaceData（URP 标准）

| 字段 | 类型 | 说明 |
|------|------|------|
| `albedo` | half3 | 漫反射反照率（Base Map × Base Color，经 Chameleon/Flake/Imperfection 修改） |
| `specular` | half3 | 镜面反射颜色（固定为 0,0,0，使用 Metallic 工作流） |
| `metallic` | half | 金属度（Standard: MaskMap.r × _Metallic；CarPaint: 1 - _BinderOpacity；Flake 区域→1.0） |
| `smoothness` | half | 光滑度（lerp(Min, Max, MaskMap.a)，经 Flake/Imperfection/Specular AA 修改） |
| `occlusion` | half | 环境光遮蔽（MaskMap.g × OcclusionStrength，混合 Fresnel Occlusion） |
| `normalTS` | half3 | 切线空间法线（经法线贴图、Flake 法线、天气法线修改） |
| `emission` | half3 | 自发光（Emission Map × Emission Color） |
| `alpha` | half | Alpha 透明度（Base Map.a × Base Color.a，经 Alpha Clip 处理） |
| `clearCoatMask` | half | ClearCoat 遮罩（_ClearCoatMask） |
| `clearCoatSmoothness` | half | ClearCoat 光滑度（_ClearCoatSmoothness，经 Imperfection 修改） |

### FRPAddSurfaceData（HMIRP 扩展）

| 字段 | 类型 | 说明 |
|------|------|------|
| `clearCoatPreAbsorption` | half3 | ClearCoat 吸收预计算值（`-log(max(_ClearCoatTint.rgb, 0.001)) × _ClearCoatThickness`） |
| `clearCoatThickness` | half | ClearCoat 厚度（`_ClearCoatThickness`） |
| `specularAAScreenSpaceVariance` | half | Specular AA 屏幕空间方差（`_SpecularAAScreenSpaceVariance`） |
| `specularAAThreshold` | half | Specular AA 阈值（`_SpecularAAThreshold`） |
| `anisotrop` | half | 各向异性值（仅 `_MATERIAL_ANISOTROPIC`，`_Anisotropy`） |

### FRPAddInputData（HMIRP 扩展）

| 字段 | 类型 | 说明 |
|------|------|------|
| `clearCoatNormalWS` | float3 | ClearCoat 法线（世界空间，使用几何法线） |
| `tangentWS` | float4 | 切线向量（xyz=切线方向, w=手性符号） |

## 文件结构

```
Surface Lit/
├── Surface Lit.shader              # 主着色器文件（Properties + SubShader + Pass 定义）
├── Surface Unlit.shader             # 无光照变体（Hidden，TODO 状态）
├── SurfaceLitInput.hlsl             # 材质输入定义（CBUFFER、贴图声明、SurfaceData 初始化）
├── SurfaceLitForwardPass.hlsl      # 前向渲染 Pass（Vertex + Fragment）
├── SurfaceLitGBufferPass.hlsl      # GBuffer 延迟渲染 Pass
├── SurfaceLitGBufferSplatPass.hlsl # GDRP GBuffer Splat Pass
├── SurfaceLitLitMetaPass.hlsl      # 光照贴图烘焙 Meta Pass
└── include/
    ├── DistanceAngleFade.hlsl              # 距离/角度淡出功能（Baidu API 变体使用）
    ├── SurfaceLitForwardPass_Baidu.hlsl     # Baidu API 前向渲染 Pass 变体
    └── SurfaceLitInput_Baidu.hlsl           # Baidu API 材质输入变体（含渐变色/透明度淡出）
```

## 技术实现

### BRDF 光照模型

Surface Lit 使用 `EvaluateBRDF` 作为主光照入口（定义于 `FRP_Surface_Lighting.hlsl`），流程如下：

1. **BRDF 初始化**：通过 `InitializeBRDFData_FRP` 构建标准 BRDF 数据，通过 `CreateClearCoatBRDFData_FRP` 构建 ClearCoat BRDF 数据
2. **主光计算**：`GetMainLight` 获取主光源，`MixRealtimeAndBakedGI` 混合实时与烘焙 GI
3. **IBL 评估**：`EvaluateIBL` 计算环境光照，支持 SSPR 反射 UV 扰动
4. **直接光照累加**：`LightingPhysicallyBased_FRP` 计算主光 + 附加光贡献，支持簇聚光源（Forward+）和区域光
5. **雾效混合**：`MixFog_FRP` 应用雾效

### 表面数据初始化流程

`InitializeSurfaceLitData` 函数（`SurfaceLitInput.hlsl`）按以下顺序处理表面数据：

1. 采样 MaskMap → 计算 metallic、smoothness、occlusion
2. 采样 BaseMap → 计算 albedo（× BaseColor）
3. **Chameleon**：基于菲涅尔角度混合变色龙颜色（CarPaint + Chameleon）
4. **Flake**：基于折射视差采样 Flake Data Map，修改法线、光滑度、金属度、颜色（CarPaint + Flake）
5. **Imperfections**：采样瑕疵贴图，修改光滑度、颜色、金属度
6. **Alpha**：计算最终 Alpha（BaseColor.a × BaseMap.a，经 Alpha Clip 处理）
7. **Emission**：采样自发光贴图
8. **ClearCoat**：设置 ClearCoat 遮罩、光滑度、厚度、吸收预计算值
9. **Specular AA**：传递阈值和方差参数

### GDRP 支持

Surface Lit 支持 GPU Driven Rendering Pipeline（GDRP），需 Tuanjie HMIRP 1.7.0+。GDRP 模式下：

- 材质属性通过 `UNITY_GDRP_MATERIAL_LOAD` 从 GPU 材质页加载，替代传统 CBUFFER
- `UNITY_DEFINE_PROP` 和 `UNITY_GDRP_NEXT_INDEX` 管理属性偏移量
- GDRP Pass 使用 `#include_with_pragmas "GPUDataDecodeDefine.hlsl"` 引入 GDRP 数据解码
- Visibility Buffer Pass 写入可见性信息，GBufferSplat Pass 基于可见性填充 GBuffer
- `PROCEDURAL_INSTANCING_ON` + `procedural:setup` 实现过程化实例化

### DOTS Instancing 支持

Surface Lit 支持 DOTS（Entities）实例化渲染。通过 `UNITY_DOTS_INSTANCING_ENABLED` 条件编译，支持以下属性的 GPU 实例化覆盖：

`_BaseColor`、`_EmissionColor`、`_Cutoff`、`_BumpScale`、`_Metallic`、`_OcclusionStrength`、`_ClearCoatMask`、`_ClearCoatSmoothness`、`_Surface`

> **性能优化**：属性值在 Shader 开头缓存到 `static` 变量（如 `unity_DOTS_Sampled_BaseColor`），避免编译器为每次属性访问重新生成加载代码。此优化在 Meta Quest 2 上提升约 10% GPU 性能。

### Custom Editor

着色器使用自定义材质编辑器 `UnityEditor.Rendering.HMIRP.HMISurfaceLitShader`，提供材质类型切换、表面类型选择、混合模式设置等 Inspector 界面。

## 相关链接

- [Surface Lit Shader 源码](../../../FRP/HMICore/Shaders/Material/Surface%20Lit/Surface%20Lit.shader)
- [SurfaceLitInput.hlsl 源码](../../../FRP/HMICore/Shaders/Material/Surface%20Lit/SurfaceLitInput.hlsl)
- [SurfaceLitForwardPass.hlsl 源码](../../../FRP/HMICore/Shaders/Material/Surface%20Lit/SurfaceLitForwardPass.hlsl)
- [FRP_Surface_Lighting.hlsl（BRDF 评估）](../../../FRP/HMICore/ShaderLibrary/FRP_Surface_Lighting.hlsl)
- [FRP_SurfaceData.hlsl（FRPAddSurfaceData 定义）](../../../FRP/HMICore/ShaderLibrary/FRP_SurfaceData.hlsl)
- [FRP_Input.hlsl（FRPAddInputData 定义）](../../../FRP/HMICore/ShaderLibrary/FRP_Input.hlsl)
- [HMIRP_Surface_Material_CommonFunction.hlsl（SetupFlakeData）](../../../FRP/HMICore/ShaderLibrary/HMIRP_Surface_Material_CommonFunction.hlsl)
- [HMIRP_Weather.hlsl（天气系统）](../../../FRP/HMICore/ShaderLibrary/HMIRP_Weather.hlsl)
- [天气系统文档](../../05-state-render-system/weather-system/index.md)
- [URP 兼容着色模型](../../08-shader-library/compatible-urp-shading-model/index.md)
- [材质系统总览](../index.md)
