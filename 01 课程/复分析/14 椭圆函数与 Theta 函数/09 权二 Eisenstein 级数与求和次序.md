---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 302
---

## proposition

设 $\tau\in\mathbb H$。撇号表示删去 $(n,m)=(0,0)$。记

$$
G_2(\tau)=\sum_m\left(\sum_n{}'\frac1{(n+m\tau)^2}\right),\quad
\widetilde G_2(\tau)=\sum_n\left(\sum_m{}'\frac1{(n+m\tau)^2}\right).
$$

则 $q=e^{2\pi i\tau}$ 时，

$$
\begin{aligned}
G_2(\tau)&=\pi^2/3-8\pi^2\sum_{r\ge1}\sigma_1(r)q^r,\\
G_2(\tau)-\widetilde G_2(\tau)&=2\pi i/\tau,\\
G_2(-1/\tau)&=\tau^2G_2(\tau)-2\pi i\tau .
\end{aligned}
$$

## 证明

**Step 1**　对 $m\ne0$ 先按 $n$ 求和，由[[04 Poisson 求和公式与高斯格点和|二次周期和]]，

$$
\sum_{n\in\mathbb Z}(n+z)^{-2}=\pi^2\csc^2(\pi z).
$$

上下两行相同，$\Im z>0$ 时右侧为 $-4\pi^2\sum_{\ell\ge1}\ell e^{2\pi i\ell z}$。沿用[[08 Eisenstein 级数、格基变换与椭圆函数的微分方程|按乘积指标分组]]的方法，$m=0$ 的一行贡献 $2\zeta(2)=\pi^2/3$，得第一式。交换两轴只改变规定的求和次序，有 $\widetilde G_2(\tau)=\tau^{-2}G_2(-1/\tau)$。

**Step 2**　因[[04 Weierstrass ℘ 函数、半周期与分歧值|℘ 的修正级数]]绝对收敛，对 $z\notin\Lambda$，

$$
\begin{aligned}
\wp(z)+G_2(\tau)&=\sum_{m\in\mathbb Z}\pi^2\csc^2(\pi(z+m\tau)),\\
\wp(z)+\widetilde G_2(\tau)&=\sum_{n\in\mathbb Z}\frac{\pi^2}{\tau^2}\csc^2(\pi(z+n)/\tau).
\end{aligned}
$$

两级数在避开格点的紧集上尾项均指数衰减。选 $h$ 使两条积分线段避开格点。由余切函数的周期性，可逐项积分得

$$
\begin{aligned}
\int_h^{h+1}(\wp+G_2)\,dz
&=\sum_m\Big[-\pi\cot\big(\pi(z+m\tau)\big)\Big]_h^{h+1}=0,\\
\int_h^{h+\tau}(\wp+\widetilde G_2)\,dz
&=\sum_n\Big[-\frac{\pi}{\tau}\cot\frac{\pi(z+n)}{\tau}\Big]_h^{h+\tau}=0.
\end{aligned}
$$

> [!note]- Remark
> 作一次减法，为什么就能换序了？在 $R\le\max(|m|,|n|)<2R$ 这一层，格点数与 $R^2$ 同阶，$|\omega|=|n+m\tau|$ 与 $R$ 同阶。原来每层的绝对值之和与 $1$ 同阶。固定 $z$，作差后
>
> $$
> \frac1{(z+\omega)^2}-\frac1{\omega^2}
> =-\frac{2z\omega+z^2}{\omega^2(z+\omega)^2}=O_z(R^{-3}).
> $$
>
> 每层至多贡献 $O_z(R^{-1})$，取 $R=2^j$ 即可求和。

**Step 3**　由[[07 Weierstrass σ 函数、ζ 函数与准周期|Weierstrass ζ 函数的准周期]]，

$$
\eta_1=-\int_h^{h+1}\wp\,dz=G_2,\qquad
\eta_\tau=-\int_h^{h+\tau}\wp\,dz=\tau\widetilde G_2.
$$

代入 $\tau\eta_1-\eta_\tau=2\pi i$ 即得其余两式。

## 证明的直观思路

若把两个二重和逐格相减，每一项都是零，为什么总和却有差别？其实每行内部都能绝对求和，但整张数表的绝对和发散。把两种累次和分别加到同一个 $\wp$ 上，所得两列单重级数各有一个周期方向的积分为零。沿这两个方向积分，恰好能分别求出两个常数。

## 复盘

对 $\tau=i$，因 $-1/i=i$，可得 $G_2(i)=\pi,\ \widetilde G_2(i)=-\pi$。而[[03 平面格点的计数与临界倒幂和|按整数坐标圆盘截断]]的和为零。对一般 $\tau$，若圆形截断的极限记作 $C_\tau$，则

$$
\lim_{R\to\infty}\sum_{m^2+n^2\le R^2}\frac1{(z+n+m\tau)^2}
=\wp(z)+C_\tau .
$$

因为逐个减去 $(n+m\tau)^{-2}$ 后余项已绝对可和。这个例子把[[二重级数的矩形和与累次和|绝对收敛条件]]的作用定量地表现出来。

## 高阶/现代视角

### 权二变换律的非全纯修正

反演时的附加项 $-2\pi i\tau$ 能否消掉？写 $y=\Im\tau$。因 $\Im(-1/\tau)=y/|\tau|^2$，而 $|\tau|^2-\tau^2=-2iy\tau$，取 $H(\tau)=G_2(\tau)-C/y$，便有

$$
H(-1/\tau)-\tau^2H(\tau)
=-2\pi i\tau-C\,\frac{|\tau|^2-\tau^2}{y}
=2i(C-\pi)\tau .
$$

因此取 $C=\pi$ 恰好合适。记 $G_2^*(\tau)=G_2(\tau)-\pi/y$。平移 $\tau\mapsto\tau+1$ 不改变 $q$ 和 $y$，结合[[14 模群与 Theta 群的基本域|平移与反演生成模群]]便有

$$
G_2^*\left(\frac{a\tau+b}{c\tau+d}\right)
=(c\tau+d)^2G_2^*(\tau),\qquad
\begin{pmatrix}a&b\\c&d\end{pmatrix}\in\mathrm{SL}_2(\mathbb Z).
$$

这样恢复了[[08 Eisenstein 级数、格基变换与椭圆函数的微分方程|格基变换]]下的权二变换律，代价是 $\partial_{\bar\tau}G_2^*=i\pi/(2y^2)\ne0$。

取 $\omega=(-1+i\sqrt3)/2$。变换 $\tau\mapsto-1/(\tau+1)$ 固定 $\omega$，而 $(\omega+1)^2\ne1$。于是

$$
(1-(\omega+1)^2)G_2^*(\omega)=0\quad\Longrightarrow\quad G_2^*(\omega)=0,\qquad
G_2(\omega)=\frac{2\pi}{\sqrt3}.
$$

在这个点无需逐行计算格点和，六角格的旋转对称性已经确定了它的值。

## 应用和例子

[[12 Dedekind η 函数与权二级数的变换公式|Dedekind η 函数的反演]]提供了另一个检验。对 $\sqrt{-i\tau}$ 取对数导数恰得 $1/(2\tau)$，换成 $G_2$ 的归一化后正是同一个换序差。[[18 Jacobi 四平方定理与约数和|四平方定理]]将两个尺度的 $G_2$ 作线性组合，使附加项相消。

---
[[08 Eisenstein 级数、格基变换与椭圆函数的微分方程|上一页]]　·　[[复分析导读|复分析目录]]　·　[[10 Jacobi Theta 函数、准周期与模变换|下一页]]
