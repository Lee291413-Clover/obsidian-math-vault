---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 209
---

## theorem

设 $f\in L^1(\mathbb R^d)$，$\widehat f(\xi)=\int f(y)e^{-iy\cdot\xi}\,dy$。若 $\widehat f\in L^1(\mathbb R^d)$，则
$$
f(x)=\frac1{(2\pi)^d}\int_{\mathbb R^d}\widehat f(\xi)e^{ix\cdot\xi}\,d\xi
\quad\text{几乎处处}.
$$
右端定义了 $f$ 的连续代表。特别地，两个 $L^1$ 函数若 Fourier 变换相同，则它们几乎处处相等。

## 直观理解

把 $\widehat f$ 代回去，形式上会出现 $\int e^{i(x-y)\cdot\xi}\,d\xi$。它在普通 Lebesgue 积分意义下并不存在。先抑制高频，再逐渐减弱这种抑制，恰好对应在原空间里对 $f$ 作一次越来越局部的平均。

## 证明

**Step 1**　设 $t>0$。由[[42 高斯函数的余弦变换]]及正弦部分的奇性，

$$
\int_{\mathbb R} e^{-t\xi^2}e^{iz\xi}\,d\xi=\sqrt{\pi/t}\,e^{-z^2/(4t)}.
$$

逐坐标相乘，并对高斯函数再用同一公式，

$$
\begin{aligned}
K_t(z)&=(4\pi t)^{-d/2}e^{-|z|^2/(4t)}
=\frac1{(2\pi)^d}\int e^{-t|\xi|^2}e^{iz\cdot\xi}\,d\xi,\\
\widehat K_t(\xi)&=e^{-t|\xi|^2},\qquad\int K_t=\widehat K_t(0)=1,\\
\int_{|z|\ge\eta}K_t(z)\,dz
&=\int_{|u|\ge\eta/\sqrt t}K_1(u)\,du\xrightarrow[t\downarrow0]{}0\quad(\eta>0).
\end{aligned}
$$

> [!note]- Remark
> 这里可直接核对常数。一维公式右侧的因子除以 $2\pi$ 后恰为 $(4\pi t)^{-1/2}$。正变换再用参数 $1/(4t)$ 的一维积分计算，因此无需预先引用反演定理。

**Step 2**　由 $\iint |f(y)|e^{-t|\xi|^2}\,dy\,d\xi=\|f\|_1(\pi/t)^{d/2}<\infty$，用 Fubini 定理得

$$
\begin{aligned}
(f*K_t)(x)
&=\int f(y)\left(\frac1{(2\pi)^d}
\int e^{-t|\xi|^2}e^{i(x-y)\cdot\xi}\,d\xi\right)dy\\
&=\frac1{(2\pi)^d}\int\widehat f(\xi)e^{-t|\xi|^2}e^{ix\cdot\xi}\,d\xi\\
&\xrightarrow[t\downarrow0]{}G(x):=\frac1{(2\pi)^d}\int\widehat f(\xi)e^{ix\cdot\xi}\,d\xi.
\end{aligned}
$$

由 $|\widehat f|\in L^1$，控制收敛同时保证上述逐点极限及 $G$ 的连续性。

> [!note]- Remark
> 一般地，$f,g\in L^1$ 时，交换 $f(y)g(\xi)e^{-iy\cdot\xi}$ 的积分次序可得 $\int\widehat f\,g=\int f\,\widehat g$。这一等式不取复共轭。

**Step 3**　给定 $\varepsilon>0$，由[[21 L1 空间中平移的连续性|平移连续性]]取 $\eta>0$，使 $|y|<\eta$ 时 $\|\tau_yf-f\|_1<\varepsilon$。由 $\int K_t=1$ 和 Tonelli 定理，

$$
\begin{aligned}
\|f*K_t-f\|_1
&\le\int K_t(y)\|\tau_yf-f\|_1\,dy\\
&\le\varepsilon+2\|f\|_1\int_{|y|\ge\eta}K_t(y)\,dy.
\end{aligned}
$$

先令 $t\downarrow0$，再令 $\varepsilon\downarrow0$，得 $f*K_t\to f$ 于 $L^1$。

**Step 4**　取 $t_n=1/n$，抽取[[08 从积分收敛抽取逐点子列|几乎处处收敛子列]]，则

$$
f=\lim_j f*K_{t_{n_j}}=G\quad\text{a.e.}
$$

若 $\widehat f_1=\widehat f_2$，则 $\widehat{f_1-f_2}=0\in L^1$，故 $f_1=f_2$ 几乎处处。$\square$

## 证明的直观思路

最初的障碍是对频率的积分不能直接换序。高斯因子有两个恰好合适的性质。乘上它以后频率积分绝对收敛，变换回去又是总质量为一、逐渐集中于原点的非负函数。于是同一个式子既能在频率一侧直接取极限，又能在空间一侧用平移连续性辨认极限。

## 复盘

两侧极限的意义不同。频率侧对每一点收敛，空间侧先得到的是范数收敛，抽子列才使两者在几乎处处的意义下相遇。若原来的 $f$ 连续，两个连续函数几乎处处相等就必处处相等。

## 补充

对指定的代表元，反演等式在它的每个 Lebesgue 点都成立。左侧的热核卷积由[[13 近似恒等的尺度衰减与 Lebesgue 点收敛|二进环带估计]]在这些点趋于 $f(x)$，右侧仍由 $\widehat f\in L^1$ 使用支配收敛。若只改一个点的值，反演积分不变，指定点是否为 Lebesgue 点却可能改变。

