---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
知识大类: "不等式与估计"
大类序号: 11
专题: "边界条件、Green 核与积分估计"
专题序号: 4
专题内顺序: 5
专题内总数: 5
顺序: 494
---

## theorem

设 $q\in C[a,b]$，方程
$$
-u''(x)=q(x)u(x),\qquad u(a)=u(b)=0
$$
有非恒零的实解 $u\in C^2[a,b]$。记 $L=b-a$，则
$$
\int_a^b |q(t)|\,dt>\frac4L.
$$
右端是所有这类积分的下确界。更一般地，只要求 $u\in C^2[a,b]$、$u(a)=u(b)=0$ 且在开区间内无零点，便有 $\int_a^b|u''/u|>4/L$，两端按反常积分理解。

## 直观理解

两端固定时，若要使同样的弯曲量产生尽量大的位移，最有利的位置是弦的中点。连续分布的弯曲量总有一部分偏离中点，所以估计中有严格不等号。让弯曲越来越集中就能逼近临界值。

## 证明

**Step 1**　记 $M=\|u\|_\infty=|u(c)|>0$，则 $a<c<b$。由[[两端为零函数的 Green 核表示与两类逐点估计|两端为零的 Green 核公式]]，
$$
\begin{aligned}
K_c(t)&=\frac{(\min(c,t)-a)(b-\max(c,t))}{L}
\le K_c(c)=\frac{(c-a)(b-c)}L\le\frac L4,\\
M&=\left|\int_a^b K_c(t)u''(t)\,dt\right|
\le\int_a^b K_c(t)|u''(t)|\,dt
<\frac L4\int_a^b |u''(t)|\,dt .
\end{aligned}
$$
事实上，$u''$ 连续且不恒为零，而 $t\ne c$ 时 $K_c(t)<L/4$。令 $w=|q|$。对内部无零点的 $C^2$ 函数，也可直接取 $w=|u''/u|$。若 $\int_a^b w<\infty$，则
$$
|u''|=w|u|\le Mw\quad(a<t<b)
\quad\Longrightarrow\quad
1<\frac L4\int_a^b w(t)\,dt .
$$
积分为 $+\infty$ 时不等式自动成立。

> [!note]- Remark
> 对商的估计始终在开区间内进行。例如 $u(x)=x(1-x)$ 在 $(0,1)$ 内为正，而 $|u''/u|=2/[x(1-x)]$ 在两端都不可积。若要求商能连续延拓到端点，就会无故排除这类函数。

**Step 2**　构造逼近下确界的解。

令 $m=(a+b)/2$。取 $0<\delta<L/2$，用面积为 $1$ 的三角形
$$
\rho_\delta(t)=\delta^{-1}\max(1-|t-m|/\delta,0),\qquad
u_\delta(x)=\int_a^b K_x(t)\rho_\delta(t)\,dt .
$$
分 $t\le x$ 与 $t\ge x$ 两段求导，边界项相消，故
$$
u_\delta'(x)=-\frac1L\int_a^x(t-a)\rho_\delta(t)\,dt+
\frac1L\int_x^b(b-t)\rho_\delta(t)\,dt,\qquad
-u_\delta''=\rho_\delta.
$$
$u_\delta$ 两端为零且内部严格为正。取 $q_\delta=\rho_\delta/u_\delta$，由于 $\rho_\delta$ 在两端的邻域恒为零，$q_\delta$ 在两端补零即为连续函数。对 $|x-m|,|t-m|\le\delta$ 有
$$
\frac{(L/2-\delta)^2}{L}\le K_x(t)\le\frac L4.
$$
因此支集上 $u_\delta$ 也在这两个常数之间，进而
$$
\frac4L<\int_a^b q_\delta(t)\,dt\le\frac{L}{(L/2-\delta)^2}
\longrightarrow\frac4L .
$$

## 证明的直观思路

先在未知解的最高处比较核的峰值与弯曲总量。反过来寻找最优常数时，先指定弯曲密度，再解两点边值问题，最后由密度和解的比值确定系数。

## 复盘

方程对 $u$ 的倍数不敏感，估计也应与振幅无关。若误写成 $\int|u''u|$，将解乘以很小的常数就会破坏任何固定正下界。

## 补充

用两个端点为零的解与另一条解组成带权行列式，可把系数大小转化为[[Sturm 零点分离定理与比较原理|零点之间能否容下另一条无零点解]]的问题。

## 推广

### 方程多出一阶导数时

