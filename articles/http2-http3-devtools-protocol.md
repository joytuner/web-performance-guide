---
layout: default
title: "Chrome Network 如何看 HTTP/2 还是 HTTP/3？协议协商不等于网速"
description: "使用 DevTools Protocol 和 Timing 查看实际协议、失败请求及页面体验。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# Chrome Network 如何看 HTTP/2 还是 HTTP/3？协议协商不等于网速

浏览器访问网站时，HTTP/3 可能用 QUIC，HTTP/2 通常通过 TLS/TCP。页面会选择实际可用的协议；不能因为服务器支持 HTTP/3，就认为每次请求必然使用它。

## 在 Chrome 中查看

打开自己的公开网页，按开发者工具快捷键进入 Network，刷新页面。右键请求表的列标题，启用 Protocol 列，查看 h2、h3 或 http/1.1。点击某个请求再看 Timing，记录相同页面在相似缓存条件和网络稳定状态下的首次及重复访问。

如果主文档是 h3 但某个资源来自另一个域名使用 h2，这并不矛盾。协议协商、CDN 节点、服务器配置和网络路径都可能不同。不通过强制浏览器参数或改动管理策略来追求 h3；消费者仅需关注正常页面是否工作。

对于自己的服务器，可检查 CDN 和 Web 服务协议支持，先在测试环境验证再部署。参考 [Chrome Network 参考](https://developer.chrome.com/docs/devtools/network/reference/)。相关 [WebSocket 建连后断开](https://docs.joytun.net/web-performance-guide/articles/websocket-101-upgrade-disconnect.html) 与 [网页性能区分](https://docs.joytun.net/web-performance-guide/articles/web-speed-network-or-server-tools.html)。
