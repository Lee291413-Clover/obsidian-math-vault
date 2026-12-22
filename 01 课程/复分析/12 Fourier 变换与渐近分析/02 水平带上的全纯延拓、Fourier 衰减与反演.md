---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 258
---

## theorem

记 $S_a=\{z:|\Im z|<a\}$。若 $f$ 在 $S_a$ 全纯，且

$$
|f(x+iy)|\le A/(1+x^2)\qquad(|y|<a),
$$

则称 $f\in\mathcal F_a$。对照[[01 Fourier 变换的频率约定与高斯积分的平移|角频率约定]] $\widehat f(\xi)=\int f(x)e^{-ix\xi}dx$，有

$$
|\widehat f(\xi)|\le \pi A e^{-a|\xi|},\qquad
f(x)=\frac1{2\pi}\int_{\mathbb R}\widehat f(\xi)e^{ix\xi}\,d\xi .
$$

反过来，若 $f$ 连续可积，$|\widehat f(\xi)|\le Ce^{-a|\xi|}$，则 $f$ 可全纯延拓到 $S_a$，但不由此断言它在整个带上满足同一个 $A/(1+x^2)$ 界。

## 直观理解

![[07 数学插图/复分析专题/正频率时实轴下移的矩形.png|600]]

取 $\xi>0$。在实轴上，指数因子只有振荡。沿图把直线向下移 $b$，相位中多出一个负实部 $-b\xi$。可移动的距离决定能多获得多少指数衰减，竖边能否消失则取决于对水平方向的估计。

## 证明

**Step 1**　设 $0<b<a$，取 $y=-b\,\operatorname{sgn}\xi$。由 $|e^{-i(x+iv)\xi}|=e^{v\xi}$，矩形每条竖边的积分至多 $bA/(1+R^2)$。由[[18 Goursat 三角形定理|矩形上的 Cauchy 定理]]，

$$
\widehat f(\xi)=\int_{\mathbb R} f(u+iy)e^{-i(u+iy)\xi}du,\qquad
|\widehat f(\xi)|\le \pi A e^{-b|\xi|}.
$$

右端常数与 $b$ 无关，令 $b\uparrow a$。$\xi=0$ 由直接积分成立。

**Step 2**　记 $L_\pm=\mathbb R\pm ib$，均从左向右。反演积分的正频部分可换序，因为绝对积分至多 $\pi A/b$（未计 $1/(2\pi)$）。由 $\int_0^\infty e^{-(b+iv)t}dt=1/(b+iv)$，

$$
\begin{aligned}
\frac1{2\pi}\int_0^\infty\widehat f(\xi)e^{ix\xi}d\xi
&=\frac1{2\pi}\int_{\mathbb R}\frac{f(u-ib)}{b+i(u-x)}du
=\frac1{2\pi i}\int_{L_-}\frac{f(z)}{z-x}dz,\\
\frac1{2\pi}\int_{-\infty}^0\widehat f(\xi)e^{ix\xi}d\xi
&=\frac1{2\pi}\int_{\mathbb R}\frac{f(u+ib)}{b-i(u-x)}du
=-\frac1{2\pi i}\int_{L_+}\frac{f(z)}{z-x}dz.
\end{aligned}
$$

![[07 数学插图/复分析专题/上下两条水平积分线围出的 Cauchy 核.png|600]]

**Step 3**　两条线的差是正向矩形的底边与顶边。对 $R>|x|$，竖边贡献之和至多 $4bA/((1+R^2)(R-|x|))$，故[[30 Cauchy 积分公式|Cauchy 积分公式]]使上两式的和等于 $f(x)$。

**Step 4**　逆向设 $|\widehat f|\le Ce^{-a|\xi|}$。由[[44 高斯核逼近与 Fourier 反演定理|可积函数反演]]及两端连续，

$$
F(z)=\frac1{2\pi}\int_{\mathbb R}\widehat f(\xi)e^{iz\xi}\,d\xi,\quad F|_{\mathbb R}=f,
\quad
|\widehat f(\xi)e^{iz\xi}|\le Ce^{-(a-b)|\xi|}\quad(|\Im z|\le b<a).
$$

由[[05 含参积分的全纯性与紧集一致控制|可积控制下的全纯性]]，$F$ 在 $S_a$ 全纯。

## 证明的直观思路

直接把变换代入反演，换序后会遇到 $\int_\mathbb R e^{i(x-u)\xi}d\xi$，作为普通积分没有意义。向下移线能使正半轴上的积分绝对收敛，却同时破坏负半轴。把两半轴分开，各选有利的方向，两个指数积分就成为一条闭围道的两条长边。

## 复盘

