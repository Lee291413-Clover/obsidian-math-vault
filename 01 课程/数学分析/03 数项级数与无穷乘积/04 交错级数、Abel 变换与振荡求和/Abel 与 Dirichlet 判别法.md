---
tags:
- math
- 数学分析
- 类型/判别
- 细讲
出处: 数分.docx
原稿段: 216–219
理论块: 级数理论
理论代码: R
aliases:
- "17 Abel 与 Dirichlet 判别法"
- "13 Abel 与 Dirichlet 判别法"
块内顺序: 13
块内总数: 19
知识大类: "数项级数与无穷乘积"
大类序号: 3
专题: "交错级数、Abel 变换与振荡求和"
专题序号: 4
专题内顺序: 5
专题内总数: 10
顺序: 99
原稿链接: "[数分.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%95%B0%E5%88%86.docx)"
---

## theorem

A: $\{a_{n}\}$ 单调有界, $\sum\limits b_{n}$ 收敛 $\Rightarrow\sum\limits_{n=1}^{\infty} a_{n}b_{n}$ 收敛

D: $a_{n}\searrow0$ , $\sum\limits_{1}^{n} b_{k}$ 有界 $\Rightarrow\sum\limits_{n=1}^{\infty} a_{n}b_{n}$ 收敛

## 直观理解

要证明 $\sum a_k b_k$ 收敛，[[Abel 引理与部分和估计|Abel 引理与部分和估计]]已将任意尾段和界定为「权重大小」与「尾段部分和大小」的乘积；两者只要其一趋零、另一有界，尾段和便一致趋零。

## proof

### 判据的选择

**Step 1**

证明部分和收敛或利用Cauchy收敛原则

### 部分和的控制

记 $B_k=\sum_{j=1}^k b_j$。对任意 $n\ge 1$ 与任意段长 $p\ge 1$，利用[[Abel 引理与部分和估计|Abel 引理与部分和估计]]控制尾段和 $\sum_{k=n+1}^{n+p} a_k b_k$。

**Step 1**　（Abel 判别法）　设实数列 $\{a_k\}$ 单调且一致有界 $|a_k|\le C$，级数 $\sum b_k$ 收敛。记尾段部分和的上界为

$$
M_n := \sup_{m > n} |B_m - B_n| = \sup_{p \ge 1} \left|\sum_{k=n+1}^{n+p} b_k\right|.
$$

由 $\sum b_k$ 收敛的 Cauchy 准则知 $M_n\to 0$（$n\to\infty$）。对 $n+1$ 至 $n+p$ 一段施用单调权重的 Abel 引理（$|a_{n+p}| + \sum_{k=n+1}^{n+p-1}|a_{k+1}-a_k| = |a_{n+p}| + |a_{n+p}-a_{n+1}| \le 3C$），得

$$
\left|\sum_{k=n+1}^{n+p} a_k b_k\right| \le \Bigl(|a_{n+p}| + |a_{n+p}-a_{n+1}|\Bigr) M_n \le 3C\,M_n \xrightarrow{n\to\infty} 0.
$$

上界与 $p$ 无关，由 Cauchy 收敛准则知 $\sum a_k b_k$ 收敛。

> [!note]- Remark
> 例如 $\sum_{k\ge1}(1+1/k)(-1)^k/\sqrt k$：原交错级数已收敛，乘以单调有界权重 $1+1/k$ 后仍收敛。

**Step 2**　（Dirichlet 判别法）　设 $a_k\downarrow 0$ 且部分和有界 $|B_k|\le M$。由三角不等式，对一切 $m>n$ 有

$$
|B_m - B_n| \le |B_m| + |B_n| \le 2M.
$$

对非负递减权重施用 Abel 引理的精细形式（$a_{n+p} + \sum_{k=n+1}^{n+p-1}(a_k - a_{k+1}) = a_{n+1}$），得

$$
\left|\sum_{k=n+1}^{n+p} a_k b_k\right| \le 2M\,a_{n+1} \xrightarrow{n\to\infty} 0.
$$

上界同样与 $p$ 无关，由 Cauchy 收敛准则知 $\sum a_k b_k$ 收敛。

> [!note]- Remark
> 例如当 $t\notin2\pi\mathbb Z$ 时，$\left|\sum_{k=1}^n e^{ikt}\right|\le2/|1-e^{it}|$ 一致有界，故 $\sum e^{ikt}/k$ 收敛；取 $t=\pi$ 即回到[[Leibniz 交错级数判别法|Leibniz 交错级数判别法]]的典型情形。需注意 $t$ 趋近于 $0$ 时该上界会发散，讨论一致收敛时须另作界定。

## 证明的直观思路

依原稿提到的 Cauchy 收敛原则，对从第 $n+1$ 项起的任意有限段施用[[Abel 变换与振荡求和|尾段上的 Abel 变换]]。由于需要同时控制所有段长 $p$，所得上界必须与 $p$ 无关。

