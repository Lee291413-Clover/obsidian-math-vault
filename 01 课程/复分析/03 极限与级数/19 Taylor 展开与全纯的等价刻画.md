---
tags:
- math
- 复分析
- 类型/定理
- 细讲
顺序: 85
出处: 复分析.docx
原稿段: 267–274
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## theorem

**Theorem:** equivalent assertions

1\. $f$ analytic, i.e. complex differentiable at $\forall z\in D$

2\. $f$ satisfies C-R equations

3\. $f$ continuous $\forall\left\langle z_{1},z_{2},z_{3}\right\rangle\subseteq D$ , $\int_{\left\langle z_{1},z_{2},z_{3}\right\rangle} f=0$

4\. $f$ locally admits primitives

5\. $f$ continuous, $\forall\overline{U}_{\rho}(a)\subset D$ , $f(z)=\frac{1}{2\pi i}\oint_{|\zeta-a|=\rho}\frac{f(\zeta)}{\zeta-z}d\zeta$ for $|z-a|<\rho$

6\. $f$ is locally representable as a convergent power series

> [!note]- Remark
> 第 2 条在实全可微的前提下理解。第 3 条取全部落在开集内的闭三角形。第 4 条只要求每一点附近有原函数。

## proof

**Step 1**　建立微分层面的直接等价：

$$
(1)\iff (2).
$$

在实全可微的前提下，实微分 $Df(z)$ 满足 Cauchy–Riemann 方程当且仅当它是复数乘法，即 $f$ 复可微，见[[12 复线性与 Cauchy–Riemann 方程|复线性与 Cauchy–Riemann 方程]]。

**Step 2**　经由三角形积分与局部原函数闭环：

$$
(1)\implies (3)\implies (4)\implies (1).
$$

各步依据如下：
- $(1)\implies(3)$：由[[18 Goursat 三角形定理|Goursat 三角形定理]]直接得到；
- $(3)\implies(4)$：利用[[36 Morera 定理|Morera 定理]]证明中的线段积分，在每个小圆盘 $U_r(a)\subset D$ 内定义局部原函数

$$
F(z)=\int_{[a,z]} f(\zeta)\,d\zeta,\qquad F'(z)=f(z)\quad \bigl(z\in U_r(a)\bigr);
$$

- $(4)\implies(1)$：由[[33 Cauchy 高阶导数公式|Cauchy 高阶导数公式]]可知，全纯函数 $F$ 的导数 $f=F'$ 依然全纯。

**Step 3**　经由圆周积分公式与幂级数展开闭环：

$$
(1)\implies (5)\implies (6)\implies (1).
$$

各步依据如下：
- $(1)\implies(5)$：由[[30 Cauchy 积分公式|Cauchy 积分公式]]可得；
- $(5)\implies(6)$：在 $|z-a|<\rho$ 上把积分核展开为几何级数并逐项积分，即得[[16 全纯函数在圆盘内的 Taylor 展开|全纯函数在圆盘内的 Taylor 展开]]：

$$
\frac{1}{\zeta-z}=\sum_{n=0}^{\infty}\frac{(z-a)^n}{(\zeta-a)^{n+1}} \implies f(z)=\sum_{n=0}^{\infty}a_n(z-a)^n;
$$

- $(6)\implies(1)$：收敛幂级数在其收敛圆盘内可逐项复求导，由[[14 幂级数的逐项求导|幂级数的逐项求导]]保证 $f$ 全纯。

## 证明的直观思路

条件 (1) 与 (2) 在微分层面直接等价；其余等价性分两条路线闭环：一条经由三角形积分与局部原函数回到全纯性，另一条经由圆周积分公式与幂级数展开回到全纯性。

## 复盘

### 怎样选择判据

已知一个积分表达式，要证极限函数全纯时，用三角形积分通常比直接算差商方便。研究零点时，则用幂级数，把第一个非零项分离出来，见[[02 零点孤立与阶数|零点孤立与阶数]]。六个刻画可互相转化，实际解题时应选已知条件最容易保留的那一个。

## 应用和例子

### 实变量的平坦函数

设 $f(x)=e^{-1/x^2}$ 当 $x>0$，$f(x)=0$ 当 $x\le0$。对 $x>0$ 令 $t=1/x$，则

$$
f^{(n)}(x)=P_n(t)e^{-t^2},\qquad
P_0=1,\quad P_{n+1}=2t^3P_n-t^2P_n'.
$$

任意多项式乘 $e^{-t^2}$ 在 $t\to\infty$ 时都趋零，多乘一个 $t$ 也一样。于是由差商归纳，$f^{(n)}(0)=0$ 且各阶导数在零点连续。Taylor 级数恒为零，却不可能在零点的任何邻域里等于 $f$。

---
[[18 平方可积全纯函数的内点估计与完备性|上一页]]　·　[[复分析导读|复分析目录]]　·　[[20 Taylor 级数的收敛半径与解析延拓|下一页]]
