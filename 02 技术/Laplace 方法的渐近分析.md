---
tags:
  - math
  - 类型/技术
  - tool_idea
  - 细讲
---

## 命题

设 $\phi$ 在 $[a,b]$ 上于唯一点 $x_0$ 取得全局最大值 $M=\phi(x_0)$，且在单侧趋近 $x_0$ 时（记 $t=x-x_0\to 0^+$，左端点或右端点对称处理）满足局部渐近展开

$$
\phi(x_0+t)-\phi(x_0) = -c t^p + o(t^p)\quad (c>0,\ p>0),
\qquad
f(x_0+t) = A t^k + o(t^k)\quad (A\neq 0,\ k\ge 0).
$$

在有限区间上，假设 $\phi$ 连续，$f$ 绝对可积。以下先讨论 $x_0=a$ 的单侧情形。

以从右侧趋近极大值点的情形（$x_0$ 为左端点，$t=x-x_0\in[0,b-x_0]$，且 $A>0$）为例，需证明

$$
\lim_{n\to\infty} n^{\frac{k+1}{p}}\int_{x_0}^b f(x)e^{n(\phi(x)-\phi(x_0))}\,\mathrm{d}x
= \frac{A\,\Gamma\!\left(\frac{k+1}{p}\right)}{p\,c^{\frac{k+1}{p}}}.
$$

## 直观理解

在估计形如 $\int_a^b f(x)e^{n\phi(x)}\,\mathrm{d}x$ 或 $\int_a^b f(x)a(x)^n\,\mathrm{d}x$（令 $\phi(x)=\ln a(x)$）的渐近行为时，最直接的障碍在于“全局积分”与“局部集中”之间的张力：随着 $n\to\infty$，被积函数在 $\phi$ 的全局最大值点 $x_0$ 之外呈指数级衰减，有效支撑收缩为一个尺度随 $n$ 趋零的窄峰；但若直接对被积函数逐点取极限，峰外几乎处处趋零，峰内缩成一点，导致控制收敛定理（DCT）只能得出 $n^0$ 阶极限为 $0$，丢失真正的主导阶与系数。**Laplace 方法**通过“局部 Taylor 阶数决定重标度尺度、峰外指数尾部直接截断、峰内 $\varepsilon$-夹逼还原无穷限积分”三步机制，将全局积分精确化约到最大峰邻域上的局部展开。

在指数部分 $n\bigl(\phi(x_0+t)-\phi(x_0)\bigr) \approx -n c t^p$ 中，为使自变量消去参数 $n$，唯一自然的重标度是令 $u = n^{1/p} t$（即有效峰宽为 $\Delta x \sim n^{-1/p}$），此时 $\mathrm{d}t = n^{-1/p}\mathrm{d}u$，振幅项 $t^k$ 贡献额外因子 $n^{-k/p}$：

$$
\int_{x_0}^{x_0+\delta} f(x)e^{n(\phi(x)-\phi(x_0))}\,\mathrm{d}x
\approx n^{-\frac{k+1}{p}} \int_0^{n^{1/p}\delta} A u^k e^{-cu^p}\,\mathrm{d}u
\sim n^{-\frac{k+1}{p}} \cdot \frac{A\,\Gamma\!\left(\frac{k+1}{p}\right)}{p\,c^{\frac{k+1}{p}}}.
$$

其中最后一个积分通过变量替换 $v = c u^p$（$\mathrm{d}u = \frac{1}{p c^{1/p}} v^{\frac{1}{p}-1}\mathrm{d}v$）直接化为 Gamma 函数：

$$
\int_0^\infty u^k e^{-cu^p}\,\mathrm{d}u
= \frac{1}{p\,c^{\frac{k+1}{p}}}\int_0^\infty v^{\frac{k+1}{p}-1}e^{-v}\,\mathrm{d}v
= \frac{\Gamma\!\left(\frac{k+1}{p}\right)}{p\,c^{\frac{k+1}{p}}}.
$$

## proof

**Step 1**　**极大值点附近的估计**：任取 $\varepsilon\in(0,\min(c,A))$。由假设的局部渐近式，存在 $\delta>0$，使得对一切 $0<t\le\delta$ 均成立双边控制

$$
-(c+\varepsilon)t^p \le \phi(x_0+t)-\phi(x_0) \le -(c-\varepsilon)t^p,
\qquad
(A-\varepsilon)t^k \le f(x_0+t) \le (A+\varepsilon)t^k.
$$

