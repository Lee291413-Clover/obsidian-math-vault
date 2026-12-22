---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
aliases:
  - 连续函数列的有界收敛定理
顺序: 123
---

## theorem

设 $f_n\in C([a,b])$，具有共同的绝对值上界 $|f_n|\le M$，且每一点都有 $f_n(x)\to0$。则仅用 Riemann 积分与紧性就能证明
$$
\lim_{n\to\infty}\int_a^b |f_n(x)|\,dx=0.
$$
因此，若一致有界的连续函数列逐点收敛到连续函数 $f$，则积分收敛到 $\int_a^b f(x)\,dx$。

## 直观理解

一个高度不变的尖峰可以逐渐变窄，峰顶也可以移动。逐点收敛只说明每一点被高峰经过的次数有限。若积分始终不小，能否找到某个点，迫使高峰无穷多次经过它？

## 证明

**Step 1**　线性换元后令 $g_n=|f_n|$，在 $[0,1]$ 上记 $\int=\int_0^1$。设

$$
G_{n,N}=\max_{n\le k\le N}g_k\in C([0,1]),\qquad
a_n=\sup_{N\ge n}\int G_{n,N}.
$$

由 $G_{n+1,N}\le G_{n,N}$ 得 $M\ge a_n\downarrow a\ge0$，且 $0\le\int g_n\le a_n$。

**Step 2**　假设 $a>0$。对每个 $j\ge1$，取 $N_j\ge j$ 使

$$
h_j=G_{j,N_j},\qquad \int h_j>a_j-2^{-j-2}a.
$$

固定 $r$。因 $\int G_{r,N}\uparrow a_r\ge a$，可取 $N\ge\max_{j\le r}N_j$ 使 $H=G_{r,N}$ 满足 $\int H>3a/4$。对 $j\le r$，

$$
H\vee h_j\le G_{j,N}
\ \Longrightarrow\
\int(H-h_j)^+
\le\int G_{j,N}-\int h_j<2^{-j-2}a.
$$

> [!note]- Remark
> $h_j$ 在选定后就固定下来，$H$ 可以随 $r$ 改变。若连 $h_j$ 也随 $r$ 重选，下一步就没有同一列闭集可供应用紧性。

**Step 3**　令 $K_j=\{h_j\ge a/2\}$。由

$$
\begin{aligned}
\min_{j\le r}h_j&\ge H-\sum_{j\le r}(H-h_j)^+,\\
\int\min_{j\le r}h_j&>\frac{3a}4-a\sum_{j\le r}2^{-j-2}\ge\frac a2
\end{aligned}
$$

得 $\bigcap_{j\le r}K_j\ne\varnothing$。由[[紧空间有限交法]]，

$$
x\in\bigcap_{j\ge1}K_j
\ \Longrightarrow\ \forall j\ \exists k\ge j,\quad g_k(x)\ge a/2,
$$

与 $g_n(x)\to0$ 矛盾。故 $a=0$。一般情形对 $f_n-f$ 应用此结论即可。$\square$

## 证明的直观思路

最直接的尾部上确界 $\sup_{k\ge n}g_k$ 确实逐点递减到零，却未必连续，甚至未必 Riemann 可积。只看有限个函数的最大值就避开了这个问题，但每次截到哪里才合适？与其要求在每个点都接近无穷尾部，不如让有限最大值的积分接近所有截断积分的上确界。以后无论把尾部延长多少，新增面积都小于预留的误差。

## 复盘

各个 $h_j$ 的峰值未必出现在同一点。关键是可以随时另选一个更晚的 $H$，使它与前面每个 $h_j$ 的正差都很小。[[几何级数误差分配法]]使总损失小于 $a/4$，而紧性再把任意有限多个共同的大值点变成一个对所有下标都有效的点。与[[49 控制收敛定理]]相比，这条证明清楚地标出了连续性和紧区间各自的用途。

## 可提炼出的技术和思想

[[极值列的单调化]]在连续函数中要小心使用。有限个连续函数的最大值仍连续，无穷多个连续函数的上确界却未必连续。例如 $x\mapsto\min(nx,1)$ 在 $[0,1]$ 上的上确界是 $\chi_{(0,1]}$。因此这里保留有限最大值，只比较积分离上确界还有多远，最后再对闭集用紧性。

---
[[58 Riemann 可积的 Lebesgue 判据|上一页]]　·　[[实分析导读|实分析目录]]　·　[[01 L1 中的稠密逼近|下一页]]
