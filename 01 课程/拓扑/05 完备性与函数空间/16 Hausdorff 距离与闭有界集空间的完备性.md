---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 259
---

## definition

设 $(X,d)$ 为度量空间，$\mathcal H$ 为其非空闭有界子集的全体。下式定义 $\mathcal H$ 上的度量。
$$
D(A,B)=\max\left\{\sup_{a\in A}d(a,B),\sup_{b\in B}d(b,A)\right\}.
$$
$X$ 的完备性、全有界性、紧性各自蕴含 $\mathcal H$ 的对应性质。

## 证明

**Step 1**

$D$ 有限且对称。$D=0$ 时两集合分别包含于对方的闭包，由闭性相等。对任意 $a\in A,\ b\in B$，
$$
d(a,C)\le d(a,b)+d(b,C)\le d(a,b)+D(B,C).
$$
先对 $b$ 取下确界再对 $a$ 取上确界，交换 $A,C$ 再作一次，即得三角不等式。等价地，$D$ 是两集互相包含于对方开 $\varepsilon$ 邻域时所有 $\varepsilon$ 的下确界。

**Step 2**

设 $X$ 完备，$(A_n)$ 是 $D$ 下的 Cauchy 列。抽子列 $B_j$ 使 $D(B_j,B_{j+1})<2^{-j}$。于是
$$
\begin{aligned}
\forall\,b\in B_j\quad &\exists\,c\in B_{j+1}:\ d(b,c)<2^{-j},\\
\forall\,c\in B_{j+1}\quad &\exists\,b\in B_j:\ d(b,c)<2^{-j}.
\end{aligned}
$$
固定 $b\in B_j$ 作 $x_j$，由第一行依次选后项，第二行补齐前 $j-1$ 项。于是 $x_i\in B_i$，且
$$
d(x_n,x_m)\le\sum_{i=n}^{m-1}d(x_i,x_{i+1})
<\sum_{i=n}^{m-1}2^{-i}\le2^{1-n}\quad(m>n).
$$
由完备性，$x_n\to x$，$d(x_n,x)\le2^{1-n}$。记所有满足这些逐步距离限制的点列的极限所成的集合为 $S$。

> [!note]- Remark
> 闭有界集未必紧，距离的下确界未必取到。例如在 $\ell^2$ 中，$B=\{(1+1/n)e_n:n\ge1\}$ 的异点间距大于 $\sqrt2$，故 $B$ 闭，且 $d(0,B)=1$，没有一个点的范数等于 $1$。抽子列时的严格不等式使我们只需选到足够近的点。

**Step 3**

$S$ 非空，且 $d(x,B_1)\le1$ 对每个 $x\in S$ 成立，故 $\overline S$ 有界。固定 $j$，由第二步，
$$
\begin{aligned}
b\in B_j&\ \Longrightarrow\ \exists\,x\in S:\ d(b,x)\le2^{1-j},\\
x\in S&\ \Longrightarrow\ \exists\,b\in B_j:\ d(x,b)\le2^{1-j}.
\end{aligned}
$$
第二行中 $d(x,B_j)$ 是 $x$ 的连续函数，故相同上界扩展到 $\overline S$。于是
$$
D(B_j,\overline S)
=\max\left\{\sup_{b\in B_j}d(b,\overline S),\sup_{x\in\overline S}d(x,B_j)\right\}\le 2^{1-j}.
$$
所以 $B_j\to\overline S\in\mathcal H$，原 Cauchy 列也收敛到它。

**Step 4**

若 $X$ 全有界，取有限 $\varepsilon/2$ 网 $F$。对每个 $A\in\mathcal H$ 令
$$
F_A=\{p\in F:d(p,A)<\varepsilon/2\}.
$$
每个 $a\in A$ 都有 $p\in F$ 使 $d(a,p)<\varepsilon/2$，此时 $p\in F_A$。因此
$$
F_A\ne\varnothing,\qquad D(A,F_A)\le\varepsilon/2,\qquad
|\{F_A:A\in\mathcal H\}|\le2^{|F|}.
$$
故 $\mathcal H$ 全有界。若 $X$ 紧，结合前两步及[[15 度量空间紧性的完备与全有界刻画|完备与全有界判据]]即得 $\mathcal H$ 紧。

## 证明的直观思路

集合之间没有预先指定的点对。要构造极限集，不妨从任意一层的任意一点出发，沿邻近的点逐层追踪。抽取几何衰减子列使每条路径都收敛，再让所有可能的路径共同决定极限集。