**Step 2**　**其余部分的指数估计**：在紧集 $[x_0+\delta, b]$ 上（若区间无界，须另外保证峰外有下述统一的正间隔，并假设存在 $n_0>0$ 使 $f e^{n_0(\phi-\phi(x_0))}\in L^1$，并用 $n-n_0$ 代替 $n$），由唯一全局最大值与连续性可知存在 $\eta>0$ 使 $\sup_{x\in[x_0+\delta,b]}\bigl(\phi(x)-\phi(x_0)\bigr)\le -\eta$。于是尾积分满足

$$
\left|n^{\frac{k+1}{p}}\int_{x_0+\delta}^b f(x)e^{n(\phi(x)-\phi(x_0))}\,\mathrm{d}x\right|
\le n^{\frac{k+1}{p}} e^{-n\eta}\int_{x_0+\delta}^b |f(x)|\,\mathrm{d}x
\xrightarrow{n\to\infty} 0.
$$

**Step 3**　**峰内重标度与 $\varepsilon$-夹逼**：在 $[x_0, x_0+\delta]$ 上作替换 $u = n^{1/p} t$（$\mathrm{d}t = n^{-1/p}\mathrm{d}u$），结合第一步的双边不等式得到

$$
(A-\varepsilon)\int_0^{n^{1/p}\delta} u^k e^{-(c+\varepsilon)u^p}\,\mathrm{d}u
\le n^{\frac{k+1}{p}}\int_{x_0}^{x_0+\delta} f(x)e^{n(\phi(x)-\phi(x_0))}\,\mathrm{d}x
\le (A+\varepsilon)\int_0^{n^{1/p}\delta} u^k e^{-(c-\varepsilon)u^p}\,\mathrm{d}u.
$$

先固定 $\varepsilon$ 令 $n\to\infty$（此时积分上限 $n^{1/p}\delta\to\infty$，尾部已趋于 $0$），再取 $\limsup_{n\to\infty}$ 与 $\liminf_{n\to\infty}$：

$$
\frac{(A-\varepsilon)\,\Gamma\!\left(\frac{k+1}{p}\right)}{p\,(c+\varepsilon)^{\frac{k+1}{p}}}
\le \liminf_{n\to\infty} n^{\frac{k+1}{p}}\int_{x_0}^b f(x)e^{n(\phi(x)-\phi(x_0))}\,\mathrm{d}x
\le \limsup_{n\to\infty} n^{\frac{k+1}{p}}\int_{x_0}^b f(x)e^{n(\phi(x)-\phi(x_0))}\,\mathrm{d}x
\le \frac{(A+\varepsilon)\,\Gamma\!\left(\frac{k+1}{p}\right)}{p\,(c-\varepsilon)^{\frac{k+1}{p}}}.
$$

最后令 $\varepsilon\to 0^+$，上下界趋于同一常数，极限即告确立。

> [!note]- Remark　何时可直接用重标度后的 DCT，何时必须用 $\varepsilon$-夹逼？
> 若全局都满足一致上界 $\phi(x_0+t)-\phi(x_0)\le -c_0 t^p$（$c_0>0$）与 $|f(x_0+t)|\le C t^k$，则重标度后的被积函数 $n^{\frac{k}{p}} f(x_0+n^{-1/p}u)e^{n(\phi(x_0+n^{-1/p}u)-\phi(x_0))}$ 在 $(0,\infty)$ 上受可积函数 $C u^k e^{-c_0 u^p}$ 一致控制，可直接用 DCT 一步求极限。但在一般问题中，局部 Taylor 展开仅在 $0<t\le\delta$ 内有效，峰外并不一定存在全局幂次衰减上界，此时拆成“峰外指数截断 + 峰内 $\varepsilon$-夹逼”更为稳妥且无需额外全局假设。

> [!note]- Remark
> 若 $A<0$，对 $-f$ 应用同一论证即可。换元 $t=n^{-1/p}u$ 时，$dt=n^{-1/p}\,du$，所以对换元后的被积函数归一化只需乘 $n^{k/p}$，另一个 $n^{1/p}$ 已由微分抵消。

## 证明的直观思路

固定 $x$ 看归一化后的被积函数，除极大值点外它都趋于零。这样只能发现积分趋零，不能确定速度。要看清主要贡献，须使指数的下降量 $nct^p$ 保持在常数量级。再将其余区域单独估计，局部近似才有理由决定全积分。

