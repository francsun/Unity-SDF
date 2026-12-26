# SDF 工具在 Unity 中的用途

这个工具用来把 Unity 场景里的网格烘焙成 **Signed Distance Field（有符号距离场，SDF）**，并在 Scene 视图里预览结果。烘焙得到的是一张 `Texture3D`，可以交给 Visual Effect Graph，让粒子贴着复杂模型表面运动、碰撞或被吸引。

适用环境：

- Unity 2022.3
- Visual Effect Graph 14
- 当前工程里的示例：`VF_Bunny`，以及已经烘焙好的 `Assets/SDF/output/sdfData_VF_Bunny.asset`

---

## 1. SDF 是什么

SDF 把一个三维模型存成体积数据。体积里每个格子记录该点到模型表面的最近距离：

| 数值 | 含义 |
| --- | --- |
| 小于 0 | 在模型内部 |
| 等于 0 | 在模型表面 |
| 大于 0 | 在模型外部 |

有了这张距离场，粒子不必再和三角面做实时碰撞，也能知道自己离兔子、头雕这类复杂外形还有多远，以及表面法线朝哪边。

本工具写出的距离已经按包围盒对角线长度归一化，并且保持 **内部为负、外部为正**，这和 Visual Effect Graph 的约定一致。

---

## 2. 在 Unity 里用来做什么

SDF 主要给粒子效果提供“形状信息”。常见用途：

| 用途 | VFX Graph 节点 | 效果 |
| --- | --- | --- |
| 在模型表面生成粒子 | `Position (Signed Distance Field)` | 粒子出生在兔子表面、内部或表面外侧一层 |
| 把粒子吸到模型上 | `Conform to Signed Distance Field` | 粒子被拉向模型表面，适合做聚形、扫描、消散后再聚拢 |
| 和模型碰撞 | `Collide with Signed Distance Field` | 粒子碰到模型后弹开、滑动或停下 |
| 查询距离和方向 | `Sample Signed Distance Field` | 读出某点到表面的距离，以及指向表面的方向 |

这些节点需要两样输入：

1. SDF 的 `Texture3D`
2. 包围这块体积的盒子，用来把世界坐标换算到纹理坐标

本工具烘焙出的 `SDFData` 里同时保存了纹理、局部包围盒、分辨率和最大距离，方便对照着填进 VFX Graph。

---

## 3. 文件夹里有什么

| 路径 | 作用 |
| --- | --- |
| `SDFr/Components/SDFBaker.cs` | 烘焙组件。挂到物体上后，从子物体网格生成 SDF |
| `SDFr/SDFVolume.cs` | 实际计算距离场：对每个体素向四周发射射线，判断内外并取最近距离 |
| `SDFr/SDFData.cs` | 烘焙结果资源，保存 `Texture3D`、包围盒、分辨率 |
| `SDFr/SDFPreview.cs` 和 `Shaders/` | 在 Scene 视图里用光线步进把 SDF 画出来 |
| `SDFr/Editor/` | Inspector 上的 Bake、Preview、参数面板 |
| `Experiments/` | 体积数据读取、半分辨率试验，以及一个尚未完成烘焙流程的 `SDFGenerator` |
| `output/` | 已烘焙资源的存放位置 |

日常使用只需要 `SDFBaker`。`SDFGenerator` 目前不会真正写出距离场。

---

## 4. 烘焙一个模型

以兔子为例：

1. 在场景里放一个空物体，例如 `VF_Bunny`。
2. 把要烘焙的模型作为它的子物体。模型需要有 `MeshRenderer` 或 `SkinnedMeshRenderer`。
3. 给父物体添加组件 **SDF Baker**。
4. 在 Inspector 里设置：
   - **Dimensions**：三个轴上的体素数量。默认 `32, 32, 32`。数值越大越接近原模型，烘焙也越慢。上限是 256。
   - **Fit To Vertices**：打开后，包围盒会贴合网格顶点。
   - **Ray Samples**：每个体素发射的射线数量。默认 256。越大，内外判断越稳，也越慢。
5. 点击 **Encapsulate**，让包围盒包住模型。
6. 点击 **Bake**。
7. 选择保存位置。建议存到 `Assets/SDF/output/`，文件名类似 `sdfData_VF_Bunny.asset`。烘焙完成后，工具会自动打开预览。

烘焙时，工具会临时给网格加上碰撞体，所以模型本身不必预先挂 Collider。子物体网格会被优先使用；如果父物体下没有可用网格，它会改去查找和包围盒相交的场景网格。

当前示例 `sdfData_VF_Bunny` 的分辨率是 `32 x 32 x 32`。抽查结果是：体积中心距离为负，角落距离为正，说明内部和外部的符号是对的。

