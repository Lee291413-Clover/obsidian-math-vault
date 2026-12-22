---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 305
---

## theorem

在 $\mathbb H$ 上定义

$$
\eta(\tau)=e^{\pi i\tau/12}\prod_{n\ge1}(1-e^{2\pi in\tau}).
$$

它全纯、无零点，满足

$$
\eta(\tau+1)=e^{\pi i/12}\eta(\tau),\qquad
\eta(-1/\tau)=\sqrt{-i\tau}\,\eta(\tau),\qquad
\frac{\eta'}{\eta}=\frac i{4\pi}G_2(\tau).
$$

根号在正虚轴取正实值。

## 证明

**Step 1**　由[[05 全纯函数的无穷乘积与对数导数|正规乘积判据]]知无零性。平移式直接代入。记 $q=e^{\pi i\tau},\ h=(1+\tau)/2$。在[[11 Jacobi 三重乘积公式与 Theta 零点|Jacobi 三重乘积]]中，$z=h$ 时只有 $1+q e^{-2\pi iz}$ 消失，导数为 $2\pi i$。其余因子合为

$$
\Theta_z(h\mid\tau)=2\pi i\prod_{n\ge1}(1-q^{2n})^3
=2\pi i e^{-\pi i\tau/4}\eta(\tau)^3.
$$

**Step 2**　记 $\tau'=-1/\tau,\ h'=(1+\tau')/2$，则 $\tau h'=h-1$。对[[10 Jacobi Theta 函数、准周期与模变换|Theta 反演]]关于 $z$ 求导，在 $z=h'$ 取值，

$$
\Theta_z(h'\mid\tau')=\tau\sqrt{-i\tau}\,e^{\pi i\tau(h')^2}\Theta_z(h\mid\tau).
$$

代入 $\tau(h')^2=\tau/4-1/2+1/(4\tau)$，得

$$
\eta(\tau')^3=(-i\tau)^{3/2}\eta(\tau)^3.
$$

两边所求三次根的比值连续且在三次单位根中取值，在 $\tau=i$ 处为一，故恒为一。

**Step 3**　对乘积取对数导数，由[[09 权二 Eisenstein 级数与求和次序|权二级数的 Fourier 展开]]，

$$
\frac{\eta'}{\eta}
=\frac{\pi i}{12}-2\pi i\sum_{n\ge1}\frac{nq^{2n}}{1-q^{2n}}
=\frac{\pi i}{12}-2\pi i\sum_{r\ge1}\sigma_1(r)q^{2r}
=\frac{i}{4\pi}G_2(\tau).
$$

## 证明的直观思路

若在一般点对 Theta 反演求导，指数因子和 Theta 本身都会贡献一项。在单零点求导，含函数值的那一项自动消失，剩下的因子又恰好分成三份完全相同的乘积。选择这个点同时解决了求导和识别乘积两个困难。

## 复盘

反演式两边再取对数导数，

$$
\frac i{4\pi\tau^2}G_2(-1/\tau)=\frac1{2\tau}+\frac i{4\pi}G_2(\tau).
$$

于是 $G_2(-1/\tau)=\tau^2G_2(\tau)-2\pi i\tau$。从格点角度看，附加项来自换序。此处它来自平方根的导数。

## 应用和例子

取 $y>0,\ \tau=iy$。由反演，

$$
\prod_{n\ge1}(1-e^{-2\pi ny})^{-1}
=\frac{e^{-\pi y/12}}{\eta(iy)}
=\sqrt y\,e^{\pi/(12y)-\pi y/12}
\prod_{n\ge1}(1-e^{-2\pi n/y})^{-1}.
$$

当 $y\downarrow0$，右边的乘积等于 $1+O(e^{-2\pi/y})$。这正是[[13 整数分拆、五边形数恒等式与递推|整数分拆生成函数]]在单位圆边缘的主要增长。

---
[[11 Jacobi 三重乘积公式与 Theta 零点|上一页]]　·　[[复分析导读|复分析目录]]　·　[[13 整数分拆、五边形数恒等式与递推|下一页]]
