---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 315
---

## theorem

设 $n\ge1$ 为整数，$N=n-1/24,\ K=\pi\sqrt{2/3}$。则

$$
p(n)=\frac1{\pi\sqrt2}\sum_{q=1}^\infty A_q(n)\sqrt q\,
\frac d{dn}\left(\frac{\sinh(K\sqrt N/q)}{\sqrt N}\right),\qquad
A_q(n)=\sum_{\substack{0\le p<q\\(p,q)=1}}\omega_{p,q}e^{-2\pi inp/q}.
$$

导数只作用于括号内的函数。相位 $\omega_{p,q}$ 由下述变换唯一确定，模为一。对每个固定的 $n$，级数绝对收敛。

## 直观理解

[[20 整数分拆数的 Hardy–Ramanujan 渐近公式|主弧估计]]只细看了单位根 $1$。若给每个单位根都划一段同样宽的邻域，分母增大时邻域必定重叠。[[21 Farey 邻项与 Ford 圆的相切条件|Ford 圆的相切条件]]恰好解决了如何分段的问题。更重要的是，把每个有理点移到无穷远以后，所有圆弧都在同一高度上。

## 证明

**Step 1**　记 $f(\tau)=e^{\pi i\tau/12}/\eta(\tau)$。取 $-ap-bq=1$，置

$$
\gamma=\begin{pmatrix}a&b\\q&-p\end{pmatrix},\qquad
\tau=p/q+iz/q^2,\quad\Re z>0,\qquad \gamma\tau=a/q+i/z .
$$

由[[14 模群与 Theta 群的基本域|模群的两个生成元]]及[[12 Dedekind η 函数与权二级数的变换公式|η 的变换公式]]，$\eta(\gamma\tau)^{24}=(q\tau-p)^{12}\eta(\tau)^{24}$。因商连续，取根号的主支有

$$
\eta(\gamma\tau)=\epsilon_\gamma\sqrt{-i(q\tau-p)}\,\eta(\tau),\qquad\epsilon_\gamma^{24}=1.
$$

故

$$
\begin{aligned}
f(\tau)&=\omega_{p,q}\sqrt{z/q}
\exp\left(\frac{\pi}{12z}-\frac{\pi z}{12q^2}\right)f(a/q+i/z),\\
\omega_{p,q}&=\epsilon_\gamma\exp\left(\frac{\pi i(p-a)}{12q}\right).
\end{aligned}
$$

将 $a$ 换成 $a+kq$ 不变，因为 $f$ 以一为周期。

> [!note]- Remark
> 相位可在 $z=1$ 处用两边的收敛乘积算出。$\epsilon_\gamma$ 是二十四次单位根，$\omega_{p,q}$ 一般只能保证是 $24q$ 次单位根。例如 $p=1,q=3,a=-1,b=0$ 时，$\omega_{1,3}^{24}=e^{4\pi i/3}\ne1$。在 $p=0,q=1$ 时取反演矩阵，$\omega_{0,1}=1$。

**Step 2**　由[[13 整数分拆、五边形数恒等式与递推|分拆生成函数]]，$p(n)=\int_i^{1+i} f(\tau)e^{-2\pi in\tau}d\tau$。在上半平面变形为 $L$ 阶 Farey 圆弧链。每个圆从左切点经最高点到右切点。起末两段按周期合为 $0/1$ 的一段。取

$$
A=\pi/12,\quad B=2\pi N/q^2,\quad
H_q(z)=z^{1/2}e^{A/z+Bz}.
$$

由第一步及 $d\tau=i\,dz/q^2$，每段的贡献为

$$
\omega_{p,q} e^{-2\pi inp/q}\frac{i}{q^{5/2}}
\int_{\mathcal C_{p,q}}H_q(z) f(a/q+i/z)\,dz,
$$

其中 $\mathcal C_{p,q}$ 在 $|z-1/2|=1/2$ 上，从上端点经 $1$ 顺时针至下端点。

**Step 3**　分出 $f=1+(f-1)$。在此圆盘内除去零点，$u=\Re(1/z)\ge1$。由分拆级数，

$$
|H_q(z)(f(a/q+i/z)-1)|
\le C_n |z|^{1/2}e^{-(2\pi-A)u}\le C_n |z|^{1/2}.
$$

