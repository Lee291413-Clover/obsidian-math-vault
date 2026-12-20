---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
aliases:
  - Riemann-Lebesgue引理
  - L1函数的Fourier系数趋零
  - "16 Riemann–Lebesgue引理：绝对可积函数的振荡积分趋零"
  - "25 Riemann–Lebesgue引理：绝对可积函数的振荡积分趋零"
理论块: 渐近分析理论
理论代码: A
块内顺序: 25
块内总数: 45
知识大类: "渐近分析与求和"
大类序号: 9
专题: "振荡积分与周期平均"
专题序号: 7
专题内顺序: 1
专题内总数: 5
---

## 命题

设 $f\in R[a,b]$，则在高频极限 $\lambda\to+\infty$ 下，其正弦与余弦振荡积分均趋于零：

$$
\lim_{\lambda\to+\infty}\int_a^b f(x)\sin(\lambda x)\,\mathrm{d}x=0,
\qquad
\lim_{\lambda\to+\infty}\int_a^b f(x)\cos(\lambda x)\,\mathrm{d}x=0. \tag{1}
$$

若 $f$ 在 $[a,+\infty)$ 上绝对反常可积，即 $\int_a^\infty|f(x)|\,\mathrm{d}x<\infty$（且在任意有限区间 $[a,A]$ 上 Riemann 可积），则上述结论同样成立：

$$
\lim_{\lambda\to+\infty}\int_a^\infty f(x)\sin(\lambda x)\,\mathrm{d}x=0,
\qquad
\lim_{\lambda\to+\infty}\int_a^\infty f(x)\cos(\lambda x)\,\mathrm{d}x=0.
$$

在实分析的 $L^1(\mathbb{R})$ 框架下，这等价于复指数形式 $\displaystyle\lim_{|\xi|\to\infty}\int_{\mathbb{R}}f(x)e^{-i\xi x}\,\mathrm{d}x=0$。

## 直观理解

当频率 $\lambda$ 极大时，$\sin(\lambda x)$ 与 $\cos(\lambda x)$ 在长度仅为 $\frac{2\pi}{\lambda}$ 的极短区间内就完成一次正负交替。只要振幅 $f(x)$ 在这种微尺度上变化缓慢，相邻正半周与负半周上的积分就会以几乎相等的权重相互抵消。

然而，一般的 Riemann 可积函数（或 $L^1$ 函数）未必光滑，甚至可能存在大量不连续点。**绝对可积性**恰好提供了跨越光滑性限制的桥梁：它允许我们在 $L^1$ 范数意义下用分段常值的阶梯函数任意逼近 $f$。一旦把 $f$ 换成阶梯函数，每个小区间上的振荡积分就可以直接显式算出并受到 $O(1/\lambda)$ 的控制，从而把任意可积函数的宏观抵消归结为常值函数的半周期相消。

![[07 数学插图/数学分析专题/数析-09-03 高频振荡中相邻半周的抵消.svg]]

## 证明

### Step 1：有限区间上用阶梯函数作 $L^1$ 逼近

设 $f\in R[a,b]$，任给 $\varepsilon>0$。由 Riemann 可积函数的阶梯函数逼近性质（例如直接取 Darboux 下和对应的阶梯函数，使上下和之差小于 $\varepsilon$），存在分划 $a=x_0<x_1<\dots<x_m=b$ 以及阶梯函数 $\varphi(x)=c_j$（$x\in(x_{j-1},x_j)$），使得

$$
\int_a^b |f(x)-\varphi(x)|\,\mathrm{d}x < \varepsilon. \tag{2}
$$

> [!note]- Remark
> 此处仅用到了积分差 $\int_a^b|f-\varphi|\,\mathrm{d}x<\varepsilon$ 这一平均误差控制，而不要求 $\varphi$ 一致逼近 $f$；这正是即使 $f$ 有跳跃间断或密集振荡点时引理依然成立的原因。

### Step 2：阶梯函数的显式振荡抵消与收口

利用三角不等式将原积分拆分为逼近误差与阶梯函数振荡项之和：

$$
\left|\int_a^b f(x)\sin(\lambda x)\,\mathrm{d}x\right|
\le \int_a^b |f(x)-\varphi(x)|\,\mathrm{d}x + \left|\sum_{j=1}^m c_j\int_{x_{j-1}}^{x_j}\sin(\lambda x)\,\mathrm{d}x\right|. \tag{3}
$$

由 $(2)$，右侧第一项严格小于 $\varepsilon$。对第二项中的每个子区间直接积分，并利用 $|\cos u|\le 1$，可得

