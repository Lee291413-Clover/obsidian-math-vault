---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 248
---

## theorem

设 $f\in L^1(\mathbb R^d)$，$K_\delta$ 可测，$\int K_\delta=a$。若存在固定的 $A,\eta>0$ 使
$$
|K_\delta(y)|\le A\delta^{-d},\qquad
|K_\delta(y)|\le\frac{A\delta^\eta}{|y|^{d+\eta}}\quad(y\ne0),
$$
则对每个[[07 Lebesgue 点|Lebesgue 点]] $x$，
$$
(f*K_\delta)(x)\longrightarrow af(x),\qquad
\sup_{\delta>0}|(f*K_\delta)(x)|\le C_{d,\eta}A\,Hf(x).
$$
后一估计对所有 $x$ 都成立。$a=1$ 时称为满足尺度衰减估计的近似恒等，$a=0$ 时卷积几乎处处趋于零。

## 直观理解

Lebesgue 点附近可能有很窄的区域，函数值和中心相差很大。一只核若能将全部质量集中在这些位置，普通球平均就无法预测卷积。两条估计分别限制中心附近的高度和每一层远处的贡献。

## 证明

**Step 1**　对非负局部可积函数 $u$，记
$$
B_x(r;u)=\frac{1}{v_dr^d}\int_{|y|\le r}u(x-y)\,dy,\qquad v_d=m(B(0,1)).
$$
内球用第一条估计。对 $k\ge0$，外环用第二条估计，
$$
\begin{aligned}
\int_{|y|\le\delta}u(x-y)|K_\delta(y)|\,dy
&\le Av_d B_x(\delta;u),\\
\int_{2^k\delta<|y|\le2^{k+1}\delta}u(x-y)|K_\delta(y)|\,dy
&\le Av_d\,2^d2^{-k\eta} B_x(2^{k+1}\delta;u).
\end{aligned}
$$
取 $u=|f|$ 求和，得极大估计，其中 $C_{d,\eta}=v_d(1+2^d/(1-2^{-\eta}))$。每个卷积的绝对收敛也直接来自 $A\delta^{-d}\|f\|_1<\infty$。

**Step 2**　固定 Lebesgue 点 $x$，令 $u(t)=|f(t)-f(x)|$，$b(r)=B_x(r;u)$。由定义 $b(r)\to0$。又由[[02 球平均关于球心与半径的联合连续性|球平均连续性]]及
$$
b(r)\le\frac{\|f\|_1}{v_dr^d}+|f(x)|\qquad(r\ge1)
$$
知 $\sup_{r>0} b(r)<\infty$。于是
$$
\begin{aligned}
|(f*K_\delta)(x)-af(x)|
&\le\int |f(x-y)-f(x)|\,|K_\delta(y)|\,dy\\
&\le Av_d\left(b(\delta)+2^d\sum_{k\ge0}2^{-k\eta}b(2^{k+1}\delta)\right)\to0.
\end{aligned}
$$
每个固定 $k$ 对应项趋零，级数尾部由同一个收敛的几何级数控制。

**Step 3**　第一步取 $u=1$ 得 $\sup_\delta\|K_\delta\|_1<\infty$。由[[34 径向积分公式|径向积分公式]]，
$$
\int_{|y|\ge r}|K_\delta(y)|\,dy
\le Ad v_d\delta^\eta\int_r^\infty t^{-1-\eta}\,dt
=\frac{Ad v_d}{\eta}(\delta/r)^\eta.
$$
故 $a=1$ 时满足[[23 近似恒等与卷积的 Lp 收敛|近似恒等的三条条件]]。

## 证明的直观思路

若只在一个固定小球内用 $\delta^{-d}$ 估计核，所得上界含有 $(r/\delta)^d$，会随 $\delta\downarrow0$ 发散。外部再按半径翻倍划分，核在每一层的衰减恰好抵消外球体积的增长，还多出可求和的 $2^{-k\eta}$。

## 复盘

第一步对任意非负 $u$ 都成立。取 $u=|f|$，得到所有尺度上的极大估计。取 $u=|f-f(x)|$，每个固定尺度层的平均又趋于零。常数 $a$ 只决定中心值前面的系数。

## 可提炼出的技术和思想

[[二进环带分解]]将径向衰减与球平均配合。使用[[05 非中心 Hardy–Littlewood 极大函数与弱型估计|非中心极大函数]]也可得到同一上界，因为 $Hf\le M_u f$。

[[近似恒等与质量集中]]解释了为何远处的总质量必须消失。若 $a=0$，则可以先从 $f(x-y)$ 中减去常数 $f(x)$。这是[[消失矩与局部多项式消去]]的零阶情形。

## 注意

令 $r_n=2^{-n}$，$I_n=(r_n,r_n+r_n^2)$，$E=\bigcup_{n\ge1}I_n$，$f=\chi_{-E}$。对 $r_{n+1}<r\le r_n$，
$$
m(E\cap(0,r))\le\sum_{k\ge n+1}r_k^2=O(r^2).
$$
故零是 $f$ 的 Lebesgue 点，$f(0)=0$。但若 $r_{n+1}<\delta\le r_n$ 时令 $K_\delta=\chi_{I_n}/r_n^2$，其余较大尺度取 $K_{r_1}$，则三条质量条件都成立，同时
$$
(f*K_\delta)(0)=1.
$$
这些核的高度达到 $r_n^{-2}$，超过相应尺度允许的 $O(r_n^{-1})$。

## 应用和例子

- 有界且支集在 $B(0,R)$ 内的归一化 $\varphi$，取 $K_\delta(y)=\delta^{-d}\varphi(y/\delta)$ 即满足两条估计，可取 $A=\|\varphi\|_\infty\max(1,R^{d+\eta})$，必要时选有界代表元。
- 上半平面的 Poisson 核 $P_y(t)=y/(\pi(t^2+y^2))$ 取 $\delta=y$。它的积分由 $\arctan(t/y)$ 在两端的差算得。[[44 高斯核逼近与 Fourier 反演定理|热核]] $(4\pi t)^{-d/2}\exp(-|x|^2/(4t))$ 取 $\delta=\sqrt t$，因为 $s^{d+1}e^{-s^2/4}$ 有界。
- 在 $[-\pi,\pi]$ 上取圆盘 Poisson 核和 Fejér 核，并在区间外补零，
$$
P_r(t)=\frac{1-r^2}{2\pi(1-2r\cos t+r^2)},\quad
F_N(t)=\frac1{2\pi N}\left|\sum_{j=0}^{N-1}e^{ijt}\right|^2.
$$
两者积分为一。前者展开为 $(2\pi)^{-1}\sum_{k\in\mathbb Z}r^{|k|}e^{ikt}$，后者展开平方后只有相同指标的项对积分有贡献。当 $1/2\le r<1$ 时，
$$
1-2r\cos t+r^2=(1-r)^2+4r\sin^2(t/2)
\ge (1-r)^2+2t^2/\pi^2.
$$
故前者取 $\delta=1-r$，$r<1/2$ 时由一致有界和有界支集补齐。后者用几何和的上界 $\min(N,1/|\sin(t/2)|)$，取 $\delta=1/N$。两者均可取 $\eta=1$。

---
[[12 强极大函数的弱型失效与矩形微分反例|上一页]]　·　[[实分析导读|实分析目录]]　·　[[14 零测集上发散的局部平均与无穷导数|下一页]]
