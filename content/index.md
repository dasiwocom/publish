---
title: Publish
description: 参考 Quartz 构建思路、使用 Obsidian Publish 样式的静态站点构建工具
permalink: /
aliases:
  - 首页
  - Home
tags:
  - publish
  - 文档
---

# Publish

> [!note] 这是什么
> Publish 把 `content/` 里的 Obsidian 风格 Markdown 编译成**纯静态站点**：没有后端、没有运行时依赖，产出物是一堆 HTML、CSS 和 JS 数据文件。界面沿用 Obsidian Publish 帮助站的排版与交互。

它参考 [Quartz](https://quartz.jzhao.xyz/) 的构建思路，但去掉了 Quartz 自带的插件体系、加密页、Explorer、Canvas、Bases 等功能。核心只有三件事：**把文章正确构建出来**、**全站搜索**、**干净 URL**。 ^intro

## 这次更新了什么

- 文档从 13 篇扩充到 30 篇左右，并整理成**真正的多级文件夹**（见下）。
- 关系图谱补齐了**孤立节点**：没有双链的笔记也会作为小点出现。详见 [[关系图谱]]。
- 目录树按 Obsidian Publish 官方样式重新对齐：每一项自带 1px 层级线，逐层缩进 18px，可折叠到任意深度。
- **移除了 favicon 与 Obsidian logo**，浏览器标签页不再显示任何站点图标。

## 多目录展示

```text
content/
├── index.md                      首页（本页）
├── 功能/                         ← 第 1 层
│   ├── index.md                  功能总览（文件夹名可点）
│   ├── 搜索.md
│   ├── 样式与主题.md
│   ├── 图谱/                     ← 第 2 层
│   │   ├── index.md
│   │   ├── 关系图谱.md
│   │   └── 悬停预览.md
│   └── 语法/                     ← 第 2 层
│       ├── index.md
│       ├── 基础/                 ← 第 3 层
│       │   ├── index.md
│       │   ├── 标题与段落.md
│       │   └── 列表与任务.md
│       ├── 扩展/                 ← 第 3 层
│       │   ├── index.md
│       │   ├── Callout 标注块.md
│       │   ├── 表格与脚注.md
│       │   ├── 数学公式.md
│       │   └── 代码高亮.md
│       └── 链接/                 ← 第 3 层
│           ├── index.md
│           ├── 双链与别名.md
│           └── 嵌入与块引用.md
├── 参考/                         ← 第 1 层
│   ├── index.md
│   ├── Callout.md / Frontmatter.md / LaTeX.md …
├── 指南/                         ← 第 1 层
│   ├── index.md
│   ├── 快速开始.md / 配置.md / 命令行.md
└── 路线图.md
```

左侧导航里可以展开到 **功能 → 语法 → 扩展 → 数学公式** 共四层：点三角箭头折叠/展开，点文件夹名进入该层的 `index.md`。这就是 Quartz 风格的文件夹规则，详见 [[功能]]、[[语法]] 与 [[扩展]]。

> [!tip]- 文件夹规则速记
> - 每个文件夹的 `index.md` 不生成单独的导航条目，而是**折叠进文件夹节点**。
> - 文件夹 `index.md` 的 `permalink` 是该层 URL 前缀；普通文件的 `permalink` 只改自己的末段。
> - 根 `index.md` 的 `permalink: /` 就是站点首页。

## 语法速查

| 写法 | 效果 | 详细文档 |
| --- | --- | --- |
| `[[双链]]` | 站内链接，支持别名/标题/块 | [[双链与别名]] |
| `![[嵌入]]` | 笔记嵌入或图片 | [[嵌入与块引用]] |
| `> [!note]` | Callout，可折叠 | [[Callout 标注块]] |
| `- [ ]` / `- [x]` | 任务列表 | [[列表与任务]] |
| `==高亮==`、`%%注释%%` | 行内标记 | [[标题与段落]] |
| `#标签` | 标签 | [[Frontmatter]] |
| `$E=mc^2` | KaTeX 公式 | [[数学公式]] |
| 围栏代码块 | 语法高亮 | [[代码高亮]] |
| 表格、脚注 | GFM | [[表格与脚注]] |

## 与 Quartz 的区别

> [!tip]- 点开看差异
> - `permalink` 在 Quartz 里生成跳转页；在 Publish 里**直接就是输出 URL**，不做跳转。
> - 中文文件名与 URL 解耦：文件名可以全是中文，URL 由 `permalink` 决定。
> - 不生成 alias 跳转页、加密页、Explorer、Canvas、Bases、评论和 OG 图片。
> - 顶栏语言切换已删除，其余配色、字体、导航、搜索框与参考站一致。

Publish 支持行内公式 $E = mc^2$，也支持 ==行内高亮== 与 %%这段不会出现在页面上%%。 #publish

## 当前进度

- [x] 文章构建（Obsidian 语法全覆盖）
- [x] 全站静态搜索、permalink 作为 URL
- [x] 关系图谱（含孤立节点）、hover 预览、多级目录
- [x] 主题切换、移动端抽屉、无刷新切页
- [ ] 反链面板、标签页、全文图谱筛选

更多信息见 [[搜索]]、[[关系图谱]]、[[样式与主题]] 与 [[路线图]]。脚注示例见[^fn]。

[^fn]: 脚注由 remark-gfm 解析，渲染在页面底部。

```yaml
# 代码块里的 [[双链]] 不会被解析，这是字面量
siteName: Publish
permalink: reference/frontmatter
```
