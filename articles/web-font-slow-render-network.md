---
layout: default
title: "网页文字一开始空白，后来突然出现？检查 Web Font 加载"
description: "用 Chrome DevTools 识别字体下载耗时、渲染延迟和 font-display 策略。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# 网页文字一开始空白，后来突然出现？检查 Web Font 加载

CSS 里引用的字体文件加载慢，页面可能出现一段时间看不到文字、换字体或布局跳变。这与页面主 HTML 下载慢是不同问题。

## 先定位资源

Chrome DevTools Network 选择 Font 过滤器，在开发环境以相同缓存条件刷新，观察字体请求的状态、大小、Waterfall 和关联 CSS。若 HTTP 响应正常但页面文字仍空白，检查 CSS 中的 @font-face 定义及 font-display。应用于自己的网页时，可考虑：

```css
@font-face {
  font-family: MySiteFont;
  src: url('/fonts/site.woff2') format('woff2');
  font-display: swap;
}
```

其中路径应替换成你合法拥有可托管权的字体文件，不下载或复制未经授权的字体。swap 允许先使用备用字体再切换，可能引起布局变化；应测试不同设备及字号是否稳定，不一律预加载所有字体。

持续观察首屏展示、LCP、CLS 和可读性，而不是只追求一次跑分。参考 [web.dev 字体优化](https://web.dev/articles/font-best-practices)。另见 [LCP 图片加载](https://docs.joytun.net/web-performance-guide/articles/lcp-hero-image-lazy-loading.html) 和 [Lighthouse 与现场数据](https://docs.joytun.net/web-performance-guide/articles/lighthouse-vs-crux-field-data.html)。
