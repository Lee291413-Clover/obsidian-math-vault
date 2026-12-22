---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 260
---

## theorem

设 $f\in\mathcal F_a$，即 $f$ 在 $|\Im z|<a$ 全纯且 $|f(x+iy)|\le A/(1+x^2)$。对 $h>0,\ x\in\mathbb R$，

$$
\boxed{\displaystyle h\sum_{n\in\mathbb Z}f(x+nh)
=\sum_{m\in\mathbb Z}\widehat f(2\pi m/h)e^{2\pi imx/h}} .
$$

两端都绝对收敛。记号为 $\widehat f(\xi)=\int_\mathbb R f(u)e^{-iu\xi}du$。在 $h=1$ 时，普通频率 $m$ 对应角频率 $2\pi m$。

## 直观理解

![[07 数学插图/复分析专题/整数极点与两条半整数竖边.png|600]]

[[18 余切、余割与整数点上的留数求和|余切求和]]让每个整数成为相同留数的极点。这里改用 $1/(e^{2\pi iz}-1)$。它有同样整齐的极点，而且在实轴两侧恰能朝相反方向展开成几何级数，从而把正、负频率分开。

## 证明

**Step 1**　先设 $x=0,\ h=1$。固定 $0<b<a$，令 $L_\pm=\mathbb R\pm ib$ 向右，取图中 $|\Re z|\le N+1/2,\ |\Im z|\le b$ 的矩形。设 $H(z)=f(z)/(e^{2\pi iz}-1)$，则

$$
2\pi i\operatorname{Res}(H,n)=f(n),\qquad
|e^{2\pi i(\pm(N+1/2)+iy)}-1|=1+e^{-2\pi y}\ge1 .
$$

竖边积分为 $O(N^{-2})$。由[[11 留数定理|留数定理]]，

$$
\sum_{n\in\mathbb Z}f(n)=\int_{L_-}H\,dz-\int_{L_+}H\,dz .
$$

**Step 2**　两直线上分别有

$$
\frac1{e^{2\pi iz}-1}=
\begin{cases}
\displaystyle\sum_{m\ge1} e^{-2\pi imz},& z\in L_-,\\
\displaystyle-\sum_{m\ge0} e^{2\pi imz},& z\in L_+.
\end{cases}
$$

各项模长之和至多 $(1-e^{-2\pi b})^{-1}$，乘 $|f|$ 后可积，故可逐项积分。由[[02 水平带上的全纯延拓、Fourier 衰减与反演|水平带移线公式]]，

$$
\int_{L_-}H-\int_{L_+}H
=\sum_{m\ge1}\widehat f(2\pi m)+\sum_{m\ge0}\widehat f(-2\pi m).
$$

**Step 3**　令 $g(t)=f(x+ht)$，则 $g\in\mathcal F_{a/h}$，$\widehat g(\xi)=h^{-1}e^{ix\xi/h}\widehat f(\xi/h)$。代入前式即得结论。

## 证明的直观思路

把整数点取值直接相加，看不出为何对偶的频率应该间隔 $2\pi$。要求一个指数在每个整数都等于一，它的最小正角频率恰好是 $2\pi$。再让这个指数减一作分母，整数点就可用留数提取。上边的展开从零次开始，下边从一次开始，零频率恰好只出现一次。

## 复盘

取 $f(x)=e^{-\pi t x^2}$，$t>0$，用[[01 Fourier 变换的频率约定与高斯积分的平移|高斯变换]]得

$$
\sum_{n\in\mathbb Z}e^{-\pi t(n+x)^2}
=t^{-1/2}\sum_{m\in\mathbb Z}e^{-\pi m^2/t}e^{2\pi imx}.
$$

取 $x=0$ 得 $\vartheta(t)=t^{-1/2}\vartheta(1/t)$，其中 $\vartheta(t)=\sum_{n\in\mathbb Z}e^{-\pi n^2t}$。当 $t$ 很小时，右边除第一项外都指数小。这个换元是[[11 Riemann ζ 函数的亚纯延拓与函数方程|Riemann ζ 函数的函数方程]]的起点。

[[矩形围道移线与留数补偿|矩形围道移线]]允许只沿一列截断位置取极限。这里取半整数的好处比避开整数更强。它同时让整条竖边上的分母都有与截断位置无关的正下界。

## 补充

若只有实轴上的连续性和衰减，可在变换取样值绝对可和时用[[连续函数的周期化与 Poisson 求和公式|周期化与 Fejér 平均]]代替围道平移。

## 其它视角

### 先作周期化，再比较 Fourier 系数

令 $P_h(x)=h\sum_{n\in\mathbb Z}f(x+nh)$。由实轴上的二次衰减，级数在 $[0,h]$ 绝对一致收敛，且 $P_h$ 连续、以 $h$ 为周期。第 $m$ 个 Fourier 系数为

