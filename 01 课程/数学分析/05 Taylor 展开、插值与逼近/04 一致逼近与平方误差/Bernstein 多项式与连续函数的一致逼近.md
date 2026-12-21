---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 方法/概率
aliases:
  - "Bernstein多项式：二项分布权把连续函数逼近"
  - Bernstein逼近定理
  - Bernstein多项式
  - "03 Bernstein多项式：二项分布权把连续函数逼近"
理论块: 逼近理论
理论代码: B
块内顺序: 3
块内总数: 4
知识大类: "Taylor 展开、插值与逼近"
大类序号: 5
专题: "一致逼近与平方误差"
专题序号: 4
专题内顺序: 1
专题内总数: 2
顺序: 156
---

## 命题

**Bernstein 逼近定理。** 设 $f\in C[0,1]$。对 $n\ge1$，定义
$$
B_nf(x)=\sum_{k=0}^n f\!\left(\frac{k}{n}\right)\binom nk x^k(1-x)^{n-k},\qquad x\in[0,1]. \tag{1}
$$
则
$$
\lim_{n\to\infty}\max_{0\le x\le1}\left|B_nf(x)-f(x)\right|=0.
$$

## 直观理解

固定 $x$，做 $n$ 次正面概率为 $x$ 的独立抛币试验，记正面次数为 $X_n$。Bernstein 多项式就是 $\mathbb E f(X_n/n)$。这个平均值只用了等距节点上的函数值，却不要求穿过每个节点。问题是，当 $x$ 也随 $n$ 变化时，频率 $X_n/n$ 还能否充分集中在 $x$ 附近？

## proof

**Step 1**　把 $B_n f(x)$ 改写为二项分布的期望

把 (1) 看成对随机变量 $X_n\sim\mathrm{Bin}(n,x)$ 取期望：
$$
B_nf(x)=\mathbb E\,f\!\left(\frac{X_n}{n}\right).
$$
二项分布的三个初等矩恒等式表明
$$
\sum_{k=0}^n p_k=1,\qquad
\sum_{k=0}^n k\,p_k=nx,\qquad
\sum_{k=0}^n(k-nx)^2p_k=nx(1-x)\le\frac n4, \tag{2}
$$
其中 $p_k=\binom nk x^k(1-x)^{n-k}$。第一式是二项式定理，后两式是二项分布的均值与方差。因此 $X_n/n$ 的均值正好是 $x$，方差不超过 $1/(4n)$，权重并非固定，而是随 $x$ 移动的非负概率分布。

![[07 数学插图/数学分析专题/数析-05-06 二项权重逐渐集中到取值点附近.svg]]

**Step 2**　利用一致连续性与 Chebyshev 不等式分段估计

任给 $\varepsilon>0$。$f$ 在紧区间 $[0,1]$ 上一致连续，故存在 $\delta>0$，使 $|u-v|\le\delta$ 时 $|f(u)-f(v)|\le\varepsilon$。又因 $f$ 有界，设 $|f|\le M$。按偏离量 $|X_n/n-x|$ 是否超过 $\delta$ 分段估计：
$$
\begin{aligned}
\left|B_nf(x)-f(x)\right|
&\le\mathbb E\left|f\!\left(\frac{X_n}{n}\right)-f(x)\right|\\
&\le\varepsilon+2M\,\mathbb P\!\left(\left|\frac{X_n}{n}-x\right|>\delta\right)\\
&\le\varepsilon+\frac{2M}{\delta^2}\operatorname{Var}\!\left(\frac{X_n}{n}\right)
=\varepsilon+\frac{2Mx(1-x)}{n\delta^2}\\
&\le\varepsilon+\frac{M}{2n\delta^2}.
\end{aligned}
$$
这里用的是 Chebyshev 不等式；离 $x$ 较近的取值由一致连续性控制，较远的异常取值由方差控制的概率乘上界 $2M$。取 $N$ 使 $n\ge N$ 时 $\frac{M}{2n\delta^2}\le\varepsilon$（若 $M=0$，结论显然），则对所有 $x\in[0,1]$ 同时有 $|B_nf(x)-f(x)|\le2\varepsilon$。因此上确界趋于零。

