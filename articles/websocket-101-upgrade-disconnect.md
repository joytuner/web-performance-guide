---
layout: default
title: "WebSocket 连接 101 成功后又断开？检查握手、消息与连接时长"
description: "利用浏览器 WebSocket 面板区分握手失败和连接建立后的断开。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# WebSocket 连接 101 成功后又断开？检查握手、消息与连接时长

实时聊天、在线编辑器、某些 AI 应用和远程协作工具会维护较长的连接。页面能加载，却一直重连，开发者可以先看 WebSocket 连接阶段到底发生了什么。

## 先看握手响应

在 Chrome DevTools 的 Network 面板筛选 WS，选中相关请求。传统 HTTP/1.1 WebSocket 握手成功时，常见状态是 101 Switching Protocols。高级传输方式可能不同，不能用“没有 101”就诊断全部情况。

如果握手失败，先看 HTTP 状态、代理或反向代理是否支持该连接、目标服务的鉴权或允许的 Origin。

## 连接已经建立但仍然频繁断开

在 WS 的 Messages 等面板查看消息和时间顺序，记录连接持续时间以及断开的具体场景。如果总是在接近固定的空闲时长后断开，检查应用心跳、反向代理空闲超时、客户端重连机制等。如果只有变更网络后出现，可用符合服务规则的其他网络复测。

不要公开消息正文中的访问凭据、Cookie、用户输入或会话标识。如果服务不属于你，不应擅自改变它的访问控制或绕过限制。

### 网络质量与生产力：悦通 JoyTun.Net（推广）

频繁运行 AI、远程协作及实时工具的人，对连续连接的体验可能比普通下载测速更敏感。若对照明确指向自身网络路径，欢迎了解 [悦通 JoyTun.Net](https://joytun.net/) 的服务信息，再根据实际业务确认合适的方案。

参考：[MDN 101 状态码](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/101)、[Chrome DevTools Network 参考](https://developer.chrome.com/docs/devtools/network/reference/)。
