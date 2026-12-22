---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 303
---

## theorem

设 $\tau\in\mathbb H,\ q=e^{\pi i\tau}$，记

$$
\Theta(z\mid\tau)=\sum_{n\in\mathbb Z}q^{n^2}e^{2\pi inz},\qquad
\theta(\tau)=\Theta(0\mid\tau).
$$

这里 $q^2=e^{2\pi i\tau}$ 是[[08 Eisenstein 级数、格基变换与椭圆函数的微分方程|Eisenstein 级数]]的展开变量。$\Theta$ 对 $z$ 整，对 $\tau$ 全纯，满足

$$
\begin{aligned}
\Theta(z+1\mid\tau)&=\Theta(z\mid\tau),\\
\Theta(z+\tau\mid\tau)&=q^{-1}e^{-2\pi iz}\Theta(z\mid\tau),\\
\Theta(z\mid\tau+1)&=\Theta(z+1/2\mid\tau),\\
\Theta(z\mid-1/\tau)&=\sqrt{-i\tau}\, e^{\pi i\tau z^2}\Theta(\tau z\mid\tau).
\end{aligned}
$$

平方根取右半平面的主支，$\tau=it,\ t>0$ 时为 $\sqrt t$。

## 证明

**Step 1**　在 $|z|\le R,\ \Im\tau\ge t_0>0$，通项模至多 $e^{-\pi t_0n^2+2\pi R|n|}$。由[[11 Theta 级数与半格点乘积的增长阶|高斯尾估计]]可逐项运算。第一式由 $e^{2\pi in}=1$，第二、三式分别由

$$
n^2+2n=(n+1)^2-1,\qquad e^{\pi i n^2}=e^{\pi in}
$$

换指标得到。特别地 $\tau\mapsto\tau+2$ 保持函数不变。

**Step 2**　若 $z=x\in\mathbb R,\ \tau=it$，由[[04 Poisson 求和公式与高斯格点和|Poisson 求和的平移公式]]，

$$
\Theta(x\mid i/t)=\sqrt t\sum_n e^{-\pi t(n+x)^2}
=\sqrt t\,e^{-\pi t x^2}\Theta(itx\mid it).
$$

固定 $x$，两边对 $\tau$ 在 $\mathbb H$ 全纯，由[[04 恒等定理与解析延拓|恒等定理]]延拓。再固定 $\tau$，两边对 $z$ 整，再次延拓。

## 证明的直观思路

把 $z$ 和 $\tau$ 同时换成复数后，直接在高斯积分中作代换会改变积分路径，还要追踪平方根的支。先在实平移、正实尺度上作 Poisson 求和，路径和根号都无歧义。再分别固定一个变量，两次一元恒等定理就够了。

## 复盘

$\theta(-1/\tau)=\sqrt{-i\tau}\,\theta(\tau)$。取半个水平周期可把交错符号改成格点偏移。写 $t=\Im\tau\to\infty$，

$$
\begin{aligned}
\theta(1-1/\tau)
&=\Theta(1/2\mid-1/\tau)
=\sqrt{-i\tau}\sum_n e^{\pi i(n+1/2)^2\tau}\\
&=\sqrt{-i\tau}\left(2e^{\pi i\tau/4}+O(e^{-9\pi t/4})\right).
\end{aligned}
$$

最靠近零的是两个半整数 $\pm1/2$。第四次方的首项是 $-16\tau^2 e^{\pi i\tau}$。这个符号在[[18 Jacobi 四平方定理与约数和|四平方定理]]的尖点比较中会用到。

## 高阶/现代视角

### 圆周上的扩散与 Fourier 模式

将下文的热核 $H_t(x)=\Theta(x\mid4\pi it)$ 作用在连续的一周期函数 $u$ 上，令

$$
(T_tu)(x)=\int_0^1 H_t(x-y)u(y)\,dy,\qquad
e_n(x)=e^{2\pi inx}.
$$

由正交性，$T_t e_n=e^{-4\pi^2 n^2t}e_n$。正时间下核的 Fourier 级数绝对一致收敛，因而可逐项相乘并积分，

$$
\int_0^1 H_s(x-y)H_t(y)\,dy
=\sum_{n\in\mathbb Z}e^{-4\pi^2 n^2(s+t)}e_n(x)=H_{s+t}(x).
$$

故 $T_sT_t=T_{s+t}$。这个等式称为热半群的合成律。常数模式的系数不变，其余模式都衰减。若 $\bar u=\int_0^1u(y)\,dy$，则对 $t>0$，

$$
\|T_tu-\bar u\|_\infty
\le 2\|u\|_\infty\sum_{n\ge1}e^{-4\pi^2 n^2t}
\le\frac{2\|u\|_\infty e^{-4\pi^2t}}{1-e^{-4\pi^2t}} .
$$

例如 $u(x)=1+\cos(2\pi x)$，偏离平均温度的最大值正好是 $e^{-4\pi^2t}$。与[[06 单侧频谱与上半平面的有界全纯延拓|Poisson 半群]]比较，同一角频率 $\xi$ 在热方程中按 $e^{-t\xi^2}$ 衰减，在上半平面的调和延拓中按 $e^{-y|\xi|}$ 衰减。

## 应用和例子

### 圆周上的热核

微分只多出多项式因子，故 $\partial_\tau\Theta=(4\pi i)^{-1}\partial_{zz}\Theta$。周期为一的圆周上，

$$
H_t(x)=\Theta(x\mid4\pi it)=\sum_n e^{-4\pi^2 n^2t}e^{2\pi inx}
=\frac1{\sqrt{4\pi t}}\sum_{j\in\mathbb Z}e^{-(x+j)^2/(4t)} .
$$

于是 $\partial_tH_t=\partial_{xx}H_t$，每个周期上积分为一。对任意 $0<\delta<1/2$，一周期内与整数距离至少 $\delta$ 的部分，其质量至多为实线高斯在 $|u|\ge\delta$ 的积分，趋于零。这解释了 $t\downarrow0$ 时初始热量集中在一点。取 $z=0$ 的同一反演还产生[[11 Riemann ζ 函数的亚纯延拓与函数方程|ζ 函数的函数方程]]。

---
[[09 权二 Eisenstein 级数与求和次序|上一页]]　·　[[复分析导读|复分析目录]]　·　[[11 Jacobi 三重乘积公式与 Theta 零点|下一页]]
