---
tags:
  - math
  - 拓扑
  - 类型/例子
  - 细讲
顺序: 200
---

## proposition

存在正则 Hausdorff 空间 $X$，其中两异点 $a,b$ 对每个连续 $f:X\to\mathbb R$ 都满足 $f(a)=f(b)$。

## 直观理解

使两个点的邻域直接相交会破坏 Hausdorff 性。可以在它们之间安排一列中间层，迫使实连续函数在相邻层的某一高度取相同值，同时让每一点的邻域仍可缩小。

## 证明

**Step 1**

取 $I=[0,1]$。对 $m\in\mathbb Z,\ k\ge1$ 设
$$
\begin{aligned}
L_m&=\{L_m(t):t\in I\},\\
C_{m,k}&=\{p_{m,k}\}\cup\{u_{m,k}(t),v_{m,k}(t):t\in I\},\\
D_m&=L_m\cup\bigcup_{k\ge1}C_{m,k},\qquad
X=\{a,b\}\cup\bigcup_{m\in\mathbb Z}D_m.
\end{aligned}
$$
各符号代表互异点。$u,v$ 两排点孤立，$p_{m,k}$ 的基本邻域为 $C_{m,k}$ 删去有限个孤立点。其余各点的基本邻域为
$$
\begin{aligned}
H_{m,t,N}&=\{L_m(t)\}\cup\{v_{m-1,k}(t),u_{m,k}(t):k\ge N\},\\
A_r&=\{a\}\cup\bigcup_{m<r}D_m,\\
B_r&=\{b\}\cup\bigcup_{m>r}D_m\cup\bigcup_{k\ge1}C_{r,k}
\qquad(r\in\mathbb Z).
\end{aligned}
$$
同一点处的基本邻域对有限交封闭。尾部所含的层点和 $p_{m,k}$ 各有基本邻域包含在该尾部中，其余非中心点均可取单点邻域，故这些集合构成基。

> [!note]- Remark
> 固定 $m,t$ 让 $k\to\infty$，则 $u_{m,k}(t)\to L_m(t)$，而 $v_{m,k}(t)\to L_{m+1}(t)$。若右尾只取 $m>r$ 的各层，$L_{r+1}(t)$ 的每个基本邻域都会遇到尾部以外的 $v_{r,k}(t)$。补上各个 $C_{r,k}$ 便消除了这个问题。

**Step 2**

任一旁点都可用删有限点、增大 $N$ 或截短尾部避开指定点，故 $X$ 是 $T_1$ 空间。
$$
\#(H_{m,t,N}\cap C_{j,k})\le1,\qquad
H_{m,t,N}\cap H_{j,s,1}=\varnothing\quad ((j,s)\ne(m,t)).
$$
故各 $H_{m,t,N}$ 闭。各 $p_{m,k}$ 的基本邻域也闭，因为相邻的层点可取 $N>k$，两端均可截短尾部。又有
$$
\begin{aligned}
\overline{A_{r-1}}&\subseteq A_{r-1}\cup L_{r-1}\subseteq A_r,\\
\overline{B_{r+1}}&\subseteq B_{r+1}\cup L_{r+1}\subseteq B_r .
\end{aligned}
$$
这是因为再远一层的点都有基本邻域避开所取的尾部。由[[01 正则空间与缩小点的邻域|闭邻域缩小判据]]知 $X$ 正则，从而 Hausdorff。

**Step 3**

固定连续 $f:X\to\mathbb R$。由 $p_{m,k}$ 处的连续性，对每个 $j\ge1$，
$$
E_{m,k,j}=\{x\in C_{m,k}:|f(x)-f(p_{m,k})|\ge1/j\}
\quad\text{有限}.
$$
将孤立点的高度记为 $\pi(u_{m,k}(t))=\pi(v_{m,k}(t))=t$。因 $I$ 不可数，可取
$$
t\in I\setminus\bigcup_{m\in\mathbb Z,\ k,j\ge1}\pi(E_{m,k,j}).
$$
故对一切 $m,k$ 都有 $f(u_{m,k}(t))=f(p_{m,k})=f(v_{m,k}(t))$。

**Step 4**

由 $H_{m,t,N}$ 的定义及连续性，
$$
\begin{aligned}
f(L_m(t))&=\lim_{k\to\infty} f(u_{m,k}(t))\\
&=\lim_{k\to\infty}f(v_{m,k}(t))=f(L_{m+1}(t)).
\end{aligned}
$$
由左右尾部的定义，$L_m(t)$ 在 $m\to-\infty$ 和 $m\to+\infty$ 时分别趋于 $a,b$。所以
$$
f(a)=\lim_{m\to-\infty}f(L_m(t))
=f(L_0(t))=\lim_{m\to+\infty}f(L_m(t))=f(b).
$$

若 $X$ 完全正则，因 $\{b\}$ 闭，就能用连续实函数分离 $a$ 和 $\{b\}$，与上式矛盾。

![[拓扑·避开例外高度后相邻层的函数值相等.svg]]

## 证明的直观思路

要令两个相距很远的点在所有连续函数下无法区分，可以先迫使相邻两层的大部分对应点取值相等。一个只有有限例外的邻域条件，经过可数个精度和可数个层次后仍只有可数例外。选一次高度就能同时穿过全部层。

## 复盘

每个具体函数可有自己的例外高度。若误把所选高度放在函数之前，要求就强得多。结论只需先固定函数，最后比较与高度无关的两个端点。

---
[[23 连续函数的零点集|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[25 零点集与闭 Gδ 集|下一页]]
