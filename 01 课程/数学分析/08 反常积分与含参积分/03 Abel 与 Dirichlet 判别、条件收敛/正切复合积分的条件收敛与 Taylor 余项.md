---
tags:
  - math
  - 数学分析
  - 类型/方法
  - 反常积分
  - 细讲
aliases:
  - "泰勒展开到绝对可积阶：三次正切余项保住条件收敛"
  - 泰勒展开到绝对可积阶
  - "11 泰勒展开到绝对可积阶：三次正切余项保住条件收敛"
  - "60 泰勒展开到绝对可积阶：三次正切余项保住条件收敛"
状态: 已精修
created: 2026-12-18
updated: 2026-12-19
理论块: 定积分理论
理论代码: I
块内顺序: 60
块内总数: 62
知识大类: "反常积分与含参积分"
大类序号: 8
专题: "Abel 与 Dirichlet 判别、条件收敛"
专题序号: 3
专题内顺序: 5
专题内总数: 6
顺序: 319
---

## proposition

无穷积分

$$
I=\int_1^\infty\tan\!\left(\frac{\sin x}{x}\right)\,dx
$$

**条件收敛**（即原积分收敛，但 $\int_1^\infty\left|\tan\!\left(\frac{\sin x}{x}\right)\right|\,dx=+\infty$）。

## 直观理解

当 $x$ 很大时，$\tan(\sin x/x)$ 和 $\sin x/x$ 很接近。问题在于，后者靠相邻半波的正负抵消才收敛。即使每个半波只多出很小的一点面积，只要偏差总是同号，也有可能积累成无穷大。

## proof

**Step 1**　Taylor 展开剥离至 $O(x^{-3})$ 绝对可积余项

令 $u(x)=\frac{\sin x}{x}$。对一切 $x\ge 1$，有 $|u(x)|\le\frac{1}{x}\le 1<\frac{\pi}{2}$，故 $\tan(u(x))$ 在 $[1,\infty)$ 上处处光滑有定义。

由 $\tan u$ 在 $u=0$ 处的泰勒展开 $\tan u=u+\frac{u^3}{3}+O(u^5)$（$u\to 0$），存在常数 $C>0$ 使得对一切 $|u|\le 1$ 均有 $|\tan u-u|\le C|u|^3$。于是当 $x\ge 1$ 时可分解为

$$
\tan\!\left(\frac{\sin x}{x}\right)=\frac{\sin x}{x}+R(x),\qquad |R(x)|\le C|u(x)|^3\le\frac{C}{x^3}.
$$

- **主项**：$\int_1^\infty\frac{\sin x}{x}\,dx$ 由 [[Abel–Dirichlet判别法：部分积分有界乘单调趋零因子|Dirichlet 判别法]] 收敛（$\sin x$ 部分积分有界，$1/x$ 单调趋于 $0$）；
- **余项**：由于 $|R(x)|\le\frac{C}{x^3}$ 且 $\int_1^\infty\frac{dx}{x^3}=\frac{1}{2}<\infty$，余项积分 $\int_1^\infty R(x)\,dx$ 绝对收敛。

两个收敛积分之和仍收敛，故原积分 $I$ 收敛。

**Step 2**　证明绝对值积分发散

对任意 $|u|<\frac{\pi}{2}$，在 $0$ 与 $u$ 之间应用 Lagrange 中值定理，利用 $\tan' t=\sec^2 t\ge 1$ 可得 $|\tan u|\ge |u|$。从而对一切 $x\ge 1$ 有

$$
\left|\tan\!\left(\frac{\sin x}{x}\right)\right|\ge\frac{|\sin x|}{x}.
$$

在每个半周期 $I_k=[k\pi,(k+1)\pi]$（$k\ge 1$）上，$x\le (k+1)\pi$ 且 $\int_{k\pi}^{(k+1)\pi}|\sin x|\,dx=2$，于是

$$
\int_{k\pi}^{(k+1)\pi}\left|\tan\!\left(\frac{\sin x}{x}\right)\right|\,dx\ge\frac{1}{(k+1)\pi}\int_{k\pi}^{(k+1)\pi}|\sin x|\,dx=\frac{2}{(k+1)\pi}.
$$

对 $k\ge 1$ 求和，因调和级数 $\sum_{k=1}^\infty\frac{1}{k+1}=+\infty$，故 $\int_1^\infty\left|\tan\!\left(\frac{\sin x}{x}\right)\right|\,dx=+\infty$。综上，$I$ 条件收敛。

