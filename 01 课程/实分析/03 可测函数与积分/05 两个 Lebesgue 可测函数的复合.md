---
tags:
- math
- 实分析
- 类型/辨析
- 细讲
顺序: 69
出处: 实分析.docx
原稿段: 412–415
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

Lebesgue-measurable:= $(\mathcal{L},\mathcal{B}_{\mathbb{C}})$ -measurable

$f,g:\mathbb{C}\to\mathbb{C}$ are Lebesgue-measurable but $f\circ g$ 不一定勒贝格可测

if $f$ is Borel-measurable then $f\circ g$ is Lebesgue-measurable

## 直观理解

### 这和复合可测定理矛盾吗

在实线或复平面上，通常说 $g$ 为 Lebesgue 可测函数，是指定义域配 Lebesgue σ 代数 $\mathcal L$，而值域配 Borel σ 代数 $\mathcal B$。这个不对称的约定对函数复合有实质影响。

若外层函数 $f$ 只是 Lebesgue 可测，对 Borel 集 $C$，原像 $f^{-1}(C)$ 可能落在 $\mathcal L\setminus\mathcal B$ 中；但内层函数 $g$ 的条件只保证 Borel 集的原像可测，因此[[01 可测映射与复合|可测映射与复合]]的第二步在这里可能卡住。

## proof

**Step 1**　**正面结论：外层 Borel 可测则复合 Lebesgue 可测。** 若 $f$ 为 $(\mathcal B,\mathcal B)$-可测且 $g$ 为 $(\mathcal L,\mathcal B)$-可测，则对任意 Borel 集 $C\in\mathcal B$，逐层取原像即得

$$
C\in\mathcal B \implies f^{-1}(C)\in\mathcal B \implies (f\circ g)^{-1}(C)=g^{-1}\bigl(f^{-1}(C)\bigr)\in\mathcal L.
$$

**Step 2**　**实线反例的几何准备：把零测 Cantor 集映成正测度集。** 取[[16 三分 Cantor 集|三分 Cantor 集]] $K\subseteq[0,1]$ 与[[18 Cantor–Lebesgue 函数|Cantor–Lebesgue 函数]] $H:[0,1]\to[0,1]$，定义

$$
h(x)=x+H(x),\qquad x\in[0,1].
$$

因为 $x$ 严格递增且 $H$ 单调不减、连续，故 $h:[0,1]\to[0,2]$ 是严格递增的连续双射（同胚）。将 $[0,1]\setminus K=\bigsqcup_{n=1}^\infty I_n$ 写成全部被删去开间隙的不交并，每个 $I_n$ 上 $H$ 取常数 $c_n$，因而 $h$ 在 $I_n$ 上仅作平移 $h(I_n)=I_n+c_n$。由平移不变性与 $m(K)=0$ 得

$$
\begin{aligned}
m\bigl(h([0,1]\setminus K)\bigr) &= \sum_{n=1}^{\infty} m\bigl(h(I_n)\bigr) = \sum_{n=1}^{\infty} m(I_n) = m([0,1]\setminus K) = 1, \\
m\bigl(h(K)\bigr) &= m([0,2]) - m\bigl(h([0,1]\setminus K)\bigr) = 2 - 1 = 1 > 0.
\end{aligned}
$$

**Step 3**　**构造一维 Lebesgue 可测函数 $f,g$ 使 $f\circ g$ 不可测。** 因为 $m(h(K))=1>0$，在 $h(K)$ 中按“差为有理数”的等价关系每类选一个代表，可取到 Lebesgue 不可测子集 $V\subseteq h(K)$（若 $V$ 可测，其在有界范围内的两两不交有理平移迫使 $m(V)=0$，而可数个有理平移却覆盖正测度集 $h(K)$，矛盾）。令 $g=h^{-1}$ 在 $[0,2]$ 上定义，并在 $[0,2]$ 两侧按端点值作常值延拓（故 $g:\mathbb R\to[0,1]$ 连续，从而 Lebesgue 可测）。取

$$
B=g(V)\subseteq K,\qquad f=\mathbf 1_B.
$$

