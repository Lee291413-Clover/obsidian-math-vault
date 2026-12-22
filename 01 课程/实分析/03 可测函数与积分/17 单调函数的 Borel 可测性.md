---
tags:
- math
- 实分析
- 类型/命题
- 细讲
顺序: 81
出处: 实分析.docx
原稿段: 490–493
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Proposition:**  $f:\mathbb{R}\to\mathbb{R}$ is monotone $\Rightarrow$ $f$ is Borel-measurable

## 直观理解

单调函数一旦越过某个高度 $a$，沿单调方向就不会再回落到 $a$ 以下。因此无论函数有多少跳跃点，“高于 $a$”这一条件在定义域上切出的集合总是一条完整的射线，至多只差一个端点。

## proof

**Step 1**

$E_{a}:=\{f>a\}$ ,suppose $f(x+\varepsilon)-f(x)\ge0$ ,thus $E_{\alpha}$ is right unbounded

> [!note]- Remark
> 严格来说，这里用的是向上封闭性：$x\in E_a$ 且 $y>x$ 蕴含 $y\in E_a$。仅仅“无上界”并不够，例如 $\mathbb N$ 无上界却不是射线。

**Step 2**

$E_{a}=(m,+\infty)$ or $[m,+\infty)$ where $m=\inf\{x:f>a\}$

> [!note]- Remark
> 当 $E_a$ 非空且不是全直线 $\mathbb R$ 时，$m=\inf E_a\in\mathbb R$；对任意 $x>m$，由下确界定义存在 $t\in E_a$ 满足 $m\le t<x$，由单调递增立得 $x\in E_a$，而端点 $m$ 是否属于 $E_a$ 取决于 $f(m)>a$ 是否成立。空集与 $\mathbb R$ 显然也是 Borel 集；若 $f$ 单调递减，对 $-f$ 套用上述结果即可。

> [!note]- Remark
> $$
> f\ \text{单调不减}\quad\Longrightarrow\quad\{x:f(x)>a\}\in\{\varnothing,\mathbb R,(c,\infty),[c,\infty)\}\quad\text{（非平凡时取阈值 }c\text{）}.
> $$

## 证明的直观思路

采用[[08 扩展实值函数的可测性判别|半直线生成族]]检验 Borel 可测性：对任意实数 $a$，确定集合 $\{f>a\}$ 的下确界 $m$，证明它只能是开射线、闭射线、空集或全直线，从而必定属于 $\mathcal B_{\mathbb R}$。

## 复盘

单调性允许跳跃，却限制了水平集的形状。无论端点取不取到，半直线的原像都是 Borel 集。这里没有用到连续性，也无须逐个寻找间断点。

## 应用和例子

以阶跃函数 $f=\mathbf1_{[0,\infty)}$ 为例，$\{f>1/2\}=[0,\infty)$；若改为 $\mathbf1_{(0,\infty)}$，则少了一个端点 $0$。单个端点的去留不影响集合的 Borel 可测性，但在含有原子的测度下会直接改变测度值。

例如对集中在原点的 Dirac 测度 $\delta_0$，前一个集合的测度为 $1$，后一个为 $0$。因此在处理[[01 分布函数与区间增量|分布函数的跳跃]]时，仍必须严格区分 $P(X\ge a)$ 与 $P(X>a)$。

---
[[16 几乎处处修改与可测版本|上一页]]　·　[[实分析导读|实分析目录]]　·　[[18 单调映射与可测性的陷阱|下一页]]
