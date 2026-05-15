# Asphyxia's Blog

物理系博士研究生的个人博客，记录量子物理、AI 与学术生活的思考。

## 部署

本站部署在 [Cloudflare Pages](https://pages.cloudflare.com/)，通过 GitHub 仓库自动部署。

### 本地预览

直接用浏览器打开 `index.html` 即可，无需任何构建工具。

### 部署到 Cloudflare Pages

1. Fork 或 clone 本仓库
2. 在 [Cloudflare Dashboard](https://dash.cloudflare.com/) → Pages → 创建项目
3. 连接 GitHub 仓库
4. 构建设置：
   - 构建命令：留空（无需构建）
   - 输出目录：`/`（根目录）
5. 部署完成，自动获得 `xxx.pages.dev` 域名

### 自定义域名（可选）

在 Pages 项目设置 → 自定义域名 → 添加你的域名。

## 技术栈

- 纯 HTML / CSS / JavaScript（单文件）
- [marked.js](https://marked.js.org/) — Markdown 渲染

## License

MIT
