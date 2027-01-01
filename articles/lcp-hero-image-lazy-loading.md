---
layout: default
title: "首屏 LCP 很慢？先别给第一张大图加 loading=lazy"
description: "从关键图片的发现时间、加载时间和渲染延迟拆解首屏慢。"
date: 2027-01-01
last_modified_at: 2027-01-01
---

# 首屏 LCP 很慢？先别给第一张大图加 loading=lazy

网页性能优化时很容易把所有图片都加 loading="lazy"。对于屏幕下方图片通常合适，但首屏最大内容元素如果恰好是头图，延迟加载反而可能让它更晚显示。

## 确认真实 LCP 元素

在 Chrome DevTools 的 Performance 面板录制一次加载，定位 LCP 标记，观察实际对应元素。打开 Network 看图片什么时候发起请求，是否需等待 JavaScript 才能发现，以及下载结束后是否有长时间渲染等待。

## 改动与复测

若是首屏图片，优先让浏览器通过正常 HTML 早期发现，使用合适的 srcset/sizes 或优化实际编码尺寸，不对它使用懒加载。仅对确实关键的图片考虑 fetchpriority="high"，别所有资源都设高优先级。其它屏幕下图片仍可延迟加载。

在同一网络模拟和缓存状态下重复测量；如果图片下载早已结束但 LCP 仍慢，转向 CSS、脚本与主线程阻塞问题，别继续盲目压缩图片。

## 参考与延伸

- [官方文档或技术标准](https://web.dev/articles/optimize-lcp)
- [Lighthouse 跑分和真实用户体验不一致？实验室与现场数据怎么用](https://joytuner.github.io/web-performance-guide/articles/lighthouse-vs-crux-field-data.html)
