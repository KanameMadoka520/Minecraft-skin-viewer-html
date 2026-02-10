# Minecraft Skin Viewer HTML

这是一个基于 Three.js 实现的纯前端 Minecraft 皮肤预览工具。它将核心的 3D 渲染逻辑封装在一个独立的 HTML 文件中，无需后端服务器即可在浏览器中完美复刻 Minecraft 人物的 3D 预览效果。

该项目移植了 `skinview3d` 的核心 UV 映射算法，并针对 WebGL 渲染进行了适配，支持本地皮肤文件上传与实时预览。

目前暂时是作为我的个人mc服务器tcymc.space官网的在线工具的一个页面。

## 功能特性 (Features)

* **纯静态运行**：基于原生 HTML/JS 开发，零后端依赖，所有计算均在本地完成，保护用户隐私。
* **双模型支持**：完美支持 **Steve (默认)** 和 **Alex (纤细)** 两种手臂模型，并能自动重新计算 UV 映射。
* **层级控制**：支持一键显示或隐藏皮肤的外层（帽子、外套、裤腿等）。
* **高清复刻**：使用 `NearestFilter` 纹理过滤，完美还原 Minecraft 游戏内的像素风渲染效果。
* **交互控制**：集成了 `OrbitControls`，支持缩放、旋转查看，并提供自动旋转展示功能。

## 技术原理 (Technical Principle)

本项目采用了 **"算法移植 + 原生渲染"** 的策略：

1. **渲染引擎**：使用 **Three.js (r128)** 进行 WebGL 渲染，配合 `PerspectiveCamera` 和 `MeshStandardMaterial` 实现标准光照材质。
2. **UV 映射重构**：核心算法移植自 `skinview3d` 的 `model.ts`。由于 Three.js 的 `BoxGeometry` 顶点顺序与原始算法不同，本项目重新编写了 UV 映射逻辑，将 64x64 的皮肤贴图精确映射到头部、身体、四肢的内层与外层几何体上。
3. **单文件架构**：通过 CDN 引入依赖，所有逻辑（包括 UV 计算、模型组装、事件监听）均内嵌于 HTML 中，便于部署和修改。

## 已知问题与贡献 (Known Issues & Contribution)

**⚠️ 目前项目处于早期 Alpha 阶段，存在已知的渲染 Bug：**

* **透明度排序问题 (Transparency Issue)**：由于 Three.js 的透明渲染机制，在某些角度下，皮肤的外层（Outer Layer）可能会出现错误的遮挡关系（例如透过身体看到背后的手臂），或者外层贴图显示异常。目前虽然使用了 `alphaTest` 和 `renderOrder` 进行缓解，但并未根治。
* **性能优化**：目前的几何体创建方式尚未进行合并优化 (Merge Geometries)，在低性能设备上可能存在提升空间。

**非常欢迎有 Three.js 经验的开发者参与贡献！**
如果你知道如何完美解决材质透明层级（Z-Fighting / Alpha Sorting）的问题，欢迎提交 **Pull Request** 或直接修改代码进行测试。让我们一起完善这个轻量级的皮肤预览工具。

## 使用方法 (Usage)

1. 克隆或下载本项目中的 `index.html` (原 skin-tool.html)。
2. 直接使用浏览器打开该文件。
3. 点击顶部的 "📂 上传皮肤" 按钮，选择本地的 Minecraft 皮肤文件（PNG 格式）。
4. 使用鼠标左键旋转，右键平移，滚轮缩放。

## 开源协议 (License)

本项目遵循 [MIT License](https://www.google.com/search?q=LICENSE) 开源协议。