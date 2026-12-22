---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 380
---

## theorem

设 $X$ 为局部紧 Hausdorff 空间，$\mu$ 为在紧集上有限的正 Borel 测度。对 Borel 集 $E$，分别用开集从外部逼近、用紧集从内部逼近。所谓**外正则性**和**内正则性**，依次指下列两个等式成立。

$$
\begin{aligned}
\mu(E)&=\inf\{\mu(V):E\subseteq V,\ V\text{ 开}\},\\
\mu(E)&=\sup\{\mu(K):K\subseteq E,\ K\text{ 紧}\}.
\end{aligned}
$$

这里分别说明这两个条件适用于哪些集合。

1. 假设 $X$ 是 $\sigma$ 紧的，即 $X$ 是可数个紧集的并。若 $\mu$ 对所有 Borel 集外正则，且对有限测度的 Borel 集内正则，则 $\mu$ 对**每个 Borel 集**都内正则。进一步，对任意 Borel 集 $E$ 及 $\varepsilon>0$，都存在闭集 $F$ 和开集 $V$，使得
   $$
   F\subseteq E\subseteq V,\qquad \mu(V\setminus F)<\varepsilon.
   $$
2. 若 $X$ 中**每一个开集**都是 $\sigma$ 紧的，则仅假设 $\mu$ 在紧集上有限，就能推出它对每个 Borel 集都内、外正则，且满足上面的夹逼结论。

## 直观理解

对一个无限测度集 $E$，即使它的每个开外包 $V$ 都有无限测度，等式 $\mu(E)=\inf_{V\supseteq E}\mu(V)$ 仍然成立。它没有回答另一个更具体的问题，能否让多出的部分 $V\setminus E$ 小到任意程度？

例如在实线上取 $E=\bigcup_{n\ge1}[2n,2n+1]$。若把每一段都向两侧各扩张同一个正长度，全部多出的长度之和就会发散。若第 $n$ 段只向两侧各扩张 $2^{-n-2}\varepsilon$，总误差便小于 $\varepsilon$。$\sigma$ 紧性使一般空间也有这样的可数分解。

## 证明

**Step 1**　在第一组假设下取紧集 $K_n\uparrow X$。由 $\mu(E\cap K_n)\le\mu(K_n)<\infty$、[[19 测度的上下连续性与集合极限|测度的下连续性]]及有限测度集的内正则性，

$$
\begin{aligned}
\mu(E)
&=\sup_n\mu(E\cap K_n)
=\sup_n\sup_{\substack{H\subseteq E\cap K_n\\H\text{ 紧}}}\mu(H)\\
&\le\sup_{\substack{H\subseteq E\\H\text{ 紧}}}\mu(H)\le\mu(E).
\end{aligned}
$$

**Step 2**　由外正则性取开集 $V_n\supseteq E\cap K_n$ 使 $\mu(V_n)<\mu(E\cap K_n)+2^{-n-1}\varepsilon$。则

$$
\begin{aligned}
E&\subseteq V:=\bigcup_nV_n,\\
\mu(V\setminus E)&\le\sum_n[\mu(V_n)-\mu(E\cap K_n)]<\varepsilon/2.
\end{aligned}
$$

对 $E^c$ 同理取开集 $W\supseteq E^c$，$\mu(W\setminus E^c)<\varepsilon/2$。故 $F=W^c$ 闭，且

$$
F\subseteq E\subseteq V,\qquad
\mu(V\setminus F)=\mu(V\setminus E)+\mu(W\setminus E^c)<\varepsilon.
$$

> [!note]- Remark
> 即使 $\mu(E)=\infty$，目标仍然是多出的那一部分测度很小。只要求 $\mu(V)<\mu(E)+\varepsilon$ 在此情形不可能成立。逐块选择 $V_n$，相减时两项就都是有限的。

**Step 3**　改设每个开集都 $\sigma$ 紧。对 $f\in C_c(X)$，

$$
\int|f|\,d\mu\le\|f\|_\infty\mu(\operatorname{supp}f)<\infty.
$$

由[[24 正线性泛函的 Riesz 表示定理|Riesz 表示定理]]，存在满足第一组正则性假设的 $\nu$，使 $\int f\,d\mu=\int f\,d\nu$。任取开集 $U=\bigcup_{j\ge1}H_j$，$H_j$ 紧。由[[12 局部紧空间的截断函数|截断函数的存在性]]取

