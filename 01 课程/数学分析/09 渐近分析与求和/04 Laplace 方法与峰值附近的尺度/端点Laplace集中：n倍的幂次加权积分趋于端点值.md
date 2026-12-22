---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
aliases:
  - 端点局部化
  - 幂次权的测度集中
  - "10 端点Laplace集中：n倍的幂次加权积分趋于端点值"
  - "01 端点Laplace集中：n倍的幂次加权积分趋于端点值"
理论块: 渐近分析理论
理论代码: A
块内顺序: 1
块内总数: 45
知识大类: "渐近分析与求和"
大类序号: 9
专题: "Laplace 方法与峰值附近的尺度"
专题序号: 4
专题内顺序: 3
专题内总数: 12
顺序: 384
---

## theorem

设 $f$ 在 $[0,1]$ 上 Riemann 可积，并在 $x=1$ 处连续。则

$$
\lim_{n\to\infty}n\int_0^1 f(x)x^n\,\mathrm{d}x=f(1). \tag{1}
$$

更一般地，只需假设 $f$ 在 $[0,1]$ 上 Riemann 可积且左极限 $\lim_{x\to 1^-}f(x)=L$ 存在，即有 $\lim_{n\to\infty}n\int_0^1 f(x)x^n\,\mathrm{d}x=L$。

## 直观理解

随着指数 $n$ 不断增大，幂函数 $x^n$ 在 $(0,1)$ 内部迅速衰减到接近 $0$，而整个区间上的积分质量却几乎全部挤在 $x=1$ 左侧宽度约为 $O(n^{-1})$ 的窄带中。乘上归一化系数 $n$ 之后，权函数 $n x^n$ 的总积分 $\int_0^1 n x^n\,\mathrm{d}x=\frac{n}{n+1}\to 1$，宛如一列不断向 $x=1$ 收紧的“尖峰概率密度”。

从加权平均的视角看，这正是连续版的 [[Toeplitz定理：趋集中的加权平均保持极限|Toeplitz 集中机制]]：固定远离右端点的任何区间 $[0,1-\delta]$，其上权重总和以 $(1-\delta)^n$ 的速度指数级趋于零；只要函数在右端点附近稳定趋近某个值，加权积分在极限下便只响应 $x\to 1^-$ 处的局部性态。

## proof

**Step 1**　分离常数主项并构造差值积分

因为 $f$ 在 $[0,1]$ 上 Riemann 可积，故 $f$ 在 $[0,1]$ 上有界，可取常数 $M>0$ 使得对一切 $x\in[0,1]$ 均有 $|f(x)|\le M$。注意到常数 $f(1)$ 的加权积分可直接算出：

$$
n\int_0^1 f(1)x^n\,\mathrm{d}x=\frac{n}{n+1}f(1)\longrightarrow f(1) \quad (n\to\infty).
$$

因此只需证明差值积分

$$
D_n:=n\int_0^1\bigl(f(x)-f(1)\bigr)x^n\,\mathrm{d}x
$$

满足 $\lim_{n\to\infty}D_n=0$。

> [!note]- Remark
> 先把常数主项 $f(1)$ 剥离出来，是处理非严格归一权函数（总质量为 $\frac{n}{n+1}$ 而非 $1$）的标准技巧。这样既避免了每次都要携带分数 $\frac{n}{n+1}$ 进行放缩，也让后续误差估计完全围绕零均值偏差 $f(x)-f(1)$ 展开。

**Step 2**　利用连续性控制端点邻域 $[1-\delta,1]$

任给 $\varepsilon>0$。由 $f$ 在 $x=1$ 处连续，存在 $\delta\in(0,1)$，使得当 $x\in[1-\delta,1]$ 时恒有 $|f(x)-f(1)|\le\varepsilon$。于是近端区间上的误差满足

$$
n\int_{1-\delta}^1|f(x)-f(1)|x^n\,\mathrm{d}x
\le \varepsilon\,n\int_{1-\delta}^1 x^n\,\mathrm{d}x
\le \varepsilon\,n\int_0^1 x^n\,\mathrm{d}x
=\varepsilon\frac{n}{n+1}<\varepsilon. \tag{2}
$$