## 复盘

单向上界只排除某一侧多出来的点。反向上界使每个中间点都有前驱，故即使从很晚的一层才开始追踪，也能补成完整序列。取闭包则使极限对象仍属于所选集合空间。

## 其它视角

一个闭集 $A$ 由函数 $d_A(x)=d(x,A)$ 的零点集唯一确定。更强的是
$$
D(A,B)=\sup_{x\in X}|d_A(x)-d_B(x)|.
$$
事实上，对任意 $a\in A$ 都有 $d_B(x)\le d(x,a)+D(A,B)$。对 $a$ 取下确界再交换 $A,B$ 得到“$\ge$”方向。反过来，只在 $A$ 和 $B$ 上取上确界，就已分别得到定义中的两项。

即使 $A$ 有界，$d_A$ 本身也可能无界。固定 $o\in X$，利用上式取 $B=\{o\}$，便知
$$
A\longmapsto d_A-d_{\{o\}}
$$
是到有界连续函数空间的等距嵌入。取单点集就回到[[13 距离嵌入与完备化|点的距离嵌入]]。若集合是函数图像，这里一致比较的是**到图像的距离函数**，原函数的横坐标仍可错开，这正是[[17 图像的 Hausdorff 收敛与函数的一致收敛|图像的 Hausdorff 收敛与函数的一致收敛]]中的区别。

## 可提炼出的技术和思想

[[强柯西子列]]在这里抽自集合列。若只逐层任取 $x_j\in B_j$，即使所有 $B_j$ 完全相同，点仍可能来回跳动。先令 $D(B_j,B_{j+1})<2^{-j}$，再按距离选择后继点，这个严格余量也避开了最近点未必存在的问题。

## 应用和例子

### 圆周的 Hausdorff 距离与最大半径

**Step 1**

记平面圆周 $S(a,r)=\{a+ru:\|u\|=1\}$，允许 $r=0$。沿同一单位方向配对，
$$
\|(a+ru)-(b+su)\|\le\|a-b\|+|r-s|.
$$
这同时估计了两个方向的距离。交换两圆后可设 $r\ge s$。若 $a\ne b$，取 $u=(a-b)/\|a-b\|$，否则任取单位向量。令 $x=a+ru$，则
$$
\begin{aligned}
\forall\,y\in S(b,s),\qquad
\|x-y\|&\ge\|x-b\|-\|y-b\|=\|a-b\|+r-s,\\
D(S(a,r),S(b,s))&=\|a-b\|+|r-s|.
\end{aligned}
$$
故圆周空间与赋予和度量的 $\mathbb R^2\times[0,\infty)$ 等距，圆心和半径均连续，正半径对应开半空间。

**Step 2**

若 $A$ 闭，则 $a\in A$ 是闭条件。为证 $S(a,r)\cap A\ne\varnothing$ 也是闭条件，设 $(a_n,r_n)\to(a,r)$ 且 $a_n+r_nu_n\in A$，$\|u_n\|=1$。由单位圆紧，
$$
u_{n_j}\to u,\quad\|u\|=1
\ \Longrightarrow\
a+ru=\lim_j(a_{n_j}+r_{n_j}u_{n_j})\in A .
$$
对非空紧集 $K$，令 $T_u(a,r)=a+ru$。则
$$
P_K=\{(a,r):S(a,r)\subseteq K\}
=\bigcap_{\|u\|=1}T_u^{-1}(K)
$$
是闭集的交，亦闭。

**Step 3**

若 $K\subseteq\overline B(0,R)$，对 $(a,r)\in P_K$ 及任意单位向量 $u$，取 $x_\pm=a\pm ru$。则
$$
\|a\|=\tfrac12\|x_++x_-\|\le R,\qquad
r=\tfrac12\|x_+-x_-\|\le R.
$$
故 $P_K$ 闭且有界。它含 $K\times\{0\}$，因而非空。由[[51 紧空间上的序拓扑极值定理|紧集上连续函数的极值定理]]，半径在 $P_K$ 上取到最大值。

> [!note]- Remark
> “圆周遇到 $A$”只要求存在一个方向，这个方向可随 $n$ 改变，故需抽子列。“圆周包含于 $K$”要求每个方向都合适，固定方向后直接取闭集的交即可。若 $K$ 就是单位圆周，最大半径为 $1$，圆心却不在 $K$ 中。

---
[[15 度量空间紧性的完备与全有界刻画|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[17 图像的 Hausdorff 收敛与函数的一致收敛|下一页]]
