---
tags:
  - math
  - 数学分析
  - 类型/命题
  - 细讲
aliases:
  - 幂次归一化的卷积极限
  - Cauchy乘积型渐近
  - "08 Cauchy乘积型极限：幂次归一化剥离主项"
  - "23 Cauchy乘积型极限：幂次归一化剥离主项"
理论块: 渐近分析理论
理论代码: A
块内顺序: 23
块内总数: 45
知识大类: "渐近分析与求和"
大类序号: 9
专题: "黎曼和、扰动与卷积渐近"
专题序号: 1
专题内顺序: 7
专题内总数: 7
顺序: 371
---

## proposition

设 $\{a_n\},\{b_n\}$ 为实数列，$p,q\ge 0$。若

$$
\lim_{n\to\infty}\frac{a_n}{n^p}=a,\qquad \lim_{n\to\infty}\frac{b_n}{n^q}=b,
$$

则成立幂次归一化后的 Cauchy 乘积型极限

$$
\lim_{n\to\infty}\frac{1}{n^{p+q+1}}\sum_{k=1}^{n}a_k b_{n+1-k}
=ab\int_0^1 x^p(1-x)^q\,\mathrm{d}x
=ab\,B(p+1,q+1). \tag{1}
$$

## 直观理解

当 $a_k\sim a k^p$ 且 $b_j\sim b j^q$ 时，卷积和 $\sum_{k=1}^n a_k b_{n+1-k}$ 中每一项的典型量级为 $n^p\cdot n^q=n^{p+q}$，共有 $n$ 项相加，因此整体量级恰好为 $n^{p+q+1}$。除以 $n^{p+q+1}$ 后，各离散项的权重自然转化为区间 $[0,1]$ 上函数 $x^p(1-x)^q$ 的 Riemann 和权重。

与普通的 Toeplitz 加权平均不同，这里的权重 $w_{nk}=\frac{k^p(n+1-k)^q}{n^{p+q+1}}$ 并非固定概率分布，其总和 $K_n=\sum_{k=1}^n w_{nk}$ 收敛于 Beta 积分 $B(p+1,q+1)$。命题的本质在于将主项系数 $ab$ 与增长阶数 $n^{p+q+1}$ 剥离出来，使相对误差 $\varepsilon_k=a_k/k^p-a$ 与 $\eta_j=b_j/j^q-b$ 分别在正权重下被平均掉。

## proof

**Step 1**　相对误差分解与权重矩阵构造

记相对偏差序列

$$
\varepsilon_k=\frac{a_k}{k^p}-a\longrightarrow 0,\qquad
\eta_j=\frac{b_j}{j^q}-b\longrightarrow 0.
$$

由于收敛数列有界，存在常数 $M>0$，使得对一切 $k,j\ge 1$ 均有 $|\varepsilon_k|\le M$ 与 $|\eta_j|\le M$。定义非负权重阵列与总权重和

$$
w_{nk}=\frac{k^p(n+1-k)^q}{n^{p+q+1}} \quad (1\le k\le n),\qquad
K_n=\sum_{k=1}^n w_{nk}.
$$

由 [[正幂Beta和的极限：从右端点黎曼和到Beta积分]] 可知，$K_n\to \int_0^1 x^p(1-x)^q\,\mathrm{d}x=B(p+1,q+1)$，从而数列 $\{K_n\}$ 有界，不妨设 $K_n\le C$（$n\ge 1$）。将 $a_k=k^p(a+\varepsilon_k)$ 与 $b_{n+1-k}=(n+1-k)^q(b+\eta_{n+1-k})$ 代入归一化卷积和，展开得

$$
\frac{1}{n^{p+q+1}}\sum_{k=1}^n a_k b_{n+1-k}
=ab K_n + b E_n + a F_n + H_n, \tag{2}
$$

其中三个误差项分别为

$$
E_n=\sum_{k=1}^n w_{nk}\varepsilon_k,\qquad
F_n=\sum_{k=1}^n w_{nk}\eta_{n+1-k},\qquad
H_n=\sum_{k=1}^n w_{nk}\varepsilon_k\eta_{n+1-k}.
$$