> [!note]- Remark　连续模估计中的常数
> 令 $\omega(f;\delta)=\sup_{|s-t|\le\delta}|f(s)-f(t)|$。将 $s$ 到 $t$ 的线段分成长度至多为 $\delta$ 的小段，则
> $$
> |f(s)-f(t)|\le\left\lceil\frac{|s-t|}{\delta}\right\rceil\omega(f;\delta)
> \le\left(1+\frac{|s-t|^2}{\delta^2}\right)\omega(f;\delta).
> $$
> 取 $s=X_n/n$、$t=x$、$\delta=n^{-1/2}$，再取期望，便得到 $|B_n f(x)-f(x)|\le \frac{5}{4}\omega(f;n^{-1/2})$。

**Step 3**　推广到一般闭区间 $[a,b]$

对 $[a,b]$ 上的连续函数，令 $F(u)=f(a+(b-a)u)$，则 $B_nF\!\left(\frac{x-a}{b-a}\right)$ 是 $x$ 的多项式并一致趋于 $f(x)$。

> [!note]- Remark　性质核对与连续性的必要性
> - **极低正则性与保形性**：这个构造只取用 $f$ 在等距节点 $k/n$ 的值，不需要任何可导性。由于 Bernstein 基非负且权和为 $1$，它还自动保持非负性、保序以及端点值 $B_nf(0)=f(0)$、$B_nf(1)=f(1)$。
> - **二次函数核对**：作为核对，取 $f(x)=1,x,x^2$，分别有
>   $$
>   B_n1=1,\qquad B_nx=x,\qquad B_n(x^2)=x^2+\frac{x(1-x)}n,
>   $$
>   最后一个的最大误差为 $1/(4n)$。
> - **连续性不可省**：若一列连续多项式一致收敛到一个有界函数，则该极限必连续；因此仅假设有界而不连续时，不可能有一致逼近。

## 证明的直观思路

大数定律固定一个 $x$ 来谈频率，定理却要求所有 $x$ 共用同一个下标。要估计平均误差，最坏的函数值差可能有 $2M$，但远离 $x$ 的那些节点未必有很大的权重。于是先用一致连续性选定一个对所有 $x$ 有效的 $\delta$，再估计落在 $|X_n/n-x|>\delta$ 中的总权重。关键是方差 $x(1-x)/n$ 在整个区间都不超过 $1/(4n)$。

## 复盘

非负权重使估计误差时不会放大正负抵消，均值 $\mathbb E[X_n/n]=x$ 确定中心，二阶中心矩控制远离中心的权重。研究 Fejér 核等逼近恒等核时也可先分近、远两段，但要按各自的定义域验证集中性。

## 补充

### 古典视角：Voronovskaja 渐近定理与饱和阶 $O(1/n)$

一次函数的误差恒为零，二次函数的误差却有 $1/n$ 阶。即使 $f\in C^\infty[0,1]$，只要某个内点的二阶导数非零，一致误差就不能是 $o(1/n)$。这可由 **Voronovskaja 定理**看出。若 $f\in C[0,1]$ 在点 $x\in[0,1]$ 处二阶可导，则
$$
\lim_{n\to\infty} n\bigl(B_n f(x)-f(x)\bigr)=\frac{1}{2}x(1-x)f''(x).
$$
在 $x$ 处作二阶 Taylor 展开，得到
$$
f(t)-f(x)=f'(x)(t-x)+\frac{1}{2}f''(x)(t-x)^2+r(t)(t-x)^2,
$$
其中当 $t\to x$ 时 $r(t)\to 0$，且 $r$ 有界（设 $|r|\le L$）。令 $t=X_n/n$ 取期望：
- 一次项期望 $\mathbb E[X_n/n-x]=0$；
- 二次项期望 $\mathbb E[(X_n/n-x)^2]=\frac{x(1-x)}{n}$；
- 余项期望可按 $|X_n/n-x|\le\delta$ 与 $>\delta$ 拆分，结合二项分布的四阶中心矩 $\mathbb E[(X_n/n-x)^4]=\frac{3x^2(1-x)^2}{n^2}+O(n^{-3})=O(n^{-2})$ 与 Cauchy–Schwarz（或直接 $\le \varepsilon\frac{x(1-x)}{n}+L\frac{\mathbb E[(X_n/n-x)^4]}{\delta^2}$），得 $\mathbb E[r(X_n/n)(X_n/n-x)^2]=o(1/n)$。

两边同乘 $n$ 取极限即得 $\frac{1}{2}x(1-x)f''(x)$。这说明只要 $f''(x)\neq 0$ 且 $x\in(0,1)$，误差主部严格为 $\frac{x(1-x)f''(x)}{2n}$，不可能更快。

## 高阶/现代视角

### 现代视角：正线性算子与 Korovkin 逼近定理