[[平方可积函数的 Fourier 变换与正算子的可逆性|平方可积情形的 Fourier 变换]]先在光滑紧支函数上由反演推出等距，再用稠密性延拓。

## 高阶/现代视角

### Fourier 反演与热方程

证明里为什么偏偏选 $e^{-t|\xi|^2}$ 来削弱高频？从热方程反过来看，这个因子可以直接算出来。对于单个平面波，
$$
\Delta e^{ix\cdot\xi}=-|\xi|^2e^{ix\cdot\xi}.
$$
若令 $u(t,x)=a(t)e^{ix\cdot\xi}$ 满足 $\partial_tu=\Delta u$，且 $a(0)=1$，就有
$$
a'(t)=-|\xi|^2a(t),\qquad a(t)=e^{-t|\xi|^2}.
$$
频率加倍，衰减到原来 $1/e$ 所用的时间便缩短为四分之一。

对任意 $f\in L^1(\mathbb R^d)$，令 $P_tf=K_t*f$。正文中已经算出，对 $t>0$，
$$
(P_tf)(x)=\frac{1}{(2\pi)^d}\int_{\mathbb R^d}
e^{-t|\xi|^2}\widehat f(\xi)e^{ix\cdot\xi}\,d\xi.
$$
固定 $t_0>0$，在 $t\ge t_0/2$ 时，对时间求一次导数或对空间求两次导数，相关被积函数的模都不超过
$$
\|f\|_1(1+|\xi|^2)e^{-t_0|\xi|^2/2}.
$$
这是可积函数。因此可以在积分号下求导，对时间求导和对空间取 Laplace 算子都会多出因子 $-|\xi|^2$，从而 $\partial_tP_tf=\Delta P_tf$。

若先扩散 $s$ 再扩散 $t$，两个频率因子相乘。由[[43 L1 函数的 Fourier 变换与 Riemann–Lebesgue 引理|卷积公式]]及本文的唯一性结论，
$$
P_tP_s=P_{t+s},\qquad
\lim_{t\downarrow0}\|P_tf-f\|_1=0.
$$
补上 $P_0=I$。由于 $\|K_t\|_1=1$，当 $t>s\ge0$ 时有
$$
\|P_tf-P_sf\|_1=\|P_s(P_{t-s}f-f)\|_1\le\|P_{t-s}f-f\|_1.
$$
所以时间零点的连续性也保证了所有时刻的连续性，这就是 $L^1$ 上的强连续热半群。

这里的初值极限只要求 $f\in L^1$。额外假设 $\widehat f\in L^1$，才可在上面的频率积分中直接令 $t\downarrow0$，得到通常意义下绝对收敛的反演积分。两种假设各自解决的困难由此分开了。

## 可提炼出的技术和思想

遇到一个不能直接绝对积分的反演式，可以先选一个频率因子使换序合法，再检查它在空间一侧是否构成[[近似恒等与质量集中|近似恒等]]。后一项至少要问清总积分是否为一、绝对积分是否一致有界、原点以外的质量是否消失。仅有频率因子逐点趋于 $1$，无法替代这些空间估计。

## 注意

$f\in L^1$ 只保证变换连续、有界且在无穷远处消失。取 $f=\chi_{[-1,1]}$，便有 $\widehat f(\xi)=2\sin\xi/\xi$，零点取延拓值 $2$。每个区间 $[k\pi+\pi/6,k\pi+5\pi/6]$ 上 $|\sin\xi|\ge1/2$，绝对积分至少含一个调和级数型的下界，故不能删去上面绝对积分公式的前提。

## 应用和例子

对任意 $\alpha>0$，用 Gamma 密度混合这些高斯核，
$$
F_\alpha(x)=\frac1{\Gamma(\alpha)}\int_0^\infty e^{-t}t^{\alpha-1}K_t(x)\,dt.
$$
由非负性与 $\int K_t=1$ 得 $\|F_\alpha\|_1=1$。由此也能交换频率变换与参数积分，再令 $s=(1+|\xi|^2)t$，得到
$$
\widehat F_\alpha(\xi)=\frac1{\Gamma(\alpha)}
\int_0^\infty e^{-(1+|\xi|^2)t}t^{\alpha-1}\,dt
=(1+|\xi|^2)^{-\alpha}.
$$
所以即使只考虑非负且积分为一的函数，其 Fourier 变换的幂次衰减也可以任意慢。

在一维，若 $f$ 可在实轴两侧全纯延拓且沿水平线一致衰减，[[02 水平带上的全纯延拓、Fourier 衰减与反演|水平带上的移线证明]]把正、负频率积分分别化为下边、上边的 Cauchy 积分。这里高斯正则化所需的假设更弱，两种证明中的反演因子同为 $1/(2\pi)$。

### 竖直积分线上的反演
对 $\alpha>1$，$t>0$ 上的 $t^{\alpha-1}e^{-t}/\Gamma(\alpha)$ 向左补零后连续，变换为 $(1+i\xi)^{-\alpha}$。以 $w=1+i\xi$ 换元，

$$
\frac1{2\pi i}\int_{1-i\infty}^{1+i\infty}e^{xw}w^{-\alpha}dw
=\frac{x^{\alpha-1}}{\Gamma(\alpha)},\qquad x>0.
$$

在[[22 分拆数的 Rademacher 收敛级数|分拆数的收敛级数]]里，每个有理点附近的圆弧经倒数变换都变成这条直线，$\alpha$ 依次取 $5/2,7/2,\ldots$。

---
[[43 L1 函数的 Fourier 变换与 Riemann–Lebesgue 引理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[45 Gamma 与 Riemann ζ 函数的积分联系|下一页]]
