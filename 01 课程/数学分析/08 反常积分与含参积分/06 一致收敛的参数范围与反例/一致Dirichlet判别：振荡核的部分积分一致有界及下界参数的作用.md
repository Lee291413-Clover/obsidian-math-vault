---
tags:
  - math
  - 数学分析
  - 含参积分
  - 类型/方法
  - 细讲
状态: 已精修
created: 2026-12-18
updated: 2026-12-19
理论块: 极限理论
理论代码: L
aliases:
- "03 一致Dirichlet判别：振荡核的部分积分一致有界及下界参数的作用"
- "30 一致Dirichlet判别：振荡核的部分积分一致有界及下界参数的作用"
块内顺序: 30
块内总数: 53
知识大类: "反常积分与含参积分"
大类序号: 8
专题: "一致收敛的参数范围与反例"
专题序号: 6
专题内顺序: 2
专题内总数: 4
顺序: 330
---

## proposition

记

$$
I(y)=\int_0^{+\infty}\frac{\sin(yx)}{y(1+x)}\,dx\qquad(y>0).
$$

对任意固定的 $\delta>0$，该积分在 $[\delta,+\infty)$ 上一致收敛；但在 $(0,+\infty)$ 上不一致收敛。

## 直观理解

这个积分靠 $\sin(yx)$ 的正负振荡相消而收敛，但相消的效率直接取决于频率 $y$。当 $y\ge\delta>0$ 时，振荡周期不超过 $2\pi/\delta$，同时权函数中的 $1/y$ 也被 $1/\delta$ 托住，尾部自然能统一收小；一旦撤去下界 $\delta$ 而允许 $y\to 0^+$，不仅振荡周期被无限拉长、正负半波来不及抵消，分母上的 $y$ 更会把被积函数放大成不可积的 $\frac{x}{1+x}$。

## proof

**Step 1**　固定 $\delta>0$，用分部积分控制 $[\delta,+\infty)$ 上的尾部

对 $0\le A<B$ 和 $y\ge\delta$，设振荡核的原函数为

$$
V(t)=\int_A^t\sin(yx)\,dx=\frac{\cos(yA)-\cos(yt)}{y},\qquad |V(t)|\le\frac{2}{y}.
$$

权函数 $\rho_y(x)=\frac{1}{y(1+x)}>0$ 关于 $x$ 严格递减，且 $V(A)=0$。由分部积分可得

$$
\begin{aligned}
\left|\int_A^B\rho_y(x)\sin(yx)\,dx\right|
&=\left|\rho_y(B)V(B)-\int_A^B\rho_y'(x)V(x)\,dx\right|\\
&\le \rho_y(B)|V(B)|+\int_A^B|\rho_y'(x)|\,|V(x)|\,dx\\
&\le \frac{2}{y}\bigl[\rho_y(B)+\rho_y(A)-\rho_y(B)\bigr]\\
&=\frac{2}{y^2(1+A)}\le\frac{2}{\delta^2(1+A)}.
\end{aligned}
$$

任给 $\varepsilon>0$，取 $A_0>0$ 满足 $\frac{2}{\delta^2(1+A_0)}<\varepsilon$，则对一切 $B>A\ge A_0$ 与 $y\ge\delta$，尾段绝对值均小于 $\varepsilon$。由一致 Cauchy 准则，积分在 $[\delta,+\infty)$ 上一致收敛。

> [!note]- Remark
> 在最后一步估计 $\frac{2}{y^2(1+A)}\le\frac{2}{\delta^2(1+A)}$ 中，下界 $\delta$ 同时控制了两个 $1/y$：一个来自权函数 $\rho_y(x)$，另一个来自振荡积分 $V(t)$ 的振幅界。

**Step 2**　下界不能换成 $0$

反设积分在 $(0,+\infty)$ 上一致收敛，则它在 $(0,1]$ 上也一致收敛。取 $\varepsilon=1$，存在 $A_0\ge 1$，使得对任意 $A_2>A_1\ge A_0$ 和 $y\in(0,1]$，恒有

