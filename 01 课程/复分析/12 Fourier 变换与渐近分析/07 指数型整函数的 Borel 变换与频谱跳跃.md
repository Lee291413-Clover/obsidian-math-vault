---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 263
---

## theorem

设 $B\ge0$。下列条件等价。
1. $F(z)=\sum_{n\ge0}a_nz^n$ 整，任意 $\epsilon>0$ 均有 $|F(z)|\le C_\epsilon e^{(B+\epsilon)|z|}$。
2. $\limsup_n(n!|a_n|)^{1/n}\le B$。
3. 存在 $|w|>B$ 上全纯、在无穷远趋零的函数 $\mathcal B(w)$，使对任意 $R>B$ 有

$$
F(z)=\frac1{2\pi i}\oint_{|w|=R}e^{izw}\mathcal B(w)\,dw .
$$

圆周取逆时针方向。这是采用振荡指数 $e^{izw}$ 的 Borel 表示。若另有 $|F(x)|\le A/(1+x^2)$ 于实轴，记 $f=F|_\mathbb R$，则 $g=i\mathcal B$ 在 $\mathbb C\setminus[-B,B]$ 全纯延拓，且

$$
\widehat f(x)=\lim_{y\downarrow0}\big(g(x+iy)-g(x-iy)\big).
$$

## 证明

**Step 1**　记 $L=B+\epsilon>0$。由[[34 Cauchy 估计|Cauchy 估计]]，选 $R=n/L$，则

$$
|a_n|\le C_\epsilon e^{LR}R^{-n}=C_\epsilon(eL/n)^n.
$$

以递增函数 $\log x$ 的积分夹住和式，得 $\log(n!)=n\log n-n+O(\log(n+1))$，故 $\limsup(n!|a_n|)^{1/n}\le L$。令 $\epsilon\downarrow0$ 得第二条。

**Step 2**　由第二条及根值判别，令

$$
\mathcal B(w)=\sum_{n\ge0}\frac{n!a_n}{i^n w^{n+1}}\qquad(|w|>B).
$$

在 $|w|=R>B$ 绝对一致收敛，且无穷远趋零。由[[33 Cauchy 高阶导数公式|圆周取系数]]，

$$
\frac1{2\pi i}\oint_{|w|=R}\frac{e^{izw}}{w^{n+1}}dw=\frac{(iz)^n}{n!}.
$$

逐项积分得第三条。反向比较 $z$ 的 Taylor 系数，由[[10 任意中心的 Laurent 系数公式|Laurent 系数的唯一性]]知 $\mathcal B$ 唯一。

**Step 3**　第三条右端关于 $z$ 整，取 $R=B+\epsilon$ 得 $|F(z)|\le R\max_{|w|=R}|\mathcal B(w)|\,e^{R|z|}$，即第一条。

**Step 4**　加上实轴衰减，由[[05 Paley–Wiener 定理与带限函数|带宽与系数界]]知 $\operatorname{supp}\widehat f\subset[-B,B]$，且

$$
\frac{n!a_n}{i^n}=\frac1{2\pi}\int_{-B}^B\xi^n\widehat f(\xi)\,d\xi .
$$

故对 $|w|>B$，由几何级数一致收敛，

$$
\mathcal B(w)=\frac1{2\pi}\int_{-B}^B\frac{\widehat f(\xi)}{w-\xi}\,d\xi,\qquad
g(w)=i\mathcal B(w)=\frac1{2\pi i}\int_{-B}^B\frac{\widehat f(\xi)}{\xi-w}\,d\xi.
$$

由[[05 直线上的 Cauchy 积分与 Sokhotski–Plemelj 跳跃公式|Cauchy 积分的跳跃公式]]即得，$B=0$ 时连续频谱支在单点，只能恒零。

## 证明的直观思路

增长率里的 $n!$ 与指数函数的分母恰好配对。如果只把 Taylor 系数倒过来写成 $1/w$ 的幂，得到的收敛半径看不出指数型。先乘 $n!$，再让指数的展开把它消去，原来的全平面增长问题就化成一个圆外的收敛问题。

## 复盘

$F(z)=e^{i\lambda z}$ 时 $\mathcal B(w)=1/(w-\lambda)$，闭路必须包住 $\lambda$ 才能复原 $F$。一般情形有一个额外的符号要记清。按本页上减下的跳跃约定与正向圆周，

$$
F(z)=-\frac1{2\pi}\oint_{|w|=R} e^{izw}g(w)\,dw.
$$

原因是 Cauchy 跳跃核以 $\xi-w$ 为分母，而正向围道内关于 $w$ 的标准留数核以 $w-\xi$ 为分母。

---
[[06 单侧频谱与上半平面的有界全纯延拓|上一页]]　·　[[复分析导读|复分析目录]]　·　[[08 常系数微分方程的 Fourier 移线解法|下一页]]
