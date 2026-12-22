---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 155
---

## lemma

设 $t>0$，$Q$ 为有理函数，$Q(z)=O(1/z)$，实轴上的极点 $a_j$ 全部简单。令 $H(z)=e^{itz}Q(z)$，则

$$
\operatorname{pv}\int_{\mathbb R}H(x)\,dx
=2\pi i\sum_{\Im p>0}\operatorname{Res}(H,p)+i\pi\sum_j\operatorname{Res}(H,a_j).
$$

这里主值指在每个极点的两侧删去等长的小段再取极限。无穷远处两条尾积分分别收敛。

## 直观理解

![[07 数学插图/复分析专题/实轴上方顺时针凹进的小半圆.png|551]]

沿实轴从左向右走，小半圆从左端绕上方到右端，辐角由 $\pi$ 降到零。它只绕半圈而且是负向。外面的大半圆则按正向走，指数模在弧顶很小，在两端却等于一。

## 证明

**Step 1**　对上半圆 $C_R$，若 $m_R=\sup_{C_R}|Q|$，则由 $\sin\theta\ge2\theta/\pi$ 于 $[0,\pi/2]$，

$$
\left|\int_{C_R}H\,dz\right|
\le Rm_R\int_0^\pi e^{-tR\sin\theta}d\theta
\le 2Rm_R\int_0^{\pi/2}e^{-2tR\theta/\pi}d\theta
\le\frac{\pi m_R}t\to0 .
$$

此估计只用到 $m_R\to0$，即 Jordan 引理。对有理 $Q$，$Q'=O(x^{-2})$，尾积分分部积分后收敛。

**Step 2**　在 $a_j$ 附近写 $H(z)=c_j/(z-a_j)+O(1)$，沿上侧凹进小弧，

$$
z=a_j+\epsilon e^{i\theta},\quad
\int_{\text{小弧}}H\,dz=ic_j\int_\pi^0d\theta+O(\epsilon)=-i\pi c_j+O(\epsilon).
$$

由[[11 留数定理|留数定理]]，实轴余段加小弧及大弧的积分为 $2\pi i\sum_{\Im p>0}\operatorname{Res}(H,p)$。令 $R\to\infty$，再令 $\epsilon\downarrow0$，即得。

> [!note]- Remark
> 改从下方绕过实轴极点，小弧积分变为 $+i\pi c_j$，同时内部多出一个极点，两种改变相抵。$t<0$ 时封闭在下半平面，右侧两个因子都改成负号，并改取下半平面极点。

## 证明的直观思路

在[[13 实轴有理积分与半圆围道|衰减为二次的有理积分]]中，仅用最大模乘弧长就够。若只有 $1/R$，这样估计至多有界，不能推出弧积分消失。把指数写成沿高度的衰减，再算两端需要多宽才显著，就能恢复一个 $1/R$。小弧上则恰好相反，极点的增长抵消了弧长缩短，必须保留主项。

## 复盘

取 $Q=1/z$，$t=1$，得 $\operatorname{pv}\int_{\mathbb R}e^{ix}\,dx/x=i\pi$。虚部在零点可去、偶对称，所以普通反常积分满足

$$
\int_0^\infty\frac{\sin x}{x}\,dx=\frac\pi2 .
$$

实部 $\cos x/x$ 在零点一侧发散，只能在对称意义下抵消。这与[[Dirichlet 积分的 Laplace 参数法|实轴上先加阻尼]]的做法可互相核对。

## 应用和例子

令 $H(z)=(1-e^{iz})/z^2$，则 $H=-i/z+O(1)$，上半圆上 $|H|\le2/R^2$，无内部极点。故大弧积分趋零，小弧积分趋于 $(-i)(-i\pi)=-\pi$。取实部即得

$$
\int_0^\infty\frac{1-\cos x}{x^2}\,dx=\frac\pi2 .
$$

---
[[13 实轴有理积分与半圆围道|上一页]]　·　[[复分析导读|复分析目录]]　·　[[15 扇形围道与幂函数的实积分|下一页]]