$$
h_j\in C_c(X),\quad
\mathbf1_{H_j}\le h_j\le\mathbf1_U,\qquad
g_n=\max_{1\le j\le n}h_j\uparrow\mathbf1_U.
$$

由单调收敛定理，

$$
\mu(U)=\lim_n\int g_n\,d\mu=\lim_n\int g_n\,d\nu=\nu(U).
$$

**Step 4**　$X$ 本身 $\sigma$ 紧。对 $\nu$ 用第二步取闭集 $F\subseteq E$ 和开集 $V\supseteq E$。因 $V\setminus F$ 开，

$$
\begin{aligned}
\mu(V\setminus F)&=\nu(V\setminus F)<\varepsilon,\\
\mu(E)&\le\mu(V)=\nu(V)\le\nu(E)+\varepsilon,\\
\nu(E)&\le\nu(V)=\mu(V)\le\mu(E)+\varepsilon.
\end{aligned}
$$

令 $\varepsilon\downarrow0$ 得 $\mu=\nu$，故前两步适用于 $\mu$。$\square$

> [!note]- Remark
> 若一方等于 $+\infty$，两条不等式就迫使另一方也等于 $+\infty$。不能合写成 $|\mu(E)-\nu(E)|<\varepsilon$，因为无穷量之间未必能作差。

## 证明的直观思路

只知道 $\mu$ 在紧集上有限，直接去证外正则性，首先就会遇到如何为任意 Borel 集选择开外包的问题。若先用 $\int f\,d\mu$ 构造一个已知具有正则性的测度 $\nu$，目标就变为比较两个测度。

此时仍不能直接引用表示定理的唯一性，因为唯一性需要的条件恰好还没有在 $\mu$ 上验证。突破口在开集。只要开集能写成可数个紧集的并，它的指示函数就能由一列连续截断函数从下方逼近。两个测度对这些连续函数的积分相同，因此对每个开集的取值也相同。再用 $\nu$ 的逼近结论，便能同时控制 $\mu$ 的误差。

## 复盘

两次可数性各有用途。只知道 $X$ 是 $\sigma$ 紧的，便能把每个可测集截成有限测度的部分，前提是已经有了局部的内外逼近。若想从连续积分重建任意开集的测度，还需要在这个开集**内部**选取可数个紧集覆盖它。

## 补充

### 在 σ 有限子集上的逼近与完备化

允许 $\mu$ 定义在包含 Borel 集的 $\sigma$ 代数上。只假设紧集有限、所有可测集外正则、开集可由紧集内逼近。若 $A$ 自身是 $\sigma$ 有限的，可把它写成 $A=\bigcup_{j\ge1}A_j$，$\mu(A_j)<\infty$。对有限测度集，由[[24 正线性泛函的 Riesz 表示定理|先取紧集再去掉多余开集的论证]]取
$$
K_j\subseteq A_j\subseteq U_j,\qquad \mu(U_j\setminus K_j)<\varepsilon2^{-j},
$$
其中 $K_j$ 紧、$U_j$ 开。于是
$$
\mu\left(\bigcup_j U_j\setminus\bigcup_j K_j\right)<\varepsilon.
$$
逐次取 $\varepsilon=1/n$ 并合并内外近似，得到 Borel 集 $B\subseteq A\subseteq C$ 且 $\mu(C\setminus B)=0$。各 $K_j$ 的有限并递增到内近似，故 $\mu(A)=\sup_{K\subseteq A,\ K\text{ 紧}}\mu(K)$。整个空间无需 $\sigma$ 紧。

若改取测度的完备化，任一新增可测集 $E$ 都夹在原可测集 $E_1\subseteq E\subseteq E_2$ 之间，$\mu(E_2\setminus E_1)=0$。从外逼近 $E_2$ 即可。开集和紧集的测度都未改变，所以原来的三条性质仍成立。

## 推广

对每个 $n\ge1$，在夹逼结论中取 $\varepsilon=1/n$，得到 $F_n\subseteq E\subseteq V_n$。令

$$
A=\bigcup_{n\ge1}F_n,\qquad B=\bigcap_{n\ge1}V_n.
$$

于是 $A$ 为 $F_\sigma$ 集，$B$ 为 $G_\delta$ 集，且 $A\subseteq E\subseteq B$。由于 $\mu(B\setminus A)\le\mu(V_n\setminus F_n)<1/n$ 对每个 $n$ 成立，便有 $\mu(B\setminus A)=0$。

