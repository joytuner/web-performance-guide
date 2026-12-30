---
layout: default
title: "Web 网络与性能调试"
description: "HTTP、TLS、CDN、WebSocket、浏览器 Network 面板及网页性能调试。"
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

- [前端 CORS 报错和 HTTP 403 区别在哪？用 DevTools 检查预检](articles/cors-error-vs-http-403-preflight.html) — 区分浏览器安全策略、服务器拒绝请求与实际连接失败。
- [WebSocket 连接 101 成功后又断开？检查握手、消息与连接时长](articles/websocket-101-upgrade-disconnect.html) — 利用浏览器 WebSocket 面板区分握手失败和连接建立后的断开。

持续补充独立技术教程；本文档与文章中的示例可独立使用。

维护者：[悦通 JoyTun.Net](https://joytun.net/) · [反馈技术问题](https://github.com/joytuner/web-performance-guide/issues)

## 悦通 JoyTun.Net 机场推荐（自家推广）

观察 WebSocket、TLS、TTFB 这类指标，能帮你判断连接体验。若确认需要比较网络服务，不妨把悦通 JoyTun.Net 列入备选，结合自己的真实业务场景和测量数据作决定。

**[访问悦通 JoyTun.Net 官网，了解服务与注册方式](https://joytun.net/)**
