---
tags:
  - math
  - 实分析
  - 类型/定义
  - 细讲
顺序: 381
---

## definition

设 $X$ 是局部紧 Hausdorff 空间，正 Borel 测度 $\mu$ 对开集具有紧集内正则性。定义
$$
S=\operatorname{supp}\mu=\{x\in X:\text{每个包含 }x\text{ 的开集 }U\text{ 都满足 }\mu(U)>0\}.
$$
则 $S$ 是最小的闭满测集，即 $\mu(X\setminus S)=0$，且每个补集为零测集的闭集都包含 $S$。

## 证明

**Step 1**　记 $\mathcal U_0=\{U:U\text{ 开},\ \mu(U)=0\}$。由定义，

$$
G:=X\setminus S=\bigcup_{U\in\mathcal U_0}U\quad\text{开}.
$$

若 $K\subseteq G$ 紧，取有限子覆盖 $U_1,\ldots,U_n\in\mathcal U_0$。由内正则性，

$$
\mu(K)\le\sum_{j=1}^n\mu(U_j)=0,\qquad
\mu(G)=\sup_{\substack{K\subseteq G\\K\text{ 紧}}}\mu(K)=0.
$$

> [!note]- Remark
> $\mathcal U_0$ 可能不可数，不能直接对整个并使用可数次可加性。先看里面的任意紧集，只需有限多个零测开集就够了。

**Step 2**　$S=G^c$ 闭。对任意闭集 $F$，

$$
\mu(F^c)=0\ \Longrightarrow\ F^c\in\mathcal U_0
\ \Longrightarrow\ F^c\subseteq G
\ \Longrightarrow\ S\subseteq F.
\qquad\square
$$

## 证明的直观思路

每个支集外的点附近都有一个零测开集。若直接对这些邻域取并，指标集可能不可数，可数可加性帮不上忙。把问题限制到一个紧集上，每次只需有限个邻域。开集的内正则性随后允许遍历所有这样的紧集。

## 复盘

在第二可数空间里，也可以直接挑出可数个零测基开集覆盖 $G$。一般空间没有这个保证，[[26 局部紧空间上 Borel 测度的内外正则性|紧集内逼近]]正好弥补了这一点。当 $X$ 紧且 $\mu(X)=1$，$S$ 便是唯一最小的紧满测集。

## 推广

有限正则符号测度或复测度 $\nu$ 的支集定义为 $\operatorname{supp}|\nu|$。相互奇异不要求拓扑支集不交。分别枚举 $\mathbb Q$ 与 $\sqrt2+\mathbb Q$ 为 $(r_n),(s_n)$，令
$$
\nu=\sum_{n\ge1}2^{-n}\delta_{r_n}-\sum_{n\ge1}2^{-n}\delta_{s_n}.
$$
两组点不交，故两项恰为 Jordan 正负部。两组点又都稠密，所以 $\operatorname{supp}\nu^+=\operatorname{supp}\nu^-=\mathbb R$。

## 其它视角

### 连续函数的几乎处处等式在哪里逐点成立

若两个连续函数 $f,g$ 满足 $f=g$ 几乎处处，究竟能在哪些点断定它们必定相等？答案正是 $\operatorname{supp}\mu$ 上的每一点。

若 $x$ 属于支集而 $f(x)\ne g(x)$，取 $\varepsilon=|f(x)-g(x)|/2$。由连续性，开集
$$
U=\{y:|f(y)-g(y)|>\varepsilon\}
$$
包含 $x$，故 $\mu(U)>0$，与假设矛盾。反过来，若 $x$ 不属于支集，取含 $x$ 的零测开集 $V$。由[[12 局部紧空间的截断函数|连续截断函数]]，可取 $\varphi\in C_c(X)$ 在 $x$ 处为 $1$，支集包含于 $V$。它和零函数几乎处处相等，却在 $x$ 处不同。

因此[[44 高斯核逼近与 Fourier 反演定理|Fourier 反演]]中两个连续代表从几乎处处相等推到处处相等，用到了 Lebesgue 测度的支集是整个空间。换成 $\delta_0$，几乎处处相等就只能确定原点的值。

## 可提炼出的技术和思想

可用[[连续截断法]]把支集改写成检验函数的条件。对每个 $x$，
$$
x\in\operatorname{supp}\mu
\iff
\int\varphi\,d\mu>0\quad
\text{对每个满足 }\varphi\ge0,\ \varphi(x)>0\text{ 的 }\varphi\in C_c(X).
$$
正向在 $\{\varphi>\varphi(x)/2\}$ 上估计积分。反向若有包含 $x$ 的零测开集，在其中取一个在 $x$ 处为 $1$ 的截断函数便得到矛盾。

## 注意

若一个紧空间有不可数个孤立点，则不存在紧集有限的满支集正 Borel 测度。每个开单点必须有正质量，而有限测度下每个 $\{\mu(\{x\})\ge1/n\}$ 只能有有限个点。这适用于不可数离散空间的单点紧化，也适用于序数区间 $[0,\omega_1]$，其中所有后继序数都是孤立点。

在 $[0,\omega_1)$ 上也不可能有这样的测度。否则某个 $1/n$ 会被不可数多个单点的质量达到或超过。任选其中可数无穷多个，它们的上确界仍是可数序数，故已同处一个紧初段，与紧集测度有限矛盾。

## 应用和例子

实线上任意非空闭集 $K$ 都可以成为一个概率测度的支集。取值域稠密于 $K$ 的点列 $(x_j)_{j\ge1}$，令 $\mu=\sum_{j\ge1}2^{-j}\delta_{x_j}$。与 $K$ 相交的开集必包含某个 $x_j$，因而有正测度，$K$ 外则有零测邻域。空集由零测度实现。对照[[25 函数的支集与非零集|连续函数的支集]]，两种支集可实现的范围不同。

---
[[26 局部紧空间上 Borel 测度的内外正则性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[28 有限符号测度与复测度的正则性|下一页]]