> [!note]- Remark　奇偶性的作用取决于衰减速度
> 本题的 $u=\sin x/x$ 满足 $u^2\le x^{-2}$，即使 Taylor 展开有二次项，它也绝对可积。$\tan$ 的奇性让余项更小，实际首项是 $u^3/3$，不能把 $\tan u-u$ 写成 $O(u^5)$。
>
> 换成 $u=\sin x/\sqrt{x}$ 就不同了。此时 $\sin u=u+O(u^3)$ 中的余项仍绝对可积，而 $\ln(1+u)$ 的二次项
> $$
> -\frac{\sin^2 x}{2x}=-\frac1{4x}+\frac{\cos 2x}{4x}
> $$
> 含有不可积的同号部分。这个积分因此发散到 $-\infty$。

## 证明的直观思路

直接用 $\tan u\sim u$ 只知道差是 $o(u)$，还不足以判断它的积分。比如 $1/(x\ln x)=o(1/x)$，但它在 $[2,\infty)$ 上的积分仍发散。更贴近本题的例子是
$$
\frac{\sin x}{x}\left(1+\frac{\sin x}{\ln x}\right)
=\frac{\sin x}{x}+\frac{\sin^2 x}{x\ln x}\quad(x\ge2).
$$
括号趋于 $1$，多出的那项却有发散的积分，因为 $\sin^2 x=(1-\cos 2x)/2$。单看 $\sin^2 x/x$ 也能看出同样的累积。于是要估的量是两函数之差。只要 Taylor 余项绝对可积，它就不可能改变主项的条件收敛性。

## 复盘

在 $\Phi(0)=0$、$u(x)=O(x^{-p})$ 且 $p>0$ 的情形，若 $\Phi$ 足够光滑，可保留 $u,\dots,u^{m-1}$，直到 $mp>1$。这时 $O(|u|^m)$ 可积，只需检查前面的有限项。对 $u=\sin x/x^p$，奇次幂振荡的平均值为零，偶次幂则有非零的平均值。[[分母含振荡扰动：参数p以二分之一为临界值|分母有振荡项的例子]]中，$\Phi(u)=u/(1+u)$ 的二次项就使临界值变成 $1/2$。

## 推广

### 三角幂的周期平均与收敛条件

对整数 $k\ge0$，$\sin^{2k+1}x$ 的 Fourier 展开只含 $\sin x,\sin 3x,\ldots,\sin((2k+1)x)$。它在一周期上的积分为零，所以 $\int_1^R\sin^{2k+1}x\,dx$ 关于 $R$ 有界。由 Dirichlet 判别法，$\int_1^\infty x^{-p}\sin^{2k+1}x\,dx$ 对每个 $p>0$ 都收敛。

对 $k\ge1$，$\sin^{2k}x$ 的平均值为 $\binom{2k}{k}/2^{2k}>0$。减去它以后仍是周期零均值函数，因此
$$
\int_1^\infty\frac{\sin^{2k}x}{x^{2kp}}\,dx
\text{ 收敛}\quad\Longleftrightarrow\quad 2kp>1 .
$$
对于光滑的 $\Phi$，若第一个非零偶次项是 $c_{2k}u^{2k}$，其后的偶次项在 $u$ 足够小时比它小一个量级。将 $\Phi$ 分成奇部和偶部，奇部展开到余项绝对可积，偶部则可与 $c_{2k}u^{2k}$ 作同号比较。

## 高阶/现代视角

### 非线性项的零频分量

若 $\Phi$ 在零点附近有 Taylor 展开，代入 $\varepsilon(x)\sin x$ 后，各阶项会产生不同频率。以二次项为例，
$$
c_2\varepsilon(x)^2\sin^2 x=\frac{c_2}{2}\varepsilon(x)^2-\frac{c_2}{2}\varepsilon(x)^2\cos 2x.
$$
这和非线性光学中的整流与倍频对应。对这里的幂次衰减 $\varepsilon(x)=x^{-p}$，倍频项在 $p>0$ 时就能靠振荡收敛，零频项则必须单独检查可积性。

## 可提炼出的技术和思想

- [[Abel–Dirichlet判别法：部分积分有界乘单调趋零因子]]：为展开后的所有奇次谐波项 $\frac{\sin(mx)}{x^p}$ 提供收敛保障。
- [[分母含振荡扰动：参数p以二分之一为临界值]]：将本节思想直接用于分式函数 $\frac{u}{1+u}$，展示二次直流分量如何产生 $p=1/2$ 临界点。
- **交错级数的 Taylor 展开。** $\sum_{n\ge1}(-1)^n\sin(1/n)$ 与交错调和级数只差绝对收敛的余项。对 $\sum_{n\ge2}\ln(1+(-1)^n/\sqrt n)$，二次项为 $-1/(2n)$，而三次余项为 $O(n^{-3/2})$，故部分和趋于 $-\infty$。若继续保留三次项，余项就是 $O(n^{-2})$。
- [[无穷积分尾部控制与对数尺度判别]]中比较同号项的办法，可以用来检查展开后没有振荡的那一项。

