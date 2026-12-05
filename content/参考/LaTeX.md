---
title: LaTeX
description: 行内与块级数学公式，构建期用 KaTeX 渲染
permalink: reference/latex
aliases:
  - 数学公式
  - Math
tags:
  - 参考
---

# LaTeX

公式在**构建时**由 KaTeX 编译成 HTML，页面无需加载任何运行时脚本。 ^latex-top

## 行内公式

勾股定理 $a^2 + b^2 = c^2$，欧拉恒等式 $e^{i\pi} + 1 = 0$，以及 $\kappa_r$、$h_D = f \sin\kappa_r$ 这类变量。

## 块级公式

$$
\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}
$$

$$
\begin{aligned}
f(x) &= \sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!}(x-a)^n \\
     &= f(a) + f'(a)(x-a) + \frac{f''(a)}{2}(x-a)^2 + \cdots
\end{aligned}
$$

多行环境：

$$
\begin{cases}
  1 & x > 0 \\
  0 & x = 0 \\
 -1 & x < 0
\end{cases}
$$

> [!tip] 分隔符
> 行内用单个 `$...$`，块级用 `$$...$$`。代码块里的 `$` 不会被当作公式。

```tex
% 代码块中的公式是字面量
$E = mc^2$
$$\nabla \cdot \mathbf{E} = \frac{\rho}{\varepsilon_0}$$
```

矩阵与希腊字母：$\alpha, \beta, \gamma, \Omega$，$\begin{pmatrix}1&0\\0&1\end{pmatrix}$。

返回 [[Markdown 基础]] 或查看 [[Frontmatter]]。
