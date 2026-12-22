---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 268
---

## theorem

设 $\phi,\psi$ 在 $[a,b]$ 上光滑，$\phi$ 实值，在内点 $x_0$ 有唯一驻点，$\lambda=\phi''(x_0)>0$。当 $\Re s\ge0,\ |s|\to\infty$，一致有

$$
\int_a^b e^{-s\phi(x)}\psi(x)dx
=e^{-s\phi(x_0)}
\left(\psi(x_0)\sqrt{\frac{2\pi}{s\lambda}}+O(|s|^{-1})\right).
$$

约定 $[a,b]$ 上除 $x_0$ 外 $\phi'$ 不为零。根号在正实轴为正。

## 直观理解

![[07 数学插图/复分析专题/非退化极小点与二次近似.png|472]]

在[[Laplace 方法的渐近分析|实参数 Laplace 方法]]中，极小点以外的振幅受到指数衰减。若 $s$ 为纯虚数，这种衰减完全消失。但在 $\phi'$ 不为零处，相邻的相位变化能使积分相互抵消。两种机制留下的主项都由同一个二次模型决定。

## 证明

**Step 1**　写 $\Phi=\phi-\phi(x_0)\ge0$。在 $|\Phi'|\ge c>0$ 的子区间 $[u,v]$ 上，

$$
\int_u^v e^{-s\Phi}\psi\,dx
=\frac1s\left(\int_u^v e^{-s\Phi}(\psi/\Phi')'dx
-[e^{-s\Phi}\psi/\Phi']_u^v\right)=O(|s|^{-1}).
$$

**Step 2**　在驻点附近置

$$
y=(x-x_0)\sqrt{\frac{2\Phi(x)}{\lambda(x-x_0)^2}} .
$$

根号内函数由 Taylor 积分余项光滑延至取值一，故 $dy/dx|_{x_0}=1$。取 $y\in[-d,d]$ 的逆变换，则

$$
\Phi(x)=\lambda y^2/2,\qquad \psi(x)\frac{dx}{dy}=\psi(x_0)+y h(y),
$$

其中 $h$ 光滑。因 $(e^{-s\lambda y^2/2})'=-s\lambda y e^{-s\lambda y^2/2}$，

$$
\int_{-d}^d y h(y)e^{-s\lambda y^2/2}dy
=\frac{\int_{-d}^d h'(y)e^{-s\lambda y^2/2}dy-[h(y)e^{-s\lambda y^2/2}]_{-d}^d}{s\lambda}
=O(|s|^{-1}).
$$

**Step 3**　两半段分别取 $u=y^2$，由[[11 端点幂函数的 Laplace 积分与光滑截断|端点的负半次幂积分]]，

$$
\int_{-d}^d e^{-s\lambda y^2/2}dy
=\int_0^{d^2}e^{-s\lambda u/2}u^{-1/2}du
=\sqrt{\frac{2\pi}{s\lambda}}+O(|s|^{-1}).
$$

合并并乘回 $e^{-s\phi(x_0)}$。

## 证明的直观思路

把 $\phi$ 写成二次主项加 $O((x-x_0)^3)$ 后，指数里的余项还要乘上任意大的 $s$，不能在一个固定邻域里把它当作小量略掉。更稳妥的是用坐标变换使相位精确成为平方，把偏差移到振幅。振幅多出的一个 $y$，又正好能和指数的导数组合。

## 复盘

令 $s=-it,\ t\to+\infty$，对极大点则用 $-\phi$，得到非退化驻点 $a_j$ 的贡献

$$
e^{it\phi(a_j)+i\frac\pi4\operatorname{sgn}\phi''(a_j)}
\psi(a_j)\sqrt{\frac{2\pi}{t|\phi''(a_j)|}} .
$$

若只有有限个这样的内驻点且端点非驻点，把区间分为各含一个驻点的小段和其余部分即可相加，总误差为 $O(1/t)$。[[08 Airy 函数的驻点与最速下降曲线|Airy 函数的负实轴渐近]]中两个主项互为共轭，合成一个余弦。

---
[[11 端点幂函数的 Laplace 积分与光滑截断|上一页]]　·　[[复分析导读|复分析目录]]　·　[[01 Gamma 函数的亚纯延拓与反射公式|下一页]]
