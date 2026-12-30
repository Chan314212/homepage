# huey314.online · 个人主页

[huey314.online](https://huey314.online) 的静态站点发布仓库，由 **EdgeOne Pages** 自动部署。

## 说明

- 本仓库 `main` 分支存放的是构建后的静态产物（HTML / CSS / JS / 图片），**不是源码**。
- 源码与内容在本地维护；修改后执行构建，再把 `dist/` 同步到本仓库 `main`，EdgeOne Pages 会自动完成部署。
- 技术栈：React 19 + TypeScript + Vite + React Router，构建产物为纯静态站点，无后端、无数据库。

## 目录

| 路径 | 说明 |
| --- | --- |
| `index.html` / `404.html` | 入口页与回退页 |
| `assets/` | 构建后的 JS / CSS / 字体等静态资源 |
| `thoughts/` | 文章列表与文章详情页构建产物 |
| `images/` | 站点图片 |
| `sitemap.xml` / `robots.txt` | SEO 文件 |

## 更新流程

1. 在源码仓库修改内容并预览
2. `npm run build` 生成 `dist/`
3. 将 `dist/` 同步到本仓库 `main` 并 push
4. 等待 EdgeOne Pages 自动部署（约 1 分钟）

## 声明

页面中的文字、图片与设计版权归作者所有，未经许可请勿转载或用于其他项目。
