---
layout: default
title: "HTTP 429 Too Many Requests：别无限重试，先看 Retry-After"
description: "识别服务限流，遵守响应建议并为安全请求设置有限重试。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# HTTP 429 Too Many Requests：别无限重试，先看 Retry-After

浏览器或应用已经收到了 429，这就不是“连不上服务器”那么简单。服务正在拒绝过多的请求，盲目每秒重试通常只会带来更多拒绝。

## 先读取响应，停止重复触发

在自己的测试 API 或允许访问的服务中检查响应状态和 Retry-After 头。该头可能是秒数，也可能是 HTTP 日期。比如 120 意味着等至少 120 秒再尝试；若是时间戳，还需考虑设备时钟是否准确。

## 在自己应用里控制重试

对安全可重复的读取操作，有限指数退避加适当随机抖动是常见选择；有 Retry-After 时至少尊重服务的等待要求。如果时间超过当前会话可等待范围，停止自动请求让用户稍后继续。支付、写入、创建订单等请求不可随意自动重放，应采用服务明确支持的幂等方案。

同时检查是否页面重复发起请求、多个组件轮询或后台任务过多。不要轮换账号、IP 或身份来逃避配额限制。

参考：[HTTP 429](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/429)、[Retry-After](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Retry-After)。