$$
\left|\int_{A_1}^{A_2}\frac{\sin(yx)}{y(1+x)}\,dx\right|<1.
$$

固定 $A_1,A_2$ 并令 $y\to 0^+$，被积函数在 $[A_1,A_2]$ 上一致趋于 $\frac{x}{1+x}$，于是

$$
\left|\int_{A_1}^{A_2}\frac{x}{1+x}\,dx\right|\le 1.
$$

然而当 $x\ge 1$ 时 $\frac{x}{1+x}\ge\frac{1}{2}$，左端至少为 $\frac{1}{2}(A_2-A_1)$，随区间长度无限增大，矛盾。因此积分在 $(0,+\infty)$ 上不一致收敛。

> [!note]- Remark
> 这里的反证法实质上是 [[含参积分一致收敛与端点延拓|边界退化]] 的应用：补充定义 $f(x,0)=\frac{x}{1+x}$ 后，被积函数在 $[0,+\infty)\times[0,1]$ 上连续，而 $y=0$ 处的积分发散，从而否定了 $(0,1]$ 上的一致收敛。

## 证明的直观思路

直接取绝对值 $\left|\frac{\sin(yx)}{y(1+x)}\right|\le\frac{1}{y(1+x)}$ 在 $[0,+\infty)$ 上不可积，因此必须像 Dirichlet 判别法那样先对 $\sin(yx)$ 积分再做分部积分，把无穷积分的收敛性归结为“振荡原函数一致有界 + 单调权因子一致趋零”。而在否定 $(0,+\infty)$ 上的一致收敛时，不必去追逐随 $y$ 移动的振荡区间，只需固定足够长的 $[A_1,A_2]$ 让 $y\to 0^+$，频率退化自然会暴露出不可积的 $\frac{x}{1+x}$。

## 复盘

一致 Dirichlet 判别法的两个前提在这里清晰可见：

- **振荡核的有限积分关于参数一致有界**：$\left|\int_A^t\sin(yx)\,dx\right|\le\frac{2}{\delta}$，依赖参数下界 $\delta>0$；
- **单调权因子关于参数一致趋零**：$\rho_y(x)\le\frac{1}{\delta(1+x)}\to 0$，同样依赖 $\delta>0$。

一旦参数区间逼近 $0$，两条支柱同时坍塌，一致收敛随之失效。

## 补充

### 一般判别法：一致 Dirichlet 与一致 Abel 判别法

本例背后的通用框架是一致 Dirichlet 判别法：设 $g(x,y)$ 对 $x$ 单调且关于 $y\in E$ 一致趋于 $0$，而 $\int_a^A f(x,y)\,dx$ 关于 $(A,y)\in[a,+\infty)\times E$ 一致有界，则 $\int_a^{+\infty} f(x,y)g(x,y)\,dx$ 在 $E$ 上一致收敛。若将条件改为 $\int_a^{+\infty} f(x,y)\,dx$ 一致收敛、$g(x,y)$ 单调且一致有界，则对应一致 Abel 判别法。

## 可提炼出的技术和思想

- [[分部求和法（Abel 变换）]]：积分中的分部积分技巧正是离散 Abel 变换在连续情形下的对应。
- [[放缩在哪一步丢失信息]]：过早对 $|\sin(yx)|$ 取绝对值会丢失振荡相消的信息，必须先积分再放缩。
- [[平方换元：带负幂因子的余弦积分在参数紧区间上一致收敛]] 与 [[振荡积分在正参数半轴上的非一致收敛]]：分别展示了非线性相位拉平后套用本法，以及参数趋于 $0$ 时一致性如何被移动尺度破坏。

- [[分部求和法（Abel 变换）]]　用单调衰减的权乘正弦函数时，部分积分的界决定最终估计对参数的依赖。
- [[头尾分段与上极限截断法]]　对 $y\ge\delta$ 可统一估计尾项，若允许 $y$ 逼近零，同一个截断点就未必有效。
- [[无穷积分尾部控制与对数尺度判别]]　正弦的部分积分上界含 $1/y$。只有参数远离零，这个估计才对所有参数同时有效。

