---
tags:
- math
- 实分析
- 类型/定理
- 细讲
aliases:
- 托内利定理
顺序: 174
出处: 实分析.docx
原稿段: 930–933
同一原稿另引: 937–938、939–940
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

Fubini-Tonelli Theorem: $\sigma$ -finite $(X,\mathcal{M},\mu)$ and $(Y,\mathcal{N},\nu)$

1.(Tonelli) if $f\in L^{+}(X\times Y)$ ,then $g(x)=\int f_{x}d\nu\in L^{+}(X)$ and $h(y)=\int f^{y}d\mu\in L^{+}(Y)$

and 

$$
\begin{aligned}&\int fd(\mu\times\nu)=\int d\mu\int f(x,y)d\nu\\&\quad =\int d\nu\int f(x,y)d\mu\end{aligned}
$$

(*)

## 直观理解

等式三端允许同为 $+\infty$。非负性杜绝了正负抵消，因此可以先交换积分次序，再判断结果是否有限。

例如取 $Y=\mathbb N$ 赋予计数测度，Tonelli 定理就化为非负函数列上的 $\int\sum_j f_j=\sum_j\int f_j$；具体计算见[[45 Gamma 与 Riemann ζ 函数的积分联系|Gamma 与 Riemann ζ 函数的积分联系]]。

## proof

**Step 1**

suppose $f=\chi_{E}$ , $E\in\mathcal{M}\otimes\mathcal{N}$ ,then $f_{x}(y)=\chi_{E_{x}}(y)$ ,thus $\int f_{x}d\nu=\nu(E_{x})$

use section measure theorem 

$$
\begin{aligned}&\int\chi_{E}d(\mu\times\nu)=\mu\times\nu(E)\\&\quad =\int\nu(E_{x})d\mu=\int d\mu\int f_{x}d\nu\end{aligned}
$$

> [!note]- Remark
> [[07 截面测度定理|截面测度定理]]同时保证 $x\mapsto\nu(E_x)$ 可测，所以外层积分有意义。

**Step 2**

for simple functions,Tonelli theorem holds.let simple $f_{n}\nearrow f$ ,then $f_{n}$ 可测 $\Rightarrow f$ 可测

$$
\begin{aligned}&\int gd\mu\mathop{=}\limits^{\mathrm{MCT}}\lim\int g_{n}d\mu\\&\quad =\lim\int f_{n}d(\mu\times\nu)\mathop{=}\limits^{\mathrm{MCT}}\int fd(\mu\times\nu)\end{aligned}
$$

> [!note]- Remark
> 原稿省去了内层的单调收敛步骤：令 $g_n(x)=\int_Y f_n(x,y)\,d\nu(y)$，固定 $x$ 在 $Y$ 上用单调收敛定理得 $g_n(x)\uparrow g(x)$，从而确立 $g$ 的可测性；随后再分别在 $X$ 与 $X\times Y$ 上各用一次单调收敛定理即可。互换两个空间即得另一式。

## 证明的直观思路

非负函数的积分可能无穷大，不能靠估计两种积分之差来证明相等。应从两边都能直接计算的函数开始，再让近似值从同一个方向递增。

从指示函数 $\mathbf1_E$ 出发，其内层积分恰好就是截面测度；有限线性组合推广到非负简单函数，再用单调递增的简单函数列从下方逼近一般非负可测函数，于是内层与外层的极限都能用单调收敛定理处理。

## 复盘

### 与 Fubini 定理的分界

若 $f$ 兼取正负值，拆分后可能出现 $\infty-\infty$，因此套用[[10 Fubini 定理|Fubini 定理]]前务必先用 Tonelli 定理检验 $|f|$ 是否可积。完整合并证明见[[11 Fubini–Tonelli 定理的截面测度证法|Fubini–Tonelli 定理的截面测度证法]]。

## 推广

### 有限测度的可数和

