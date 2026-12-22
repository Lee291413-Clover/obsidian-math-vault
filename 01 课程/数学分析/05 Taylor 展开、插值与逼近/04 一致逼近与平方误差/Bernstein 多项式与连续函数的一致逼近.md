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
专题内总数: 5
顺序: 200
---

## theorem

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

[[Weyl 等分布判别法与无理旋转|Weyl 判别法]]在圆周上用非负的 Fejér 核代替二项权重，先逼近连续函数，再用上下界处理区间计数。

将二项权重的方差换成坐标平均的二阶中心矩，能在[[高维立方体上坐标平均的集中与二阶修正|高维立方体积分]]中同时算出极限及第一项偏差。

[[Müntz 矩条件与幂函数的最佳平方逼近|稀疏指数的矩唯一性]]先通过正交投影恢复普通整数幂的矩，再用一致逼近确定连续函数。

[[非负系数的 Hardy–Littlewood Tauber 定理|由指数权还原截断和]]先把 $e^{-st}$ 看成一个变量，再以多项式逼近连续权。非负性把一致误差转为和式误差。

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

## 推广

### 同时逼近一个函数和它的前几阶导数

若 $f\in C^k[a,b]$，$k\ge1$，取多项式 $q$ 使 $\|q-f^{(k)}\|_\infty<\delta$，令
$$
p(x)=\sum_{j=0}^{k-1}f^{(j)}(a)\frac{(x-a)^j}{j!}
+\int_a^x\frac{(x-t)^{k-1}}{(k-1)!}q(t)\,dt .
$$
它是多项式。逐次积分给出
$$
\|p^{(j)}-f^{(j)}\|_\infty\le\frac{(b-a)^{k-j}}{(k-j)!}\delta,\qquad 0\le j\le k .
$$
固定有限个阶数就能同时控制误差。若改用 $1,e^x,e^{2x},\ldots$，先在 $[e^a,e^b]$ 上用多项式逼近 $f^{(k)}(\log t)/t$，代入 $t=e^x$ 后乘 $e^x$，就得到无常数项的指数和。对 $k=1$ 积分一次并补齐初值，仍是所要求的指数和。对更高阶，可直接把 $f(\log t)$ 在正紧区间上按上式同时逼近至 $k$ 阶，再代入 $e^x$。链式法则中各个系数都在紧区间有界。

### 保单调与保下凸

记 $b_{n,j}(x)=\binom nj x^j(1-x)^{n-j}$，下标越界时为零。直接求导得 $b'_{n,j}=n(b_{n-1,j-1}-b_{n-1,j})$。记 $\Delta_hf(t)=f(t+h)-f(t)$，则
$$
\begin{gathered}
B_n' f=n\sum_{j=0}^{n-1}\Delta_{1/n} f(j/n)b_{n-1,j},\\
B_n''f=n(n-1)\sum_{j=0}^{n-2}\Delta_{1/n}^2 f(j/n)b_{n-2,j}\quad(n\ge2).
\end{gathered}
$$
一阶差分同号便保持单调性，二阶差分非负便保持下凸性。这两项结论都无需先对 $f$ 求导。

### 改变自变量或定义域

在 $[0,1]$ 上，先用 $q(t)=\sum_{j=0}^m a_jt^j$ 逼近 $f(t^{1/4})$，误差小于 $\varepsilon/2$。将每个 $a_j$ 换成相差小于 $\varepsilon/(2m+2)$ 的有理数 $b_j$，则 $\sum b_j x^{4j}$ 与 $f(x)$ 相差小于 $\varepsilon$。系数的自由度不可省去，若全取一，在零点就不能逼近常值零。

若多项式列在整条实轴上一致收敛，则尾部任意两项之差有界，只能是常数，故极限仍是多项式。紧区间的假设在这里改变了结论。

## 其它视角

### 两种局部平均怎样实现逼近

把 $B_nf(x)$ 看成对 $k/n$ 处函数值的加权平均。记权重为 $p_{n,k}(x)$。由正文的二阶矩，
$$
\sum_{|k/n-x|\ge\delta} p_{n,k}(x)\le\frac{x(1-x)}{n\delta^2}.
$$
离 $x$ 较远的点还有权重，只是总量越来越小。若想让远处的权重严格为零，可以把离散权重换成支在半径 $\delta$ 内的光滑密度。这样得到的函数一般不再是多项式。配合截断，可以在任意开集内用紧支光滑函数作 $L^p$ 逼近。在全空间上还可以同时逼近弱导数。

设 $U\subset\mathbb R^d$ 为开集，$1\le p<\infty$。

**Step 1**　对 $f\in L^p(U)$，先用 $K_j=\{|x|\le j,\ d(x,U^c)\ge1/j\}$ 截去边缘和远处，在全空间时只保留半径限制。由控制收敛，$f_j=f\,1_{K_j}$ 在 $L^p$ 中趋于 $f$。将 $f_j$ 在域外补零，取
$$
\rho(x)=\begin{cases}c\exp\left(-\frac1{1-|x|^2}\right),&|x|<1,\\0,&|x|\ge1,\end{cases}
\qquad \rho_\delta(x)=\delta^{-d}\rho(x/\delta),
$$
其中 $c$ 使积分为一。每阶导数在球面趋于零。因 $f_j$ 可积，求导可移到核上。当 $\delta<1/(2j)$ 时 $f_j*\rho_\delta$ 光滑且支集紧含于 $U$，由[[23 近似恒等与卷积的 Lp 收敛|近似恒等]]知它在 $\delta\downarrow0$ 时趋于 $f_j$。在 $(0,T)$ 上做这件事，所得函数两端附近都为零，周期延拓后仍然光滑。

