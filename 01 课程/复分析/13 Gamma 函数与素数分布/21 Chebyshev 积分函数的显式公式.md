---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 289
---

## theorem

令 $c_1=\zeta'(0)/\zeta(0),\ c_0=\zeta'(-1)/\zeta(-1)$，用 $\rho$ 表示非平凡零点，计重。对 $x>1$，

$$
\boxed{\displaystyle
\psi_1(x)=\frac{x^2}2
-\sum_\rho\frac{x^{\rho+1}}{\rho(\rho+1)}
-c_1x+c_0
-\sum_{k\ge1}\frac{x^{1-2k}}{2k(2k-1)}.}
$$

两列和都绝对收敛，$x^s=e^{s\log x}$。

## 直观理解

[[20 素数定理与对数导数的围道移线|素数定理]]只跨过一个极点。如果想计入所有零点，就要在任意大的围道上控制对数导数。还有另一条路，先把对数导数拆成简单分式，让每个分式只面对有限个极点。

## 证明

**Step 1**　设 $\omega$ 遍历 $\zeta$ 的全部零点，$F(s)=(s-1)\zeta(s)$。由[[17 Riemann ξ 函数的增长阶与非平凡零点|一阶增长]]和[[10 Hadamard 因子分解定理与有限阶整函数|Hadamard 分解]]，

$$
\begin{aligned}
F(s)&=e^{A+Bs}\prod_\omega(1-s/\omega)e^{s/\omega},&
B&=F'(0)/F(0)=c_1-1,\\
-\frac{\zeta'}{\zeta}(s)&=\frac1{s-1}+1-c_1
-\sum_\omega\frac{s}{\omega(s-\omega)} .
\end{aligned}
$$

在避开极点的紧集上，尾项为 $O_K(|\omega|^{-2})$，故可取对数导数。

**Step 2**　在 $s=2+it$ 上，令 $R=|\omega|\ge4$。有

$$
\int_{\mathbb R}\frac{dt}{|s+1|\,|s-\omega|}
\le C\frac{\log(2+R)}{R}.
$$

事实上 $|t|>2R$ 时被积函数至多 $2/t^2$。在 $|t|\le2R$ 上，置 $a=|s+1|,\ b=|s-\omega|$，

$$
a+b\ge|1+\omega|\ge R/2,\quad
\frac1{ab}\le\frac2R\left(\frac1a+\frac1b\right),\quad
a\ge\sqrt{1+t^2},\quad b\ge\sqrt{1+(t-\Im\omega)^2}.
$$

由[[04 整函数的增长阶、Taylor 系数与零点密度|零点倒幂和]]，$\sum_\omega|\omega|^{-2}\log(2+|\omega|)<\infty$。乘 $x^{s+1}/(s(s+1))$ 后，各零点项的绝对积分之和有限。

**Step 3**　令 $K_x(s)=x^{s+1}/(s(s+1))$。在[[18 Perron 积分与 Chebyshev 函数的平滑化|平滑 Perron 积分]]中逐项向左闭合。每个有理因子在大半圆上为 $O_\omega(|s|^{-2})$，$|x^{s+1}|\le x^3$。按内部极点分别有

$$
\begin{aligned}
\frac1{2\pi i}\int_{(2)}\frac{K_x(s)}{s-1}ds&=x^2/2-x+1/2,\\
\frac1{2\pi i}\int_{(2)}K_x(s)ds&=x-1,\\
\frac1{2\pi i}\int_{(2)}K_x(s)\frac{s}{\omega(s-\omega)}ds
&=\frac{x^{\omega+1}-1}{\omega(\omega+1)}.
\end{aligned}
$$

**Step 4**　第一步在 $s=-1$ 取值，有

$$
-c_0=\tfrac12-c_1-\sum_\omega\frac1{\omega(\omega+1)}.
$$

合并三项，常数为 $c_1-1/2+\sum_\omega1/(\omega(\omega+1))=c_0$。分出 $\omega=-2k$ 即得结论。

> [!note]- Remark
> 可在原被积函数中直接复查两个符号。$s=-1$ 时 $1/s=-1$，与对数导数前面的负号相乘，故常数为 $+c_0$。若 $\rho$ 为单零点，则 $-\zeta'/\zeta$ 的留数为 $-1$，余下因子在 $\rho$ 处是 $x^{\rho+1}/(\rho(\rho+1))$。重根则按重数累加。

## 证明的直观思路

无限条极点同时留在一个不断扩大的矩形里，靠近零点时对数导数的大小很难估计。初等因子中看似多余的 $e^{s/\omega}$ 恰好使每个简单分式多减去常数项。配上积分核后，逐项积分的代价只比 $|\omega|^{-2}$ 多一个对数，因而完全可和。

## 复盘

$x^2/2$ 来自极点，指数的实部决定各零点项的大小，虚部决定它沿 $\log x$ 方向的振荡频率。不能只对绝对收敛的级数逐项求导来恢复跳跃函数。[[22 素数计数误差与 ζ 函数的无零区域|素数计数误差与零点位置]]改用差分，并对低、高两段分别估计。

---
[[20 素数定理与对数导数的围道移线|上一页]]　·　[[复分析导读|复分析目录]]　·　[[22 素数计数误差与 ζ 函数的无零区域|下一页]]