## 应用和例子

**练习**

如果把分母上的 $y$ 去掉，考察 $\displaystyle\int_0^{+\infty}\frac{\sin(yx)}{1+x}\,dx$，它在 $(0,+\infty)$ 上是否一致收敛？

> [!question]- 提示
> 此时 $y\to 0^+$ 时被积函数趋于 $0$，因此固定区间 $[A_1,A_2]$ 上取极限不会直接导出矛盾；试着仿照后文移动尺度的方法，令 $y$ 与截断点同步变化（例如取 $y=\pi/(2A)$）。

> [!tip]- 答案
> 仍然**不一致收敛**。对任意大的 $A>0$，取 $y=\pi/(2A)$ 并考察区间 $[A,2A]$，则 $yx\in[\pi/2,\pi]$，从而 $\sin(yx)\ge 0$ 且在 $[A,3A/2]$ 上 $\sin(yx)\ge\sqrt2/2$。于是
> $$
> \int_A^{2A}\frac{\sin(yx)}{1+x}\,dx\ge\frac{\sqrt2}{2}\int_A^{3A/2}\frac{1}{1+x}\,dx=\frac{\sqrt2}{2}\ln\frac{1+3A/2}{1+A}\to\frac{\sqrt2}{2}\ln\frac{3}{2}>0,
> $$
> 破坏一致 Cauchy 准则（这正是 [[振荡积分在正参数半轴上的非一致收敛|移动尺度的振荡反例]] 的核心机制）。

### 频率趋零时的对数权

令 $x>0$，$F(x)=\int_2^\infty\sin(xt)/\ln t\,dt$。固定 $x$ 时积分由 Dirichlet 判别法收敛。若令 $u=xt$ 再把缓慢变化的对数项看成常数，将遇到发散的 $\int_0^\infty\sin u\,du$。

改用在零点消失的原函数 $1-\cos(xt)$。记 $R=1/x$，当 $R>4$ 时，分部积分给出
$$
xF(x)=-\frac{1-\cos(2x)}{\ln 2}
+\int_2^\infty\frac{1-\cos(xt)}{t\ln^2t}\,dt.
$$
在 $[2,\sqrt R]$ 上分子不超过 $1/(2R)$，这一段为 $O(1/R)$。在 $[\sqrt R,R]$ 上用 $1-\cos(xt)\le t^2/(2R^2)$ 和 $\ln t\ge(\ln R)/2$，积分至多为
$$
\frac{2}{R^2\ln^2 R}\int_{\sqrt R}^R t\,dt\le\frac1{\ln^2 R}.
$$
在 $[R,\infty)$ 上令 $w(t)=1/(t\ln^2t)$，$H(t)=\int_R^t\cos(xs)\,ds$。有
$$
\int_R^\infty w(t)\,dt=\frac1{\ln R},\qquad |H(t)|\le2/x.
$$
因 $H(R)=0,\ w\downarrow0$，由分部积分，
$$
\left|\int_R^\infty w(t)\cos(xt)\,dt\right|
\le \frac2x\int_R^\infty(-w'(t))\,dt
=\frac2{xR\ln^2R}=\frac2{\ln^2R}.
$$
因此
$$
xF(x)=\frac1{\ln(1/x)}+O\left(\frac1{\ln^2(1/x)}\right),\qquad
\lim_{x\downarrow0}x\ln x\,F(x)=-1.
$$
这里[[无穷积分尾部控制与对数尺度判别|无穷积分的尾部估计]]把尾部的常数主项与较低阶的振荡项分开了。

> [[00 反常积分与含参积分总览|08 · 反常积分与含参积分]]　›　[[00 反常积分与含参积分总览#06 · 一致收敛的参数范围与反例|一致收敛的参数范围与反例]]　·　专题内顺序 **02 / 04**

---
[[含参积分一致收敛与端点延拓|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[平方换元：带负幂因子的余弦积分在参数紧区间上一致收敛|下一页]]