> [!note]- Remark
> 在 $(2)$ 中将下限 $1-\delta$ 放大到 $0$，是因为被积函数非负。这样一来，近端误差上界与 $\delta$ 的具体数值完全脱钩，对一切 $n\ge 1$ 一致小于 $\varepsilon$。

**Step 3**　用指数衰减压制远端区间 $[0,1-\delta]$

对于上述固定的 $\delta\in(0,1)$，在远端区间 $[0,1-\delta]$ 上始终有 $|f(x)-f(1)|\le 2M$ 且 $0\le x^n\le(1-\delta)^n$。因此

$$
n\int_0^{1-\delta}|f(x)-f(1)|x^n\,\mathrm{d}x
\le 2Mn\int_0^{1-\delta}(1-\delta)^n\,\mathrm{d}x
\le 2Mn(1-\delta)^n. \tag{3}
$$

由于 $q:=1-\delta\in(0,1)$ 固定，当 $n\to\infty$ 时 $nq^n\to 0$。结合 $(2)$ 与 $(3)$ 可得

$$
\limsup_{n\to\infty}|D_n|\le \varepsilon+\lim_{n\to\infty}2Mn(1-\delta)^n=\varepsilon.
$$

由 $\varepsilon>0$ 的任意性，必有 $\lim_{n\to\infty}D_n=0$，即得 $(1)$。

> [!note]- Remark
> 远端估计仅用到了 $f$ 的全局有界性与可积性，以及 $n(1-\delta)^n\to 0$ 这一指数压制事实。即使 $f$ 在 $[0,1-\delta]$ 上剧烈振荡或存在大量间断点，只要整体 Riemann 可积，远端贡献都会在 $n\to\infty$ 时彻底消失。

## 证明的直观思路

整个证明遵循“剥离主项 + 两段截断”的经典范式：先把目标极限 $f(1)$ 从被积函数中减去，将问题转化为证明偏差积分 $D_n\to 0$；接着用半径 $\delta$ 把 $[0,1]$ 切为远端与近端两半。近端 $[1-\delta,1]$ 上由 $f$ 在 $1$ 处的连续性把偏差振幅压到 $\varepsilon$ 以内，再靠总质量小于 $1$ 控制积分；远端 $[0,1-\delta]$ 上偏差幅度虽只受 $2M$ 限制，但权函数 $x^n$ 不超过 $(1-\delta)^n$，指数衰减轻松战胜前置因子 $n$，最终让总偏差任意小。

## 复盘

- **质量归一与局部化缺一不可**：仅知道总质量 $\int_0^1 nx^n\,\mathrm{d}x\to 1$ 不足以锁定极限，必须同时满足远离 $x=1$ 的区域权重一致趋零。
- **真正需要的是左极限而非连续性**：证明中唯一用到 $x=1$ 附近性质的地方，是 $[1-\delta,1)$ 上 $|f(x)-L|\le\varepsilon$；单点 $x=1$ 处的取值改变不影响 Riemann 积分。
- **更高阶消失时的自然过渡**：当 $f(1^-)=0$ 时，$n$ 倍缩放得到的极限为 $0$，此时需要把放大倍数提升到 $n^{k+1}$ 来提取高阶导数或幂次余项，这正是 [[端点高阶消失时的幂权积分渐近式]] 的主题。

## 补充

如果峰值区域的宽度与网格同阶，[[离散端点集中与幂和的几何极限|离散幂和的端点极限]]由几何级数决定，常数与积分近似不同。

### 端点单点跳跃的反例边界

若仅假设 $f$ 在 $[0,1]$ 上 Riemann 可积且 $f(1)=1$，但 $f$ 在 $x=1$ 处不连续，则结论 $(1)$ 未必成立。例如取

$$
f(x)=\begin{cases}0, & 0\le x<1,\\ 1, & x=1.\end{cases}
$$

此时 $f$ 在 $[0,1]$ 上仅有单个间断点故 Riemann 可积，但对一切 $n\ge 1$ 都有 $n\int_0^1 f(x)x^n\,\mathrm{d}x=0$，极限为 $0\ne f(1)$。这说明积分算子只能看见左极限 $\lim_{x\to 1^-}f(x)$，单个孤立点的值在积分中测度为零。

