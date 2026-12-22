---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 277
---

## proposition

对任意复数 $x$，

$$
\operatorname{Ai}(-x)=\frac1\pi\sum_{n=0}^\infty
\frac{x^n}{n!}\sin\frac{\pi(n+1)}3\,
3^{(n-2)/3}\Gamma\left(\frac{n+1}3\right).
$$

其增长阶恰为 $3/2$。当 $x>0$，记 $v=2x^{3/2}/3$，则

$$
\operatorname{Ai}(-x)=\frac{\sqrt x}3\left(J_{1/3}(v)+J_{-1/3}(v)\right).
$$

## 证明

**Step 1**　对实 $x$，将[[08 Airy 函数的驻点与最速下降曲线|Airy 积分]]变形到从 $\infty e^{5\pi i/6}$ 至 $0$，再至 $\infty e^{\pi i/6}$ 的两条射线。连接边上 $z=\pm R+iy,\ 0\le y\le R/\sqrt3$，

$$
|e^{i(z^3/3-xz)}|\le e^{-y(8R^2/9-x)}.
$$

连接边积分趋于零。两射线上 $z^3=ir^3$，对 $|x|\le M$ 展开 $e^{-ixz}$，绝对值之和乘 $e^{-r^3/3}$ 不超过 $e^{-r^3/3+Mr}$。由[[04 恒等定理与解析延拓|恒等定理]]及逐项积分，

$$
\begin{aligned}
[x^n]\operatorname{Ai}(-x)
&=\frac{(-i)^n}{2\pi n!}
\left(e^{i(n+1)\pi/6}-e^{5i(n+1)\pi/6}\right)\int_0^\infty r^ne^{-r^3/3}dr\\
&=\frac{\sin(\pi(n+1)/3)}{\pi n!}\,3^{(n-2)/3}\Gamma((n+1)/3).
\end{aligned}
$$

**Step 2**　记系数为 $c_n$。由[[01 Gamma 函数的亚纯延拓与反射公式|反射公式]]及 $y''=-xy$，

$$
c_0=\frac1{3^{2/3}\Gamma(2/3)},\quad
c_1=\frac1{3^{1/3}\Gamma(1/3)},\quad
c_2=0,\quad c_{n+3}=-\frac{c_n}{(n+3)(n+2)}.
$$

由[[06 第一类 Bessel 函数的积分表示与微分方程|Bessel 级数]]，$\sqrt x\,J_{\pm1/3}(v)/3$ 的第 $m$ 项为

$$
\frac{(-1)^m3^{-1\mp1/3-2m}}{m!\Gamma(m+1\pm1/3)}
x^{3m+(1\pm1)/2}.
$$

首项分别是 $c_1 x,\ c_0$，相邻系数比为 $-1/(9(m+1)(m+1\pm1/3))$，分别等于上述递推在 $n=3m+1,3m$ 的比值。

**Step 3**　对 $n\not\equiv2\pmod3$，由[[04 复平面扇形中的 Stirling 公式|Stirling 公式]]，

$$
\log|c_n|=-\tfrac23 n\log n+\tfrac23 n+O(\log n)
\quad\Longrightarrow\quad
\limsup n^{2/3}|c_n|^{1/n}=e^{2/3}.
$$

由[[04 整函数的增长阶、Taylor 系数与零点密度|增长阶的系数判别]]即得。

## 证明的直观思路

若直接把实轴积分里的线性指数展开，系数会涉及 $\int x^n e^{ix^3/3}dx$，高次矩连收敛都不能保证。把实轴弯到立方项提供衰减的方向，才可以积分每个单项式。两条射线的方向相反，它们的差正好消去每三个系数中的一个。

## 复盘

检查符号只需看一次项。$\operatorname{Ai}(-x)$ 在 $x=0$ 的导数为正。若把正弦中的角度加倍，奇数项全部变号，得到的是 $\operatorname{Ai}(x)$。两支 Bessel 函数各有分数次幂，乘 $\sqrt x$ 后却各自只含整数次幂。

---
[[08 Airy 函数的驻点与最速下降曲线|上一页]]　·　[[复分析导读|复分析目录]]　·　[[10 Mellin 变换、振荡积分与端点导数|下一页]]
