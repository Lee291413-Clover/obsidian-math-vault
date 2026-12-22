---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 213
---

## theorem

在上半平面 $\mathbb H$ 给定有界分段连续边值 $g$。在 $g$ 的每个连续点取所给极限的有界调和函数唯一，且

$$
u(X+iY)=\frac1\pi\int_{\mathbb R}
\frac{Y\,g(t)}{(X-t)^2+Y^2}\,dt,\qquad Y>0.
$$

在水平带 $0<y<1$，若下、上两条边的有界连续数据为 $f_0,f_1$，则唯一的有界调和延拓为

$$
u(x+iy)=\frac{\sin\pi y}{2}\int_{\mathbb R}
\left[\frac{f_0(t)}{\cosh\pi(t-x)-\cos\pi y}
+\frac{f_1(t)}{\cosh\pi(t-x)+\cos\pi y}\right]dt .
$$

若 $f_0,f_1$ 在实轴两端都趋于零，则 $u(x+iy)$ 在 $|x|\to\infty$ 时关于 $0<y<1$ 一致趋于零。

## 直观理解

![[07 数学插图/复分析专题/从上半平面一点出发的等角测地线.png|600]]

实轴很长，各点不可能有相同的非零权重。把它看作双曲平面的无穷远边界，按测地线从内点出发的角度分配，全部方向恰好是一周。

![[07 数学插图/复分析专题/边界区间张开的双曲角与欧氏角.png|600]]

## 证明

**Step 1**　先验证[[02 圆盘的 Poisson 积分与 Schwarz 公式|圆盘 Poisson 积分]]对有界可测的实边值 $h$ 仍适用。在单位圆上记 $\xi=e^{it}$，$dm=dt/(2\pi)$。令

$$
P(w,\xi)=\Re\frac{\xi+w}{\xi-w}
=\frac{1-|w|^2}{|\xi-w|^2},\qquad
U(w)=\int P(w,\xi)h(\xi)\,dm.
$$

因 $|w|\le r<1$ 时 $|\xi-w|\ge1-r$，核 $(\xi+w)/(\xi-w)$ 及其导数一致有界。由支配收敛可在积分号下求导，故 $U$ 是全纯函数的实部。又

$$
P\ge0,\qquad \int P\,dm=1
\quad\Longrightarrow\quad |U|\le\|h\|_\infty.
$$

设 $h$ 在 $\zeta$ 连续。对 $|w-\zeta|<\delta/2$，按 $|\xi-\zeta|<\delta$ 与否分两段，

$$
|U(w)-h(\zeta)|
\le \sup_{|\xi-\zeta|<\delta}|h(\xi)-h(\zeta)|
+\frac{8\|h\|_\infty(1-|w|^2)}{\delta^2}.
$$

先令 $w\to\zeta$，再令 $\delta\downarrow0$，即得所需边值。若有界调和函数 $V$ 的径向极限几乎处处为 $h$，则对 $|w|<r<1$ 用内圆公式与支配收敛，

$$
V(w)=\int P(w/r,\xi)V(r\xi)\,dm
\xrightarrow{r\uparrow1} U(w).
$$

> [!note]- Remark
> 例如 $g(t)=\sin t$ 在实轴上处处连续。把实轴映到圆周后，从任一侧趋近代表无穷远的点，边值都没有极限。这个点可以任意赋值，因为改动一个点不影响积分。

**Step 2**　固定一个半平面到圆盘的分式映射，把 $g$ 移到圆周，在 $\infty$ 的像点任意赋值。因不连续点至多可数，由第一步和[[27 全纯映射下的拉普拉斯算子与调和性|调和性的共形不变性]]，有界解存在且唯一。

求 $a=X+iY$ 处的值时，改用[[13 圆盘对合的反射构造与半平面自同构|半平面到圆盘的分式变换]] $M(z)=(z-a)/(z-\bar a)$，使 $M(a)=0$。因 $P(0,\xi)=1$，圆心处取圆周平均，即[[03 圆盘的调和测度与欧氏、双曲视角|双曲角度平均]]。沿实轴连续取角，

$$
\begin{aligned}
M(t)&=\frac{t-a}{\overline{t-a}},\qquad
\frac d{dt}\arg M(t)=2\Im\frac1{t-a}=\frac{2Y}{(t-X)^2+Y^2},\\
u(a)&=\frac1{2\pi}\int_{\mathbb R}g(t)\,d\arg M(t)
=\frac1\pi\int_{\mathbb R}\frac{Yg(t)}{(t-X)^2+Y^2}\,dt .
\end{aligned}
$$

![[07 数学插图/复分析专题/微小线段的欧氏视角与正弦投影.png|600]]

