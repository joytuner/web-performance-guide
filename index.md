---
layout: default
title: "Web 网络与性能调试"
description: "HTTP、TLS、CDN、WebSocket、浏览器 Network 面板及网页性能调试。"
last_modified_at: 2027-01-02
---

# Web 网络与性能调试

HTTP、TLS、CDN、WebSocket、浏览器 Network 面板及网页性能调试。

## 页面卡住时，用 DevTools 看具体哪个请求慢

在 Chrome 打开开发者工具，切换到 Network 面板，再刷新自己的页面。先看 Status 是否异常，然后选中请求打开 Timing：

- Waiting/TTFB 高：可能是网络往返时间，也可能是服务端处理慢。
- Content Download 高：检查响应体积和连接吞吐。
- Queueing/Stalled 高：检查请求依赖及浏览器并发等因素。

单次测试不要下结论，改动前后用同样的缓存条件测试。导出 HAR 时选择不包含敏感数据的版本，仍然检查是否有 token 或个人信息。参考 [Chrome Network 面板参考](https://developer.chrome.com/docs/devtools/network/reference/)。

## 文章索引

- [Chrome Network 如何看 HTTP/2 还是 HTTP/3？协议协商不等于网速](articles/http2-http3-devtools-protocol.html) — 使用 DevTools Protocol 和 Timing 查看实际协议、失败请求及页面体验。（技术）
- [网页文字一开始空白，后来突然出现？检查 Web Font 加载](articles/web-font-slow-render-network.html) — 用 Chrome DevTools 识别字体下载耗时、渲染延迟和 font-display 策略。（技术）
- [浏览器打开网页慢：该换机场、清扩展，还是优化网站？](articles/browser-speed-extensions-or-network-choice.html) — 用清洁浏览器配置、同一 HTTPS 页面和 Network 瀑布图切分原因。（分享推荐）

- [网站请求返回 304 Not Modified 是错误吗？理解 ETag 条件请求](articles/http-etag-304-cache.html) — 验证请求头与响应头，理解 304 为什么通常没有响应正文。（技术）
- [首屏 LCP 很慢？先别给第一张大图加 loading=lazy](articles/lcp-hero-image-lazy-loading.html) — 从关键图片的发现时间、加载时间和渲染延迟拆解首屏慢。（技术）
- [Lighthouse 跑分和真实用户体验不一致？实验室与现场数据怎么用](articles/lighthouse-vs-crux-field-data.html) — 分别使用开发复现和实际用户指标，不用单次跑分代表全部用户。（分享推荐）

- [HTTP 429 Too Many Requests：别无限重试，先看 Retry-After](articles/http-429-retry-after-backoff.html) — 识别服务限流，遵守响应建议并为安全请求设置有限重试。（技术）
- [网页上线新版却还是旧页面？检查 Service Worker 缓存](articles/service-worker-stale-cache-update.html) — 通过 Chrome Application 和 Network 区分普通缓存与 Service Worker 旧版本。（技术）
- [网页加载慢，到底怪网速还是网站？DevTools 工具选择](articles/web-speed-network-or-server-tools.html) — 通过 Network Waterfall、缓存对照和真实首屏时间区分前后端瓶颈。（分享推荐）

- [前端 CORS 报错和 HTTP 403 区别在哪？用 DevTools 检查预检](articles/cors-error-vs-http-403-preflight.html) — 区分浏览器安全策略、服务器拒绝请求与实际连接失败。
- [WebSocket 连接 101 成功后又断开？检查握手、消息与连接时长](articles/websocket-101-upgrade-disconnect.html) — 利用浏览器 WebSocket 面板区分握手失败和连接建立后的断开。

持续补充独立技术教程；本文档与文章中的示例可独立使用。

维护者：[悦通 JoyTun.Net](https://joytun.net/) · [反馈技术问题](https://github.com/joytuner/web-performance-guide/issues)

## 悦通 JoyTun.Net 机场推荐（自家推广）

观察 WebSocket、TLS、TTFB 这类指标，能帮你判断连接体验。若确认需要比较网络服务，不妨把悦通 JoyTun.Net 列入备选，结合自己的真实业务场景和测量数据作决定。

**[访问悦通 JoyTun.Net 官网，了解服务与注册方式](https://joytun.net/)**
