---
title: Frontmatter
description: YAML 属性，以及 permalink 如何直接成为输出 URL
permalink: reference/frontmatter
aliases:
  - 属性
  - YAML
tags:
  - 参考
  - permalink
---

# Frontmatter

文档开头用 `---` 包裹的 YAML 块提供元数据。 ^fm-top

| 字段 | 作用 |
| --- | --- |
| `title` | 页面标题、导航文字、搜索结果标题 |
| `permalink` | **构建后的 URL 路径** |
| `aliases` | 别名，可被 [[双链]] 命中 |
| `description` | 搜索结果摘要 |
| `tags` | 标签列表 |
| `draft` | 为 `true` 时不构建 |

## permalink 规则

> [!important] 与 Quartz 的关键区别
> Quartz 把 `permalink` 当成 alias，生成一个跳转到真实页面的重定向页。Publish 直接把它当作**输出路径**，不生成任何跳转页。

```yaml
---
title: 双链
permalink: reference/wikilinks
---
```

上面这篇构建后就是 `public/reference/wikilinks/index.html`，访问地址为 `/reference/wikilinks`。

| frontmatter | 输出文件 | URL |
| --- | --- | --- |
| `permalink: /` | `public/index.html` | `/` |
| `permalink: guide/getting-started` | `public/guide/getting-started/index.html` | `/guide/getting-started` |
| `permalink: reference/frontmatter` | `public/reference/frontmatter/index.html` | `/reference/frontmatter` |
| 未填写 | 按相对路径生成 | 相对路径 |

> [!note]- 文件名与 URL 解耦
> 本项目的源文件叫 `参考/双链.md`（中文路径），但 URL 是 `reference/wikilinks`。这正是 permalink 的用途：文件名随便改，公开链接保持稳定。

## 示例

```yaml
---
title: 快速开始
description: 安装与第一次构建
permalink: guide/getting-started
aliases:
  - 安装
tags:
  - 指南
draft: false
---
```

别名 `安装` 也能作为双链目标：`[[安装]]` → [[安装]]。

配置站点级字段见 [[配置]]，双链解析优先级见 [[双链]]。
