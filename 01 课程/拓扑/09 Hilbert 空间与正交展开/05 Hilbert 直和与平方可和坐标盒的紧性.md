---
tags:
  - math
  - 拓扑
  - 类型/定义
  - 细讲
顺序: 389
---

## definition

对同一数域上的内积空间 $H_i$，令
$$
H=\left\{x=(x_i):\sum_i\|x_i\|^2<\infty\right\},\qquad
(x,y)=\sum_i(x_i,y_i) .
$$
这是内积空间，它完备当且仅当每个 $H_i$ 完备。对 $I\ne\varnothing$、$E\ne\{0\}$，$\ell^2(I,E)$ 的范数来自内积当且仅当 $E$ 的范数来自内积。

在标量 $\ell^2(\mathbb N)$ 中，对 $b_n\ge0$，集合 $K_b=\{x:|x_n|\le b_n\}$ 紧当且仅当 $b\in\ell^2$。

## 证明

**Step 1**

由 $\|x_i+y_i\|^2\le2(\|x_i\|^2+\|y_i\|^2)$ 知加法封闭，且
$$
\sum_i|(x_i,y_i)|\le
\left(\sum_i\|x_i\|^2\right)^{1/2}\left(\sum_i\|y_i\|^2\right)^{1/2}
$$
由有限和估计取上确界而得。内积公理由逐坐标运算成立。

**Step 2**

各坐标子空间由其余连续坐标的零点集相交而成，故闭，限制到任一坐标即得两项必要性。反之，若各 $H_i$ 完备，Cauchy 列 $x^m$ 逐坐标趋于 $x_i$。对 $m,l\ge N$ 有 $\|x^m-x^l\|\le\varepsilon$，故
$$
\sum_{i\in F}\|x_i^m-x_i\|^2=\lim_l\sum_{i\in F}\|x_i^m-x_i^l\|^2\le\varepsilon^2
$$
对一切有限 $F$ 成立。于是 $x-x^m\in H$ 且范数不超过 $\varepsilon$。

**Step 3**

记 $b^{(N)}=(b_1,\ldots,b_N,0,\ldots)$。若 $K_b$ 紧，由有界性，
$$
\sum_{n\le N}b_n^2=\|b^{(N)}\|_2^2\le\sup_{x\in K_b}\|x\|_2^2<\infty,
$$
故 $b\in\ell^2$。反之，取 $N$ 使 $\sum_{n>N}b_n^2<\varepsilon^2/4$。前 $N$ 维的闭盒紧，取有限 $\varepsilon/2$ 网，给每个网点补零。对 $x\in K_b$，可选补零后的网点 $y$ 使
$$
\|x-y\|_2^2=\sum_{n\le N}|x_n-y_n|^2+\sum_{n>N}|x_n|^2
<\varepsilon^2/4+\varepsilon^2/4<\varepsilon^2.
$$
故 $K_b$ 全有界，且由坐标连续性知它闭，由[[15 度量空间紧性的完备与全有界刻画|完备与全有界判据]]知 $K_b$ 紧。

## 证明的直观思路

逐个坐标收敛不能排除质量跑到远处。直和的完备性靠 Cauchy 条件对所有有限坐标集同时估计，坐标盒的紧性则靠同一条平方可和上界。

## 复盘

例如 $b_n=1/n$ 允许无穷多个坐标自由变化，仍能用有限维的网逼近整个盒子。单位球虽然有界，标准基却彼此相距 $\sqrt2$。

[[头尾分段与上极限截断法|尾部的一致估计]]决定有限网能否从前 $N$ 维扩展到整个盒子。若先给 $x$ 再选 $N$，每个 $\ell^2$ 向量都有小尾部，甚至单位球也符合。紧性要求的是先选 $N$ 再让 $x$ 在整个集合中变化。

## 可提炼出的技术和思想

$b_n\to0$ 时，单看 $b_ne_n$ 无法否定紧性。若 $\sum b_n^2=\infty$，可依次选取不交的有限区间 $I_j$，使 $\sum_{n\in I_j}b_n^2\ge1$。令 $v_j$ 在 $I_j$ 上等于 $b$，其余坐标为零。则 $v_j/\|v_j\|\in K_b$，不同项距离为 $\sqrt2$。这样即使只看盒子与闭单位球的交，也有[[一致分离点列与非紧性的判别|一致分离点列]]。

## 应用和例子

### 平移与相关估计

由[[07 Hilbert 空间与平行四边形恒等式|内积的 Cauchy–Schwarz 不等式]]，对 $f\in L^2(\mathbb R;\mathbb C)$，平移与共轭不改变范数，故
$$
\left|\int_{\mathbb R} f(t)f(t-a)\,dt\right|
=|(f,\overline{f(\cdot-a)})|\le\|f\|_2^2 .
$$
同理，对 $b\in\ell^2(\mathbb N)$，左移的范数至多为一，
$$
\left|\sum_{n\ge1}b_nb_{n+1}\right|
\le\left(\sum_{n\ge1}|b_n|^2\sum_{n\ge2}|b_n|^2\right)^{1/2}\le\|b\|_2^2.
$$
把第二个向量先取共轭，便能估计原来不含共轭的乘积。

---
[[04 内积空间等距嵌入的实线性|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[06 平方可积调和函数空间与点值泛函|下一页]]
