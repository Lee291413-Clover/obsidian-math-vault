---
tags:
- math
- 复分析
- 类型/定理
- 细讲
顺序: 124
出处: 复分析.docx
原稿段: 413–421
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## theorem

Laurent Decomposition:analytic $f$ defined on $A:=\{z\in\mathbb{C}:0\le r<|z|<R\le\infty\}$

then $f(z)=g(z)+h(1/z)$ ,analytic $g:U_{R}(0)\to\mathbb{C}$ ,analytic $h:U_{1/r}(0)\to\mathbb{C}$

if $h(0)=0$ ,the decomposition is unique

约定 $r=0$ 时将 $1/r$ 读作无穷。

## 直观理解

其中 $g(z)$ 可以向内延拓到原点，$h(1/z)$ 可以向外延拓到无穷远。例如 $z^2+3+1/z$ 可分解为 $g(z)=z^2+3$ 与 $h(w)=w$；若不要求 $h(0)=0$，常数 $3$ 便可以任意分摊到两边。

## proof

**Step 1**

uniqueness:assume $f(z)=g_{1}(z)+h_{1}(1/z)=g_{2}(z)+h_{2}(1/z)$

let $g:=g_{1}+g_{2}$ , $h:=h_{1}+h_{2}$ ,then $g(z)=-h(1/z)$ on $A$ ,by analytic continuation

> [!note]- Remark
> 原稿此处笔误写成了加号，应取两份分解之差 $g=g_1-g_2$ 与 $h=h_1-h_2$，才能由 $g_1(z)+h_1(1/z)=g_2(z)+h_2(1/z)$ 推出 $g(z)=-h(1/z)$。

**Step 2**

$\exists$ an entire function 

$$
H(z):=\left\{\begin{aligned}&g(z),|z|<R\\&-h(1/z),|z|>r\end{aligned}\right.\text{,}
$$

$g(z)|_{A}=-h(1/z)|_{A}$

> [!note]- Remark
> 两个开集 $|z|<R$ 与 $|z|>r$ 的并集覆盖整个复平面，交集恰好是原圆环 $A$；两段表达式在交集上完全一致，因此在复平面每一点的邻域内皆为全纯函数。

**Step 3**

$h_{1}(0)=h_{2}(0)=0\Rightarrow h(0)=0$ ,thus $\mathop{\lim}\limits_{|z|\to\infty}H(z)=0\Rightarrow|H(z)|\le M<\infty$

$H\equiv0$ by Liouville’s Theorem, $\Rightarrow g\equiv0\equiv h$ , $g_{1}=g_{2}$ , $h_{1}=h_{2}$

> [!note]- Remark
> 由 $\lim_{|z|\to\infty}H(z)=0$ 知 $H$ 在某个大圆盘外部有界，在剩余的紧闭圆盘上由连续性也有界，故 $H$ 在全平面有界。由[[38 Liouville 定理|Liouville 定理]]知 $H$ 为常数，而无穷远极限迫使该常数为零。

## 证明的直观思路

本页先按原稿证明唯一性：将两种分解作差，得到一个既能向内延拓至圆盘、又能向外延拓至外部区域的函数；两者在圆环上取值一致，从而粘合成一个整函数，最后借助无穷远处的极限与 Liouville 定理证明它恒为零。存在性从下一页[[07 圆环上的 Cauchy 积分公式|圆环上的 Cauchy 积分公式]]开始。

## 复盘

### 条件 $h(0)=0$ 解决了什么

即便去掉 $h(0)=0$，上述构造的 $H$ 仍满足 $\lim_{|z|\to\infty}H(z)=-h(0)$，因而仍为常数。可见，两种分解之间唯一可能出现的差异，就是把同一个常数从一边移到另一边；规定 $h(0)=0$ 后，常数项便统一归入 $g$。

## 应用和例子

![[07 数学插图/复分析专题/同一有理函数的三个展开区域.png|600]]

$$
F(z)=\frac1{(1-z)(2-z)}=\frac1{1-z}-\frac1{2-z}.
$$

每一项都要按分母中模较大的部分提出公因子，故

$$
F(z)=
\begin{cases}
\displaystyle\sum_{n=0}^\infty(1-2^{-n-1})z^n,& |z|<1,\\[4pt]
\displaystyle-\sum_{n=1}^\infty z^{-n}-\sum_{n=0}^\infty 2^{-n-1}z^n,& 1<|z|<2,\\[4pt]
\displaystyle\sum_{n=1}^\infty(2^{n-1}-1)z^{-n},&|z|>2.
\end{cases}
$$

最外一圈的 $z^{-1}$ 系数为零，首项为 $z^{-2}$，与无穷远处的增长阶吻合。Laurent 展开的唯一性同时依赖中心和指定圆环。

---
[[08 圆环上的 Laurent 分解|上一页]]　·　[[复分析导读|复分析目录]]　·　[[10 任意中心的 Laurent 系数公式|下一页]]