> [!note]- Remark
> 拆出 $a_k=k^p(a+\varepsilon_k)$ 与 $b_j=j^q(b+\eta_j)$ 后，幂次增长因子 $k^p(n+1-k)^q$ 全部吸收到权重 $w_{nk}$ 中，待估计的只剩下两个趋零序列 $\{\varepsilon_k\}$、$\{\eta_j\}$。

**Step 2**　利用单列趋零与总权重有界控制线性误差 $E_n$ 与 $F_n$

先考察 $E_n$。对任意固定的指标 $k\ge 1$，因为 $1\le n+1-k\le n$ 且 $q\ge 0$，所以单列权重满足

$$
0\le w_{nk}=\frac{k^p(n+1-k)^q}{n^{p+q+1}}
\le \frac{k^p n^q}{n^{p+q+1}}
=\frac{k^p}{n^{p+1}}\longrightarrow 0 \qquad (n\to\infty). \tag{3}
$$

任给 $\varepsilon>0$，取正整数 $N$ 使得当 $k>N$ 时 $|\varepsilon_k|\le\varepsilon$。对 $n>N$ 将求和分为前 $N$ 项与尾部两段：

$$
|E_n|\le \sum_{k=1}^N w_{nk}|\varepsilon_k| + \varepsilon\sum_{k=N+1}^n w_{nk}
\le M\sum_{k=1}^N w_{nk} + \varepsilon K_n
\le M\sum_{k=1}^N w_{nk} + \varepsilon C.
$$

固定 $N$ 并令 $n\to\infty$，由 $(3)$ 可知有限和 $\sum_{k=1}^N w_{nk}\to 0$，于是

$$
\limsup_{n\to\infty}|E_n|\le \varepsilon C.
$$

由 $\varepsilon>0$ 的任意性即得 $E_n\to 0$。

对 $F_n$ 作倒序代换 $j=n+1-k$，则 $F_n=\sum_{j=1}^n \tilde{w}_{nj}\eta_j$，其中 $\tilde{w}_{nj}=\frac{(n+1-j)^p j^q}{n^{p+q+1}}$。对固定的 $j$，同样有

$$
0\le \tilde{w}_{nj}\le \frac{n^p j^q}{n^{p+q+1}}=\frac{j^q}{n^{q+1}}\longrightarrow 0 \qquad (n\to\infty),
$$

且总权重和仍为 $K_n\le C$。重复上述分段估计，即得 $F_n\to 0$。

> [!note]- Remark
> 此处只需用到权重非负、总权重有界以及固定位置权重趋零这三条性质，完全与 [[Toeplitz定理：趋集中的加权平均保持极限|Toeplitz 定理]] 的“头部逐项消去、尾部总权控制”结构一致。

**Step 3**　利用一致有界因子收口交叉误差 $H_n$ 并完成极限

对于双线性交叉项 $H_n$，利用 $|\eta_{n+1-k}|\le M$ 作逐项放缩：

$$
|H_n|\le \sum_{k=1}^n w_{nk}|\varepsilon_k|\,|\eta_{n+1-k}|
\le M\sum_{k=1}^n w_{nk}|\varepsilon_k|.
$$

由于 $|\varepsilon_k|\to 0$，将 Step 2 对 $E_n$ 的论证直接施于非负趋零数列 $\{|\varepsilon_k|\}$ 上，立即得到 $\sum_{k=1}^n w_{nk}|\varepsilon_k|\to 0$，从而 $H_n\to 0$。

回到分解式 $(2)$，结合 $ab K_n\to ab B(p+1,q+1)$ 与 $E_n,F_n,H_n\to 0$，最终证得极限 $(1)$ 成立。$\qquad\square$

> [!note]- Remark
> 交叉项 $H_n$ 的处理无需再拆分两端的尾部，只需将其中一个趋零因子放缩为常数上界 $M$，把双线性结构降回线性误差即可。

## 证明的直观思路

证明先把原序列改写为主项与相对误差之和，从而将归一化卷积和精确分解为“Beta 总权重主项 + 两个线性误差 + 一个交叉误差”。随后在非负且总和有界的权重阵列 $w_{nk}$ 下，借助固定列权重趋零把前 $N$ 项的有限误差抹平，再靠总权重上界 $C$ 控制尾部，由此一并消去三个误差项，只留下 $ab$ 乘以 Beta 积分。

