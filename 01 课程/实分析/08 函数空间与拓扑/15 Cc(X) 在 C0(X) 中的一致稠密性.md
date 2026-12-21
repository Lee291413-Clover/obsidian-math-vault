---
tags:
- math
- 实分析
- 类型/命题
- 细讲
顺序: 241
出处: 实分析.docx
原稿段: 1391–1397
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## 命题

**Proposition:**  $X$ is LCH with uniform metric $\rho$ $\Rightarrow\overline{C_{c}(X)}=C_{0}(X)$

## 直观理解

在 $\mathbb R$ 上作图观察 $e^{-|x|}$：当容许误差为 $1/n$ 时，只需在 $[-\log n,\log n]$ 上保留原值；区间外部的原函数本就小于 $1/n$，哪怕乘上一个逐渐降至零的截断因子，误差也不会超标。

## proof

**Step 1**

$\{f_{n}\}\subset C_{c}(X)$ , $f_{n}\rightrightarrows f\in C(X)$ , $\forall\varepsilon>0$ $\exists n$ such that $\rho(f_{n},f)<\varepsilon$

then $|f(x)|<\varepsilon$ if $x\notin\sup p(f_{n})\Rightarrow f\in C_{0}(X)$

> [!note]- Remark
> 由一致误差小于 $\varepsilon$ 可知 $\{|f|\ge\varepsilon\}\subseteq\operatorname{supp} f_n$；又因一致极限 $f$ 连续，左侧是紧集 $\operatorname{supp} f_n$ 中的闭子集，因而必紧。

**Step 2**

Conversely if $f\in C_{0}(X)$ ,let $K_{n}=\{x:|f(x)|\ge n^{-1}\}$ ,then $K_{n}$ is compact,use Urysohn Lemma

$\exists g_{n}\in C_{c}(X)$ with $0\le g_{n}\le1$ and $g(K_{n})=\{1\}$ ,let $f_{n}=g_{n}f\Rightarrow f_{n}\in C_{c}(X)$ and

> [!note]- Remark
> 这里原稿的 $g(K_n)$ 实指 $g_n(K_n)$。直接乘以示性函数 $\mathbf1_{K_n}$ 虽也能满足误差估计，却会在边界处破坏连续性；借助 $g_n$ 才能保证截断后的函数依然连续。

**Step 3**

$\rho(f_{n},f)\le n^{-1}\to0$ ,thus $f_{n}\mathop{\to}\limits^{\rho}f$

> [!note]- Remark
> $$
> \begin{aligned}&|f(x)-f_n(x)|\\&\quad =\begin{cases}0,&x\in K_n,\\ |f(x)|\,|1-g_n(x)|\le1/n,&x\notin K_n.\end{cases}\end{aligned}
> $$

## 证明的直观思路

把函数在一个大紧集外直接截为零，边界上可能失去连续性。要在保留主要函数值的同时连续过渡到零，就要把截断位置选在函数本来已经很小的地方。

正向先选一个足够接近极限的 $C_c$ 函数，用它的紧支集包住极限函数的大值集合；反向则按误差要求反推必须保留原值的紧集，再借助[[11 局部紧空间的截断函数|局部紧空间的截断函数]]构造连续截断。

## 复盘

**为什么不先选一列递增的紧集？** 一般的局部紧空间未必是 $\sigma$ 紧的（例如不可数离散空间的紧集全是有限集）。这里只需覆盖 $\{f\ne0\}=\bigcup_n K_n$，这一可数紧集族直接由 $f$ 自身确定，完全无须覆盖整个 $X$。

**稠密性还说明了什么？** 由[[04 有界连续函数空间的一致完备性|有界连续函数空间的一致完备性]]可知，$C_0(X)$ 作为闭子空间是完备的，因此它恰好是 $C_c(X)$ 关于一致范数的完备化；而开头的例子 $e^{-|x|}$ 正说明 $C_c(\mathbb R)$ 自身并不完备。

## 应用和例子

**练习**

常函数 $1$ 到 $C_c(\mathbb R)$ 的一致距离是多少？

> [!question]- 提示
> 固定一个紧支集函数，先只看它的支集外。

> [!tip]- 答案
> 距离是 $1$。对任意 $h\in C_c(\mathbb R)$，支集外 $|1-h|=1$，故距离至少为 $1$。取 $h=0$ 即达到。

---
[[14 紧支撑与无穷远消失|上一页]]　·　[[实分析导读|实分析目录]]　·　[[16 有向集与网的五个例子|下一页]]