> [!note]- Remark
> 从 $a$ 看长度 $dt$ 的小段，先投到垂直于视线的方向，长度为 $Y\,dt/|t-a|$，再除以 $|t-a|$ 才是欧氏视角。双曲视角恰好加倍，因为边界上分子分母的辐角互为相反数。沿有限区间连续取角，这个倍数仍成立。

**Step 3**　取 $w=e^{\pi z}$，由[[09 复指数映射与水平带|指数映射的条带分支]]，下、上边分别映到正、负半轴。令 $A=e^{\pi x}$，$B=e^{\pi t}$，$\theta=\pi y$。两半轴分别以 $\pm B$ 代换，

$$
|\pm B-Ae^{i\theta}|^2=2AB(\cosh\pi(t-x)\mp\cos\theta),\qquad
|d(\pm B)|=\pi B\,dt .
$$

变换后的边值在两条开半轴上分别连续。把 $0,\infty$ 列为例外点，前两步仍适用。半平面核的分子为 $A\sin\theta$，代入即得第二式。

**Step 4**　若 $f_0,f_1$ 在两端趋零，则圆周上两个例外点均可连续补零。因 $|e^{\pi(x+iy)}|=e^{\pi x}$ 与 $y$ 无关，第一步的边界极限蕴涵

$$
\sup_{0<y<1}|u(x+iy)|\longrightarrow0
\qquad(|x|\to\infty).
$$

## 证明的直观思路

把半平面压到圆盘，求一个固定点的值时，最省事的是让这点恰好对应圆心。随后真正要算的只有边界上转角的快慢。条带则先用指数映射展开。两条边在实轴上方向相反，只有距离平方中的交叉项变号，积分权重都为正。

## 复盘

下、上边各自的总权重是 $1-y,y$。取一边恒为一、另一边恒为零，直接由线性调和函数和有界唯一性可知。中线 $y=1/2$ 处两核均为 $1/(2\cosh\pi t)$。若去掉有界要求，$e^{\pi x}\sin\pi y$ 的上下边值均为零。若只假设实轴上分段连续，$g(t)=t^2$ 甚至使第一式发散。

## 应用和例子

### 沿不同方向趋近跳点
实轴上 $t<0$ 时取 $A$，$t>0$ 时取 $B$，则

$$
u(z)=B+(A-B)\frac{\operatorname{Arg}z}{\pi}.
$$

当 $z\to0$ 且 $\arg z\to\beta\pi$，极限为 $\beta A+(1-\beta)B$。若两侧只有单侧极限 $A,B$，减去阶跃数据，余项在零点连续补零，仍得到同一结论。用分式变换将圆周拉直到实轴，因变换在该点导数不为零，夹角保留。正交趋近跳点时极限才恰是两侧均值（两侧值不同时）。

将上边核作[[16 矩形围道与指数函数的虚周期|虚周期矩形积分]]，变换为 $\sinh(y\xi)/\sinh\xi$。同理，下边核变换为 $\sinh((1-y)\xi)/\sinh\xi$。两者在零频率分别为 $y,1-y$，与常数边值的直接解一致。

### 圆周上两条边的方向

![[07 数学插图/复分析专题/水平带上下边值与中轴观测点.png|575]]

沿水平方向平移，只需算 $z=iy$。令 $G(z)=(i-e^{\pi z})/(i+e^{\pi z})$，$q=\pi y$。直接通分，

$$
G(iy)=\frac{i\cos q}{1+\sin q},\quad |G(iy)|^2=\frac{1-\sin q}{1+\sin q},\quad
\frac{1-|G(iy)|^2}{|e^{i\phi}-G(iy)|^2}=\frac{\sin q}{1-\cos q\sin\phi}.
$$

即使 $y=1/2$ 使像点为零，也无须另选辐角。下面用 $\sigma=1,-1$ 依次标记下、上边，$B=e^{\pi t}$。边界参数满足

$$
e^{i\phi}=\frac{i-\sigma B}{i+\sigma B},\qquad
\sin\phi=\frac{\sigma}{\cosh\pi t},\quad
\cos\phi=-\tanh\pi t,\quad
\phi'=\frac{\sigma\pi}{\cosh\pi t}.
$$

$t$ 从 $-\infty$ 增到 $+\infty$，上半圆 $\phi:0\to\pi$，下半圆 $\phi:0\to-\pi$。在第二段反转积分限，$d\phi/(2\pi)$ 的权重都为 $dt/(2\cosh\pi t)$。乘上圆盘核，分母分别为 $\cosh\pi t-\cos q$ 与 $\cosh\pi t+\cos q$。

---
[[03 圆盘的调和测度与欧氏、双曲视角|上一页]]　·　[[复分析导读|复分析目录]]　·　[[05 直线上的 Cauchy 积分与 Sokhotski–Plemelj 跳跃公式|下一页]]
