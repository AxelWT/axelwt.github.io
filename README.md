# Felix's Space

个人 GitHub Pages 主页 — Vue 3 + Vite 构建，WebGL 海面 shader 项目展示页。

线上地址：<https://axelwt.github.io>

## 技术栈

- [Vue 3](https://vuejs.org/)（Composition API + `<script setup>`）
- [Vite 6](https://vite.dev/)
- WebGL 片段着色器（高度场光线步进海面）

## 本地开发

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # 产物输出到 dist/
npm run preview
```

## 部署

推送到 `main` 分支即自动触发 GitHub Actions（`.github/workflows/deploy.yml`）：
构建 `dist/` → 发布到 GitHub Pages。

> 需在仓库 Settings → Pages → Build and deployment → Source 选择 **GitHub Actions**。

## 项目结构

```
├── index.html              # 入口 HTML
├── vite.config.js          # Vite 配置
├── package.json
├── .github/workflows/
│   └── deploy.yml          # Pages 自动部署
├── public/
│   └── favicon.svg
└── src/
    ├── main.js             # 应用入口
    ├── App.vue             # 根组件（海面 shader + 项目浮层）
    ├── assets/
    │   └── style.css       # 全局样式与 CSS 变量
    └── data/
        └── projects.js     # 项目数据
```

## 添加项目

编辑 `src/data/projects.js`，按格式追加：

```js
{
  name: '项目名称',
  description: '项目描述',
  url: 'https://example.com',
  icon: '🚀'
}
```
