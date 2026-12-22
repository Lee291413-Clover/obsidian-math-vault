---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 279
---

## theorem

当 $\Re s>1$ 时，记

$$
\zeta(s)=\sum_{n=1}^\infty n^{-s},\qquad
\Lambda(s)=\pi^{-s/2}\Gamma(s/2)\zeta(s).
$$

$\Lambda$ 可亚纯延拓至全平面，满足 $\Lambda(s)=\Lambda(1-s)$，仅有 $0,1$ 两个单极点，留数分别为 $-1,1$。因此 $\zeta$ 仅在 $1$ 有单极点，留数为 $1$。此外 $\zeta(0)=-1/2$，负偶数均为单零点。

## 直观理解

级数只能在直线 $\Re s=1$ 右边直接使用。若想把 $s$ 和 $1-s$ 放到同一式子里，需要一个在两个方向上都有意义的操作。[[04 Poisson 求和公式与高斯格点和|高斯格点和的反演]]恰好能把尺度 $u$ 与 $1/u$ 交换。

## 证明

**Step 1**　令 $\sigma=\Re s>1$，$\vartheta(u)=\sum_{n\in\mathbb Z}e^{-\pi n^2u}$，$p(u)=(\vartheta(u)-1)/2$。级数 $\sum n^{-s}$ 在每个 $\sigma\ge1+\delta$ 上正规收敛。由[[10 Mellin 变换、振荡积分与端点导数|Mellin 变换]]及 $v=\pi n^2u$，

$$
\begin{aligned}
\int_0^\infty e^{-\pi n^2u}u^{s/2-1}du&=(\pi n^2)^{-s/2}\Gamma(s/2),\\
\sum_{n\ge1}\int_0^\infty e^{-\pi n^2u}u^{\sigma/2-1}du&=\pi^{-\sigma/2}\Gamma(\sigma/2)\zeta(\sigma)<\infty .
\end{aligned}
$$

故 $\Lambda(s)=\int_0^\infty p(u)u^{s/2-1}du$。

**Step 2**　因 $\vartheta(u)=u^{-1/2}\vartheta(1/u)$，

$$
p(u)=u^{-1/2}p(1/u)+\tfrac12(u^{-1/2}-1).
$$

只在 $(0,1)$ 上代入，并以 $v=1/u$ 换元，

$$
\boxed{\displaystyle
\Lambda(s)=\frac1{s-1}-\frac1s+
\int_1^\infty p(u)\left(u^{s/2}+u^{(1-s)/2}\right)\frac{du}{u}.}
$$

$u\ge1$ 时 $0<p(u)\le e^{-\pi u}/(1-e^{-\pi u})$，故积分项整。右端在 $s\mapsto1-s$ 下不变。

**Step 3**　由[[01 Gamma 函数的亚纯延拓与反射公式|Gamma 的极点和无零性]]，

$$
\zeta(s)=\pi^{s/2}\frac{\Lambda(s)}{\Gamma(s/2)},\qquad
\zeta(0)=\lim_{s\to0}\frac{-1/s+O(1)}{2/s+O(1)}=-\tfrac12,\quad
\operatorname{Res}_{s=1}\zeta=\frac{\sqrt\pi}{\Gamma(1/2)}=1.
$$

若 $n\ge1$，则 $\Lambda(-2n)=\Lambda(1+2n)>0$，故 $1/\Gamma(s/2)$ 的单零点恰保留一阶。

## 证明的直观思路

直接把 $\vartheta(u)=u^{-1/2}\vartheta(1/u)$ 两边乘幂积分，零号格点会在无穷端贡献一个不可积的常数。即使先减去它，变换后也会留下两个不同的幂。将积分在反演的不动点 $1$ 处分开，两个幂恰能单独算清，正是函数方程中容易遗漏的极点。

## 复盘

若要使用整函数的工具，可取 $\xi(s)=\tfrac12s(s-1)\Lambda(s)$。有 $\xi(0)=\xi(1)=1/2$，$\xi(s)=\xi(1-s)$。这个归一化将有极点的补全函数 $\Lambda$ 与整函数 $\xi$ 分开。由实系数和延拓唯一性，$\xi(\bar s)=\overline{\xi(s)}$，故在 $\Re s=1/2$ 上 $\xi(s)$ 为实数。

## 其它视角

由[[02 倒 Gamma 函数的规范乘积与增长阶|倍乘公式]]取参数 $(1-s)/2$，再用 $\Gamma(s/2)\Gamma(1-s/2)=\pi/\sin(\pi s/2)$，可改写为

$$
\zeta(s)=2^s\pi^{s-1}\sin(\pi s/2)\Gamma(1-s)\zeta(1-s).
$$

两边均按亚纯恒等式理解。若只想求负整数值，[[12 Bernoulli 数与 ζ 函数的整数值|零端展开]]更直接。若想估计靠近 $\Re s=1$ 时的模，[[13 ζ 函数的截断公式与竖带增长估计|带有截断项的级数]]更合适。

## 应用和例子

[[15 Euler 乘积、Dirichlet 卷积与 Möbius 反演|Euler 乘积]]排除了 $\Re s>1$ 的零点。结合函数方程，左半平面只剩来自 Gamma 因子的平凡零点。再把整函数 $\xi(1/2+z)$ 写成 $z^2$ 的函数，就能用[[17 Riemann ξ 函数的增长阶与非平凡零点|增长阶下降]]证明其余零点无穷多。

---
[[10 Mellin 变换、振荡积分与端点导数|上一页]]　·　[[复分析导读|复分析目录]]　·　[[12 Bernoulli 数与 ζ 函数的整数值|下一页]]
