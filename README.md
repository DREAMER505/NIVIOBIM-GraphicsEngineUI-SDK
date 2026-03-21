## NIVIOBIM-GraphicsEngine-UI-SDK

### 项目简介
NIVIOBIM-GraphicsEngine-UI-SDK 是 NIVIOBIM 轻量化图形引擎[（NIVIOBIM-GraphicsEngine-SDK）](https://gitee.com/nwydbim/NIVIOBIM-GraphicsEngine-SDK)的前端 UI 层，提供围绕三维模型的通用交互与可视化控制能力（如模型树、属性、测量、剖切、行走/漫游、设置等），以"微内核 + 插件式"架构实现按需组合与扩展。

### 架构与技术栈
- **架构**：微内核架构、插件式扩展，低耦合、可组合。
- **技术栈**：
  - `JavaScript (ESM)`
  - `Webpack 5`
  - `Bootstrap 5`
  - `jQuery`
  - `zTree`
  - `bootstrap-slider` (滑块组件)
  - `qrcode` (二维码生成)
### 快速开始

#### 1. 浏览器直接引入（SDK 产物）

```html
<link rel="stylesheet" href="./sdk/ViewerUI-SDK@v2.2.0-r c.css" />
<div id="App"></div>
<script type="module">
  import * as UI from './sdk/ViewerUI-SDK@v2.2.0-rc1.js';
  const app = UI.GUI.Initializer('App');
  // 在这里对接图形引擎实例与业务事件
</script>
```

### 版权与版本信息
- **版权归属**：北京逆维悦动科技有限公司
- **最后更新**：2026年3月


