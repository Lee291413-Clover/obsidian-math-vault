---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 286
---

## lemma

记 $\int_{(c)}$ 为沿 $\Re s=c$ 直线向上的积分。若 $c>0,\ a>0$，有

$$
\begin{aligned}
\lim_{T\to\infty}\frac1{2\pi i}\int_{c-iT}^{c+iT}a^s\frac{ds}{s}
&=\begin{cases}1&a>1,\\1/2&a=1,\\0&a<1,\end{cases}\\
\frac1{2\pi i}\int_{(c)}\frac{a^s}{s(s+1)}ds&=(1-1/a)_+ .
\end{aligned}
$$

其中 $u_+=\max(u,0)$。若 $a=0$，取 $0^s=0$（$\Re s>0$），第一个积分恒为零。若 $D(s)=\sum b_n n^{-s}$ 在直线 $c>0$ 上绝对收敛，则对 $x\ge1$，

$$
\int_1^x\sum_{n\le u}b_n\,du=\frac1{2\pi i}\int_{(c)}
D(s)\frac{x^{s+1}}{s(s+1)}ds .
$$

## 证明

**Step 1**　若 $a>1$，向左闭合。若 $0<a<1$，向右闭合，均取以 $c$ 为圆心、半径 $T$ 的半圆。

![[07 数学插图/复分析专题/竖直积分线与向左闭合的半圆.png|600]]

在所选弧上 $|a^s|\le a^c$，故第二个核的弧积分为 $O(T^{-1})$。第一个核令 $b=|\log a|>0$，则当 $T>2c$，

$$
\left|\int_{\mathrm{arc}}a^s\frac{ds}{s}\right|
\le 2a^c\int_{-\pi/2}^{\pi/2}e^{-bT\cos\theta}d\theta
\le\frac{2\pi a^c}{bT}.
$$

左半圆正向，由[[11 留数定理|留数定理]]，第一个核留数为 $1$，第二个在 $0,-1$ 处的留数为 $1,-1/a$。右半圆内无极点。

**Step 2**　$a=1$ 时，第二核仍可向左闭合，留数和为零。第一核则有

$$
\frac1{2\pi}\int_{-T}^{T}\frac{c-it}{c^2+t^2}dt
=\frac1\pi\arctan(T/c)\longrightarrow\tfrac12.
$$

**Step 3**　因

$$
x^{c+1}\sum_{n\ge1}|b_n|n^{-c}
\int_{\mathbb R}\frac{dt}{|(c+it)(c+1+it)|}<\infty ,
$$

代入 $a=x/n$ 可逐项积分。故所得为

$$
x\sum_n b_n(1-n/x)_+=\sum_{n\le x}b_n(x-n)
=\int_1^x\sum_{n\le u}b_n\,du.
$$

## 证明的直观思路

要截取 $n\le x$，最直接的核恰好是第一个。但跳点处只有半权，竖线上的绝对积分也发散。若先对计数函数积一次，跳跃变成连续的斜坡，分母增加一阶，原来困难的换序就有了绝对收敛的根据。

## 复盘

取[[15 Euler 乘积、Dirichlet 卷积与 Möbius 反演|von Mangoldt 系数]] $b_n=\Lambda_v(n)$，记

$$
\psi(x)=\sum_{n\le x}\Lambda_v(n),\qquad
\psi_1(x)=\int_1^x\psi(u)du .
$$

于是 $c>1$ 时，

$$
\psi_1(x)=\frac1{2\pi i}\int_{(c)}\frac{x^{s+1}}{s(s+1)}
\left(-\frac{\zeta'(s)}{\zeta(s)}\right)ds .
$$

这里 $\psi$ 是 Chebyshev 函数。分母的额外衰减将使[[20 素数定理与对数导数的围道移线|素数定理]]的移线只在有限高度越过边界。

积一次所换来的衰减，要用什么条件才能换回原来的计数？当 $b_n\ge0$ 时，部分和非减，[[积分渐近式的单调差商法|左右两段的积分平均]]恰好夹住一点的函数值。若权重可变号，得到平滑和的渐近式以后还需另外估计短区间内的抵消。

## 应用和例子

若 $b_n\ge0$，部分和 $B(x)=\sum_{n\le x}b_n$ 单调不减。知道原函数 $A$ 后，可用

$$
\frac{A(x)-A(x-h)}h\le B(x)\le\frac{A(x+h)-A(x)}h
$$

恢复增长阶。[[19 素数计数的等价形式与单调性估计|素数幂的对数加权计数]]就是取 $h=\varepsilon x$ 后再让 $\varepsilon$ 趋零的例子。

---
[[17 Riemann ξ 函数的增长阶与非平凡零点|上一页]]　·　[[复分析导读|复分析目录]]　·　[[19 素数计数的等价形式与单调性估计|下一页]]
