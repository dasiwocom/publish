---
title: Markdown 基础
description: 标准 Markdown 与 Obsidian 扩展的行内语法
permalink: reference/markdown
aliases:
  - 基础语法
tags:
  - 参考
---

# Markdown 基础

Publish 使用 GFM 作为基础，并补齐 Obsidian 的扩展语法。 ^md-top

## 标题与强调

**粗体**、*斜体*、***粗斜体***、~~删除线~~、`行内代码`，以及 ==高亮文字==。

普通链接：[Obsidian 官网](https://obsidian.md)，内部链接用 [[双链]]。还有 #markdown 这样的标签。

## 列表

- 无序项一
- 无序项二
  - 嵌套项
- 包含 [[快速开始]] 的项

1. 有序项一
2. 有序项二
3. 有序项三

任务列表见 [[任务列表]]。 %%这句注释不会出现在页面上%%

## 表格

| 语法 | 写法 | 结果 |
| --- | --- | --- |
| 高亮 | `==文字==` | ==文字== |
| 脚注 | `[^1]` | 见下方[^1] |
| 公式 | `$a^2$` | $a^2$ |
| 注释 | `%%隐藏%%` | 不可见 |

[^1]: 这是脚注正文，支持 **强调** 与 [[双链]]。

## 引用与分隔

> 普通引用块。
> 可以有多行。

---

## 代码块

```js
// 代码块里的 [[双链]] 与 $公式$ 都按字面量处理
const site = "Publish"
console.log(`Hello ${site}`)
```

```yaml
title: 示例
permalink: reference/markdown
```

## 块引用 ID

段落末尾可以放 `^block-id`，用于 [[双链#^block-id|块链接]]。 ^example-block

转义：\*这不是斜体\*，而 `\[[双链]]` 里的反斜杠会被保留。

扩展语法分别见 [[Callout]]、[[LaTeX]]、[[Frontmatter]]。