为什么证明中恰好算了 $B_n 1, B_n x, B_n(x^2)$ 这三个函数？**Bohman–Korovkin 定理**揭示了这背后的泛函分析本质：

设 $L_n: C[a,b]\to C[a,b]$ 是一列**正线性算子**（即 $f\ge 0 \implies L_n f\ge 0$）。则对**一切** $f\in C[a,b]$ 都有 $L_n f\rightrightarrows f$ 的充要条件是：只需对三个检验函数 $e_0(t)=1,\ e_1(t)=t,\ e_2(t)=t^2$ 有
$$
L_n e_k \rightrightarrows e_k\qquad (k=0,1,2).
$$
**统一机制**：给定 $\varepsilon>0$，由 $f$ 的一致连续性选取 $\delta>0$，使 $|t-x|\le\delta$ 时 $|f(t)-f(x)|\le\varepsilon$。较远处利用 $|f|\le\|f\|_\infty$，两段合起来有
$$
|f(t)-f(x)|\le \varepsilon + \frac{2\|f\|_\infty}{\delta^2}(t-x)^2,\qquad \forall t\in[a,b].
$$
对变量 $t$ 作用算子 $L_n$ 并利用保序性：
$$
\bigl|L_n f(x)-f(x)L_n e_0(x)\bigr| \le L_n(|f(\cdot)-f(x)|)(x) \le \varepsilon L_n e_0(x) + \frac{2\|f\|_\infty}{\delta^2} L_n((t-x)^2)(x).
$$
而展开平方 $(t-x)^2 = e_2(t) - 2x e_1(t) + x^2 e_0(t)$ 正好把广义方差表达为三个检验函数的线性组合：
$$
L_n((t-x)^2)(x) = L_n e_2(x) - 2x L_n e_1(x) + x^2 L_n e_0(x) \rightrightarrows x^2 - 2x^2 + x^2 = 0.
$$
最后加回常数函数的误差，取上确界后得到
$$
\limsup_{n\to\infty}\|L_nf-f\|_\infty
\le\varepsilon+\|f\|_\infty\limsup_{n\to\infty}\|L_ne_0-e_0\|_\infty
=\varepsilon.
$$
让 $\varepsilon\downarrow0$ 即证充分性，必要性则取 $f=e_k$ 即可。这里利用了闭区间上 $x,x^2$ 有界。圆周上的 Fejér 算子通常检验 $1,\cos t,\sin t$，实轴上的高斯卷积则要另选函数空间并估计尾部。

## 应用和例子

**练习**

证明中利用了 $f\in C[0,1]$ 的一致连续性。如果把定理中的“连续”减弱为“在 $[0,1]$ 上 Riemann 可积”，$B_n f(x)$ 还会收敛到 $f(x)$ 吗？

> [!question]- 提示
> 在固定点 $x$ 处分开讨论 $|k/n-x|<\delta$ 与其余项。比较在连续点选择 $\delta$ 与对全部 $x$ 选择同一个 $\delta$ 的区别。

> [!tip]- 答案
> 若 $f$ 不连续，连续多项式 $B_nf$ 就不可能一致收敛到 $f$，但有更精细的逐点结果：在 $f$ 的每一个**连续点** $x$ 处，只要 $f$ 有界，[[分段估计]]中的一致连续性可替换为在该点 $x$ 的局部连续性，因此仍有 $\lim_{n\to\infty}B_n f(x)=f(x)$；而在间断点处一般不再收敛到 $f(x)$。例如取 $f=\mathbf1_{\{1/2\}}$，则 $B_nf(1/2)$ 在奇数阶为零，偶数阶等于 $\binom{n}{n/2}2^{-n}\to0$，而 $f(1/2)=1$。若有界函数 $f$ 在内点 $x$ 处有跳跃间断，由二项分布的中心极限定理，$X_n/n$ 落在 $x$ 左右两侧的概率都趋于 $1/2$，恰好等于 $x$ 的概率趋于零。再由 $X_n/n$ 依概率收敛于 $x$，可得 $B_n f(x)\to\frac12(f(x^-)+f(x^+))$。

> [[00 Taylor 展开、插值与逼近总览|05 · Taylor 展开、插值与逼近]]　›　[[00 Taylor 展开、插值与逼近总览#04 · 一致逼近与平方误差|一致逼近与平方误差]]　·　专题内顺序 **01 / 02**

---
[[数学分析导读|数学分析导读]]　·　[[不可能同时逼近正弦与余弦：平方距离的平行四边形障碍|下一页]]
