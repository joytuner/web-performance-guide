---
layout: default
title: "Lighthouse 跑分和真实用户体验不一致？实验室与现场数据怎么用"
description: "分别使用开发复现和实际用户指标，不用单次跑分代表全部用户。"
date: 2027-01-01
last_modified_at: 2027-01-01
---

# Lighthouse 跑分和真实用户体验不一致？实验室与现场数据怎么用

Lighthouse 跑到 95 分，不说明每个真实用户打开网页都是一样快。实验室测量使用特定设备、网络和负载条件；现场数据汇总真实访问环境，可能包含低端设备、复杂缓存或不同地区连接。

## 两种数据的分工

- Lab：适合本地改动前后复测，找出具体的阻塞资源。
- Field：适合了解真实访客分布和长期趋势，但小站可能因样本不足没有结果。

在 Chrome 用相同条件跑三次并记录中位数、具体 LCP 元素与请求时序。再检查现场数据的统计时间范围和设备类别。如果实验室正常但实际访客慢，排查实际接入地区、缓存和首屏内容是否不同。

个人访问的网络问题与网站服务器性能不同。若仅自己设备访问异常，先通过同目标与另一网络做对照。需要比较个人网络服务时，可以看看本站维护者的自家推广 [悦通 JoyTun.Net](https://joytun.net/)，但不应把第三方工具的网页跑分当任何网络产品的保证。

## 参考与延伸

- [官方文档或技术标准](https://web.dev/articles/optimize-vitals-lighthouse)
- [网站请求返回 304 Not Modified 是错误吗？理解 ETag 条件请求](https://joytuner.github.io/web-performance-guide/articles/http-etag-304-cache.html)
