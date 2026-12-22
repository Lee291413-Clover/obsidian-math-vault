---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 379
---

## theorem

设 $X$ 紧且 Hausdorff。使所有实连续函数可测的最小 $\sigma$ 代数称为 **Baire $\sigma$ 代数**，记作 $\mathcal B_0(X)$。有
$$
\mathcal B_0(X)=\sigma\{K:K\text{ 为闭 }G_\delta\text{ 集}\}\subseteq\mathcal B(X).
$$
闭集属于 $\mathcal B_0(X)$ 当且仅当它是 $G_\delta$ 集。每个有限正 Baire 测度均可用开 Baire 集从外、紧 Baire 集从内逼近。每个 $C(X,\mathbb R)$ 上的正线性泛函恰有一个这样的表示测度。

## 证明

**Step 1**　对 $f\in C(X,\mathbb R)$，
$$
\{f\le a\}=\bigcap_{n\ge1}\{f<a+1/n\}.
$$
反之，若 $K=\bigcap_n U_n$ 闭且各 $U_n$ 开，由 Urysohn 引理取连续函数
$$
0\le f_n\le1,\qquad f_n|_K=0,\qquad f_n|_{U_n^c}=1.
$$
则 $f=\sum_n2^{-n}f_n$ 一致收敛，$K=\{f=0\}$。故
$$
\mathcal B_0(X)=\sigma\{K:K\text{ 为闭 }G_\delta\text{ 集}\}\subseteq\mathcal B(X).
$$

**Step 2**　设 $K$ 为非空闭 Baire 集。由[[09 生成 σ-代数的可数生成元刻画|可数生成元刻画]]取连续函数列 $u_n$，使
$$
K\in\sigma(u_n:n\ge1),\qquad T(x)=(u_n(x))_{n\ge1}\in\mathbb R^{\mathbb N}.
$$
因 $K$ 是纤维的并，$T(K)$ 紧，对乘积拓扑的相容度量 $d$ 有
$$
K=T^{-1}(T(K))
=\bigcap_{m\ge1}\{x:d(T(x),T(K))<1/m\}.
$$
故 $K$ 为 $G_\delta$ 集，空集亦然。

> [!note]- Remark
> 若 $T(x)=T(y)$，每个生成集 $u_n^{-1}(B)$ 都同时包含或同时不包含这两点。满足这一性质的集合对取补和可数并封闭，所以 $K$ 也无法区分它们。这正是 $T^{-1}(T(K))\subseteq K$ 的理由。

**Step 3**　设 $\mu$ 是有限正 Baire 测度。令 $\mathcal D$ 为满足下式的 Baire 集 $A$ 所成的族，其中 $K,U$ 分别为紧、开 Baire 集，
$$
\forall\varepsilon>0,\quad\exists K\subseteq A\subseteq U,\qquad
\mu(U\setminus K)<\varepsilon.
$$
由 $\{|f|<1/n\}\downarrow\{f=0\}$，所有闭 $G_\delta$ 集均属 $\mathcal D$。又
$$
K\subseteq A\subseteq U\Longrightarrow U^c\subseteq A^c\subseteq K^c,
\qquad \mu(K^c\setminus U^c)=\mu(U\setminus K).
$$
对 $A=\bigcup_j A_j$，$A_j\in\mathcal D$，取 $K_j\subseteq A_j\subseteq U_j$ 使 $\mu(U_j\setminus K_j)<\varepsilon2^{-j-1}$。由 $\mu(X)<\infty$，当 $N$ 充分大时，
$$
\mu\left(\bigcup_j U_j\setminus\bigcup_{j\le N}K_j\right)
\le\sum_j\mu(U_j\setminus K_j)
+\mu\left(A\setminus\bigcup_{j\le N}A_j\right)<\varepsilon.
$$
故 $\mathcal D=\mathcal B_0(X)$。

> [!note]- Remark
> 外逼近可以保留全部开集，内逼近只取前 $N$ 个紧集。可数个紧集的并未必紧，截去尾部所需的误差由 $\mu(A)<\infty$ 保证。

**Step 4**　将[[24 正线性泛函的 Riesz 表示定理|Riesz 表示测度]]限制到 $\mathcal B_0(X)$ 即得存在性。对任一表示测度，
$$
(1-n|f|)^+\downarrow\chi_{\{f=0\}}
\quad\Longrightarrow\quad
\mu\{f=0\}=\lim_n\Lambda\big((1-n|f|)^+\big).
$$
零点集族含 $X$，对有限交封闭且生成 $\mathcal B_0(X)$，故由有限测度唯一性得证。

## 证明的直观思路

连续函数能区分任意两点，但要用它们辨认一个集合，只能执行可数次集合运算。把真正参与构造的函数收集成一个可数坐标映射，就能到一个可度量空间中判断该集合的复杂程度。

## 复盘

第二可数的紧 Hausdorff 空间可度量化，所以所有闭集都是 $G_\delta$ 集，Baire 集与 Borel 集相同。缺少可数性时，连续函数的积分仍唯一确定 Baire 测度，推广到 Borel 集则要留意正则性。

## 可提炼出的技术和思想

[[可数生成与可数依赖]]先找出一个集合实际使用的可数多个函数，再观察它是否能把同一纤维中的点分开。这里闭性与紧性进一步把这个信息转成 $G_\delta$ 性质。

## 应用和例子

### 可分的紧空间仍可能没有可数基

设 $I=[0,1]$，$X=I^I$ 取乘积拓扑。由[[48 Tychonoff 乘积定理]]，$X$ 紧。只有有限个有理分点、各段取有理值的右连续阶梯函数（末点另取有理值）构成可数稠密集。因为每个基本开集只约束有限个自变量，可以用有理分点将它们分开。

但即使在一个点处也不存在可数邻域基。否则在每个基元中取含该点的基本柱集，所有受约束的坐标合起来至多可数。另取一个未受约束的坐标，将它限制到一个真开邻域，前面的每个柱集都不能包含在这个新邻域内。相同论证适用于任一至少有两点的 Hausdorff 空间的不可数次幂。

另一方面，由[[58 Stone–Weierstrass 定理|Stone–Weierstrass 定理]]，连续实函数可由有限坐标多项式一致逼近，故每个连续函数只依赖可数个坐标。具有此性质的集合对补和可数并封闭，所以每个 Baire 集都只依赖可数个坐标。对 Baire 可测实函数只需再合并有理水平集使用的坐标。单点必须指定所有坐标，故它是闭 Borel 集，却不是 Baire 集。


### 两个紧空间的 Baire 乘积

若 $X,Y$ 均为紧 Hausdorff 空间，则
$$
\mathcal B_0(X\times Y)=\mathcal B_0(X)\otimes\mathcal B_0(Y).
$$
两个投影连续，故右侧包含于左侧。反过来，有限和 $\sum_i f_i(x)g_i(y)$，$f_i\in C(X,\mathbb R),g_i\in C(Y,\mathbb R)$，构成含常数并分离点的代数。由[[58 Stone–Weierstrass 定理|Stone–Weierstrass 定理]]，任意连续实函数都是这些和的一致极限，故对右侧可测。与[[15 乘积 σ 代数与 Borel 结构|Borel 乘积]]对比，这里无须可数基。

---
[[24 正线性泛函的 Riesz 表示定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[26 局部紧空间上 Borel 测度的内外正则性|下一页]]
