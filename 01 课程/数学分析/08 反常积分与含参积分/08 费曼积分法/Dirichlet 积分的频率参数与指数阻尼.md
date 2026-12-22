---
tags:
- math
- 数学分析
- 类型/例子
- 费曼积分法
- 细讲
aliases:
- "Dirichlet 积分的指数阻尼法"
知识大类: "反常积分与含参积分"
大类序号: 8
专题: "费曼积分法"
专题序号: 8
方法分组: "指数阻尼与振荡积分的参数方程"
专题内顺序: 13
专题内总数: 27
顺序: 350
---

## proposition

证明下列三个等式，并判断能否直接对 $\sin(ax)/x$ 中的频率 $a$ 求导。

$$
\begin{aligned}
\int_0^\infty\frac{\sin x}{x}\,dx&=\frac\pi2,\\
\int_0^\infty\frac{\sin(x^2)}x\,dx&=\frac\pi4,\qquad
\int_0^\infty\frac{\sin^2 x}{x^2}\,dx=\frac\pi2 .
\end{aligned}
$$

## 直观理解

$1/x$ 看起来妨碍积分，实际却使每一段振荡的贡献越来越小。若对频率求导，这一因子消失了。要在无穷区间里消去 $1/x$，必须另外保证尾部收敛。

## 证明

**Step 1**　先检验频率参数

设 $D(a)=\int_0^\infty\sin(ax)\,dx/x$。对 $a\ne0$，积分由 Dirichlet 判别法收敛，换元 $t=|a|x$ 得

$$
D(a)=\operatorname{sgn}(a)D(1),\qquad D(0)=0.
$$

然而当 $a>0$ 时，

$$
\int_0^R\partial_a\frac{\sin(ax)}x\,dx
=\frac{\sin(aR)}a
$$

在 $R\to\infty$ 时没有极限。因此，尽管 $D'(a)=0$（$a>0$），却不能用上述积分计算它。

**Step 2**　改用阻尼参数

令 $F(s)=\int_0^\infty e^{-sx}\sin x\,dx/x$。对 $s\ge\delta>0$，偏导的绝对值不超过 $e^{-\delta x}$，故

$$
\begin{aligned}
F'(s)&=-\int_0^\infty e^{-sx}\sin x\,dx\\
&=\left[\frac{e^{-sx}(s\sin x+\cos x)}{1+s^2}\right]_0^\infty
=-\frac1{1+s^2},\\
|F(s)|&\le\int_0^\infty e^{-sx}\,dx=1/s,\\
F(s)&=\int_s^\infty\frac{dt}{1+t^2}=\frac\pi2-\arctan s.
\end{aligned}
$$

**Step 3**　撤去阻尼

对任意 $s\ge0$，$g_s(x)=e^{-sx}/x$ 单调递减。分部积分得

$$
\begin{aligned}
\left|\int_R^T g_s(x)\sin x\,dx\right|
&\le g_s(R)+g_s(T)+\int_R^T|g_s'(x)|\,dx\\
&=2g_s(R)\le\frac2R\qquad(T>R>0).
\end{aligned}
$$

有限段上令 $s\downarrow0$，尾部由上式一致控制，故 $D(1)=F(0)=\lim_{s\downarrow0}F(s)=\pi/2$。

> [!note]- Remark
> $F'$ 的计算只需在 $s>0$ 的紧区间上成立。撤去阻尼时需要一致估计的是 $F$ 的尾部。若在 $s=0$ 处直接求导，仍会遇到发散的 $\int_0^\infty\sin x\,dx$。[[Dirichlet 积分的 Laplace 参数法]]从积分换序出发，同样需要这一步极限论证。

**Step 4**　平方相位与平方振幅

第一式令 $t=x^2$。第二式先在 $[\varepsilon,R]$ 上分部积分，再令 $\varepsilon\downarrow0,\ R\to\infty$，

$$
\begin{aligned}
\int_0^\infty\frac{\sin(x^2)}x\,dx
&=\frac12\int_0^\infty\frac{\sin t}{t}\,dt=\frac\pi4,\\
\int_0^\infty\frac{\sin^2x}{x^2}\,dx
&=\left[-\frac{\sin^2x}{x}\right]_0^\infty
+\int_0^\infty\frac{\sin(2x)}x\,dx=\frac\pi2.
\end{aligned}
$$

## 证明的直观思路

频率变化只会伸缩整条半轴，换元后积分是常数。对它求导，即便成功也无法确定这个常数。指数阻尼有两个独立的好处。其一，求导产生 $-x$ 时还留下指数衰减。其二，阻尼足够强时积分趋于零，有了可以确定积分常数的端点。

## 复盘

[[含参反常积分的 Abel 与 Dirichlet 判别]]中，原函数的一致有界性与权的单调衰减各有作用。这里 $2/R$ 的估计与 $s$ 无关，因而能延伸到边界。对平方振幅若还需要有限截断的误差，可继续读[[sinc平方积分：分部积分归结为Dirichlet尾项|正弦平方商的尾项展开]]。

> [[00 反常积分与含参积分总览|08 · 反常积分与含参积分]]　›　[[费曼积分法]]　·　专题内顺序 **13 / 27**

---
[[反余切积分的角参数与双曲参数|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[高斯核的线性相位与二次相位积分|下一页]]