---

## 5. 预览烘焙结果

1. 确认 **SDF Baker** 的 **Sdf Data** 已经指向烘焙资源。
2. 点击 **Preview**。
3. 在 Scene 视图里查看光线步进出来的外形。预览时原来的网格会被暂时隐藏。
4. 看完后点击 **End Preview**，网格会重新显示。

预览模式：

| 模式 | 用途 |
| --- | --- |
| Normal | 用法线颜色显示表面，适合检查外形是否完整 |
| Intensity Steps | 按距离分层，方便看表面附近的过渡 |
| Heatmap Steps | 用热力图显示距离层次 |
| Distance | 直接显示距离值 |

如果预览看起来内外反了，可以打开 **Sdf Flip**。这只影响预览显示，不会改资源里的数据。

**Epsilon** 和 **Normal Delta** 控制光线步进的停止精度和法线采样间距。表面发虚或法线破碎时再微调。

---

## 6. 把 SDF 用到 Visual Effect Graph

1. 打开目标 VFX。
2. 在 Blackboard 里新增一个 `Texture3D` 属性。展开 `SDFData` 资源，把里面的 3D 纹理拖进去。VFX 节点读取的是这张纹理。
3. 再按节点类型准备空间范围：
   - `Position (Signed Distance Field)` 使用 **Box**。
   - `Sample Signed Distance Field` 使用 **Oriented Box**。
   - `Conform to Signed Distance Field` 和 `Collide with Signed Distance Field` 使用 **Field Transform**。
4. 盒子的中心和尺寸按 `SDFData.bounds` 填写。`sdfData_VF_Bunny` 的局部中心大约是 `(-0.11, 1.63, -0.19)`，尺寸大约是 `(2.25, 3.81, 3.47)`。
5. 按效果选用节点：
   - 粒子要长在模型上：Initialize 里加 `Position (Signed Distance Field)`，Position Mode 选 Surface。
   - 粒子要被吸到模型上：Update 里加 `Conform to Signed Distance Field`。
   - 粒子要撞上模型：Update 里加 `Collide with Signed Distance Field`。
6. 把 Texture3D 和对应的盒子或 Field Transform 接到节点输入上。

注意坐标：

- `SDFData.bounds` 是相对烘焙物体的局部包围盒。
- 如果 VFX 物体和烘焙物体不在同一个位置，要把盒子放到模型实际所在的位置，或者让 VFX 使用和烘焙物体一致的变换。
- 纹理里存的是归一化距离。用 `Sample Signed Distance Field` 读出来的数值，需要乘回体积尺度后，才是接近世界单位的距离。`maxDistance` 就是烘焙时使用的包围盒对角线长度。当前兔子资源的 `maxDistance` 约为 `5.63`。

---

## 7. 参数怎么选

| 参数 | 建议 |
| --- | --- |
| Dimensions | 先用 32 检查外形和符号，确认后再升到 64 或更高 |
| Ray Samples | 默认 256 通常够用。薄壁、开口模型如果内外判断不稳，再加大 |
| Fit To Vertices | 模型烘焙时保持打开，避免包围盒过大、有效分辨率被浪费 |
| 保存位置 | 固定放到 `Assets/SDF/output/`，避免烘焙结果散落在项目各处 |

分辨率提高后，烘焙时间会按体素数量增加。`64 x 64 x 64` 的体素数是 `32 x 32 x 32` 的 8 倍。

---

## 8. 使用时注意

- 烘焙依赖网格可读。模型导入设置里需要打开 **Read/Write**。
- 距离符号按 Visual Effect Graph 约定保存：内部为负，外部为正。
- 重新烘焙并覆盖已有 `SDFData` 时，工具会重建资源。如果 VFX 引用的是旧纹理，重新指定一次。
- Scene 预览使用的是 `XRA/SDFr` 着色器。它用于检查烘焙结果，不是最终的粒子渲染。
- `Log Volume Data` 只适合很小的体积。超过 512 个体素时它会直接跳过，避免 Console 被大量数字淹没。
- `BakeHalfSize` 会从已有结果再生成一张一半分辨率的试验资源，正式效果仍以完整烘焙结果为准。

---

## 9. 和向量场工具的关系

这个工程里已经有 `.vf` 向量场，用来驱动粒子的运动方向。SDF 解决的是另一件事：粒子如何认识一个具体模型的形状。

两者可以一起用。例如先用 SDF 把粒子放到兔子表面，再用向量场让这些粒子沿着表面附近流动。向量场决定“往哪走”，SDF 决定“形状在哪里”。
