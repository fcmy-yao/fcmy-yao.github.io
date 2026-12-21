# fcmy-yao.github.io

基于 **Hexo + Butterfly** 搭建的个人博客，使用 GitHub Actions 自动构建并部署到 GitHub Pages。

## 本地开发

```bash
# 安装依赖
npm install

# 启动本地预览（http://localhost:4000）
npm run server

# 生成静态文件
npm run clean && npm run build
```

## 发布新文章

```bash
npx hexo new post "文章标题"
```

在 `source/_posts/` 下编辑生成的 Markdown 文件，推送到 `main` 分支即可自动部署：

```bash
git add .
git commit -m "post: 添加新文章"
git push
```

## 配置文件说明

- `_config.yml`：Hexo 站点配置（标题、作者、URL、语言、搜索等）
- `_config.butterfly.yml`：Butterfly 主题覆盖配置（菜单、社交链接、暗色模式等）
- `.github/workflows/pages.yml`：GitHub Actions 自动构建部署流程