### 变量替换视角与 Laplace 方法的联系

令 $x=e^{-t/n}$（$t\in[0,\infty)$），则 $\mathrm{d}x=-\frac{1}{n}e^{-t/n}\,\mathrm{d}t$，原积分化为

$$
n\int_0^1 f(x)x^n\,\mathrm{d}x=\int_0^\infty f(e^{-t/n})e^{-(n+1)t/n}\,\mathrm{d}t.
$$

对每个固定的 $t>0$，当 $n\to\infty$ 时 $e^{-t/n}\to 1^-$，从而被积函数逐点趋于 $f(1^-)e^{-t}$。由于 $|f(e^{-t/n})e^{-(n+1)t/n}|\le M e^{-t}$ 在 $[0,\infty)$ 上可积，积分号下取极限即得 $f(1^-)\int_0^\infty e^{-t}\,\mathrm{d}t=f(1^-)$。这揭示了幂次权集中与指数权 Laplace 积分在渐近机制上的等价性。

### 向一般权重核与连续 Toeplitz 核的推广

将 $K_n(x)=n x^n$ 替换为任意非负可积核函数列 $K_n(x)$，只要满足：
1. 总质量趋于 $1$：$\lim_{n\to\infty}\int_0^1 K_n(x)\,\mathrm{d}x=1$；
2. 远离端点的质量趋于 $0$：对任意 $\delta\in(0,1)$，均有 $\lim_{n\to\infty}\int_0^{1-\delta} K_n(x)\,\mathrm{d}x=0$；

则对任意在 $[0,1]$ 上有界可积且左极限 $f(1^-)$ 存在的函数 $f$，均有 $\lim_{n\to\infty}\int_0^1 f(x)K_n(x)\,\mathrm{d}x=f(1^-)$。这构成了近似恒等元（approximate identity）在区间端点处的标准模型。

## 推广

### 只需核的质量集中

在紧区间或紧矩形 $D$ 中固定 $a$。若 $K_n\ge0$、$\int_D K_n\to1$，且对每个 $\delta>0$ 都有 $\int_{|x-a|\ge\delta} K_n\to0$，则对在 $a$ 连续的有界可积函数 $f$，
$$
\int_D fK_n\to f(a).
$$
事实上，取 $\delta$ 使近处振幅小于 $\varepsilon$，则
$$
\left|\int_D(f-f(a))K_n\right|
\le\varepsilon\int_D K_n+2\|f\|_\infty\int_{|x-a|\ge\delta}K_n.
$$
另加 $f(a)(\int_D K_n-1)$ 即可。这正是[[近似恒等与质量集中|近似恒等与质量集中]]在固定点的形式。

例如 $K_n(x)=n\sum_{k=n}^\infty x^k/k$ 在 $[0,1)$ 上非负，端点可任赋值。逐项积分得
$$
\int_0^1K_n=n\sum_{k=n}^\infty\frac1{k(k+1)}=1,\qquad
\int_0^{1-\delta}K_n\le(1-\delta)^{n+1}.
$$
又如 $w_n(x)=[x(1-x)]^n/\int_0^1[t(1-t)]^n dt$。在 $|x-1/2|\ge\delta$ 处，分子至多为 $(1/4-\delta^2)^n$，分母在较小邻域 $|t-1/2|<\delta/2$ 上的贡献至少为 $\delta(1/4-\delta^2/4)^n$，其中 $0<\delta<1/2$。故 $w_n(x)w_n(y)$ 在正方形中心集中，因为小正方形外至少一个坐标在相应区间外。

## 可提炼出的技术和思想

- [[Laplace 方法的渐近分析]]：将本文右端点线性衰减（$p=1,\ k=0$）的集中机制纳入一般 $(p,k)$ 标度律与三步证明模板。
- 同样的权换成等距取样，端点的一项能否忽略要看峰宽里有多少个格点。[[峰的宽度与网格取样|幂和的三种极限]]展示了连续积分、几何级数和单个端点分别起主要作用的情形。

## 应用和例子

**练习**