## 复盘

- **归一化指数来源**：$p+q+1$ 中 $p+q$ 抵消乘积项 $k^p(n+1-k)^q$ 的尺度，额外的 $+1$ 对应 $n$ 项求和化为 Riemann 积分时的步长 $\frac{1}{n}$。
- **核心预算原则**：非负权重、总权重有界、固定列（或倒序固定列）权重趋零，足以同时控制两端的线性误差与交叉误差。
- **退化情形**：当 $p=q=0$ 时，权重退化为 $w_{nk}=1/n$，$(1)$ 恰好回到普通卷积平均 $\frac{1}{n}\sum_{k=1}^n a_k b_{n+1-k}\to ab$。

## 补充

### 特例退化与负指数范围：$p=q=0$ 与 $p,q>-1$

1. **普通卷积平均**：取 $p=q=0$，此时 $a_n\to a$，$b_n\to b$，$w_{nk}=1/n$，总权重 $K_n\equiv 1$，结论 $(1)$ 退化为 [[两端收敛序列的普通卷积平均：平移后化为零极限]] 中的经典结果 $\lim_{n\to\infty}\frac{1}{n}\sum_{k=1}^n a_k b_{n+1-k}=ab$。
2. **推广到 $p,q>-1$**：事实上条件 $p,q\ge 0$ 可放宽至 $p,q>-1$，此时 Beta 积分 $\int_0^1 x^p(1-x)^q\,\mathrm{d}x$ 作为反常积分仍收敛，且 [[正幂Beta和的极限：从右端点黎曼和到Beta积分]] 中已说明 $K_n\to B(p+1,q+1)$ 依然成立。不过当 $-1<q<0$ 时，$n+1-k\le n$ 不再保证 $(n+1-k)^q\le n^q$；此时对固定 $k$，当 $n\ge 2k$ 时有 $n+1-k\ge n/2$，从而

$$
0\le w_{nk}=\frac{k^p(n+1-k)^q}{n^{p+q+1}}\le \frac{k^p (n/2)^q}{n^{p+q+1}}=2^{-q}\frac{k^p}{n^{p+1}}\longrightarrow 0,
$$

因此 Step 2 中的固定列趋零估计对一切 $p,q>-1$ 依然有效。

### 典型算例：幂次渐近乘积与组合求和

若已知 $a_k=\sqrt{k^2+3k+1}$ 与 $b_j=\ln(1+e^{2j})$，则当 $k,j\to\infty$ 时有 $\frac{a_k}{k}\to 1$（$p=1,a=1$）与 $\frac{b_j}{j}\to 2$（$q=1,b=2$）。直接套用 $(1)$ 得

$$
\lim_{n\to\infty}\frac{1}{n^3}\sum_{k=1}^n \sqrt{k^2+3k+1}\,\ln\bigl(1+e^{2(n+1-k)}\bigr)
=1\cdot 2\int_0^1 x(1-x)\,\mathrm{d}x=2\cdot\frac{1}{6}=\frac{1}{3}.
$$

若直接展开根号与对数再求和会十分繁琐，而通过“剥离主幂次、合并进权重”只需辨认 $(p,q)$ 与极限系数 $(a,b)$ 即可瞬间算出。

## 高阶/现代视角

### 现代分析视角：弱收敛测度与 Mellin 卷积

在测度论视角下，将离散权重阵列 $w_{nk}$ 视为 $[0,1]$ 上的离散正测度

$$
\mu_n = \sum_{k=1}^n w_{nk}\,\delta_{k/n}.
$$

Riemann 和收敛到 Beta 积分意味着在弱*拓扑下 $\mu_n \Rightarrow x^p(1-x)^q\,\mathrm{d}x$。而固定列权重趋零与倒序固定列权重趋零，实质上等价于测度序列 $\{\mu_n\}$ 在端点 $0$ 与 $1$ 处没有原子质量集中（no concentration at the boundary endpoints），从而允许乘上只在有限个索引处偏离极限的扰动序列 $\varepsilon_k$ 与 $\eta_{n+1-k}$ 而不影响弱收敛极限。此外，在解析组合学中，序列 $\{a_n\},\{b_n\}$ 的普通生成函数 $A(z)=\sum a_n z^n$ 与 $B(z)=\sum b_n z^n$ 在奇点 $z=1$ 附近分别呈现 $(1-z)^{-p-1}$ 与 $(1-z)^{-q-1}$ 的奇性，其乘积 $A(z)B(z)$ 的奇性阶数为 $(1-z)^{-(p+q+2)}$，由 Darboux–Tauber 原理同样对应系数 $n^{p+q+1}B(p+1,q+1)$ 的渐近主项。

