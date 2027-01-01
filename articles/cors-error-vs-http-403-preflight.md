---
layout: default
title: "前端 CORS 报错和 HTTP 403 区别在哪？用 DevTools 检查预检"
description: "区分浏览器安全策略、服务器拒绝请求与实际连接失败。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# 前端 CORS 报错和 HTTP 403 区别在哪？用 DevTools 检查预检

前端联调时经常遇到：Console 里红色 CORS error，但后端同事用 curl 请求却能拿到数据。浏览器和命令行的安全策略不完全一样，不能用 curl 正常这一点推断浏览器肯定也能读取响应。

## 打开 Network，而不是只看 Console

检查真正的 API 请求以及前面的 OPTIONS 请求（若有预检）。重点看请求的 Origin、实际响应状态码，以及 Access-Control-Allow-Origin 等响应头。

- 预检失败：查看服务端或网关是否为允许的来源配置了预检响应。
- 实际响应 403：通常是服务器或网关拒绝访问，仍需检查访问控制及鉴权。
- 请求没有收到 HTTP 响应：可能是 DNS、TCP/TLS、网络超时等，CORS 报错有时只是表象。

在你有权调试的 API 上，可用 curl 做一次预检式观察：

```bash
curl -i -X OPTIONS 'https://api.example.com/resource' -H 'Origin: https://app.example.com' -H 'Access-Control-Request-Method: GET'
```

使用你自己实际的地址替换示例。响应头是否正确只能结合具体业务判断。不要关闭浏览器安全检查或把允许来源全改成 * 来处理带凭据的跨域请求；那不是真正的上线方案。

如果确认问题是网络链路而非 CORS 配置，可从网络排错专题开始查：[网络排错笔记](https://github.com/joytuner/network-troubleshooting)。

参考：[MDN CORS 指南](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)、[CORS 连接错误](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS/Errors/CORSDidNotSucceed)。