$$
\left|\sum_{j=1}^m c_j\int_{x_{j-1}}^{x_j}\sin(\lambda x)\,\mathrm{d}x\right|
=\left|\sum_{j=1}^m c_j\frac{\cos(\lambda x_{j-1})-\cos(\lambda x_j)}{\lambda}\right|
\le \frac{2}{\lambda}\sum_{j=1}^m |c_j| \longrightarrow 0 \qquad (\lambda\to+\infty).
$$

固定 $\varepsilon$ 并对 $\lambda\to+\infty$ 取上极限，得

$$
\limsup_{\lambda\to+\infty}\left|\int_a^b f(x)\sin(\lambda x)\,\mathrm{d}x\right|\le \varepsilon.
$$

由 $\varepsilon>0$ 的任意性即得极限为 $0$。将 $\sin(\lambda x)$ 换为 $\cos(\lambda x)$ 时，原函数变为 $\frac{\sin(\lambda x)}{\lambda}$，其余估计完全平行。

> [!note]- Remark
> 上界 $\frac{2}{\lambda}\sum_{j=1}^m |c_j|$ 依赖于所选阶梯函数 $\varphi$（从而依赖于 $\varepsilon$）。因此证明必须先固定 $\varepsilon$ 让 $\lambda\to+\infty$，再令 $\varepsilon\downarrow 0$，这说明对一般的 $f\in R[a,b]$ 并不能直接得到一致的 $O(1/\lambda)$ 衰减速率。

### Step 3：推广到无穷区间上的绝对反常可积函数

若在 $[a,+\infty)$ 上满足 $\int_a^\infty |f(x)|\,\mathrm{d}x<\infty$，任给 $\varepsilon>0$，由反常积分收敛性可选取充分大的 $A>a$，使得尾部绝对积分满足 $\int_A^\infty |f(x)|\,\mathrm{d}x<\varepsilon$。于是对任意 $\lambda>0$，有

$$
\left|\int_a^\infty f(x)\sin(\lambda x)\,\mathrm{d}x\right|
\le \left|\int_a^A f(x)\sin(\lambda x)\,\mathrm{d}x\right| + \int_A^\infty |f(x)|\,\mathrm{d}x
< \left|\int_a^A f(x)\sin(\lambda x)\,\mathrm{d}x\right| + \varepsilon.
$$

由 Step 1–2，有限区间 $[a,A]$ 上的振荡积分当 $\lambda\to+\infty$ 时趋于 $0$，故

$$
\limsup_{\lambda\to+\infty}\left|\int_a^\infty f(x)\sin(\lambda x)\,\mathrm{d}x\right|\le \varepsilon.
$$

再由 $\varepsilon>0$ 任意性，结论对无穷区间亦成立；余弦情形同理。$\qquad\square$

> [!note]- Remark
> 无穷区间推广的关键在于 $|\sin(\lambda x)|\le 1$ 配合 $\int_A^\infty|f(x)|\,\mathrm{d}x<\varepsilon$ 能够提供**关于 $\lambda$ 一致**的尾部控制。若只有条件收敛，尾部无法脱离 $\lambda$ 一致压小。

## 证明的直观思路

整个证明采用“逼近—抵消—截断”三步策略：在有限区间上先用 $L^1$ 意义下的阶梯函数 $\varphi$ 替换 $f$，付出小于 $\varepsilon$ 的代价；阶梯函数在各分段上显式积分后自带 $1/\lambda$ 因子，随 $\lambda\to+\infty$ 自动归零；到了无穷区间，则先利用绝对可积性把远端 $[A,+\infty)$ 截断在 $\varepsilon$ 以内，再把有限区间部分交给前两步处理。

## 复盘

- **核心机制**：高频振荡本身负责产生 $1/\lambda$ 的抵消因子，而可积性负责提供与 $\lambda$ 无关的 $L^1$ 逼近或尾部截断。
- **逼近顺序**：必须先固定误差 $\varepsilon$ 确定阶梯函数和截断点 $A$，再取 $\lambda\to+\infty$，最后令 $\varepsilon\downarrow 0$。
- **衰减速率**：对一般 $L^1$ 或 $R[a,b]$ 函数，收敛速率可以任意慢；只有当 $f$ 具备额外正则性（如 $C^1$ 或有界变差）时，才能获得定量的 $O(1/\lambda)$ 速率。

## 补充

### 定量速率：$C^1$ 函数的分部积分

当 $f\in C^1[a,b]$ 时，无需阶梯函数逼近，直接分部积分即可把 $1/\lambda$ 因子提取出来：

$$
\int_a^b f(x)\sin(\lambda x)\,\mathrm{d}x
=\left[-\frac{f(x)\cos(\lambda x)}{\lambda}\right]_a^b + \frac{1}{\lambda}\int_a^b f'(x)\cos(\lambda x)\,\mathrm{d}x
=O\!\left(\frac{1}{\lambda}\right).
$$

