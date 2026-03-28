# “网站建设中”单页展示主页 (Coming Soon)

这是一个具有 3D 星空粒子交互背景和毛玻璃 (Glassmorphism) 质感卡片的“网站建设中”单页展示项目。

## ✨ 核心特性

*   **3D 星空背景**: 基于 `Three.js` 渲染的 3D 星空，带有景深雾效 (Fog) 和点点星光闪烁特效。
*   **粒子连线与交互**: 鼠标移动时，星空视角会平滑跟随；星空粒子间会自动计算距离并生成微弱的连接线。
*   **毛玻璃 UI 设计**: 使用 CSS3 `backdrop-filter` 配合微光边框与深层阴影，在暗色背景下实现逼真的磨砂玻璃质感。
*   **全响应式适配**: 兼容移动端与桌面端，确保在各种尺寸的屏幕上均有良好的视觉体验。

## 🛠️ 技术栈

*   **HTML5 / CSS3** (原生实现，无需构建工具)
*   **JavaScript (ES6)**
*   **Three.js (r128)** (用于 WebGL 渲染)

## 🚀 如何运行与预览

由于这是一个纯前端的静态页面项目，无需安装任何依赖或配置复杂的环境：

1. 克隆本仓库到本地：
   ```bash
   git clone https://github.com/XYD-Studio/starry-coming-soon.git
    ```
2. 直接双击打开 `index.html` 文件，即可在浏览器中预览效果。
3. （可选）如果你使用 VS Code，推荐安装 `Live Server` 插件，右键 `index.html` 选择 "Open with Live Server" 以获得更好的开发体验。