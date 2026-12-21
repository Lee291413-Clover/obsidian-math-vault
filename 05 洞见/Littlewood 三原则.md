---
tags:
  - math
  - 类型/洞见
  - 细讲
---

## 命题

在欧氏空间的 Lebesgue 测度下，集合、函数与收敛分别有一种“除去少量误差就变得规则”的现象。给定 $\varepsilon>0$，在以下有限测度条件下可以做到三件事。

| 对象 | 可以得到的性质 | 误差如何计量 |
|---|---|---|
| 可测集 $E$，$m(E)<\infty$ | 有限个有界矩形的并 $R$ 逼近它 | $m(E\triangle R)<\varepsilon$ |
| $E$ 上的可测复值函数 $f$ | 在紧集 $K\subseteq E$ 上的限制连续 | $m(E\setminus K)<\varepsilon$ |
| $E$ 上几乎处处收敛的可测函数列 | 在紧集 $K\subseteq E$ 上一致收敛 | $m(E\setminus K)<\varepsilon$ |

后两行同样假设 $m(E)<\infty$。三个结论都允许每次重新选择例外集。

## 证明

**Step 1**　由[[16 欧氏空间的正则性与矩形逼近]]取紧集 $H\subseteq E$、开集 $U\supseteq E$，使 $m(U\setminus H)<\varepsilon$。取有限个有界开矩形覆盖 $H$ 且包含于 $U$，则

$$
H\subseteq R:=\bigcup_{j=1}^N R_j\subseteq U
\ \Longrightarrow\ E\triangle R\subseteq U\setminus H
\ \Longrightarrow\ m(E\triangle R)<\varepsilon.
$$

**Step 2**　设 $f_n\to f$ 几乎处处，取有限值代表。对每个 $j\ge1$，由 $m(E)<\infty$ 及测度的上连续性，

$$
B_{j,N}:=\bigcup_{n\ge N}\{x\in E:|f_n(x)-f(x)|>1/j\},\qquad
m(B_{j,N})\downarrow0.
$$

取 $N_j$ 使 $m(B_{j,N_j})<2^{-j-1}\varepsilon$。令 $A=E\setminus\bigcup_j B_{j,N_j}$，再取紧集 $K\subseteq A$ 使 $m(A\setminus K)<\varepsilon/2$。则

$$
\begin{aligned}
m(E\setminus K)&\le\sum_jm(B_{j,N_j})+m(A\setminus K)<\varepsilon,\\
n\ge N_j&\ \Longrightarrow\ |f_n(x)-f(x)|\le1/j\quad(\forall x\in K).
\end{aligned}
$$

故 $f_n$ 在 $K$ 上一致收敛。

> [!note]- Remark
> [[19 Egorov 定理]]中的 $N_j$ 随精度改变，却对整个 $K$ 有效。取尾并是为了让同一个下标以后的每一项都满足估计。若只去掉第 $N_j$ 项的坏点，后续项仍可能超出误差。

**Step 3**　将 $f$ 在 $E$ 外延为零，由[[20 矩形阶梯函数对可测函数的几乎处处逼近|连续函数的几乎处处逼近]]及第二步，

$$
\begin{aligned}
g_n\in C_c(\mathbb R^d),\quad g_n\to f\ \text{a.e.}
&\ \Longrightarrow\ \exists K\subseteq E\text{ 紧},\quad m(E\setminus K)<\varepsilon,\\
&\hspace{24pt}g_n|_K\rightrightarrows f|_K
\ \Longrightarrow\ f|_K\in C(K).
\end{aligned}
$$

这就得到[[22 Lusin 定理]]。$\square$

## 证明的直观思路

逐点估计只说明每个点最终满足条件，却没有共同的起始下标。哪怕每个单独的坏集都很小，它们仍可能轮流经过每一点，所以要控制整个尾并。集合逼近时，紧性把无穷覆盖化为有限块。函数列逼近时，有限测度把每个精度下递减的例外集变得足够小。函数的连续性则由一次连续逼近和一次一致收敛合成。它们都需要控制例外集，却在不同环节使用有限性。

## 复盘

三种“几乎”不能混用。集合用对称差，函数用限制，收敛用共同下标。以 $x^n$ 在 $[0,1]$ 上的收敛为例，去掉点 $1$ 可使极限恒为零，却仍不能得到一致收敛。对每个 $\varepsilon\in(0,1)$ 改取 $[0,1-\varepsilon/2]$，才有统一的估计 $(1-\varepsilon/2)^n\to0$。

---
[[跨学科索引]]　·　[[证明工具箱]]