**Step 2**　全空间上若还要同时逼近弱偏导 $g_i\in L^p$，即对任意光滑紧支函数 $\phi$ 有 $\int f\partial_i\phi=-\int g_i\phi$，先乘光滑截断 $\chi(x/R)$，其中 $\chi$ 在单位球为一、两倍球外为零。记 $\chi_R(x)=\chi(x/R)$。把 $\chi_R\phi$ 代入弱导数定义，再对 $\chi_Rf$ 用测试函数 $\rho_\delta(x-\cdot)$，得
$$
\begin{aligned}
G_{i,R}&=\partial_i(\chi_R f)=\chi_R g_i+R^{-1}f(\partial_i\chi)(\cdot/R),\\
\partial_i[(\chi_R f)*\rho_\delta]&=G_{i,R}*\rho_\delta,\\
\|G_{i,R}-g_i\|_p&\le\|(\chi_R-1)g_i\|_p
+R^{-1}\|f\|_p\|\partial_i\chi\|_\infty\to0.
\end{aligned}
$$
先选大 $R$ 使函数与各弱偏导的截断误差都小，再固定 $R$ 选小 $\delta$，由第一步同时控制各卷积误差。

> [!note]- Remark
> 几乎处处存在的普通导数可能漏掉跳跃。例如 $f=\mathbf1_{(0,1)}$ 的普通导数几乎处处为零，但 $\int f\phi'=\phi(1)-\phi(0)$ 未必为零，不能把零代入上面的卷积公式。

### 远移后的叠加

对 $f\in L^p(\mathbb R^d)$，这种逼近还能说明为何相距很远的两个平移副本使两个积分近似相加。取 $\|f-g\|_p<\varepsilon$ 且 $g$ 紧支，记 $\tau_h g(x)=g(x-h)$。当 $|h|$ 足够大时两支集不交，$\|g+\tau_hg\|_p=2^{1/p}\|g\|_p$。由三角不等式，
$$
\left|\|f+\tau_h f\|_p-2^{1/p}\|f\|_p\right|\le(2+2^{1/p})\varepsilon .
$$
故远移叠加后的 $p$ 次方积分趋于原来的两倍。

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

### 带符号的二项平均

对 $f\in C[0,1]$，令 $L_nf=2^{-n}\sum_{k=0}^n(-1)^k\binom nk f(k/n)$。则 $|L_nf|\le\|f\|_\infty$，而对次数小于 $n$ 的多项式 $P$，
$$
2^n L_nP=(-1)^n\Delta_{1/n}^n P(0)=0,
$$
因为每一次差分至少降一次。固定 $\varepsilon>0$，先取 $\|P-f\|_\infty<\varepsilon$，再取 $n>\deg P$，便有 $|L_nf|<\varepsilon$。这里先固定逼近多项式，不能把它的次数也取成 $n$。

### 用非负多项式核逼近绝对值

令 $c_n=\int_0^1(1-t^2)^n\,dt$，$p_n(x)=c_n^{-1}\int_0^x(1-t^2)^n\,dt$。它是奇多项式，且 $|p_n|\le1$（$|x|\le1$）。在 $[0,1/\sqrt{2n}]$ 上由 Bernoulli 不等式有 $(1-t^2)^n\ge1/2$，故
$$
c_n\ge\frac1{2\sqrt{2n}},\qquad
\sup_{\delta\le |x|\le1}|p_n(x)-\operatorname{sgn}x|
\le2\sqrt{2n}(1-\delta^2)^n .
$$
尽管不可能一致逼近有跳跃的符号函数，其原函数却满足
$$
\sup_{|x|\le1}\left|\int_0^x p_n(t)\,dt-|x|\right|
\le\delta+2\sqrt{2n}(1-\delta^2)^n\to0
$$
（先取 $n$ 的上极限，再令 $\delta\downarrow0$）。这与[[57 绝对值函数的多项式一致逼近|单调迭代构造的绝对值多项式]]提供了两种彼此独立的逼近方法。

### 用简单分式逼近多项式

设 $a_n>1$ 且 $a_n\to\infty$。记 $V$ 为 $1/(x-a_n)$ 的线性张成在 $C[0,1]$ 中的闭包。对 $m\ge0$，
$$
a_n^m\left(\frac{a_n}{a_n-x}-\sum_{j=0}^{m-1}(x/a_n)^j\right)
=\frac{x^m}{1-x/a_n}.
$$
若低于 $m$ 次的幂已在 $V$ 中，则左端在 $V$ 中。右端与 $x^m$ 的一致误差至多 $1/(a_n-1)$。从 $m=0$ 的空和起归纳，所有多项式都在 $V$ 中，故 $V=C[0,1]$。

### 整系数的限制

在 $[a,b]\subset(0,1)$ 上，将连续函数在两端常值延拓至 $[0,1]$。把 Bernstein 多项式中每个 $\binom nk f(k/n)$ 舍入到最近的整数，所得 $P_n$ 展开后系数均为整数。令 $q=\max(b,1-a)<1$，则
$$
\sup_{[a,b]}|P_n-B_nf|\le\frac12\sum_{k=0}^n q^k q^{n-k}
=\tfrac12(n+1)q^n\to0.
$$
若区间含零或一，就不能用整系数多项式一致逼近常值 $1/2$。舍入要在二项系数已乘入之后进行。

> [[00 Taylor 展开、插值与逼近总览|05 · Taylor 展开、插值与逼近]]　›　[[00 Taylor 展开、插值与逼近总览#04 · 一致逼近与平方误差|一致逼近与平方误差]]　·　专题内顺序 **01 / 05**

---
[[数学分析导读|数学分析导读]]　·　[[Müntz 矩条件与幂函数的最佳平方逼近|下一页]]