由于 $B\subseteq K$ 且 $m(K)=0$，由 Lebesgue 测度的完备性知 $B\in\mathcal L$（$m(B)=0$），故 $f$ 是 Lebesgue 可测函数；然而复合函数取值为 $1$ 的点集满足

$$
[0,2]\cap(f\circ g)^{-1}(\{1\})=[0,2]\cap g^{-1}(B)=h(B)=V\notin\mathcal L,
$$

故 $(f\circ g)^{-1}(\{1\})\notin\mathcal L$，即 $f\circ g$ 不可测。这一构造在[[18 单调映射与可测性的陷阱|单调映射与可测性的陷阱]]中还会从单调函数的视角再审视一次。

**Step 4**　**把反例提升到复平面 $\mathbb C$。** 定义仅依赖实部的函数

$$
\widetilde f(x+iy)=f(x),\qquad \widetilde g(x+iy)=g(x)\qquad (x,y\in\mathbb R).
$$

显然 $\widetilde g:\mathbb C\to\mathbb C$ 连续（从而二维 Lebesgue 可测）。对 $\widetilde f=\mathbf 1_{B\times\mathbb R}$，将其包在可数个二维零测集之并中：

$$
B\times\mathbb R\subseteq\bigcup_{n=1}^{\infty}\bigl(K\times[-n,n]\bigr),\qquad m_2\bigl(K\times[-n,n]\bigr)=m(K)\cdot 2n=0,
$$

由二维 Lebesgue 测度的完备性知 $B\times\mathbb R$ 是零测可测集，故 $\widetilde f$ 二维 Lebesgue 可测。若 $\widetilde f\circ\widetilde g$ 可测，则

$$
\bigl([0,2]\times[0,1]\bigr)\cap(\widetilde f\circ\widetilde g)^{-1}(\{1\})=V\times[0,1]
$$

也将是二维 Lebesgue 可测集；但由[[12 完备乘积与欧氏空间的截面|完备乘积与欧氏空间的截面]]，几乎每个 $y\in[0,1]$ 对应的水平截面都应一维可测，而所有 $y\in(0,1)$ 的水平截面全是不可测集 $V$，矛盾。

## 证明的直观思路

正面结论按定义逐层取原像即可。反例的核心是找一个 Lebesgue 可测集 $B$ 和一个连续映射 $g$，使 $g^{-1}(B)$ 成为不可测集：只要让 $B$ 藏在某个零测集里，它就自动 Lebesgue 可测；同时让这个零测集在 $g$ 下的原像具有正测度，从而能在其中挑出不可测集。

## 复盘

连续性只能保证 Borel 集的原像仍是 Borel 集。要让内层函数能处理全部 Lebesgue 可测集，还必须额外控制那些从零测集中任意挑出的子集——例如，若每个 Borel 零测集的原像仍为零测集，借助[[26 测度与完备化|测度与完备化]]便可将结论推广到整个 Lebesgue σ 代数。

## 可提炼出的技术和思想

这里有两个可以分开检验的问题。若 $T$ 把零集的原像变成可测的正测度集，复合可能仍可测，但在等价类上就不能随意更换外层函数。比如 $T\equiv0$ 时每次复合都为常数，却能察觉外层函数在单点 $0$ 的改值。后一项要求见[[模零等价与代表元的选择]]。

## 应用和例子

### 连续函数可以把零测集映成不可测集

设 $F$ 是[[18 Cantor–Lebesgue 函数|Cantor 函数]]，$C$ 是三分 Cantor 集。由 $F(C)=[0,1]$，对任一不可测集 $V\subseteq[0,1]$ 都有
$$
N=C\cap F^{-1}(V)\subseteq C,\qquad m(N)=0,\qquad F(N)=V.
$$
这里没有声称 $F^{-1}(V)$ 可测。$N$ 可测仅因为它是零测集的子集。这个例子与复合问题互相补充，分别考察连续映射的像与原像。

---
[[04 在子集上可测与迹 σ 代数|上一页]]　·　[[实分析导读|实分析目录]]　·　[[06 可测映射与坐标判别|下一页]]
