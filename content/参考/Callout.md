---
title: Callout
description: Obsidian 标注块的全类型与折叠语法
permalink: reference/callouts
aliases:
  - 标注块
  - 提示框
---

# Callout

写法是 `> [!类型][+-] 标题`，`+` 默认展开、`-` 默认折叠。 ^callout-top

> [!note] Note
> 普通提示。

> [!info] Info
> 补充信息。

> [!tip] Tip
> 小技巧。

> [!hint] Hint
> 暗示。

> [!important] Important
> 重要内容。

> [!warning] Warning
> 警告。

> [!danger] Danger
> 危险操作。

> [!error] Error
> 错误。

> [!success] Success
> 成功。

> [!failure] Failure
> 失败。

> [!bug] Bug
> 缺陷。

> [!example] Example
> 示例。

> [!question] Question
> 问题。

> [!faq] FAQ
> 常见问答。

> [!quote] Quote
> 引述。

> [!abstract] Abstract
> 摘要。

> [!summary] Summary
> 总结。

> [!todo] Todo
> 待办事项。

> [!done] Done
> 已完成。

> [!compatibility] Compatibility
> 兼容性说明。

## 折叠

> [!tip]- 默认折叠（点开）
> 内容藏起来了。

> [!warning]+ 默认展开（可收起）
> 内容默认可见。

## 标题留空与多行

> [!info]
> 没有标题时使用类型名作为标题。
>
> 支持多段内容、==高亮== 与 [[双链]]。

## 嵌套

> [!question] 可以嵌套吗？
> 可以。
> > [!note] 内层
> > 这是嵌套的 callout。

自定义别名同样支持：`> [!check]`、`> [!help]`、`> [!caution]` 会映射到已有配色。

其它语法见 [[Markdown 基础]] 与 [[任务列表]]。
