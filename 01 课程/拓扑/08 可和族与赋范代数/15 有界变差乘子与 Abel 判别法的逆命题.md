---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 371
---

## proposition

实或复数列 $\lambda_n$ 满足 $\sum_{n\ge1}|\lambda_n-\lambda_{n+1}|<\infty$ 当且仅当对每个收敛级数 $\sum a_n$，级数 $\sum\lambda_n a_n$ 也收敛。

## 证明

**Step 1**

记 $s_0=0,\ s_n=\sum_{j\le n}a_j$。由[[Abel 引理与部分和估计|分部求和]]，
$$
L_N(s)=\sum_{n=1}^N\lambda_n(s_n-s_{n-1})
=\lambda_Ns_N+\sum_{n=1}^{N-1}(\lambda_n-\lambda_{n+1})s_n .
$$
若变差有限，$\lambda_N$ 有极限，而 $s_n$ 有界，右端第二项绝对收敛。

**Step 2**

反向取[[12 赋范空间的可分性与可数全系|收敛序列的 Banach 空间]] $c$，范数为上确界。任意 $s\in c$ 都是收敛级数 $\sum_n(s_n-s_{n-1})$ 的部分和序列，其中 $s_0=0$。固定 $N$，令
$$
c_j=
\begin{cases}
\lambda_j-\lambda_{j+1},&j<N,\\
\lambda_N,&j=N,
\end{cases}
\qquad
s_j^{(N)}=
\begin{cases}
\overline{c_j}/|c_j|,&j\le N,\ c_j\ne0,\\
0,&\text{其余情形}.
\end{cases}
$$
此序列有限支撑且范数至多为一。结合三角不等式，
$$
\|L_N\|\le\sum_{j=1}^N|c_j|=L_N(s^{(N)})\le\|L_N\|.
$$
由假设，$\sup_N|L_N(s)|<\infty$ 对每个 $s\in c$ 成立。由[[45 Baire 范畴定理|一致有界原理]]，
$$
\sum_{n=1}^{N-1}|\lambda_n-\lambda_{n+1}|\le\|L_N\|
\le\sup_M\|L_M\|<\infty .
$$
令 $N\to\infty$ 即证。

## 证明的直观思路

要从所有加权级数收敛反推系数变差有限，似乎需要找一个部分和序列，能同时与无穷多个差分同相。只对有限项同相很容易，难处是测试序列随 $N$ 改变。一致有界原理恰能把逐点的界提升成算子范数界。

## 复盘

若假设改成对所有**收敛数列** $(a_n)$ 都有 $\sum\lambda_n a_n$ 收敛，则判据变为 $\sum|\lambda_n|<\infty$。这时直接在 $c$ 上考察 $\sum_{n\le N}\lambda_na_n$，同样的相位选择使其范数为前 $N$ 项的绝对值之和。取 $\lambda_n=1,a_n=1$ 便能区分两种陈述。

[[Baire 闭覆盖与一致估计|Baire 闭覆盖]]应写在部分和空间 $c$ 里。若直接把 $a_n$ 当作有界序列的坐标，任意有界列未必构成收敛级数，题设就不能保证逐点有界。先把定义域选对，才有权应用一致有界原理。

## 推广

设 $T:E\times F\to G$ 连续双线性，$G$ 完备，$\sum x_n$ 收敛，$\sum\|y_n-y_{n+1}\|<\infty$。记 $S_j=\sum_{n=p}^jx_n$，则由[[16 多重线性映射的连续性与算子范数|双线性范数估计]]
$$
\begin{aligned}
\left\|\sum_{n=p}^qT(x_n,y_n)\right\|
&=\left\|T(S_q,y_q)+\sum_{n=p}^{q-1}T(S_n,y_n-y_{n+1})\right\|\\
&\le\|T\|\sup_{j\ge p}\|S_j\|
\left(\sup_n\|y_n\|+\sum_n\|y_n-y_{n+1}\|\right)\to0 .
\end{aligned}
$$
因此在 Banach 空间内 $\sum na_n$ 收敛蕴涵 $\sum a_n$ 收敛，取 $y_n=1/n$ 即可。

## 高阶/现代视角

将收敛数列 $s$ 看成[[76 单点紧化|自然数单点紧化]]上的连续函数，记 $s_\infty=\lim_ns_n$。当 $\lambda$ 变差有限时，令 $\lambda_\infty=\lim_n\lambda_n$，分部求和取极限便是
$$
L(s)=\lambda_\infty s_\infty+\sum_{n\ge1}(\lambda_n-\lambda_{n+1})s_n .
$$
差分是各有限点的系数，$\lambda_\infty$ 是无穷远点的系数。与[[17 积分泛函、离散取值泛函与范数取等|离散取值泛函]]一样，
$$
\|L\|=|\lambda_\infty|+\sum_{n\ge1}|\lambda_n-\lambda_{n+1}|.
$$
上界来自三角不等式。取 $s$ 的前 $N$ 项使各对应乘积等于系数的模，其后的项恒取一个使 $\lambda_\infty s_\infty=|\lambda_\infty|$ 的单位数。未能同时取等的部分至多损失两倍差分尾和，令 $N\to\infty$ 即可。

例如 $\lambda_n\equiv1$ 时所有差分都为零，$L(s)=s_\infty$ 仍有范数 $1$。若只记有限点的系数，就会漏掉原级数的和。

## 可提炼出的技术和思想

[[分部求和法（Abel 变换）|分部求和]]决定应当检验哪一组系数，[[符号选择与算子范数的下界|相位选择]]再把这些系数的绝对值之和变成算子范数。每个 $N$ 改选一次部分和列是允许的。把逐个输入上的有界性转成范数的一致上界，则另需完备性。

## 注意

在取上确界范数的 $c_{00}$ 内令 $s_n=e_n/n,\ s_0=0,\ a_n=(s_n-s_{n-1})/n$。则 $\sum_{j=1}^n ja_j=s_n\to0$，但是 $\sum a_j$ 的第 $k$ 个坐标最终为 $(1/k-1/(k+1))/k>0$。极限需要无限支撑，不属于 $c_{00}$。

## 应用和例子

当乘子依赖参数时，只要尾部变差与原尾和上界之积一致趋零，就有[[20 函数级数的加权尾和与一致收敛|函数级数的加权尾和与一致收敛]]。

---
[[14 条件收敛级数的二阶余项判据|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[16 交错指数级数的平均收敛与点态发散|下一页]]
