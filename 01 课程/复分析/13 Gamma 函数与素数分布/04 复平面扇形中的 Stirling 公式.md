---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 272
---

## theorem

令 $0<\delta<\pi$，$|\operatorname{Arg}s|\le\pi-\delta$，$|s|\to\infty$。对每个整数 $N\ge0$，

$$
\Gamma(s)=\sqrt{2\pi}\,e^{(s-1/2)\operatorname{Ln}s-s}
\left(1+\sum_{j=1}^N\frac{a_j}{s^j}+O_{\delta,N}(|s|^{-N-1})\right),
\qquad a_1=\frac1{12},\quad a_2=\frac1{288}.
$$

## 直观理解

当 $s>0$ 很大时，积分中增长的幂和下降的指数在 $x$ 约为 $s$ 的地方相抵。若 $s$ 离开实轴，$x=s$ 已经不在积分路上。先在正实轴把驻点移到固定的 $1$，再延拓参数，驻点便能一直留在实积分路上。

## 证明

**Step 1**　对 $s>0$ 令 $x=st$。由[[01 Gamma 函数的亚纯延拓与反射公式|Gamma 积分]]和[[04 恒等定理与解析延拓|恒等定理]]，在 $\Re s>0$ 有

$$
\Gamma(s)=e^{s\operatorname{Ln}s-s}
\int_0^\infty e^{-s\phi(t)}\frac{dt}t,\qquad
\phi(t)=t-1-\log t,\quad \phi'(t)=\frac{t-1}t,\quad \phi''(1)=1.
$$

右侧积分在 $\Re s\ge\epsilon>0$ 由 $e^{-\epsilon\phi(t)}/t$ 支配。

**Step 2**　在 $[1/2,2]$ 用[[12 复参数 Laplace 方法与一维驻相法|复参数 Laplace 公式]]。对 $(0,1/2)$ 和 $(2,\infty)$ 分别取端点极限，

$$
\int_a^b e^{-s\phi(t)}\frac{dt}t
=-\frac1s\left[\frac{e^{-s\phi(t)}}{t-1}\right]_a^b
-\frac1s\int_a^b\frac{e^{-s\phi(t)}}{(t-1)^2}dt
=O(|s|^{-1}).
$$

故积分为 $\sqrt{2\pi/s}+O(|s|^{-1})$。由 $\Gamma$ 的连续性，所得估计在 $\Re s=0,\ s\ne0$ 仍成立。

> [!note]- Remark
> 这里取极限的是已经估计过的函数值。纯虚参数下，原积分在 $t=0$ 处不一定按通常的广义积分收敛。

**Step 3**　在左半平面先设 $\Im s>0$。此时 $\Im s\ge|s|\sin\delta$。由[[01 Gamma 函数的亚纯延拓与反射公式|反射公式]]，

$$
\begin{aligned}
\Gamma(s)&=-\frac{\pi}{s\sin(\pi s)\Gamma(-s)},&
\operatorname{Ln}(-s)&=\operatorname{Ln}s-i\pi,\\
\sin(\pi s)&=\tfrac i2 e^{-i\pi s}(1-e^{2\pi is}),&
|e^{2\pi is}|&\le e^{-2\pi |s|\sin\delta}.
\end{aligned}
$$

代入第二步，得 $\Gamma(s)=\sqrt{2\pi}e^{(s-1/2)\operatorname{Ln}s-s}(1+O_\delta(|s|^{-1/2}))$。下半平面取共轭。

**Step 4**　要再求各阶系数，令 $L$ 为割平面上沿正实轴取实值的 $\Gamma$ 的全纯对数。由[[03 Gamma 函数的对数导数与 Raabe 积分|对数导数的级数]]，对 $g(t)=(s+t)^{-1}$ 用[[任意阶欧拉–麦克劳林公式：Bernoulli数与积分余项|Euler–Maclaurin 公式]]至 $N+1$ 阶 Bernoulli 偶数项，

$$
\begin{aligned}
L'(s)&=\lim_{m\to\infty}\left(\log m-\sum_{k=0}^{m-1}g(k)\right)\\
&=\operatorname{Ln}s-\frac1{2s}-\sum_{j=1}^N\frac{B_{2j}}{2j\,s^{2j}}
+O_{\delta,N}(|s|^{-2N-2}).
\end{aligned}
$$

这里 $g^{(k)}(t)=(-1)^k k!/(s+t)^{k+1}$，且

$$
|s+t|\ge (|s|+t)\sin(\delta/2),\qquad
\int_0^\infty|g^{(2N+2)}(t)|dt\le C_{\delta,N}|s|^{-2N-2}.
$$

**Step 5**　记

$$
H_N(s)=L(s)-(s-\tfrac12)\operatorname{Ln}s+s
-\sum_{j=1}^N\frac{B_{2j}}{2j(2j-1)s^{2j-1}}.
$$

由第二步，$H_N(r)\to\frac12\log(2\pi)$，$r\to+\infty$。沿正实轴积分，再沿半径 $r=|s|$ 的圆弧积分，

$$
\left|H_N(s)-\tfrac12\log(2\pi)\right|
\le C_{\delta,N}\left(\int_r^\infty t^{-2N-2}dt+\pi r\cdot r^{-2N-2}\right)
=O_{\delta,N}(r^{-2N-1}).
$$

取指数并按 $1/s$ 展开到 $N$ 次即可。前两项来自 $\exp(1/(12s)+O(s^{-3}))$。

## 证明的直观思路

只靠递推 $\Gamma(s+1)=s\Gamma(s)$，渐近式前面乘上任意常数都不影响递推。实轴上的峰宽能确定这个常数。反过来，若直接在积分里逐阶展开，靠近虚轴时用不到指数衰减。换成对数导数后，余项只涉及点 $-s$ 到正半轴的距离，只要扇形离负实轴有固定角度，估计就能统一。

## 复盘

两个方向可相互校准。由 $\Gamma(n+1)=n\Gamma(n)$ 得 $n!\sim\sqrt{2\pi n}(n/e)^n$。固定实数 $\sigma$，令 $|t|\to\infty$，因 $\operatorname{Arg}(\sigma+it)=\operatorname{sgn}(t)\pi/2-\sigma/t+O(|t|^{-3})$，

$$
|\Gamma(\sigma+it)|\sim\sqrt{2\pi}\,|t|^{\sigma-1/2}e^{-\pi|t|/2}.
$$

竖线上出现的指数衰减来自复幂的辐角，实轴上的阶乘估计看不出这一点。

---
[[03 Gamma 函数的对数导数与 Raabe 积分|上一页]]　·　[[复分析导读|复分析目录]]　·　[[05 Gauss 超几何函数与 Euler 积分表示|下一页]]
