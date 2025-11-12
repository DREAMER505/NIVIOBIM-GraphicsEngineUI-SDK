## NIVIOBIM-GraphicsEngine-UI

### 项目简介
NIVIOBIM-GraphicsEngine-UI 是 NIVIOBIM 轻量化图形引擎（NIVIOBIM-GraphicsEngine）的前端 UI 层，提供围绕三维模型的通用交互与可视化控制能力（如模型树、属性、测量、剖切、行走/漫游、设置等），以“微内核 + 插件式”架构实现按需组合与扩展。

### 架构与技术栈
- **架构**：微内核架构、插件式扩展，低耦合、可组合。
- **技术栈**：Bootstrap 5（结合 Bootswatch Morph 风格改造）、jQuery、zTree。
- **打包**：Webpack 5，产物发布到 `NIVIOBIM-GraphicsEngineUI-SDK/`，提供 ES Module 输出，便于原生 `<script type="module">` 或现代构建工具直接引入。

### 功能模块（插件）
- **导航栏**
- **工具栏（底部/左侧）**
- **模型树**
- **模型属性**
- **图纸-模型联动**
- **剖切**
- **测量与设置**
- **行走/漫游（含移动端摇杆）**
- **视图方块（ViewCube）**
- **进度/右键菜单/通用能力**

### 快速开始


1) 在页面中引用与初始化
```html
<link rel="stylesheet" href="NIVIOBIM-GraphicsEngineUI-SDK/Viewer@v2.1.0.css">
<div id="App"></div>
<script type="module">
  import { GUI } from './NIVIOBIM-GraphicsEngineUI-SDK/NIVIOBIM-GraphicsEngineUI-SDK@v2.1.0.js';

  const GUIApplication = GUI.Initializer('App');
  // TODO: 将 GUI 与图形引擎实例进行对接
</script>
```
若在自定义构建/打包流程中使用，可直接从包入口导入：
```js
import { GUI, CORE } from 'NIVIOBIM-GraphicsEngine-UI';
```
示例可参考仓库内 `index.html`。

### 目录结构要点
- `core/`：通用 UI 能力（进度、上下文菜单、工具方法、全局样式等）
- `plugins/`：功能插件（模型树、属性、测量、剖切、漫游、设置、视图方块、下载等）
- `main/`：应用上下文与配置（`GUIContext`、`UIOptions`、资源与 favicon）
- `vendor/`：第三方库（Bootstrap、zTree、jQuery）
- `NIVIOBIM-GraphicsEngineUI-SDK/`：构建产物目录（版本化 JS/CSS 及示例数据）
- `UINIVIOBIM.module.js`：UI 总装配与初始化入口，导出 `GUI`、`CORE`、`Utils`

### 配置与扩展
- 全局 UI ID、按钮位、卡片结构、进度数据位等由 `main/js/UIOptions.module.js` 统一定义，可按需覆写或扩展。
- 工具栏、面板、右键菜单等通过事件与 ID 约定进行联动；移动端行走组件会根据工具栏高度自适应位置与显隐。

### 版权与版本
- 初始化时将输出版本信息，名称 `NIVIOBIM-GraphicsEngine-UI`，版权归属：北京逆维悦动科技有限公司。


