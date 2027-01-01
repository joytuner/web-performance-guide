---
layout: default
title: "网站请求返回 304 Not Modified 是错误吗？理解 ETag 条件请求"
description: "验证请求头与响应头，理解 304 为什么通常没有响应正文。"
date: 2027-01-01
last_modified_at: 2027-01-01
---

# 网站请求返回 304 Not Modified 是错误吗？理解 ETag 条件请求

浏览器 Network 面板里出现一片 304，不用急着改接口。浏览器可能在验证缓存的文件是否还是原版本，服务器确认未变化后不再传完整正文。

## 自有资源的最小对照

```bash
curl -I https://example.com/
```

查看 ETag 或 Last-Modified。若服务器返回 ETag，将实际含引号的值原样传给 If-None-Match，使用受控 GET 或 HEAD 请求测试：

```bash
curl -I -H 'If-None-Match: "实际ETag"' https://example.com/
```

资源未变化且服务器支持条件请求时，可能返回 304；如果内容改变或服务器没有支持，可能返回 200。

## 缓存更新场景

生成带内容哈希的静态文件名，结合实际更新策略；HTML 本身要能及时发现新文件。区分 no-cache（允许缓存但使用前需验证）与 no-store（禁止存储）。包含敏感用户数据的响应要采用合适的私有/不存储策略，不给所有路径复制同一缓存头。

## 参考与延伸

- [官方文档或技术标准](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/304)
- [首屏 LCP 很慢？先别给第一张大图加 loading=lazy](https://joytuner.github.io/web-performance-guide/articles/lcp-hero-image-lazy-loading.html)