$f\in\mathcal F_a$ 强调整个开带共用一个常数。若只知 $(1+x^2)|f(x+iy)|$ 在每个更窄的闭带上各自有界，则一般只能断言对每个 $b<a$ 有 $C_b e^{-b|\xi|}$ 的估计。比如 $1/(1+z^2)$ 在 $S_1$ 全纯，但趋于 $i$ 时无界。另由第四步和[[04 恒等定理与解析延拓|恒等定理]]，若 $f$ 在非退化实区间上为零而 $\widehat f$ 指数衰减，必有 $f\equiv0$。因此非零函数与其变换不可能同时紧支。

这里移线没有遇到奇点，衰减全部来自指数因子。若延拓后有极点，就要先用[[矩形围道移线与留数补偿|矩形围道的留数补偿]]把越过的极点逐项计入。即使新路径上的积分很小，原积分也可能主要由这些项决定。

## 补充

### 导数与更弱的水平衰减
取 $\rho=\min(1,(a-b)/2)$。若 $|\zeta-(x+iy)|\le\rho,\ |y|\le b$，则 $1+x^2\le3(1+(\Re\zeta)^2)$，由[[34 Cauchy 估计|Cauchy 估计]]，

$$
|f^{(m)}(x+iy)|\le\frac{3A m!}{\rho^m(1+x^2)}.
$$

若原界改为 $A/(1+|x|^{1+\eta})$，$\eta>0$，竖边仍消失，水平线上的统一可积界仍成立，只需把 $\pi A$ 改成该上界的积分。

## 推广

### 超指数衰减与共轭指数
设 $|\widehat f(\xi)|\le C e^{-a|\xi|^p}$，$p>1$，$q=p/(p-1)$。对 $v=|\Im z|,\ u\ge0$，在 $u=(2v/(ap))^{1/(p-1)}$ 取得

$$
\sup_{u\ge0}\left(vu-\frac a2 u^p\right)
=\frac1q\left(\frac{2}{ap}\right)^{q-1}v^q=Bv^q .
$$

因而反演积分在全平面局部有可积支配，并有

$$
|F(z)|\le\frac C{2\pi} e^{B|\Im z|^q}\int_{\mathbb R}e^{-a|\xi|^p/2}d\xi .
$$

增长常数依赖于 $a,p$。例如 $\widehat f=e^{-a\xi^2}$ 时沿虚轴恰为常数乘 $e^{y^2/(4a)}$，指数系数通常不同于 $a$。当 $p\downarrow1$，$q$ 趋于无穷，直接看积分就会重新出现带宽限制。另一方面，若同一个函数对一列 $p_j\to\infty$ 满足上述衰减界，且 $C,a$ 与 $j$ 无关，那么固定 $|\xi|>1$ 后令 $j\to\infty$，必有 $\widehat f(\xi)=0$。反演积分只剩 $[-1,1]$，其增长至多为常数乘 $e^{|\Im z|}$。

## 其它视角

### 不用反演的唯一性证明
对连续可积的 $f$，若 $\widehat f\equiv0$，固定 $t\in\mathbb R$，令

$$
A(z)=\int_{-\infty}^t f(x)e^{-iz(x-t)}dx,\qquad
B(z)=-\int_t^\infty f(x)e^{-iz(x-t)}dx.
$$

在闭上、下半平面分别有 $|A|,|B|\le\|f\|_1$，由支配收敛连续，在内部全纯。实轴上 $A-B=e^{i\xi t}\widehat f(\xi)=0$。由[[06 Schwarz 反射原理与全纯函数的拼接|拼接原理]]及[[38 Liouville 定理|Liouville 定理]]，二者拼成常数。又 $A(iy)\to0$ 当 $y\to+\infty$，故 $A(0)=\int_{-\infty}^t f=0$，对 $t$ 求导得 $f(t)=0$。

## 应用和例子

### 水平带边缘的增长
取 $h(z)=\exp(az-e^z)$，$a>0$。对 $0<b<\pi/2$，$|\Im z|\le b$ 时指数实部至多为 $a\Re z-e^{\Re z}\cos b$。在[[10 Mellin 变换、振荡积分与端点导数|对数坐标]]下，$\widehat h(\xi)=\Gamma(a-i\xi)$。移至高度 $\pm b$ 后积分常数恰为 $\Gamma(a)(\cos b)^{-a}$，不能令 $b=\pi/2$ 而仍把此常数看成有限。

将 Fourier 变换除以多项式 $P(z)$ 后，实轴可能经过零点。改在两条不同高度的水平线上反演，差值来自两线之间的极点。[[08 常系数微分方程的 Fourier 移线解法|常系数方程的移线解法]]说明这些留数的和恰好满足齐次方程。

---
[[01 Fourier 变换的频率约定与高斯积分的平移|上一页]]　·　[[复分析导读|复分析目录]]　·　[[03 有理函数的 Fourier 变换与最近极点|下一页]]