## 可提炼出的技术和思想

- [[Toeplitz定理：趋集中的加权平均保持极限]]：本节的误差控制直接复用“正权 + 总权有界 + 单列趋零”的 Toeplitz 核心架构。
- [[两个趋零序列的卷积：绝对可和尾项控制整体]]：对比有限总权重下趋零卷积与本节相对误差交叉项 $H_n$ 的处理方式。
- [[两端收敛序列的普通卷积平均：平移后化为零极限]]：对应本节 $p=q=0$ 的最简情形。
- [[正幂Beta和的极限：从右端点黎曼和到Beta积分]]：本节总权重 $K_n\to B(p+1,q+1)$ 的直接前提。
- [[Lp范数趋向最大值：积分与离散的统一机制]]：下一篇从幂次卷积转向高次幂平均集中到极大值的统一机制。

## 应用和例子

**练习**

计算极限：

$$
\lim_{n\to\infty}\frac{1}{n^4}\sum_{k=1}^n \sqrt{k^2+k}\,(n+1-k)^2.
$$

> [!question]- 提示
>
> 令 $a_k=\sqrt{k^2+k}$、$b_j=j^2$，分别确定增长指数 $p,q$ 与极限 $\lim_{k\to\infty}a_k/k^p$、$\lim_{j\to\infty}b_j/j^q$，再计算对应的 Beta 积分 $\int_0^1 x^p(1-x)^q\,\mathrm{d}x$。

> [!tip]- 答案
>
> $\dfrac{1}{12}$。
>
> 取 $p=1$、$q=2$，则 $p+q+1=4$。由
>
> $$
> \lim_{k\to\infty}\frac{\sqrt{k^2+k}}{k}=\lim_{k\to\infty}\sqrt{1+\frac{1}{k}}=1,\qquad
> \lim_{j\to\infty}\frac{j^2}{j^2}=1,
> $$
>
> 应用本节公式 $(1)$ 得
>
> $$
> \lim_{n\to\infty}\frac{1}{n^4}\sum_{k=1}^n \sqrt{k^2+k}\,(n+1-k)^2
> =1\cdot 1\cdot\int_0^1 x(1-x)^2\,\mathrm{d}x
> =\int_0^1(x-2x^2+x^3)\,\mathrm{d}x
> =\frac{1}{2}-\frac{2}{3}+\frac{1}{4}=\frac{1}{12}.
> $$

### 幂次归一化看不出的对数因子

设 $a_k=1/\ln k$（$k\ge2$）。由[[幂对数级数的部分和与尾和渐近|幂对数和式]]，$\sum_{k=2}^m a_k\sim m/\ln m$。在卷积和里，$k$ 与 $n-k$ 不会同时很小。取 $2\le k\le n/2$ 时，
$$
1\le\frac{\ln n}{\ln(n-k)}
\le\frac{\ln n}{\ln(n/2)}\longrightarrow1.
$$
由对称性，偶数 $n$ 的中项若算两次，只多出 $O(1/\ln^2 n)$，于是
$$
\sum_{k=2}^{n-2}\frac1{\ln k\,\ln(n-k)}
\sim\frac2{\ln n}\sum_{k=2}^{\lfloor n/2\rfloor}\frac1{\ln k}
\sim\frac{n}{\ln^2 n}.
$$
两端必须都从下标 $2$ 起算，$a_1$ 没有定义。

> [[00 渐近分析与求和总览|09 · 渐近分析与求和]]　›　[[00 渐近分析与求和总览#01 · 黎曼和、扰动与卷积渐近|黎曼和、扰动与卷积渐近]]　·　专题内顺序 **07 / 07**

---
[[正幂Beta和的极限：从右端点黎曼和到Beta积分|上一页]]　·　[[数学分析导读|数学分析导读]]