若 $\mu=\sum_j\mu_j,\ \nu=\sum_k\nu_k$，各项均为有限正测度，对任何非负乘积可测函数 $f$ 仍有
$$
\int\!\int f\,d\nu\,d\mu
=\sum_{j,k}\int\!\int f\,d\nu_k\,d\mu_j
=\sum_{j,k}\int\!\int f\,d\mu_j\,d\nu_k
=\int\!\int f\,d\mu\,d\nu.
$$
第一步对指示函数由测度的和成立，再由单调逼近推广。内层积分是可测函数的非负级数，故可测。中间只对各对有限测度使用 Tonelli 定理。

每个 $\sigma$ 有限测度可分块写成这种和。反向不成立，例如 $\sum_{j\ge1}\delta_0$ 在单点 $0$ 上就有无穷质量。上述计算只证明两种累次积分相等，不能据此推出任意此类乘积测度的唯一性。

## 可提炼出的技术和思想

把计数测度看成其中一个因子，[[截面法与积分换序]]就变成了逐项积分。若 $g_k\ge0$ 可测，在另一个 $\sigma$ 有限空间上有
$$
\sum_k\int g_k\,d\mu=\int\sum_k g_k\,d\mu.
$$
也可直接用[[单调逼近与序连续性]]对部分和证明，后一条路甚至无需 $\mu$ 为 $\sigma$ 有限。

## 注意

令 $\mu=m$ 为实线上的 Lebesgue 测度，$\nu$ 为实线上的计数测度，$D=\{(x,y):x=y\}$。则
$$
\int\!\int\chi_D\,d\nu(y)\,dm(x)=\int1\,dm=\infty,\qquad
\int\!\int\chi_D\,dm(x)\,d\nu(y)=\int0\,d\nu=0.
$$
即使非负也不能对任意两种测度换序。这里的计数测度甚至不能写成有限测度的可数和，每个有限测度至多在可数个单点上有正质量。

## 应用和例子

### 距离函数与奇异积分

设 $F\subseteq\mathbb R$ 闭，$m(F^c)<\infty$，$\delta(y)=d(y,F)$。由三角不等式 $|\delta(x)-\delta(y)|\le|x-y|$。考虑非负积分
$$
I(x)=\int_{\mathbb R\setminus\{x\}}\frac{\delta(y)}{|x-y|^2}\,dy.
$$
若 $x\notin F$，则 $\delta(x)>0$，在其附近 $\delta(y)\ge\delta(x)/2$，故 $I(x)=\infty$。若 $x\in F$，直接估计 $\delta(y)\le |x-y|$ 只得到不可积的 $1/|x-y|$。改为对整个 $F$ 求积分，固定 $y\notin F$ 时，所有 $x\in F$ 都在距离 $\delta(y)$ 之外。因此
$$
\int_F I(x)\,dx
=\int_{F^c}\delta(y)\int_F\frac{dx}{|x-y|^2}\,dy
\le\int_{F^c}\delta(y)\frac{2}{\delta(y)}\,dy
=2m(F^c).
$$
这里 $y\in F$ 时分子为零，先令对角线上被积函数为零再换序即可。于是 $I$ 在 $F$ 上几乎处处有限。这个估计的关键是交换观察方向后，原来导致发散的点附近恰好空出一段区间。

对 $a_{mn}\ge0$，每个有限指标集都含于一个有限矩形，故
$$
\sup_{F\subset\mathbb N^2,\ F\text{ 有限}}\sum_{(m,n)\in F}a_{mn}
=\sup_M\sup_N\sum_{m\le M,n\le N}a_{mn}
=\sum_m\sum_n a_{mn}.
$$
交换两个上确界即可换序。这是两因子都取计数测度时的直接证明。若 $\sum_{m,n}|a_{mn}|<\infty$，分别对实虚部的正负部分使用它，四项均有限，因而复数项也能换序。

---
[[08 测度核诱导的联合测度|上一页]]　·　[[实分析导读|实分析目录]]　·　[[10 Fubini 定理|下一页]]