设 $f$ 在 $[0,1]$ 上连续，求极限

$$
\lim_{n\to\infty} n\int_0^1 f(x)\,x^{2n}\,\mathrm{d}x.
$$

> [!question]- 提示
> 注意权函数是 $x^{2n}$ 而非 $x^n$，先计算常数函数的加权积分 $\int_0^1 n x^{2n}\,\mathrm{d}x$，看总质量趋于什么常数，再把 $f(x)$ 拆成 $f(1)+\bigl(f(x)-f(1)\bigr)$。

> [!tip]- 答案
> 先将积分改写为
>
> $$
> n\int_0^1 f(x)\,x^{2n}\,\mathrm{d}x=\frac{n}{2n+1}\cdot(2n+1)\int_0^1 f(x)\,x^{2n}\,\mathrm{d}x.
> $$
>
> 由本节结论（将幂次 $n$ 换为 $2n$）可知，$(2n+1)\int_0^1 f(x)x^{2n}\,\mathrm{d}x\to f(1)$（更直接地，$(2n)\int_0^1 f(x)x^{2n}\,\mathrm{d}x\to f(1)$），而前置系数 $\frac{n}{2n+1}\to\frac{1}{2}$。因此
>
> $$
> \lim_{n\to\infty} n\int_0^1 f(x)\,x^{2n}\,\mathrm{d}x=\frac{1}{2}f(1).
> $$

### 随幂次移动的峰

设 $a_k\ge0,\ a_k\to a$。对
$$
F_n(x)=1+a_nx^n,\qquad
G_n(x)=1+\frac1n\sum_{k=1}^na_{2k-1}x^{2k-1}
$$
都有 $\|F_n\|_{L^n[0,1]},\|G_n\|_{L^n[0,1]}\to1+a$。事实上，二者的最大值都在 $1$ 处，并由普通平均的收敛性知这两个最大值都趋于 $1+a$。任取其中一个记作 $H_n$，则对 $n\ge2$，
$$
n^{-2/n}\left[1+(1-n^{-2})^{2n}(H_n(1)-1)\right]
\le\|H_n\|_n\le H_n(1).
$$
左侧只用到了 $[1-n^{-2},1]$ 上的积分。该区间内所有幂次都至多为 $2n$，而区间长度的 $n$ 次根趋于 $1$。若峰值区间只有 $e^{-n}$ 那么宽，长度开根后仍有 $e^{-1}$ 的损失。

### 极值只能集中在端点时

若 $\int_0^1|f|=1$，令 $x=t^2$ 得 $\int_0^1 |f(\sqrt x)|\,dx=2\int_0^1 t|f(t)|\,dt\le2$。连续函数若取等，必有 $(1-t)|f(t)|\equiv0$，与归一化矛盾。取 $f_n(t)=(n+1)t^n$，则积分为一，而目标值 $2(n+1)/(n+2)\to2$。幂权集中在这里还给出一列逼近上确界的函数。

### 逐项在原点取值与把和函数延到原点

对 $x>0$，$t\mapsto e^{-x\sqrt t}$ 递减，故
$$
\begin{gathered}
0\le\int_0^\infty e^{-x\sqrt t}\,dt-\sum_{n\ge1}e^{-x\sqrt n}\le1,\\
\int_0^\infty e^{-x\sqrt t}\,dt=\frac2{x^2}\int_0^\infty u e^{-u}\,du=\frac2{x^2}.
\end{gathered}
$$
因此 $x^a\sum_{n\ge1}e^{-x\sqrt n}$ 在 $x\downarrow0$ 时，若 $a>2$ 趋零，若 $a=2$ 趋于二，若 $a<2$ 趋于正无穷。临界时存在连续延拓，但每一项分别在零点补零后，原级数在零点的和却是零。

> [[00 渐近分析与求和总览|09 · 渐近分析与求和]]　›　[[00 渐近分析与求和总览#04 · Laplace 方法与峰值附近的尺度|Laplace 方法与峰值附近的尺度]]　·　专题内顺序 **03 / 12**

---
[[连续正函数的幂积分：比值趋于最大值|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[离散端点集中与幂和的几何极限|下一页]]
