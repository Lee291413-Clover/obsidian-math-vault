---
tags:
- math
- 拓扑
- 类型/定理
顺序: 195
来源: 补充推论与讲解
---

## theorem

设 $X$ 正规，$A\subseteq X$ 闭，$f:A\to\mathbb R$ 连续，如何利用已证的闭区间版本作延拓，而不让扩张在某点取到无穷？

## proof

**Step 1**　（压入 $(-1,1)$ 并做有界扩张）　取同胚 $h:\mathbb R\to(-1,1)$，由 [[18 Tietze 扩张定理|Tietze 扩张定理]] 的有界版本将 $h\circ f$ 延拓至 $[-1,1]$：

$$
\begin{aligned}
h(t) &:= \frac{t}{1+|t|}, \qquad h^{-1}(s) = \frac{s}{1-|s|}, \\
\exists\,G\in C\bigl(X,[-1,1]\bigr):&\quad G|_A = h\circ f.
\end{aligned}
$$

此时 $G$ 在 $A$ 外可能触及端点 $\pm 1$，尚不能直接复合 $h^{-1}$。

**Step 2**　（用 Urysohn 函数把触及端点处压回 $0$）　将触及端点处收为与 $A$ 不交的闭集 $B$，由 [[03 Urysohn 引理|Urysohn 引理]] 取截断函数 $u$ 并作乘积修正：

$$
\begin{aligned}
B &:= \{x\in X : |G(x)|=1\} = G^{-1}(\{-1,1\}) \implies B\text{ 闭且 }A\cap B=\varnothing, \\
\exists\,u\in C(X,[0,1]):&\quad u|_A\equiv 1,\qquad u|_B\equiv 0, \\
H(x) &:= u(x)G(x) \implies \begin{cases}
H|_A = 1\cdot(h\circ f)=h\circ f, \\
x\in B \implies H(x)=0, \\
x\notin B \implies |H(x)|\le |G(x)|<1.
\end{cases}
\end{aligned}
$$

**Step 3**　（还原到 $\mathbb R$）　因 $|H(x)|<1$ 处处成立，复合逆同胚即得全空间上的连续实值扩张：

$$
\tilde f(x) := h^{-1}\!\bigl(H(x)\bigr) = \frac{H(x)}{1-|H(x)|}, \qquad \tilde f|_A = h^{-1}\!\circ(h\circ f) = f.
$$

![[拓扑04-17 无界扩张如何避开两个端点.svg]]

若 $A$ 不闭，即使是有界连续函数也未必能延拓；例如 $(0,1]$ 上的 $\sin(1/x)$ 在 $0$ 附近没有极限，因而无法连续扩张到 $[0,1]$。

## 证明的直观思路

先通过同胚把值域压进开区间 $(-1,1)$，再用闭区间版本延拓到 $[-1,1]$。唯一的障碍在于延拓后的函数可能在 $A$ 外触及端点 $\pm 1$；把所有触及端点的点收进一个闭集，再用一次 Urysohn 引理将其压回零，即可在不改动原函数的前提下避开端点。

## 复盘

无界函数先经同胚变成有界函数，扩张后却可能取到不能作逆变换的端点值。修正函数必须在原闭集上等于 $1$，同时在取到端点处使乘积的绝对值严格小于 $1$。

---
[[18 Tietze 扩张定理|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[20 可度量空间的伪紧性与所有相容度量的有界性|下一页]]