更一般地，只要 $f$ 在 $[a,b]$ 上有界变差（$f\in BV[a,b]$），同样成立 $O(1/\lambda)$ 估计。但若 $f$ 仅连续或仅 $L^1$，则可能存在衰减任意慢的构造，Riemann–Lebesgue 引理本身只保证极限为 $0$。

### 常见误区：条件收敛反常积分与非绝对可积函数

在无穷区间上，**绝对可积性**不能随意放宽为条件收敛。若仅知道反常积分 $\int_a^\infty f(x)\,\mathrm{d}x$ 条件收敛，一般不能推得 $\int_a^\infty f(x)\sin(\lambda x)\,\mathrm{d}x\to 0$。例如函数

$$
f(x)=\frac{\sin x}{x} \qquad (x\ge 1)
$$

在 $[1,+\infty)$ 上条件收敛但不绝对可积；此时直接套用 Riemann–Lebesgue 引理是无效的，需要借助 Dirichlet 判别法或分部积分单独分析（事实上对 $f(x)=\frac{\sin x}{x}$，当 $\lambda\to+\infty$ 时可由分部积分或变量替换验证其极限，而若取 $f(x)=\frac{\sin(\lambda_0 x)}{x}$ 或振荡叠加函数则可能出现共振与失控）。

### 现代分析视角：$C_c^1(\mathbb{R})$ 稠密性与 Fourier 变换

在 Lebesgue 积分框架下，紧支集连续可微函数空间 $C_c^1(\mathbb{R})$ 在 $L^1(\mathbb{R})$ 中稠密。对任意 $f\in L^1(\mathbb{R})$，取 $\varphi\in C_c^1(\mathbb{R})$ 使 $\|f-\varphi\|_{L^1}<\varepsilon$，再对 $\varphi$ 分部积分得 $\hat{\varphi}(\xi)=O(1/|\xi|)$，即证明了 Fourier 变换 $\hat{f}(\xi)=\int_{\mathbb{R}}f(x)e^{-i\xi x}\,\mathrm{d}x$ 属于无穷远趋零的连续函数空间 $C_0(\mathbb{R})$。这一结论是 Fourier 分析与分布理论中最基础的正则性定理之一。

### 联系

- [[振幅在峰值处消失：二次零点迫使额外缩放]]：对比核局部集中与高频振荡抵消这两种截然不同的积分渐近机制。
- [[快速周期调制的平均：非零频率被平均掉]]：将 $\sin(\lambda x),\cos(\lambda x)$ 的零均值振荡推广到任意周期函数 $g(\lambda x)$，得到 Fejér 平均引理。
- [[Dirichlet积分：Laplace正则化与分部积分尾项]]：在非绝对可积函数 $\frac{\sin x}{x}$ 的反常积分计算中，结合分部积分与局部振荡估计处理尾项。

## 自检

利用 Riemann–Lebesgue 引理计算极限：

$$
\lim_{\lambda\to+\infty}\int_0^1 \frac{\cos^2(\lambda x)}{1+x^2}\,\mathrm{d}x.
$$

> [!question]- 提示
> 利用倍角公式将 $\cos^2(\lambda x)$ 拆成常数均值项与高频振荡项 $\cos(2\lambda x)$ 之和，再对振荡部分应用 Riemann–Lebesgue 引理。

> [!tip]- 答案
> $\dfrac{\pi}{8}$。
>
> 由 $\cos^2(\lambda x)=\dfrac{1+\cos(2\lambda x)}{2}$，可将积分拆为
>
> $$
> \int_0^1 \frac{\cos^2(\lambda x)}{1+x^2}\,\mathrm{d}x = \frac{1}{2}\int_0^1 \frac{\mathrm{d}x}{1+x^2} + \frac{1}{2}\int_0^1 \frac{\cos(2\lambda x)}{1+x^2}\,\mathrm{d}x.
> $$
>
> 第一项恒为 $\dfrac{1}{2}\arctan 1 = \dfrac{\pi}{8}$；第二项中 $\dfrac{1}{1+x^2}\in R[0,1]$，由 Riemann–Lebesgue 引理当 $\lambda\to+\infty$（从而 $2\lambda\to+\infty$）时趋于 $0$，故原极限为 $\dfrac{\pi}{8}$。

---

> **知识大类**　[[00 渐近分析与求和总览|09 · 渐近分析与求和]]
> **所属专题**　[[00 渐近分析与求和总览#07 · 振荡积分与周期平均|振荡积分与周期平均]]　·　专题内顺序 **01 / 05**
> **专题路线**　上一篇：—　｜　下一篇：[[快速周期调制的平均：非零频率被平均掉|02 · 快速周期调制的平均：非零频率被平均掉]]　｜　[[数学分析导读|返回专题地图]]