设 $f\in C^2[0,1]$，$f(0)=f(1)=0$，且开区间内无零点。则
$$
\int_0^1\frac{|f''+f'|}{|f|}\,dx\ge\frac{\sqrt e+1}{\sqrt e-1}.
$$
取 $|f(c)|=\|f\|_\infty>0$，令 $z=e^c$。由于 $(e^x f)'/(e^x)'=f+f'$，在 $[0,c]$ 和 $[c,1]$ 分别应用 Cauchy 中值定理，存在 $0<s<c<t<1$ 使
$$
(f+f')(s)=\frac{zf(c)}{z-1},\qquad (f+f')(t)=-\frac{zf(c)}{e-z}.
$$
令 $v=f+f'$。在 $[s,t]$ 上用 $|f|\le |f(c)|$，得
$$
\int_0^1\frac{|f''+f'|}{|f|}\,dx
\ge \frac{\int_s^t |v'|}{|f(c)|}
\ge\frac{|v(t)-v(s)|}{|f(c)|}.
$$
代入两端的表达式，最后一项为
$$
\frac{z}{z-1}+\frac{z}{e-z}
=\frac{e-1}{e+1-z-e/z}\ge\frac{e-1}{e+1-2\sqrt e}.
$$
这与分两侧估计斜率的做法相同，只是割线的横坐标改成了 $e^x$。加入内点零点时，须先说明商在零点的意义，不能直接对恒零函数书写该式。

## 其它视角

### 看解的导数能量，还能数出多少个零点

令 $|u(c)|=\|u\|_\infty=M>0$。从两端分别用 Cauchy–Schwarz 不等式，
$$
\int_a^b |u'|^2\ge M^2\left(\frac1{c-a}+\frac1{b-c}\right)
\ge\frac{4M^2}{b-a}.
$$
第一步若取等，$u$ 在两边都是线性的，且在内部峰点的两侧斜率异号，与 $C^1$ 矛盾。另一方面，方程乘 $u$ 后分部积分有
$$
\int_a^b|u'|^2=\int_a^b qu^2\le M^2\int_a^b q_+,\qquad q_+=\max(q,0).
$$
所以仅取正部也有 $\int_a^b q_+>4/(b-a)$。

若 $a=x_0<x_1<\cdots<x_k=b$ 都是零点，则各段都不是恒零解，否则由[[二阶线性方程的降阶、常数变易与响应核|二阶线性方程的初值唯一性]]原解恒为零。各段分别应用上式，
$$
\int_a^b q_+>4\sum_{j=1}^k\frac1{x_j-x_{j-1}}
\ge\frac{4k^2}{b-a}.
$$
所以区间长度固定时，零点分出的段数越多，$q$ 的正部积分就必须越大，下界按段数的平方增长。

## 可提炼出的技术和思想

按[[放缩在哪一步丢失信息]]追踪常数。由 $K_c(t)\le K_c(c)\le L/4$，若想接近等号，$c$ 必须靠近中点，且弯曲的质量应聚在 $c$ 附近。再从选定的密度重新解出函数，才能区分[[锐界与取等：最佳常数何时能达到|下确界与最小值]]。

## 应用和例子

### 远处是否还会有零点

设 $y''=q(x)y$，$q$ 连续，$y$ 为非平凡实解。

**Step 1**　若尾段上 $q\ge0$，则至多有一个零点。否则取其中两个零点 $a<b$，分部积分得
$$
0\ge-\int_a^b(y')^2=\int_a^b yy''=\int_a^b qy^2\ge0 .
$$
故 $y'=0$ 于 $[a,b]$，再由初值唯一性得 $y\equiv0$，矛盾。

**Step 2**　若正向尾段上 $q\le-c<0$，却没有任意远的零点，换号后可设 $y>0$ 于 $[X,\infty)$。因 $y''<0$，若 $y'(s)<0$，则
$$
y(t)\le y(s)+(t-s)y'(s)<0\qquad(t\text{ 充分大}).
$$
故 $y'\ge0$。但此时 $y(t)\ge y(X)>0$，从而
$$
y''(t)\le-cy(X)
\quad\Longrightarrow\quad
y'(t)\le y'(X)-cy(X)(t-X)\to-\infty ,
$$
仍然矛盾。

> [!note]- Remark
> 对 $q(x)=x^3+ax$，右端用第一步。向左令 $z(t)=y(-t)$，则 $z''(t)=q(-t)z(t)$，$q(-t)$ 最终小于 $-1$，故可用第二步。

> [[00 不等式与估计总览|11 · 不等式与估计]]　›　[[00 不等式与估计总览#04 · 边界条件、Green 核与积分估计|边界条件、Green 核与积分估计]]　·　专题内顺序 **05 / 05**

---
[[两端为零函数的 Green 核表示与两类逐点估计|上一页]]　·　[[数学分析导读|数学分析导读]]
