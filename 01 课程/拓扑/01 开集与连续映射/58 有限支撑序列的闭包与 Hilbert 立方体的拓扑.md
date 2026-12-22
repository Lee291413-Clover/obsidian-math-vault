---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 58
---

## proposition

在 $\mathbb R^{\mathbb N}$ 中，记 $c_{00}$ 为有限支撑序列全体，$c_0$ 为趋于零的序列全体。一致度量取 $\rho(x,y)=\sup_n\min(1,|x_n-y_n|)$。则
$$
\overline{c_{00}}^{\,\mathrm{prod}}=\mathbb R^{\mathbb N},\quad
\overline{c_{00}}^{\,\rho}=c_0,\quad
\overline{c_{00}}^{\,\mathrm{box}}=c_{00}.
$$
在 $H=\prod_{n\ge1}[0,1/n]$ 上，积拓扑、一致拓扑与 $\ell^2$ 拓扑相同，均严格粗于箱拓扑。

## 证明

**Step 1**

记 $P_Nx=(x_1,\ldots,x_N,0,\ldots)$。任一积基本邻域只限制有限个坐标，故最终含 $P_Nx$。而对 $0<\varepsilon<1$，
$$
\rho(x,P_Nx)<\varepsilon\implies\sup_{n>N}|x_n|<\varepsilon.
$$
若 $x\in c_0$，取尾部各项绝对值小于 $\varepsilon/2$ 即可。反过来，若 $x$ 对每个 $\varepsilon$ 均能由有限支撑的 $y$ 逼近到 $\rho(x,y)<\varepsilon$，则在其支撑以外 $|x_n|<\varepsilon$。

**Step 2**

若 $x$ 有无穷多个非零坐标，令 $r_n=|x_n|/2$（$x_n\ne0$），其余取 $r_n=1$。则
$$
x\in\prod_n(x_n-r_n,x_n+r_n),\qquad
\prod_n(x_n-r_n,x_n+r_n)\cap c_{00}=\varnothing.
$$

**Step 3**

对 $x,y\in H$ 及 $\varepsilon>0$，取 $N\ge1$ 使 $\sum_{n>N}n^{-2}<\varepsilon^2/2$。则
$$
\max_{n\le N}|x_n-y_n|<\frac{\varepsilon}{\sqrt{2N}}
\implies \|x-y\|_2^2\le\sum_{n\le N}|x_n-y_n|^2+\sum_{n>N}n^{-2}<\varepsilon^2.
$$
结合[[56 积拓扑、一致拓扑与 lp 拓扑的比较|四种拓扑的包含关系]]即得前三者相同。取 $x^{(n)}=e_n/n$，则 $\|x^{(n)}\|_2\to0$，但箱邻域 $\prod_k(-1/(2k),1/(2k))$ 不含任何一项。

## 证明的直观思路

能否截掉尾项，要看一个邻域对所有尾项提出了什么要求。积拓扑总能绕过有限个指定坐标，一致拓扑要求整段尾项同时小，箱拓扑甚至允许逐坐标按待逼近点的大小来指定误差。

## 复盘

在 $H$ 上，尾部的平方和有一个与点无关的上界 $\sum_{n>N}n^{-2}$，所以能先选一个统一的 $N$，再处理前面的有限个坐标。单有每一点自身的尾和趋零远远不够，单位向量列 $e_n$ 就能区分这两种量词次序。

在可数积上，前 $N$ 个坐标最终会包含任一指定的有限集。若指标集不可数，[[有限坐标与公共核|有限坐标的逼近]]仍逐个邻域成立，但要把所有这些选择排成一列就可能失败。

---
[[57 一致拓扑开球与逐项开区间积的区别|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[59 两种诱导可数积拓扑的度量|下一页]]
