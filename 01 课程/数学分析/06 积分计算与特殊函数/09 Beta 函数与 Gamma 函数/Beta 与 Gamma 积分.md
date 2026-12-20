---
tags:
- math
- 数学分析
- 类型/定理
- 细讲
出处: 数分.docx
原稿段: 119–121
理论块: 定积分理论
理论代码: I
aliases:
- "22 Beta 与 Gamma 积分"
- "23 Beta 与 Gamma 积分"
块内顺序: 23
块内总数: 62
知识大类: "积分计算与特殊函数"
大类序号: 6
专题: "Beta 函数与 Gamma 函数"
专题序号: 9
专题内顺序: 3
专题内总数: 4
---

$$
\Gamma(l)\Gamma(1-l)=\frac{\pi}{\sin l\pi}
$$

$$
B(x,y)=\frac{\Gamma(x)\Gamma(y)}{\Gamma(x+y)}
$$

## 直观理解

[[Beta 积分与递推|Beta 积分]]关心一份总量如何按比例分成两部分，[[Gamma 积分与阶乘|Gamma 积分]]关心总量本身。将两个正变量改写为「总和」与「份额」后，这两个积分便自然地联系到了一起。

## 证明思路

先把两个 Gamma 积分的乘积写成第一象限上的二重积分。由 $e^{-u}e^{-v}=e^{-(u+v)}$ 可以看出，应取总和 $u+v$ 作为新变量；而另一个变量最好固定在 $(0,1)$ 内变化，这恰好就是比例 $u/(u+v)$。分离变量即可证得原稿第二式，再令两参数互补便得到第一式。

## 乘积公式 · 补证

设 $\Re s,\Re t>0$。先证明不含除法的等价形式

$$
\Gamma(s)\Gamma(t)=B(s,t)\Gamma(s+t).
$$

**Step 1（写为绝对可积的二重积分）**　将两个 Gamma 积分的乘积写成第一象限 $(0,\infty)^2$ 上的累次积分，再核验绝对积分有限性：

$$
\begin{aligned}
\iint_{(0,\infty)^2} \bigl|u^{s-1}v^{t-1}e^{-(u+v)}\bigr|\,du\,dv
&= \left(\int_0^\infty u^{\Re s-1}e^{-u}\,du\right)\left(\int_0^\infty v^{\Re t-1}e^{-v}\,dv\right) \\
&= \Gamma(\Re s)\Gamma(\Re t) < \infty.
\end{aligned}
$$

因此由[[00 Fubini 与 Tonelli 定理|Fubini 与 Tonelli 定理]]，乘积等于该二重积分：

$$
\Gamma(s)\Gamma(t) = \iint_{(0,\infty)^2} u^{s-1}v^{t-1}e^{-(u+v)}\,du\,dv.
$$

**Step 2（总和与份额换元）**　指数中只出现 $u+v$，故令总量 $r=u+v\in(0,\infty)$、份额 $x=u/r\in(0,1)$。反解得 $(0,\infty)\times(0,1)\to(0,\infty)^2$ 的光滑双射：

$$
u = rx, \qquad v = r(1-x),
$$

其 Jacobian 行列式为

$$
\frac{\partial(u,v)}{\partial(r,x)} =
\begin{vmatrix}
x & r \\
1-x & -r
\end{vmatrix}
= -r, \qquad \left|\frac{\partial(u,v)}{\partial(r,x)}\right| = r.
$$

**Step 3（分离变量）**　代入换元公式并整理 $r$ 与 $x$ 的幂次，两个变量完全分离：

$$
\begin{aligned}
\Gamma(s)\Gamma(t)
&= \int_0^\infty \int_0^1 (rx)^{s-1}\bigl(r(1-x)\bigr)^{t-1} e^{-r} \cdot r\,dx\,dr \\
&= \left(\int_0^\infty r^{s+t-1}e^{-r}\,dr\right)\left(\int_0^1 x^{s-1}(1-x)^{t-1}\,dx\right) \\
&= \Gamma(s+t)\,B(s,t).
\end{aligned}
$$

两边同除以 $\Gamma(s+t)$ 即得 $B(s,t)=\Gamma(s)\Gamma(t)/\Gamma(s+t)$。当参数为正实数时分母显然为正；对复参数情形，下面说明分母同样不为零。

> [!tip]- 右半平面内 Gamma 没有零点
> 对实部为正的 $z$，作代换 $t=nx$ 将 Beta 积分化为 $(0,n)$ 上的积分：
>
> $$
> n^z B(z,n+1) = n^z \int_0^1 x^{z-1}(1-x)^n\,dx = \int_0^n t^{z-1}\left(1-\frac{t}{n}\right)^n dt.
> $$
>
> 因 $\mathbf{1}_{(0,n)}(t)\bigl|t^{z-1}(1-t/n)^n\bigr| \le t^{\Re z-1}e^{-t} \in L^1(0,\infty)$，由控制收敛定理可将极限移入积分号内，再结合 Beta 函数的递推关系得 Gauss 乘积极限：
>
> $$
> \Gamma(z) = \lim_{n\to\infty} n^z B(z,n+1) = \lim_{n\to\infty} \frac{n^z\, n!}{z(z+1)\cdots(z+n)}.
> $$
>
> 将右端乘积写成指数形式：
>
> $$
> \frac{n^z\, n!}{z(z+1)\cdots(z+n)} = \frac{1}{z}\exp\!\left(z\ln n - \sum_{k=1}^n \operatorname{Log}\!\left(1+\frac{z}{k}\right)\right).
> $$
>
> 拆出调和级数主部，写为
>
> $$
> z\ln n - \sum_{k=1}^n \operatorname{Log}\!\left(1+\frac{z}{k}\right)
> = z\left(\ln n - \sum_{k=1}^n \frac{1}{k}\right) + \sum_{k=1}^n \left(\frac{z}{k} - \operatorname{Log}\!\left(1+\frac{z}{k}\right)\right).
> $$
>
> 因 $\ln n - \sum_{k=1}^n \frac{1}{k} \to -\gamma$ 且 $\frac{z}{k}-\operatorname{Log}(1+\frac{z}{k})=O(k^{-2})$ 绝对收敛，指数部分有有限极限，故 $\Gamma(z)\ne 0$。

原稿另一等式 $\Gamma(s)\Gamma(1-s)=\pi/\sin\pi s$ 的推导见[[Euler 反射公式|Euler 反射公式]]；将两个正变量换作总和与份额的手法也同样用于[[09 随机变量换元与边缘化|随机变量换元与边缘化]]。

## 回看证明

换元中的 Jacobian 因子 $r$ 不可遗漏。几何上看，固定总量 $r$ 时，变量 $u\in(0,r)$ 所在区间的长度为 $r$，将其缩放为 $x=u/r$ 后微分相应变为 $r\,dx$。于是 $r$ 的指数从 $(s-1)+(t-1)$ 升为 $s+t-1$，正是这个因子补足了所差的 $1$。

---

> **知识大类**　[[00 积分计算与特殊函数总览|06 · 积分计算与特殊函数]]
> **所属专题**　[[00 积分计算与特殊函数总览#09 · Beta 函数与 Gamma 函数|Beta 函数与 Gamma 函数]]　·　专题内顺序 **03 / 04**
> **专题路线**　上一篇：[[Beta 积分与递推|02 · Beta 积分与递推]]　｜　下一篇：[[Euler 反射公式|04 · Euler 反射公式]]　｜　[[数学分析导读|返回专题地图]]
> **原稿**　[数分.docx](file:///C:/Users/djh/Desktop/%E6%95%B0%E5%88%86.docx)
