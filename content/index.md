---
title: Publish
description: 参考 Quartz、使用 Obsidian Publish 样式的静态站点构建工具
permalink: /
aliases:
  - 首页
  - Home
tags:
  - publish
---

# Publish

> [!note] 这是什么
> Publish 是一个**静态站点构建工具**：把 `content/` 里的 Obsidian 风格 Markdown 编译成纯静态 HTML，界面沿用 Obsidian Publish 帮助站的样式。

它参考了 [Quartz](https://quartz.jzhao.xyz/) 的构建思路，但不带 Quartz 的插件体系、加密页面、图谱等额外功能。第一阶段的目标只有两个：**文章构建**与**搜索**。 ^intro

## 开始使用

- [[快速开始]] —— 安装、目录结构与第一次构建
- [[配置]] —— `publish.config.yaml` 全部字段
- [[命令行]] —— `build` / `serve` 命令

## 语法支持

| 主题 | 说明 |
| --- | --- |
| [[Markdown 基础]] | 标题、列表、表格、脚注、高亮、注释 |
| [[双链]] | `[[内部链接]]`、别名、块引用、嵌入 |
| [[Callout]] | `> [!note]` 等全部标注块 |
| [[LaTeX]] | 行内与块级公式，KaTeX 渲染 |
| [[任务列表]] | `- [ ]` / `- [x]` |
| [[Frontmatter]] | 特别是 **permalink 直接决定 URL** |

## 与 Quartz 的区别

> [!tip]- 点开看差异
> - `permalink` 在 Quartz 里会生成一个跳转页；在 Publish 里它**就是输出 URL**。
> - 不生成 alias 跳转、加密页、Explorer、Graph、Canvas、Bases、评论、OG 图片等。
> - 顶部栏的**语言切换已删除**，其余配色、字体、导航、搜索框样式与扒下来的站点一致。

Publish 支持行内公式，例如质能方程 $E = mc^2$，也支持 ==行内高亮== 与 %%被隐藏的注释%%。 #publish

## 当前进度

- [x] 文章构建（Obsidian 语法全覆盖）
- [x] 全站静态搜索
- [x] permalink 作为 URL
- [ ] 图谱视图、反链、标签页（第二阶段）

更多信息见 [[搜索]]、[[样式与主题]] 与 [[路线图]]。脚注示例见[^fn]。

[^fn]: 脚注内容会在页面底部渲染。

---

![[publish-logo.png|96]]

```yaml
# 代码块里的 [[双链]] 不会被解析，这是字面量
siteName: Publish
permalink: reference/frontmatter
```
