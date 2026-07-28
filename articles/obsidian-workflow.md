---
title: "我的写作工作流：Obsidian + GitHub + Cloudflare"
slug: "obsidian-workflow"
summary: "介绍如何用 Obsidian 写作、GitHub 托管、Cloudflare Workers 提供 API，打造零成本个人博客"
cover_image: ""
tags: ["工作流", "Obsidian", "GitHub", "Cloudflare"]
category: "工具"
status: "published"
---

## 为什么选择这个组合

作为一个开发者，我一直在寻找一个**简单、高效、零成本**的博客方案。最终我选择了：

- **Obsidian** — 本地 Markdown 编辑器，支持双向链接和图谱视图
- **GitHub** — 免费私有仓库托管 Markdown 文件
- **Cloudflare Workers** — 免费边缘计算，提供 API 服务
- **Flutter Web** — 前端展示，Material Design 3 风格

## 写作流程

### 1. 在 Obsidian 中写作

Obsidian 提供了极致的 Markdown 编辑体验：

- 实时预览
- 快捷键支持
- 双向链接 `[[文章名]]`
- 标签系统 `#标签`
- 本地文件管理

### 2. 推送到 GitHub

写完文章后，我只需要一个推送按钮，文章就会自动：

```bash
git add articles/我的新文章.md
git commit -m "Add: 我的新文章"
git push origin main
```

### 3. 自动部署

Cloudflare Workers 监听 GitHub 仓库变动：

> 整个流程无需任何手动部署操作，从写作到上线只需要 **30 秒**。

## 技术细节

### Worker API 架构

```typescript
// 公开读取文章
app.get('/api/articles', async (c) => {
  const files = await listDirectory('articles');
  return c.json(files);
});

// 管理写入文章
app.post('/api/admin/articles', async (c) => {
  const body = await c.req.json();
  await putFile(`articles/${body.slug}.md`, body.content);
  return c.json({ success: true });
});
```

### 缓存策略

- 文章列表缓存 5 分钟
- 单篇文章缓存 1 小时
- 图片通过 Cloudflare CDN 自动缓存

## 总结

这个方案的核心优势是**零成本**和**极简**。不需要数据库、不需要服务器，一切都在 GitHub 和 Cloudflare 的免费额度内运行。