$$
\begin{aligned}
\frac1h\int_0^h P_h(x)e^{-2\pi imx/h}\,dx
&=\sum_n\int_{nh}^{(n+1)h} f(u)e^{-2\pi imu/h}\,du\\
&=\widehat f(2\pi m/h).
\end{aligned}
$$

换元时多出的因子为 $e^{2\pi imn}=1$。由[[02 水平带上的全纯延拓、Fourier 衰减与反演|带内移线]]，对 $0<b<a$ 有 $|\widehat f(\xi)|\le\pi A e^{-b|\xi|}$，因此右边的 Fourier 级数一致绝对收敛。其和与 $P_h$ 具有相同的系数。将 $2\pi x/h$ 作为角变量，对两者之差取[[17 圆周 Fourier 系数与全纯边界值|圆周 Poisson 平均]]，每个半径上都为零，令半径趋于一便得两者相等。

## 应用和例子

### 半平面的边界核
由[[03 有理函数的 Fourier 变换与最近极点|Poisson 核的 Fourier 变换]]，

$$
\frac1\pi\sum_{n\in\mathbb Z}\frac{a}{a^2+n^2}
=\sum_{m\in\mathbb Z}e^{-2\pi a|m|}
=\frac{1+e^{-2\pi a}}{1-e^{-2\pi a}}=\coth(\pi a),\quad a>0.
$$

### 高阶周期和
若 $\Im\tau>0,\ k\ge2$ 为整数，取 $f(x)=(x+\tau)^{-k}$。唯一极点在下半平面。零频率和负频率均为零，$\xi>0$ 时

$$
\widehat f(\xi)=-2\pi i\frac{(-i\xi)^{k-1}}{(k-1)!}e^{i\tau\xi},
\qquad
\sum_{n\in\mathbb Z}\frac1{(\tau+n)^k}
=\frac{(-2\pi i)^k}{(k-1)!}\sum_{m\ge1}m^{k-1}e^{2\pi im\tau}.
$$

取 $k=2$，由 $\sum m q^m=q/(1-q)^2$ 得 $\pi^2/\sin^2\pi\tau$。左端在 $\mathbb C\setminus\mathbb Z$ 局部正规收敛，故与右端的余割表达式在该域恒等，指数级数本身仍只在上半平面收敛。

### 双曲正割
设 $t>0,\ a\in\mathbb R$，对 $f(x)=e^{-2\pi iax}/\cosh(\pi x/t)$ 应用[[16 矩形围道与指数函数的虚周期|双曲正割的变换]]，有 $\widehat f(\xi)=t/\cosh(t(\xi+2\pi a)/2)$。故

$$
\sum_{n\in\mathbb Z}\frac{e^{-2\pi ian}}{\cosh(\pi n/t)}
=t\sum_{n\in\mathbb Z}\frac1{\cosh(\pi(n+a)t)}.
$$

这里的 $a$ 是调制参数。取 $a=1/2$，左侧就出现交错符号。

### 半整数与格点行和
在周期和 $\sum_{n\in\mathbb Z}(n+z)^{-2}=\pi^2\csc^2\pi z$ 中取 $z=1/2$，再对等式求两次导数并除以六，

$$
2^3\sum_{\substack{n\ge1\\n\text{ 奇}}}\frac1{n^2}=\pi^2,\qquad
2^5\sum_{\substack{n\ge1\\n\text{ 奇}}}\frac1{n^4}=\frac{\pi^4}3.
$$

把奇数和除以 $1-2^{-k}$ 分别得 $\zeta(2)=\pi^2/6$ 与 $\zeta(4)=\pi^4/90$。若把 $z$ 换成 $m\tau$，再对非零整数 $m$ 求和，便得到[[08 Eisenstein 级数、格基变换与椭圆函数的微分方程|高权 Eisenstein 级数]]的非常数部分。权二时必须保留[[09 权二 Eisenstein 级数与求和次序|原有的行列次序]]。

### 等距求积的误差

取 $x=0$，频率为零的一项恰好是积分，其余各项用上面的指数界估计，

$$
\left|h\sum_{n\in\mathbb Z}f(nh)-\int_{\mathbb R}f(x)\,dx\right|
\le 2\pi A\sum_{m\ge1}e^{-2\pi bm/h}
=\frac{2\pi A}{e^{2\pi b/h}-1},\qquad 0<b<a.
$$

这只估计离散化误差。若计算时只保留 $|n|\le N$，$N\ge1$，则还须加上尾项的上界 $2A/(Nh)$，因为 $\sum_{n>N}n^{-2}\le1/N$。固定 $N$ 而缩短步长会同时缩短覆盖的区间。

---
[[03 有理函数的 Fourier 变换与最近极点|上一页]]　·　[[复分析导读|复分析目录]]　·　[[05 Paley–Wiener 定理与带限函数|下一页]]
