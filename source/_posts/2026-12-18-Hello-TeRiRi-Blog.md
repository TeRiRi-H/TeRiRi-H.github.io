---
title: Hello TeRiRi's Blog · 博客启航与日常写作指南
categories:
  - 博客指南
tags:
  - Hexo
  - Fomalhaut
  - 建站
cover: 'https://picsum.photos/id/1015/1200/675'
description: 记录个人技术博客从 0 到 1 搭建完成的过程，并附带日常撰写 Markdown 文章、本地预览与 GitHub Actions 自动部署的工作流说明。
comments: false
abbrlink: 8b9651a9
date: 2026-12-18 15:40:00
updated: 2026-12-18 15:40:00
---

## 欢迎来到 TeRiRi's Blog

这里是基于 **Hexo 6.3.0** 与 **Fomalhaut v1.1.0**（Butterfly 深度二次开发主题）搭建的个人技术博客，后续将主要记录 **AI Agents**、**Text2SQL**、**RAG** 以及相关工程实践中的思考与笔记。

全站采用 **单仓库源码 + GitHub Actions 自动构建** 的方式部署到 GitHub Pages，配置与主题源码解耦，支持本地全文搜索、深浅色自动切换、Pjax 无刷新路由与自定义美化面板。

## 日常写作与发布流程

### 1. 新建一篇文章

在仓库根目录执行以下命令，Hexo 会在 `source/_posts/` 下生成对应的 Markdown 文件：

```bash
npx hexo new post "你的文章标题"
```

推荐的 Front-matter 模板如下：

```yaml
---
title: 文章标题
categories:
  - AI Agents
tags:
  - Agent
  - LLM
cover: 'https://picsum.photos/id/1036/1200/675'
description: 一句话概括这篇文章的核心内容。
---
```

### 2. 本地启动预览

```bash
npx hexo server
```

浏览器打开 `http://localhost:4000` 即可实时预览排版、公式与代码高亮效果。

### 3. 推送即自动上线

确认内容无误后，将改动提交并推送到 `master` 分支：

```bash
git add .
git commit -m "post: 新增文章"
git push origin master
```

GitHub Actions 会自动运行 `npx hexo generate` 与 `npx gulp` 压缩产物，并在几分钟内更新线上站点 `https://teriri-h.github.io/`。

{% note info flat %}
如果想启用评论区，只需在根目录 `_config.fomalhaut.yml` 的 `comments.use` 中取消 `Giscus` 或 `Twikoo` 的注释并填入配置参数即可；更多内置排版标签可参考下一篇《外挂标签速查》。
{% endnote %}
