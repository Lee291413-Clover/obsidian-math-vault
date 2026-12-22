---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 257
---

## definition

沿用[[43 L1 函数的 Fourier 变换与 Riemann–Lebesgue 引理|实分析中的角频率]]，

$$
\widehat f(\xi)=\int_{\mathbb R}f(x)e^{-ix\xi}\,dx,\quad
\mathcal F_{2\pi}f(\nu)=\int_{\mathbb R}f(x)e^{-2\pi ix\nu}\,dx=\widehat f(2\pi\nu).
$$

故 $\xi=2\pi\nu$，$d\nu=d\xi/(2\pi)$。在[[44 高斯核逼近与 Fourier 反演定理|反演定理]]成立的点，

$$
f(x)=\frac1{2\pi}\int_{\mathbb R}\widehat f(\xi)e^{ix\xi}\,d\xi
=\int_{\mathbb R}\mathcal F_{2\pi}f(\nu)e^{2\pi ix\nu}\,d\nu .
$$

对 $a>0,\ \xi\in\mathbb C$，

$$
\int_{\mathbb R}e^{-ax^2}e^{-ix\xi}\,dx
=\sqrt{\frac\pi a}\exp\left(-\frac{\xi^2}{4a}\right).
$$

## 直观理解

![[07 数学插图/复分析专题/高斯积分沿平行直线的矩形平移.png|600]]

图中上边的高度取普通频率。沿一条水平线移动，$z^2$ 的交叉项恰好产生线性相位。于是高斯变换可由实轴上的一个积分推得。要证实这个想法，须先排除两条竖边对积分的贡献。

## 证明

**Step 1**　先取实 $\xi$，令 $h=\xi/(2a)$。在顶点 $\pm R,\pm R+ih$ 的矩形上对 $e^{-az^2}$ 使用[[18 Goursat 三角形定理|矩形上的 Cauchy 定理]]。任一竖边满足

$$
\left|\int_{\pm R}^{\pm R+ih} e^{-az^2}\,dz\right|
\le|h|e^{-aR^2+ah^2}\to0.
$$

$h<0$ 时向下平移，零积分等式不变。因此由[[高斯积分的极坐标证法]]，

$$
\sqrt{\pi/a}=\int_{\mathbb R} e^{-a(x+ih)^2}dx
=e^{ah^2}\int_{\mathbb R}e^{-ax^2}e^{-ix\xi}dx.
$$

**Step 2**　对 $|\xi|\le M$，

$$
|e^{-ax^2-ix\xi}|\le e^{-ax^2+M|x|}
\le e^{M^2/(2a)}e^{-ax^2/2}.
$$

由[[05 含参积分的全纯性与紧集一致控制|含参积分的全纯性]]，等号两端都是 $\xi$ 的整函数，在实轴上相同，由[[04 恒等定理与解析延拓|恒等定理]]在全平面相同。

## 证明的直观思路

把实变量积分中的平方配完整，得到的是复平面上另一条直线。把积分变量形式上换成 $x+ih$ 不能自动把它改回实轴。先在有限矩形上比较两个水平段，竖边的估计才允许把这次平移理解成不改变积分的换元。

## 复盘

取 $a=\pi$，$\widehat{e^{-\pi x^2}}(\xi)=e^{-\xi^2/(4\pi)}$。写成普通频率才是 $e^{-\pi\nu^2}$。相同的换算也解释了为什么单位格点的[[04 Poisson 求和公式与高斯格点和|Poisson 求和公式]]在角频率侧取样于 $2\pi\mathbb Z$。

## 应用和例子

对 $e^{-az^2}$ 先移线再生成负相位，$\xi>0$ 时向上。对已有 $e^{-iz\xi}$ 的[[02 水平带上的全纯延拓、Fourier 衰减与反演|带域 Fourier 积分]]，要让相位的实部为负，$\xi>0$ 时须向下。

---
[[11 Theta 级数与半格点乘积的增长阶|上一页]]　·　[[复分析导读|复分析目录]]　·　[[02 水平带上的全纯延拓、Fourier 衰减与反演|下一页]]
