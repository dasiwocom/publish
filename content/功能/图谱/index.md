---
title: 图谱
description: 图形化浏览：关系图谱与悬停预览
permalink: graph
aliases:
  - 图谱总览
tags:
  - 功能
  - 图谱
---

# 图谱

图谱层包含两篇文档。两个功能共用构建期生成的 `data/graph.js` 与 `data/previews.js`。

- [[关系图谱]] —— 节点、连线、孤立点与交互
- [[悬停预览]] —— 内链浮层与滚动

> [!note] 为什么单独成层
> 图谱与预览都是「在文章之外看懂文章之间关系」的能力，所以从功能里再往下拆一层，正好用来演示三级目录。

```js
// 构建期数据结构（示意）
window.__GRAPH__ = { nodes: {}, links: [], slugs: {}, globalPositions: {} }
window.__PB_PREVIEWS__ = {}
```
