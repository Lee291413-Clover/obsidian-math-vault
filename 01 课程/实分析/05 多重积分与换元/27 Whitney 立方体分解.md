---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 192
---

## theorem

对非空真开集 $\Omega\subsetneq\mathbb R^d$，可以选取至多可数个内部两两不交的二进闭立方体 $Q$，其并为 $\Omega$，并且
$$
\operatorname{diam}Q\le \operatorname{dist}(Q,\Omega^c)
<4\operatorname{diam}Q .
$$
因此每个方块的边长都与它到外部的距离同阶，比较常数只与维数有关。

## 直观理解

在 $(0,1)$ 内，紧贴 $0$ 的区间 $[2^{-k},2^{1-k}]$（$k\ge2$）长度恰好等于它离左端点的距离。把这些区间关于 $1/2$ 反射一次便覆盖整个开区间。越靠近边界就需要越细的局部尺度。

## 证明

**Step 1**　记 $\rho(x)=d(x,\Omega^c)$，$D_Q=\operatorname{diam}Q$。在可数族

$$
Q=2^{-k}(j+[0,1]^d),\qquad (k,j)\in\mathbb Z\times\mathbb Z^d
$$

中保留满足 $D_Q\le\inf_Q\rho$ 的方块。任取 $x\in\Omega$，选 $Q\ni x$ 使 $2D_Q<\rho(x)$，则

$$
\inf_{y\in Q}\rho(y)\ge\rho(x)-D_Q>D_Q.
$$

**Step 2**　记 $Q^{(n)}$ 为 $Q$ 的第 $n$ 级祖先。由

$$
D_{Q^{(n)}}=2^nD_Q\to\infty,\qquad
\inf_{Q^{(n)}}\rho\le\rho(x)<\infty
$$

知存在最后一个合格的祖先（含 $Q$ 本身）。令 $\mathcal W$ 为所有极大合格方块，则

$$
\Omega=\bigcup_{Q\in\mathcal W}Q,\qquad
Q,R\in\mathcal W,\quad Q^\circ\cap R^\circ\ne\varnothing
\ \Longrightarrow\ Q=R.
$$

末式由同一网格中内部相交的二进方块必嵌套而得。

**Step 3**　设 $Q\in\mathcal W$，父方块 $P$ 不合格。由 $\rho$ 是 $1$-Lipschitz 函数，

$$
D_Q\le\inf_Q\rho\le\inf_P\rho+D_P
<2D_P=4D_Q.
\qquad\square
$$

> [!note]- Remark
> 中间的不等式可以先固定 $z\in Q$，对任意 $y\in P$ 写 $\rho(z)\le\rho(y)+|z-y|\le\rho(y)+D_P$，再对 $y$ 取下确界。这样无需挑出离边界最近的点。

## 证明的直观思路

只要求方块位于开集内，方块的边缘仍可能几乎贴住边界。若先缩得很小，又容易远小于局部允许的尺度。于是把“距离至少有一个直径”作为可以继续放大的条件，直到父方块第一次失败。成功的这一级证明下界，失败的上一级证明上界。

## 复盘

与[[26 开集的内网格与紧集的外网格|普通二进分解]]相比，这里额外保留了方块与边界间的空隙。对 $x\in Q$ 有
$$
\operatorname{diam}Q\le d(x,\Omega^c)<5\operatorname{diam}Q.
$$
因此对离边界距离的幂作积分时，在每个方块上可以用一个固定尺度作双向估计。

## 可提炼出的技术和思想

与[[不交子族与放大覆盖]]对照，二进网格的关键优势在于方块内部相交时必有包含关系。因此只保留极大方块就能兼顾覆盖与内部不交。父方块不合格表示再放大一倍就离边界太近，因而还能排除方块过小的情形。

---
[[26 开集的内网格与紧集的外网格|上一页]]　·　[[实分析导读|实分析目录]]　·　[[28 Jordan 容度与边界|下一页]]
