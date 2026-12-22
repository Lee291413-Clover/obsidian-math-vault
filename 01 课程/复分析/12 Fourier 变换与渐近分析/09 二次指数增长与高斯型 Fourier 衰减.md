---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 265
---

## proposition

若 $F$ 整，满足 $|F(z)|\le Ce^{c|z|^2}$ 及 $|F(x)|\le Ce^{-d x^2}$，$c,d>0$，则存在 $a,b>0$ 使

$$
|F(x+iy)|\le C'e^{-a x^2+b y^2}.
$$

反之此式蕴含前两种界。此时 $\widehat F(\zeta)=\int_{\mathbb R}F(x)e^{-ix\zeta}dx$ 是整函数，且

$$
|\widehat F(\xi+i\eta)|\le C'\sqrt{\pi/a}\exp\left(-\frac{\xi^2}{4b}+\frac{\eta^2}{4a}\right).
$$

## 证明

**Step 1**　固定 $0<a_0<d$，令 $G=Fe^{a_0z^2}$，$D=c+a_0$。则 $|G(x)|\le C,\ |G(z)|\le Ce^{D|z|^2}$。在 $0\le\theta\le\pi/4$ 考虑 $G(z)e^{iDz^2}$。因 $|e^{iDz^2}|=e^{-D r^2\sin2\theta}$，两边界上模至多 $C$。由[[13 扇形域的 Phragmén–Lindelöf 原理与三线引理|扇形增长估计]]，$2<\pi/(\pi/4)=4$，故内部

$$
|G(x+iy)|\le C e^{2Dxy}.
$$

对邻近正、负实轴的其余三个小扇形，依 $xy$ 的符号改用 $e^{\pm iDz^2}$，得 $|G|\le Ce^{2D|xy|}$ 于 $|y|\le|x|$。

**Step 2**　由 $2D|xy|\le a_0x^2/2+2D^2 y^2/a_0$，

$$
|F(x+iy)|\le C e^{-a_0x^2/2+(a_0+2D^2/a_0)y^2}\quad (|y|\le|x|).
$$

在 $|x|\le|y|$ 用 $c|z|^2\le2cy^2$，取 $a=a_0/2,\ b=\max(a_0+2D^2/a_0,2c+a)$ 即可。反向取 $y=0$ 或舍去负项。

**Step 3**　由[[05 含参积分的全纯性与紧集一致控制|参数积分的局部可积控制]]，$e^{-ax^2+M|x|}$ 可积，故变换整。取任意 $v\in\mathbb R$，由[[02 水平带上的全纯延拓、Fourier 衰减与反演|平行移线]]，竖边为 $O_{v,\zeta}(e^{-aR^2+|\eta|R})$，所以

$$
|\widehat F(\xi+i\eta)|
\le C'e^{bv^2+v\xi}\int_{\mathbb R}e^{-ax^2+x\eta}dx
=C'\sqrt{\pi/a}\,e^{bv^2+v\xi+\eta^2/(4a)}.
$$

取 $v=-\xi/(2b)$，即得所求。

## 证明的直观思路

只把积分线移动一个固定高度，无论怎样选都只能得到一次指数衰减。高斯衰减要求把移动的距离也看成频率的函数。另一个困难是已知的平面增长恰好处于象限原理的临界阶，先把扇形缩到半个象限，才有余量使用最大模原理。

## 复盘

当 $F(z)=e^{-az^2}$ 时 $b=a$，两个方向的常数都与[[01 Fourier 变换的频率约定与高斯积分的平移|高斯变换的精确值]]相合。通过改变移线高度把 $bv^2$ 与 $v\xi$ 配方，所得指数来自这两个量的最小值。

---
[[08 常系数微分方程的 Fourier 移线解法|上一页]]　·　[[复分析导读|复分析目录]]　·　[[10 Hardy 不确定性原理与临界高斯函数|下一页]]
