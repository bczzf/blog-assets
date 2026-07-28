---
title: "Cloudflare Workers 入门指南：从零到部署"
slug: "cloudflare-workers-guide"
summary: "手把手教你用 Hono 框架在 Cloudflare Workers 上构建 REST API，包括 KV 缓存、D1 数据库和 R2 存储"
cover_image: ""
tags: ["Cloudflare", "Workers", "Hono", "教程"]
category: "教程"
status: "published"
---

## 什么是 Cloudflare Workers

Cloudflare Workers 是一个**无服务器边缘计算平台**。你的代码部署在全球 300+ 个数据中心，离用户最近的节点执行。

### 优势

- **零冷启动**：基于 V8 引擎，启动时间 < 5ms
- **全球部署**：300+ 节点，覆盖全球
- **免费额度**：每天 10 万次请求免费
- **丰富的生态**：KV、D1、R2、Queues、AI 等

## 快速开始

### 1. 安装 Wrangler

```bash
npm install -g wrangler
```

### 2. 创建项目

```bash
npx create-cloudflare@latest my-api -- template=worker-typescript
cd my-api
```

### 3. 编写第一个 Worker

```typescript
// src/index.ts
import { Hono } from 'hono';

const app = new Hono();

app.get('/', (c) => c.json({ message: 'Hello from Cloudflare!' }));

app.get('/api/users/:id', async (c) => {
  const id = c.req.param('id');
  // 从数据库获取用户
  return c.json({ id, name: 'John' });
});

export default app;
```

### 4. 部署

```bash
wrangler deploy
```

## 存储方案

| 场景 | 产品 | 特点 |
|------|------|------|
| 键值缓存 | KV | 最终一致性，全球同步 < 60s |
| 关系型数据 | D1 | SQLite 兼容，边缘查询 |
| 对象存储 | R2 | S3 兼容，零出口费 |
| 消息队列 | Queues | 异步处理，自动重试 |

## 进阶技巧

### 中间件模式

```typescript
// 认证中间件
const auth = createMiddleware(async (c, next) => {
  const token = c.req.header('Authorization');
  if (token !== c.env.ADMIN_TOKEN) {
    return c.json({ error: 'Unauthorized' }, 401);
  }
  await next();
});

app.use('/api/admin/*', auth);
```

### 缓存策略

```typescript
app.get('/api/articles', async (c) => {
  const cacheKey = 'articles:list';
  const cached = await c.env.CACHE.get(cacheKey);
  if (cached) return c.json(JSON.parse(cached));

  const articles = await fetchArticles();
  c.executionCtx.waitUntil(
    c.env.CACHE.put(cacheKey, JSON.stringify(articles), { expirationTtl: 300 })
  );
  return c.json(articles);
});
```

## 总结

Cloudflare Workers + Hono 是一个强大的组合，适合构建轻量级、高性能的 API 服务。配合 KV、D1、R2 等存储方案，可以覆盖绝大多数应用场景。
