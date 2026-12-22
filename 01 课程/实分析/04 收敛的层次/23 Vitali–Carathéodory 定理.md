---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 146
---

## theorem

设 $f$ 是 $\mathbb R^d$ 上实值 Lebesgue 可积函数。对每个 $\varepsilon>0$，存在上半连续的 $u$ 和下半连续的 $v$，使
$$
u\le f\le v\quad\text{处处成立},\qquad
\int_{\mathbb R^d}(v-u)\,dm<\varepsilon.
$$
这里 $u$ 可在零测集上取 $-\infty$，$v$ 可在零测集上取 $+\infty$。更一般地，在 Hausdorff 空间上，若开集可测且有限测度可测集能由紧集内逼近、开集外逼近，同一证明仍成立。

## 直观理解

对于 $f=\chi_E$，从内部选紧集 $K$，从外部选开集 $U$，就有 $\chi_K\le f\le\chi_U$。闭集的指示函数上半连续，开集的指示函数下半连续。一般函数的困难在于，要对许多层同时逼近，并且合起来以后仍然保持半连续性。

## 证明

**Step 1**　设 $f\ge0$。取非负简单函数 $0=s_0\le s_j\uparrow f$。逐项展开非零水平集，由单调收敛定理，

$$
\begin{aligned}
f&=\sum_{j\ge1}(s_j-s_{j-1})=\sum_{k\ge1}c_k\chi_{E_k},\qquad c_k>0,\\
\sum_k c_km(E_k)&=\int f\,dm<\infty
\ \Longrightarrow\ m(E_k)<\infty.
\end{aligned}
$$

**Step 2**　由正则性和[[几何级数误差分配法]]，取紧集 $K_k$、开集 $U_k$ 及 $N$ 使

$$
K_k\subseteq E_k\subseteq U_k,\quad
c_km(U_k\setminus K_k)<2^{-k-1}\varepsilon,\quad
\sum_{k>N}c_km(E_k)<\varepsilon/2.
$$

由[[54 半连续函数与水平集|半连续函数的求和性质]]，

$$
\underbrace{\sum_{k\le N}c_k\chi_{K_k}}_{u\ \text{上半连续}}
\le f\le
\underbrace{\sum_{k\ge1}c_k\chi_{U_k}}_{v\ \text{下半连续}}.
$$

于是

$$
\begin{aligned}
\int(v-u)\,dm
&=\sum_{k\le N}c_km(U_k\setminus K_k)+\sum_{k>N}c_km(U_k)\\
&\le\sum_kc_km(U_k\setminus K_k)+\sum_{k>N}c_km(E_k)<\varepsilon.
\end{aligned}
$$

> [!note]- Remark
> 若下界也取无穷和，上半连续性未必保留。例如 $\chi_{[1/n,1]}\uparrow\chi_{(0,1]}$，极限在零点失去上半连续性。因此下界需要截断，尾项的积分须单独估计。若原展开只有有限项，保留全部项即可。

**Step 3**　分别取 $u_\pm\le f^\pm\le v_\pm$，各自积分误差小于 $\varepsilon/2$。由 $u_\pm$ 处处有限，

$$
\begin{aligned}
u&=u_+-v_-\le f\le v_+-u_-=v,\\
\int(v-u)\,dm&=\int(v_+-u_+)\,dm+\int(v_--u_-)\,dm<\varepsilon.
\end{aligned}
$$

$u$ 上半连续，$v$ 下半连续。由可积性，无穷值只可能出现在零测集上。$\square$

## 证明的直观思路

若内外两侧都取无穷级数，内部的上半连续性可能丢失。若两侧都截断，外侧就未必还能逐点盖住 $f$。只有下界可以安全地舍去正项，而可积性恰好保证舍去的尾部足够小。

## 复盘

逐点次序和积分精度依靠不同的事实。集合的包含关系保证处处成立的夹逼，可积性与正则性分别控制截断和替换集合的损失。与[[22 Lusin 定理]]比较，这里始终保留每一个点的大小关系，代价是只要求单侧连续性。

## 可提炼出的技术和思想

区分[[上下包络与单侧逼近]]的两种方向，可以从指示函数看起。若 $K\subseteq E\subseteq U$，其中 $K$ 紧、$U$ 开，则 $\chi_K$ 上半连续，$\chi_U$ 下半连续。乘以负系数时，上下界的位置和半连续性的方向一起交换。这就解释了构造 $f^+-f^-$ 的下界时为什么要取正部的内逼近、负部的外逼近。

## 注意

方向不能任意交换。若 $K\subseteq[0,1]$ 是正测度、无内点的紧集，而下半连续函数 $w$ 满足 $w\le\chi_K$，则开集 $\{w>0\}\subseteq K$ 只能为空。因此从下方用这样的 $w$ 逼近，积分误差至少为 $m(K)$。

---
[[22 Lusin 定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[24 Ky Fan 距离与依测度收敛|下一页]]
