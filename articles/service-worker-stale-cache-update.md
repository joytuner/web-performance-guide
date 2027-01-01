---
layout: default
title: "网页上线新版却还是旧页面？检查 Service Worker 缓存"
description: "通过 Chrome Application 和 Network 区分普通缓存与 Service Worker 旧版本。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# 网页上线新版却还是旧页面？检查 Service Worker 缓存

前端发布好了，同事新设备打开能看到新版，你自己的浏览器却还是旧按钮。HTTP 缓存是一种可能；注册了 Service Worker 的网页，还可能被旧 worker 或缓存策略控制。

## 先看证据，不急着清全部数据

打开 DevTools 的 Application → Service Workers，查看当前页面有没有被 worker 控制、是否有 waiting 的新版。在 Network 面板刷新页面，观察资源是否标明由 Service Worker 提供。关闭其他同站点标签再打开，可以帮助观察新版何时激活。

仅在自己有权限的测试站点，使用 Application 里的更新或 Bypass for network 选项做对照。清理该站点数据或注销 worker 可能删除离线内容并登出，不应作为首选。普通 Hard Reload 也不等同于完整清理所有 Service Worker 缓存。

## 开发者怎么减少旧版本冲突

让缓存名称具有版本标识，并在合适的 activate 流程删除仅属于本应用的过期缓存。确保旧客户端仍可获取它需要的构建资源，避免混用新旧前端文件。不要为了强制更新直接删除其他应用缓存。

参考：[Service Worker 生命周期与缓存](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers)、[Chrome Network 参考](https://developer.chrome.com/docs/devtools/network/reference/)。
