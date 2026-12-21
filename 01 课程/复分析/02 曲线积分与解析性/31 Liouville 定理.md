---
tags:
- math
- 复分析
- 类型/定理
- 细讲
aliases:
- 刘维尔定理
顺序: 46
出处: 复分析.docx
原稿段: 207–210
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## 命题

Liouville’s Theorem: $\forall$ bounded entire $f\equiv C$ ,equivalently $f\ne C\Rightarrow f$ is unbounded

这里的有界要求同一个 $M<\infty$ 对所有 $z\in\mathbb C$ 都满足 $|f(z)|\le M$。

$\sin x$ 在实轴上有界，却有 $\sin(iy)=i\sinh y$，沿虚轴无界。只在一条直线有界不足以控制整个积分圆周。

## proof

**Step 1**

$$
{f'}(z)=\frac{1}{2\pi i}\oint_{|\zeta-z|=r}\frac{f(\zeta)}{(\zeta-z)^{2}}d\zeta
$$

> [!note]- Remark
> 这是[[27 Cauchy 高阶导数公式|Cauchy 高阶导数公式]]取 $n=1$，并把求导点选作圆心。

**Step 2**

$|{f'}(z)|\le\frac{1}{2\pi}2\pi r\frac{C}{r^{2}}=\frac{C}{r}\to0$ as $r\to\infty$

> [!note]- Remark
> 不等式左端与 $r$ 无关，右端随 $r\to\infty$ 趋于零，故 $f'(z)=0$。由于 $z\in\mathbb C$ 任意且复平面连通，从而 $f$ 恒为常数。

## 证明的直观思路

固定一个点，估计这个点的导数。整函数允许积分圆周任意大，全局有界又让分子的上界与半径无关。只要让半径增大，导数的上界就能任意小。

## 复盘

在一个固定的圆上，Cauchy 估计只能说明导数有界。决定性的是左端的点始终固定，而右端的半径可以任意增大。只要 $M(r)=o(r)$，同样的论证就足以推出整函数为常数。

## 补充

### 用半径消去高阶项

一阶导数的上界是 $M_r/r$。即便 $M_r$ 随 $r$ 增长，只要它是次线性的（即 $M_r=o(r)$），同样的论证依然有效：对任意固定 $z$，圆周 $|\zeta-z|=r$ 含于闭圆盘 $\overline B(0,r+|z|)$ 中，由[[08 最大模原理|最大模原理]]（或直接取圆盘上的最大模），$|f'(z)|\le M_{r+|z|}/r\to 0$。

> [!tip]- 推广 · 增长至多为多项式
> 若 $|f(z)|\le C(1+|z|^m)$，$m$ 是非负整数，由 [[28 Cauchy 估计|Cauchy 估计]] 得 $|f^{(k)}(0)|/k!\le C(1+r^m)/r^k$。令 $r\to\infty$，所有 $k>m$ 的系数都消失，所以 $f$ 是次数至多为 $m$ 的多项式。这也解释了[[25 Riemann 球面上的亚纯函数即有理函数|Riemann 球面上的亚纯函数即有理函数]]的最后一步。

---
[[30 整函数|上一页]]　·　[[复分析导读|复分析目录]]　·　[[32 代数基本定理|下一页]]