## 应用和例子

### 不同衰减阶下的复合振荡积分

设 $u(x)=\frac{\sin x}{x^p}$（$p>0$），对比几种常见复合函数的敛散性：

| 复合被积函数 | 初次展开的余项 | 关键低阶交叉项 | 收敛临界参数 $p$ | 结论机制 |
| --- | --- | --- | --- | --- |
| $\tan\!\left(\frac{\sin x}{x^p}\right)$ | $O(x^{-3p})$ | 无 $u^2$ 项（奇函数） | 对一切 $p>0$ 收敛 | $p>1/3$ 时直接估计三次余项即可，$0<p\le 1/3$ 时继续展开奇次项 |
| $\ln\!\left(1+\frac{\sin x}{x^p}\right)$ | $O(x^{-3p})$ | $-\frac{\sin^2 x}{2x^{2p}}$ | $p>\frac{1}{2}$ 收，$0<p\le\frac{1}{2}$ 发散 | 二次非正项 $2p>1$ 决定收敛 |
| $\cos\!\left(\frac{\sin x}{x^p}\right)-1$ | $O(x^{-4p})$ | $-\frac{\sin^2 x}{2x^{2p}}$ | $p>\frac{1}{2}$ 绝对收，$0<p\le\frac{1}{2}$ 发散 | 偶函数主项本身就是二次项 |
| $e^{\frac{\sin x}{\sqrt{x}}}-1$ | $O(x^{-3/2})$ | $+\frac{\sin^2 x}{2x}$ | 发散到 $+\infty$ | 二次非负项发散 |

### 反正切与线性主项之差

遇到 $\int_1^\infty\bigl(\arctan\frac{\sin x}{x^{1/3}}-\frac{\sin x}{x^{1/3}}\bigr)\,dx$ 时，保留到 $u^3$：$\arctan u-u=-\frac{u^3}{3}+O(u^5)$。虽然余项 $O(x^{-5/3})$ 绝对可积，但主项 $-\frac{\sin^3 x}{3x}$ 的指数只有 $1$。由于 $\sin^3 x=\frac{3\sin x-\sin 3x}{4}$ 仍是零均值振荡，于是 $-\frac{\sin^3 x}{3x}$ 仍由 Dirichlet 判别法收敛。

**练习**

用本节方法判断反常积分 $\int_1^\infty\ln\!\left(1+\frac{\sin x}{\sqrt{x}}\right)\,dx$ 的敛散性。

> [!question]- 提示
> 将 $\ln(1+u)$ 展开到几阶才能使余项绝对可积？注意展开式中的 $u^2$ 项是恒非正的！

> [!tip]- 答案
> **发散（至 $-\infty$）。** 令 $u=\frac{\sin x}{\sqrt{x}}$，保留到二次项，$\ln(1+u)=u-\frac{u^2}{2}+O(|u|^3)$。其中：
> - 一次项 $\frac{\sin x}{\sqrt{x}}$ 由 Dirichlet 判别法收敛；
> - 三阶余项 $O(x^{-3/2})$ 绝对可积；
> - 二次项 $-\frac{\sin^2 x}{2x}=-\frac{1-\cos 2x}{4x}$ 的积分发散到 $-\infty$（因为 $\int_1^\infty\frac{dx}{4x}=+\infty$ 而 $\int_1^\infty\frac{\cos 2x}{4x}\,dx$ 收敛）。
>
> 三项之和决定原积分发散到 $-\infty$。

### 三次余项正处在临界阶时

考察 $\int_0^\infty x^2\sin(\cos(x^3)/(1+x))\,dx$。令 $t=x^3$，$a(t)=(1+t^{1/3})^{-1}$，积分变为 $\frac13\int_0^\infty\sin(a(t)\cos t)\,dt$。仅保留一次项，余项只能估计到 $O(t^{-1})$。再多保留一项，
$$
\sin(a\cos t)=a\cos t-\frac{a^3}6\cos^3t+O(a^5).
$$
两种余弦幂都是零均值周期函数，$a,a^3$ 递减趋零，余项 $O(t^{-5/3})$ 绝对可积。故原积分收敛。又 $|\sin u|\ge |u|/2$（$|u|\le1$），而 $\int_1^\infty a(t)|\cos t|\,dt$ 发散，所以这里只是条件收敛。

> [[00 反常积分与含参积分总览|08 · 反常积分与含参积分]]　›　[[00 反常积分与含参积分总览#03 · Abel 与 Dirichlet 判别、条件收敛|Abel 与 Dirichlet 判别、条件收敛]]　·　专题内顺序 **05 / 06**

---
[[分部积分消去高阶振荡：sin x^4乘sin x的可积性|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[分母含振荡扰动：参数p以二分之一为临界值|下一页]]