把余项弧换为两端间的直弦。由[[21 Farey 邻项与 Ford 圆的相切条件|切点和短弧估计]]，弦长与弦上 $|z|$ 均为 $O(q/L)$。主项补足经过零点两侧的短弧，弧上 $u=1$，故 $|H_q(z)|\le C_n |z|^{1/2}$。两种误差合计至多

$$
C_n\sum_{q\le L}q\,q^{-5/2}(q/L)^{3/2}=O_n(L^{-1/2}).
$$

> [!note]- Remark
> 主项也可以沿直弦积分，但只用弦长估计会怎样？以 $0/1$ 为例，左右邻项的分母都是 $L$，弦端为 $(1\pm iL)/(1+L^2)$。在弦中点 $z_0=1/(1+L^2)$，
>
> $$
> |H_1(z_0)|=\frac{\exp\!\big(A(1+L^2)+B/(1+L^2)\big)}{\sqrt{1+L^2}}.
> $$
>
> 即使弦长趋于零，单是中点处的模就已趋于无穷。圆弧上始终有 $\Re(1/z)=1$，主项中的指数因子便没有这个问题。

**Step 4**　令 $\mathcal C$ 为去掉零点的完整顺时针圆，积分在两端取极限。每个完整圆连同外因子的绝对积分为 $O_n(q^{-5/2})$，且 $\sum q\cdot q^{-5/2}<\infty$。令 $L\to\infty$ 再取 $w=1/z$，

$$
\begin{aligned}
p(n)&=\sum_{q\ge1}q^{-5/2} A_q(n)I_q,\\
I_q&=i\int_{\mathcal C}H_q(z)\,dz
=-i\int_{1-i\infty}^{1+i\infty}e^{Aw+B/w}w^{-5/2}dw .
\end{aligned}
$$

**Step 5**　对 $\alpha>1$，令 $g(t)=t^{\alpha-1}e^{-t}/\Gamma(\alpha)$（$t>0$），在非正轴取零。由[[01 Gamma 函数的亚纯延拓与反射公式|Gamma 积分]]的参数延拓，$\widehat g(\xi)=(1+i\xi)^{-\alpha}\in L^1$。$g$ 连续，由[[44 高斯核逼近与 Fourier 反演定理|Fourier 反演]]，

$$
-i\int_{1-i\infty}^{1+i\infty}e^{Aw}w^{-\alpha}dw
=e^A\int_{\mathbb R} e^{iA\xi}(1+i\xi)^{-\alpha}d\xi
=\frac{2\pi A^{\alpha-1}}{\Gamma(\alpha)} .
$$

展开 $e^{B/w}$，由 $e^{A+B}|w|^{-5/2}$ 支配，

$$
I_q=2\pi\sum_{j\ge0}\frac{B^j A^{j+3/2}}{j!\Gamma(j+5/2)} .
$$

**Step 6**　对照 $N$ 的幂级数，

$$
\frac{\sqrt q}{\pi\sqrt2}\frac d{dN}\left(\frac{\sinh(K\sqrt N/q)}{\sqrt N}\right)
=\frac{\sqrt q}{\pi\sqrt2}\sum_{j\ge0}\frac{(j+1)(K/q)^{2j+3}N^j}{(2j+3)!}.
$$

由 $\Gamma(5/2)=3\sqrt\pi/4$，此式与 $q^{-5/2}I_q$ 常数项均为 $K^3/(6\pi\sqrt2\,q^{5/2})$。相邻系数比均为 $K^2/(2q^2(j+1)(2j+5))$，因为 $K^2=8\pi A$。

## 证明的直观思路

只把一个尖点的近似复制到所有有理点，既没有不重叠的积分区间，也不能保证误差相加以后趋零。选圆弧后，主项在圆上容易估计，余项在圆内还有额外的指数衰减。两者必须分开处理。主项补成整圆，余项缩成短弦，才会同时出现可求和的分母幂次和随阶数消失的误差。

## 复盘

$q=1$ 时 $\sinh(K\sqrt N)$ 的正指数部分恰为 [[20 整数分拆数的 Hardy–Ramanujan 渐近公式|Hardy–Ramanujan 主项]]。若把每个 $\sinh$ 都换成单独的正指数，分母很大时原来两个指数之间的抵消就消失了。精确式的绝对收敛也可从 $\sinh x=x+x^3/6+\cdots$ 看出，最前一项除以 $\sqrt N$ 后与 $n$ 无关，求导把它消去。

---
[[21 Farey 邻项与 Ford 圆的相切条件|上一页]]　·　[[复分析导读|复分析目录]]