## 复盘

指数的局部阶 $p$ 决定有效区间的宽度，振幅的消失阶 $k$ 再贡献 $n^{-k/p}$。若左右两侧或不同极大值点的首项抵消，就必须比较下一项。无界区间还须检查远处是否出现趋近同一最大值的部分。

## 推广

### 多峰竞争：谁决定全局渐近阶？

若 $\phi$ 在 $[a,b]$ 上于有限个点 $x_1,\dots,x_m$ 处同时达到全局最大值 $M$，各峰具有局部阶数 $(p_j, k_j)$，则第 $j$ 个峰的局部贡献量级为 $n^{-\frac{k_j+1}{p_j}} e^{nM}$。全局渐近主项由指数 $-\frac{k_j+1}{p_j}$ **最大**（即 $\frac{k_j+1}{p_j}$ **最小**）的峰接管：

- 当所有峰的振幅均非零（$k_j=0$）时，$\frac{1}{p_j}$ 最小意味着 $p_j$ **最大**——即**峰顶越平坦（有效峰宽 $n^{-1/p_j}$ 越宽）的极大值点主导总积分**；
- 若多个峰拥有相同的最小比值 $\alpha = \min_j \frac{k_j+1}{p_j}$，则总极限为这些主导峰局部贡献的**线性叠加**。

## 可提炼出的技术和思想

### 联系

- [[证明工具箱]]：在“怎样把局部估计累积起来”中与 [[头尾分段与上极限截断法]]、[[ε-余量松弛法]] 并列，负责处理指数集中型渐近积分。
- [[端点Laplace集中：n倍的幂次加权积分趋于端点值]]：对应边界线性极大值 $(p=1,k=0)$ 的最简情形。
- [[端点高阶消失时的幂权积分渐近式]] 与 [[振幅在峰值处消失：二次零点迫使额外缩放]]：分别展示 $p=1$ 与 $p=2$ 下振幅高阶零点 $k$ 如何将缩放阶从 $n^{1/p}$ 推高至 $n^{(k+1)/p}$。
- [[幂次正弦积分的平方根缩放：峰值宽度与Gaussian积分]]：对应 $p=2,\ k=0$ 的半轴 Gaussian 常数与重标度机制。
- [[两个等高的边界峰：曲率阶数决定谁主导]] 与 [[多个线性峰：绝对正弦幂的积分质量]]：分别演示多峰竞争中“$p_j$ 较大者主导”与“同阶峰线性叠加”。

## 应用和例子

- [[复合幂积分的边界层与对数矩|复合函数的内层越来越陡，先展开内层还是先把它换成积分变量？]]
- [[区间平均的反复卷积与导数衰减|区间平均卷积很多次后，每多求一次导数为何多衰减半次幂？]]

### 典型情形