### 半有限化与内正则性

设 $\mu_\bullet$ 为[[18 有限、σ-有限与半有限测度的蕴含关系|测度的半有限化]]。由有限测度子集的紧逼近，
$$
\mu_\bullet(E)=\sup_{K\subseteq E,\ K\text{ 紧}}\mu(K)
=\sup_{K\subseteq E,\ K\text{ 紧}}\mu_\bullet(K).
$$
故 $\mu_\bullet$ 与 $\mu$ 在开集上相等。若 $\mu_\bullet$ 也对所有可测集外正则，则由开集上相等可推出处处相等。反向显然。于是
$$
\mu_\bullet\text{ 对所有可测集外正则}
\iff\mu_\bullet=\mu
\iff\text{每个可测局部零集都是零集}.
$$
最后一步由[[30 Lp 空间与本质上确界|局部零集与半有限性的关系]]。把所有集合的内逼近写进定义，可能改变原来的测度。

## 可提炼出的技术和思想

比较两个对所有 $C_c(X)$ 函数积分相同的测度时，先取 $K\subseteq U$，用[[连续截断法]]得到 $\mu(K)\le\nu(U)$。若开集能在内部用紧集逼近，就可取上确界得到 $\mu(U)\le\nu(U)$。交换两个测度再做一遍，所需的是另一边的内逼近性质，不能由第一次比较自动推出。

## 应用和例子

$\mathbb R^d$ 中的开集可由所有包含于其中、球心各坐标与半径均为有理数的闭球覆盖。这样的闭球只有可数多个，所以第二条适用于每个在紧集上有限的正 Borel 测度。这也说明，[[15 欧氏空间的正则 Borel 测度]]中要求的紧集有限性与外正则性，在欧氏空间中已经可以推出所有 Borel 集的内正则性。

### 无穷测度闭集未必能用紧集内逼近

给 $\mathbb R^2$ 配上距离
$$
d((x,y),(u,v))=\chi_{\{x\ne u\}}+|y-v|.
$$
这是第一坐标上的离散距离与第二坐标上的通常距离之和。每条竖线都是开闭集，半径小于 $1$ 的闭球是单条竖线上的紧区间，因而空间局部紧。紧集只能与有限条竖线相交，否则按竖线组成的开覆盖没有有限子覆盖。

由此，对 $f\in C_c(X)$ 可以定义正线性泛函
$$
\Lambda(f)=\sum_{x\in\mathbb R}\int_{\mathbb R}f(x,y)\,dy,
$$
因为只有有限项可能非零。取[[24 正线性泛函的 Riesz 表示定理|表示测度]] $\mu$。限制在任一条竖线上，紧支集连续函数可向外延为零，故由唯一性，该线上的测度就是一维 Lebesgue 测度。

令 $E=\mathbb R\times\{0\}$。它是闭集，任一紧子集只有有限个点，测度为零。但包含 $E$ 的开集 $U$ 在每条竖线上都包含一段正长度区间。若 $\mu(U)<\infty$，其中测度超过 $1/n$ 的竖直截面只能有有限多个，对 $n$ 取并也至多可数，矛盾。于是由外正则性，
$$
\mu(E)=\inf_{U\supseteq E,\ U\text{ 开}}\mu(U)=\infty,\qquad
\sup_{K\subseteq E,\ K\text{ 紧}}\mu(K)=0.
$$
这个空间不能由可数个紧集覆盖。正因为少了这样的覆盖，有限测度集合的内逼近结论无法逐块推广到 $E$。

在前述竖线空间中，设 $A$ 为 Borel 集，$A_x=\{y:(x,y)\in A\}$。若只有可数条竖截面非空，则 $\mu(A)=\sum_x m(A_x)$。若非空竖截面有不可数多条，任何开外包在这些线上都有正长度，故 $\mu(A)=\infty$。这正是[[30 Lp 空间与本质上确界|按局部零集取商的横轴例子]]中的测度限制到 Borel 集后的结果。$C_c(X)$ 中的函数也可逐线刻画，每条竖线上的限制都连续且有紧支集，仅有限条线上不恒为零。

---
[[25 紧 Hausdorff 空间的 Baire 集与表示测度|上一页]]　·　[[实分析导读|实分析目录]]　·　[[27 正 Borel 测度的支集|下一页]]
