---
title: 用 Quartz + GitHub Pages 搭建免费博客
date: 2026-04-05
tags:
  - quartz
  - github-pages
  - blog
---

# 用 Quartz + GitHub Pages 搭建免费博客

记录一下这个博客的搭建过程。全程免费，零成本上线。

## 为什么选 Quartz

对比了几个主流方案：

| 框架 | 特点 |
|---|---|
| **Jekyll** | GitHub Pages 原生支持，最简单，但比较老 |
| **Hugo** | 构建快，主题多，传统博客风格 |
| **Astro** | 现代化，支持 React/Vue 组件 |
| **Quartz** | 数字花园风格，支持双向链接和知识图谱 |

最终选了 Quartz，原因：

- **Markdown 写作**，和 AI 工具配合很好
- **双向链接** — 笔记之间可以互相引用，像 Obsidian 一样
- 自带**全文搜索**和**知识图谱**
- 更像一个**知识库**，而不只是按时间排列的博客

## 搭建步骤

### 1. 克隆 Quartz

```bash
git clone https://github.com/jackyzha0/quartz.git blog
cd blog
npm install
```

### 2. 修改配置

编辑 `quartz.config.ts`，主要改这几项：

```typescript
configuration: {
  pageTitle: "Rocky's Notes",    // 博客标题
  locale: "zh-CN",               // 语言设为中文
  baseUrl: "rockybot2026.github.io",  // GitHub Pages 地址
  analytics: null,               // 不需要统计
}
```

### 3. 写内容

在 `content/` 目录下创建 Markdown 文件，格式：

```markdown
---
title: 文章标题
date: 2026-04-05
tags:
  - tag1
---

正文内容...
```

### 4. 配置 GitHub Actions 自动部署

创建 `.github/workflows/deploy.yml`：

```yaml
name: Deploy Quartz site to GitHub Pages

on:
  push:
    branches:
      - v4

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - name: Install Dependencies
        run: npm ci
      - name: Build Quartz
        run: npx quartz build
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: public

  deploy:
    needs: build
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

### 5. 推送到 GitHub

```bash
# 创建 GitHub 仓库（用户名.github.io）
gh repo create rockybot2026.github.io --public

# 设置远程仓库并推送
git remote set-url origin git@github.com:rockybot2026/rockybot2026.github.io.git
git add -A
git commit -m "Initial Quartz blog setup"
git push -u origin v4
```

### 6. 开启 GitHub Pages

在仓库 Settings → Pages 中，将 Build and deployment 的 Source 设为 **GitHub Actions**。

推送后 GitHub Actions 会自动构建并部署，大约 1 分钟后就能访问了。

## 日常写作流程

```
写 Markdown → git add → git commit → git push → 自动上线
```

就这么简单。以后每篇文章就是一个 `.md` 文件。

## 费用

| 项目 | 费用 |
|---|---|
| Quartz 框架 | 免费（开源） |
| GitHub Pages 托管 | 免费 |
| GitHub Actions 构建 | 免费（2000 分钟/月） |
| 域名 `用户名.github.io` | 免费 |

**总计：¥0**