| 典型情形 | 局部阶数 $(p,k)$ | 峰宽与缩放阶 | 主导渐近公式 |
| --- | --- | --- | --- |
| 内部非退化极大值（$\phi'(x_0)=0,\ \phi''(x_0)<0$，双侧） | $p=2,\ k=0$，$c=\frac{\lvert\phi''(x_0)\rvert}{2}$ | $n^{-1/2}$ | $\displaystyle f(x_0)e^{n\phi(x_0)}\sqrt{\frac{2\pi}{n\lvert\phi''(x_0)\rvert}}$ |
| 端点线性极大值（如右端点 $\phi'(b)>0$，单侧） | $p=1,\ k=0$，$c=\phi'(b)$ | $n^{-1}$ | $\displaystyle \frac{f(b)}{n\phi'(b)}e^{n\phi(b)}$ |
| 内部平坦极大值（$\phi''(x_0)=0$ 等高阶临界点，双侧） | $p\ge 4$（偶）,$k=0$ | $n^{-1/p}$ | $\displaystyle 2f(x_0)e^{n\phi(x_0)}\frac{\Gamma(1/p)}{p\,(cn)^{1/p}}$ |
| 峰值处振幅 $k$ 阶消失（单侧） | 一般 $p>0,\ k>0$ | $n^{-(k+1)/p}$ | $\displaystyle e^{n\phi(x_0)}\frac{A\,\Gamma\!\left(\frac{k+1}{p}\right)}{p\,(cn)^{\frac{k+1}{p}}}$ |

> [!note]- Remark：内部峰值处振幅出现奇数阶零点 $k$ 时，对称项会相互抵消
> 若 $x_0\in(a,b)$ 为内部极大值点且 $\phi(x)-\phi(x_0)\sim -c|x-x_0|^p$（$p$ 为偶数），但 $f(x)\sim A(x-x_0)^k$ 中的 $k$ 为**奇数**，则左右两侧在重标度后的主项分别为 $+A\int_0^\infty u^k e^{-cu^p}\mathrm{d}u$ 与 $-A\int_0^\infty u^k e^{-cu^p}\mathrm{d}u$，恰好相互抵消。此时真实主导阶由展开式下一项（包括 $\phi$ 的非对称高阶项与 $f$ 的偶次项乘积）中的最低偶次幂决定，不可直接套用单侧公式乘以 $2$。

**练习**

试确定唯一使以下极限存在且非零的实数 $\alpha>0$，并求出该极限值：

$$
\lim_{n\to\infty} n^{\alpha}\int_{-1}^1 (1-\cos x)\,e^{-n x^4}\,\mathrm{d}x.
$$

> [!question]- 提示
> 确认 $\phi(x)=-x^4$ 的唯一全局最大值点及其局部阶数 $p$，再将振幅 $1-\cos x$ 在峰值处展开以确定最低非零幂次 $k$（注意检验 $k$ 的奇偶性是否引起左右抵消），由 $\alpha=\frac{k+1}{p}$ 确定缩放阶后作重标度 $u=n^{1/p}x$。

> [!tip]- 答案
> $\phi(x)=-x^4$ 在 $[-1,1]$ 上的唯一全局最大值点为 $x_0=0$，此处 $\phi(0)=0$，$p=4$，$c=1$。
>
> 将振幅在 $x=0$ 处展开得 $1-\cos x = \frac{1}{2}x^2 + O(x^4)$，故 $k=2$（偶次幂，左右两侧同号相加而不抵消），$A=\frac{1}{2}$。
>
> 由此确定唯一使极限存在且非零的指数为
>
> $$
> \alpha = \frac{k+1}{p} = \frac{2+1}{4} = \frac{3}{4}.
> $$
>
> 作变量替换 $u=n^{1/4}x$，双侧峰贡献之和为
>
> $$
> \lim_{n\to\infty} n^{3/4}\int_{-1}^1 (1-\cos x)\,e^{-nx^4}\,\mathrm{d}x
> = 2\cdot\frac{1}{2}\int_0^\infty u^2 e^{-u^4}\,\mathrm{d}u
> = \int_0^\infty u^2 e^{-u^4}\,\mathrm{d}u
> \stackrel{v=u^4}{=} \frac{1}{4}\int_0^\infty v^{-1/4}e^{-v}\,\mathrm{d}v
> = \frac{1}{4}\Gamma\!\left(\frac{3}{4}\right).
> $$

### 纯振荡参数
若把 $n$ 旋转到虚轴，离开极值点就看不到模的衰减了。对 $\phi'(x)\ne0$ 的部分可用

$$
e^{it\phi(x)}=\frac1{it\phi'(x)}\frac d{dx}e^{it\phi(x)}
$$

分部积分，得到 $O(t^{-1})$。非退化内驻点保留 $t^{-1/2}$ 量级，并按曲率正负附加 $e^{\pm i\pi/4}$，详见[[12 复参数 Laplace 方法与一维驻相法|一维驻相法]]。若要消除端点人为产生的同阶边界项，须区分硬截断与[[11 端点幂函数的 Laplace 积分与光滑截断|光滑截断]]。

### 从积分走到离散和

若峰顶附近有 $\phi(x_0)-\phi(x)\sim c|x-x_0|^\alpha$，$c,\alpha>0$，则 $e^{n\phi}$ 的自然宽度为 $(nc)^{-1/\alpha}$。对间距 $h_n$ 的网格，先看这段宽度能放进多少个点。[[峰的宽度与网格取样]]中，少掉一个端点有时无关主项，有时会改变整个极限。

- 在[[连续正函数的幂积分：比值趋于最大值|正函数的幂积分]]中，若 $G(x)\uparrow1$ 而始终不到一，可先解 $n(1-G(x))\approx1$ 找出过渡位置。比较其两侧的贡献，还要计入积分的权。
