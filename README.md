# Unity SDF

把 Unity 网格烘焙成 Signed Distance Field，供 Visual Effect Graph 使用。

这个仓库只包含 SDF 工具本身。把 `SDF` 文件夹复制到 Unity 项目的 `Assets` 目录即可。

适用环境：

- Unity 2022.3
- Visual Effect Graph 14

详细说明见 [SDF/SDF工具说明.md](SDF/SDF工具说明.md)。

## 用途

SDF 记录空间中每个点到模型表面的距离：内部为负，表面为 0，外部为正。烘焙结果是一张 `Texture3D`，可以接到这些 VFX Graph 节点上：

- `Position (Signed Distance Field)`：在模型表面或体积内生成粒子
- `Conform to Signed Distance Field`：把粒子吸到模型表面
- `Collide with Signed Distance Field`：让粒子和模型碰撞
- `Sample Signed Distance Field`：查询距离和指向表面的方向

## 安装

1. 下载本仓库。
2. 把 `SDF` 文件夹放到 Unity 项目的 `Assets` 下。
3. 在场景物体上添加 **SDF Baker**。
4. 把要烘焙的网格放到该物体下面，点击 **Bake**。

## 来源

烘焙与预览代码基于开源项目 [SDFr](https://github.com/xraxra/SDFr)，按 MIT 许可证发布。许可证全文见 [LICENSE.md](LICENSE.md)。
