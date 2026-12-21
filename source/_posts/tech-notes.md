---
title: 技术学习笔记：欢迎来到我的 Hexo 博客
date: 2026-12-21 15:50:00
categories:
  - 技术学习笔记
tags:
  - Hexo
  - GitHub Pages
  - Butterfly
---

个人网站已经从原本的单页 HTML 升级为 **Hexo + Butterfly** 静态博客，并通过 GitHub Actions 实现自动构建与部署。

## 常用命令

```bash
# 新建文章
npx hexo new post "文章标题"

# 本地预览（默认 http://localhost:4000）
npm run server

# 清理并重新生成静态文件
npm run clean && npm run build
```

## 后续发布流程

只需在 `source/_posts/` 目录下编写 Markdown 文章，然后提交并推送到 `main` 分支：

```bash
git add .
git commit -m "docs: 添加新文章"
git push
```

GitHub Actions 会自动完成构建并发布到 [fcmy-yao.github.io](https://fcmy-yao.github.io/)。
