---
tags:
- math
- 复分析
- 类型/定理
- 细讲
顺序: 82
出处: 复分析.docx
原稿段: 261–266
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## theorem

**Theorem:** analytic $f:D\to\mathbb{C}$ , $D\subset\mathbb{C}$ open, $U_{R}(a)\subseteq D$

then $f(z)=\sum\limits_{0}^{\infty} a_{n}(z-a)^{n}$ for $\forall z\in U_{R}(a)$ ,where $a_{n}=\frac{f^{(n)}(a)}{n!}=\frac{1}{2\pi i}\oint_{|\zeta-a|=\rho}\frac{f(\zeta)}{(\zeta-a)^{n+1}}d\zeta$

## 直观理解

即便已经证明任意阶导数都存在，仍未回答 Taylor 级数是否收敛到 $f$ 本身。答案取决于展开圆盘内的全纯性。只要以 $a$ 为圆心的整个开圆盘 $U_R(a)$ 都含于全纯区域内，同一组 Taylor 系数就能在整个圆盘内还原出 $f$。

## proof

**Step 1**

given $\rho\in(0,R)$ ,we have $f(z)=\frac{1}{2\pi i}\oint_{|\zeta-a|=\rho}\frac{f(\zeta)}{(\zeta-z)}d\zeta$ for $|z-a|<\rho$

**Step 2**

$$
\begin{aligned}&\frac{1}{\zeta-z}=\frac{1}{\zeta-a}\cdot\frac{1}{1-\frac{z-a}{\zeta-a}}\\&\quad =\frac{1}{\zeta-a}\sum\limits_{0}^{\infty}(\frac{z-a}{\zeta-a})^{n}=\sum\limits_{0}^{\infty}\frac{1}{(\zeta-a)^{n+1}}(z-a)^{n}\text{,}\end{aligned}
$$

$|\frac{z-a}{\zeta-a}|<1$

> [!note]- Remark
> 在圆周 $|\zeta-a|=\rho$ 上，公比的模恒为 $q=|z-a|/\rho<1$，与 $\zeta$ 的辐角无关，因此几何级数沿整个积分圆周一致收敛。

**Step 3**

$$
\begin{aligned}&f(z)=\frac{1}{2\pi i}\oint_{|\zeta-a|=\rho} f(\zeta)\sum\limits_{0}^{\infty}\frac{1}{(\zeta-a)^{n+1}}(z-a)^{n}d\zeta\\&\quad =\frac{1}{2\pi i}\sum\limits_{0}^{\infty}\oint_{|\zeta-a|=\rho}\frac{f(\zeta)}{(\zeta-a)^{n+1}}d\zeta(z-a)^{n}\end{aligned}
$$

> [!note]- Remark
> 乘以圆周上有界的 $f(\zeta)$ 后，级数仍一致收敛，因而可逐项积分；积分出的系数恰好由 [[33 Cauchy 高阶导数公式|Cauchy 高阶导数公式]] 识别为 $f^{(n)}(a)/n!$，与辅助半径 $\rho$ 的选取无关。对 $U_R(a)$ 中任意一点都能选到满足 $|z-a|<\rho<R$ 的半径，故同一展开式在整个开圆盘内有效。

## 证明的直观思路

直接展开 $f$ 正是待证的结论。为此先固定 $z\in U_R(a)$，取 $\rho\in(|z-a|,R)$，借助 [[30 Cauchy 积分公式|Cauchy 积分公式]] 把对 $z$ 的依赖全部转移到已知的核函数 $(\zeta-z)^{-1}$ 中。

随后将这一分母展开为几何级数并逐项积分：只需控制一个显式的核函数，便彻底避开了实分析中对高阶导数余项的复杂估计。

## 复盘

选取半径 $\rho$ 时要同时满足两个限制。它大于 $|z-a|$，几何级数才有统一的小于 $1$ 的比值。它小于原圆盘半径，积分圆周才始终处于全纯区域内。

## 补充

### 还能读出一个误差界

将几何级数在 $N$ 次截断，尾项的模和至多为 $\frac1\rho\,q^{N+1}/(1-q)$。取 $M_\rho=\max_{|\zeta-a|=\rho}|f(\zeta)|$，用[[07 复线积分与 ML 估计|复线积分与 ML 估计]]得

$$
\left|f(z)-\sum_{n=0}^N a_n(z-a)^n\right|\le M_\rho\frac{q^{N+1}}{1-q}.
$$

同一个 $\rho$ 能控制它内部的任意较小闭盘。越靠近所选圆周，$q$ 越接近 $1$，这个估计也就越弱。

例如 $1/(1-z)$ 在 $a=0$ 处所有 Taylor 系数均为 $1$。虽然在 $z=-2$ 处函数值存在，围绕零点的级数在那里却发散。展开的保证来自以中心为圆心的**整个圆盘**。

## 应用和例子

![[07 数学插图/复分析专题/积分圆扩大到解析延拓的首个障碍.png|600]]

实线圆 $|Z|=\rho$ 是任选的积分路径。设 $0<r<\rho$，则在 $|z|\le r$ 上，几何级数余项满足

$$
\left|\frac1{Z-z}-\sum_{k=0}^{N-1}\frac{z^k}{Z^{k+1}}\right|
\le\frac{(r/\rho)^N}{\rho-r}.
$$

因此只要整个闭盘仍能单值全纯延拓，实线圆就可以继续向外移。图中虚线圆标出真正的障碍，[[20 Taylor 级数的收敛半径与解析延拓|人为选取的割线]]却未必是障碍。

沿圆周取 $z=p+re^{it}$，每个非负幂变为单个非负频率。[[17 圆周 Fourier 系数与全纯边界值|边界值的 Fourier 刻画]]用它辨别哪些圆周数据能全纯延拓，[[18 平方可积全纯函数的内点估计与完备性|平方可积全纯函数的内点估计]]则把每一项的平方贡献累加起来。

---
[[15 幂级数系数的唯一性|上一页]]　·　[[复分析导读|复分析目录]]　·　[[17 圆周 Fourier 系数与全纯边界值|下一页]]