## 复盘

两条判别法彼此相通：若 $a_n$ 单调有界，记 $a=\lim a_n$，则可拆为 $\sum a_nb_n=a\sum b_n+\sum(a_n-a)b_n$。前者已知收敛，后者权重单调趋零（必要时取负号），直接套用 Dirichlet 判别法即可——由此便从 D 推出了 A。

## 补充

若振荡项先经过非线性变换，[[条件收敛级数的非线性变换与二阶判据|二阶判据]]把仍可用 Dirichlet 判别的线性项和始终同号的余项分开。

## 推广

### 反过来寻找 Abel 判别法中的因子

$\sum u_n$ 收敛当且仅当它可写成 $u_n=a_nb_n$，其中 $a_n>0$ 单调趋零，$\sum b_n$ 收敛。充分性正是 Abel 判别法，也可把后一个条件减弱为部分和有界。

反过来，取严格递增的 $N_j$，使任意 $q\ge p\ge N_j$ 都有 $|\sum_{n=p}^q u_n|\le2^{-j}/j$。在 $N_j\le n<N_{j+1}$ 令 $a_n=1/j$、$b_n=ju_n$，当 $n<N_1$ 时取 $a_n=1$、$b_n=u_n$。于是 $\sum b_n$ 自 $N_J$ 以后的任意有限段按这些区间截开，总和的绝对值至多为 $\sum_{j\ge J}2^{-j}\to0$。这也说明收敛级数总可以乘上某个缓慢增至无穷的权而仍收敛。

## 可提炼出的技术和思想

出现二次相位乘一次相位时，先查积化和差后的两个多项式能否靠平移一个下标完全重合。若能，用[[望远镜求和]]直接得到有界部分和。若只能降低次数，[[相位差分与指数和估计|相位差分]]得到的平均趋零通常弱得多。

## 应用和例子

### 权重即将失去衰减时

若 $|z|=1,\ z\ne1$，则对 $t>0$，$F_t=\sum_{n\ge1}z^n/n^t$ 由 Dirichlet 判别法收敛。错开一项相减得
$$
(1-z)F_t=z-\sum_{n\ge1}z^{n+1}\big(n^{-t}-(n+1)^{-t}\big).
$$
括号内的差由凸性可知为正且递减至零。任一段几何和的模至多为 $2/|1-z|$，分部求和使最后一项级数的模不超过 $2(1-2^{-t})/|1-z|\to0$。所以
$$
\lim_{t\downarrow0}F_t=\frac z{1-z}
=-\frac12+\frac i2\cot(x/2),\qquad z=e^{ix},\quad x\notin2\pi\mathbb Z .
$$
只排除 $x=0$ 并不够。若 $x$ 为任一整周角，余弦级数在 $0<t\le1$ 发散。

### 二次相位也能出现有界部分和

看到 $\sin n\sin(n^2)$，先把乘积改成两个相位的差。因为 $n^2+n=(n+1)^2-(n+1)$，相邻两项正好衔接，
$$
\begin{aligned}
&2\sum_{n=1}^N\sin n\sin(n^2)\\
&\quad=\sum_{n=1}^N\bigl[\cos(n(n-1))-\cos(n(n+1))\bigr]\\
&\quad=1-\cos(N(N+1)).
\end{aligned}
$$
所以对任何 $b_n\downarrow0$，$\sum b_n\sin n\sin(n^2)$ 都收敛。这里无需单独估计二次相位的指数和。

### 让抽取间隔相对越来越短

设 $a_n>0$，$\sum a_n/n<\infty$。由本页的分解可取单调不减的 $\lambda_n\to\infty$，使 $\sum\lambda_na_n/n<\infty$。从 $m_1=1$ 开始，令 $m_{j+1}=\lceil m_j(1+1/\lambda_{m_j})\rceil$，在 $[m_j,m_{j+1})$ 内取 $a_n$ 最小的下标 $n_j$。因 $m_{j+1}/m_j\to1$，故 $1<n_{j+1}/n_j<m_{j+2}/m_j\to1$。又
$$
\sum_{n=m_j}^{m_{j+1}-1}\frac{\lambda_na_n}n
\ge a_{n_j}\lambda_{m_j}\ln\frac{m_{j+1}}{m_j}
\ge a_{n_j}\lambda_{m_j}\ln(1+1/\lambda_{m_j}).
$$
末尾乘在 $a_{n_j}$ 上的因子趋于一，因而 $\sum a_{n_j}<\infty$。

> [[00 数项级数与无穷乘积总览|03 · 数项级数与无穷乘积]]　›　[[00 数项级数与无穷乘积总览#04 · 交错级数、Abel 变换与振荡求和|交错级数、Abel 变换与振荡求和]]　·　专题内顺序 **05 / 10**

---
[[Abel 引理与部分和估计|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[条件收敛级数的非线性变换与二阶判据|下一页]]
