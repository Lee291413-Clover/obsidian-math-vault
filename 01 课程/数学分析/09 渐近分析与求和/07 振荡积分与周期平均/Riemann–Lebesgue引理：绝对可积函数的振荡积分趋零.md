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
专题内总数: 9
顺序: 400
---

## lemma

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

## proof

**Step 1**　有限区间上用阶梯函数作 $L^1$ 逼近

设 $f\in R[a,b]$，任给 $\varepsilon>0$。由 Riemann 可积函数的阶梯函数逼近性质（例如直接取 Darboux 下和对应的阶梯函数，使上下和之差小于 $\varepsilon$），存在分划 $a=x_0<x_1<\dots<x_m=b$ 以及阶梯函数 $\varphi(x)=c_j$（$x\in(x_{j-1},x_j)$），使得

$$
\int_a^b |f(x)-\varphi(x)|\,\mathrm{d}x < \varepsilon. \tag{2}
$$

> [!note]- Remark
> 此处仅用到了积分差 $\int_a^b|f-\varphi|\,\mathrm{d}x<\varepsilon$ 这一平均误差控制，而不要求 $\varphi$ 一致逼近 $f$；这正是即使 $f$ 有跳跃间断或密集振荡点时引理依然成立的原因。

**Step 2**　阶梯函数的显式振荡抵消与收口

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

**Step 3**　推广到无穷区间上的绝对反常可积函数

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

振幅在端点带可积的代数奇性时，[[两端幂奇性的 Fourier 积分渐近展开|端点展开]]能进一步确定衰减的幂次及相位。

绝对可积性保证变换在高频趋零，[[平方可积函数的 Fourier 变换与正算子的可逆性|Plancherel 定理]]改用平方积分定义变换并保持总能量。

[[Fourier 级数的 Dini 判别与局部化原理|Fourier 级数的局部化]]先消去 Dirichlet 核在原点的奇性，再对剩余振幅使用振荡积分趋零。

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

## 推广

### 从抵消中保留衰减阶

对有界变差函数，令 $H(x)=\int_a^x e^{i\lambda t}dt$，则 $|H|\le2/|\lambda|$。由[[53 有界变差的分部积分|有界变差分部积分]]，
$$
\left|\int_a^b f(x)e^{i\lambda x}dx\right|
\le\frac{2}{|\lambda|}(|f(b)|+\operatorname{Var}_{[a,b]}f).
$$
若 $f$ 是 $2\pi$ 周期函数，$I_n=\int_{-\pi}^\pi f(x)e^{inx}dx$，平移半个振荡周期得
$$
2I_n=\int_{-\pi}^\pi [f(x)-f(x+\pi/n)]e^{inx}dx .
$$
所以 $\alpha$ 阶 Hölder 连续时 $|I_n|\le \pi L(\pi/n)^\alpha$，其中 $L$ 为 Hölder 常数。

### 从半周期比较到低频极限

若 $F$ 在 $[0,\infty)$ 非负递减到零，$S(s)=\int_0^\infty F(t)\sin(st)\,dt$（$s>0$），每段半周期的绝对积分递减到零，故偶数段部分和为下界、奇数段部分和为上界。尤其
$$
0\le \int_0^{2\pi/s}F(t)\sin(st)\,dt\le S(s)\le \int_0^{\pi/s}F(t)\sin(st)\,dt .
$$
上限按半周期数决定，不能把 $\pi/s$ 随意改成 $\pi$。例如 $s=2$，$F=e^{-t}$，前两段给的是严格下界。

若 $S(1/n)\to0$，将前两段配对，仅保留 $[0,1]$ 上的换元变量 $u=t/n$，得
$$
\begin{aligned}
S(1/n)&\ge n\int_0^1[F(nu)-F(nu+n\pi)]\sin u\,du\\
&\ge (1-\cos1)n[F(n)-F(2n)] .
\end{aligned}
$$
若 $k\ge n$ 时 $k[F(k)-F(2k)]\le\varepsilon$，对 $k=2^jn$ 作望远镜求和得 $nF(n)\le2\varepsilon$，由单调性 $tF(t)\to0$。反过来，用上面的首段上界及 $\sin(st)\le st$ 得 $S(s)\le s\int_0^{\pi/s}tF(t)\,dt\to0$（$s\downarrow0$）。

对于下凸函数 $f$，令 $h(x)=f(x)+f(-x)$。在 $[0,\pi]$ 上 $h$ 非减下凸，先将端点取为内侧极限，不影响积分。由[[凸函数在紧子区间上的 Lipschitz 估计|凸函数的绝对连续性]]，$h'$ 几乎处处等于一个非负非减函数。分部积分并令 $t=\pi-x$，
$$
\int_{-\pi}^\pi f(x)\cos(nx)\,dx
=\frac{(-1)^n}{n}\int_0^\pi h'(\pi-t)\sin(nt)\,dt .
$$
右侧积分按半周期两两配对非负，剩下的单段若有也是正半波，故偶数阶非负，奇数阶非正。

### 紧参数族

若 $h$ 在 $[0,1]\times K$ 上连续，$K$ 是紧度量空间，则
$$
\sup_{s\in K}\left|\int_0^1 h(t,s)\sin(\lambda t)\,dt\right|\to0 .
$$
由一致连续性可选有限个 $s_j$，使每个 $h(\cdot,s)$ 都与某个 $h(\cdot,s_j)$ 一致相差小于 $\varepsilon$。两积分相差至多 $\varepsilon$。再把有限个 $s_j$ 所需的频率下界取最大值即可。若允许振幅随频率取为 $\sin(\lambda t)$，积分会趋于 $1/2$。一致有界本身不能代替上述有限逼近。

## 高阶/现代视角

### 现代分析视角：$C_c^1(\mathbb{R})$ 稠密性与 Fourier 变换

在 Lebesgue 积分框架下，紧支集连续可微函数空间 $C_c^1(\mathbb{R})$ 在 $L^1(\mathbb{R})$ 中稠密。对任意 $f\in L^1(\mathbb{R})$，取 $\varphi\in C_c^1(\mathbb{R})$ 使 $\|f-\varphi\|_{L^1}<\varepsilon$，再对 $\varphi$ 分部积分得 $\hat{\varphi}(\xi)=O(1/|\xi|)$，即证明了 Fourier 变换 $\hat{f}(\xi)=\int_{\mathbb{R}}f(x)e^{-i\xi x}\,\mathrm{d}x$ 属于无穷远趋零的连续函数空间 $C_0(\mathbb{R})$。这一结论是 Fourier 分析与分布理论中最基础的正则性定理之一。

## 可提炼出的技术和思想

- [[振幅在峰值处消失：二次零点迫使额外缩放]]：对比核局部集中与高频振荡抵消这两种截然不同的积分渐近机制。
- [[快速周期调制的平均：非零频率被平均掉]]：将 $\sin(\lambda x),\cos(\lambda x)$ 的零均值振荡推广到任意周期函数 $g(\lambda x)$，得到 Fejér 平均引理。
- [[Dirichlet积分：Laplace正则化与分部积分尾项]]：在非绝对可积函数 $\frac{\sin x}{x}$ 的反常积分计算中，结合分部积分与局部振荡估计处理尾项。
- 要分清[[逐点检验与一致检验|固定检验函数和随频率变化的检验函数]]。若在有界集 $E$ 上有逐点极限 $g$，就能用固定的 $g\mathbf1_E$ 去检验。改用随 $k$ 变化的 $\sin(\lambda_k x)\mathbf1_E$ 时，不能直接套引理，得先把平方拆成常数和倍频余弦。矛盾来自这两个积分本应有同一极限。

## 应用和例子

**练习**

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

### 倍频方程

设 $f\in C^1(\mathbb R)$ 为周期一的函数，且 $f(x)+f(x+1/2)=f(2x)$。令 $c_j=\int_0^1 f(x)e^{-2\pi ijx}dx$，取两端第 $2j$ 个系数。左边平移因子为 $e^{2\pi ij}=1$，右边换元 $u=2x$，得
$$
2c_{2j}=\tfrac12\int_0^2 f(u)e^{-2\pi iju}\,du=c_j,\qquad c_0=0 .
$$
对 $j\ne0$，由分部积分和振荡积分趋零，
$$
2\pi i j c_j=2\pi i(2^m j)c_{2^mj}
=\int_0^1 f'(x)e^{-2\pi i\,2^m jx}\,dx\to0\quad(m\to\infty).
$$
故所有频率的系数都为零。由[[60 复函数代数的 Stone–Weierstrass 定理|三角多项式的稠密性]]，用三角多项式一致逼近 $\bar f$，得到 $\int|f|^2=0$。

### 反复求导后的符号

设 $f\in C^\infty[0,\pi]$，每个 $g_j=(-1)^jf^{(2j)}$ 都非负且两端为零。记 $b_k=\int_0^\pi f\sin(kx)$。逐次分部积分给出 $k^{2j}b_k=\int_0^\pi g_j\sin(kx)$。由正弦加法公式归纳有 $|\sin(kx)|\le k\sin x$，所以
$$
k^{2j}|b_k|\le k\int_0^\pi g_j\sin x=k b_1 .
$$
令 $j\to\infty$ 得 $b_k=0$（$k\ge2$）。作奇延拓后由同一稠密性知 $f=(2b_1/\pi)\sin x$。系数非负，只有排除零函数后才严格为正。

### 能否预先选一列频率，使正弦在正测度集上收敛

设 $\lambda_k\to+\infty$。在每个有界区间上，$\sin(\lambda_k x)$ 的收敛点组成可测集 $E$，因为 Cauchy 条件只有可数次交并。令极限为 $g$。由控制收敛及[[43 L1 函数的 Fourier 变换与 Riemann–Lebesgue 引理|绝对可积函数的 Fourier 变换在无穷远趋零]]，
$$
\int_E g^2=\lim_k\int_Eg(x)\sin(\lambda_kx)\,dx=0 .
$$
可是对平方直接过极限又有
$$
\int_Eg^2=\lim_k\int_E\frac{1-\cos(2\lambda_kx)}2\,dx=\frac{|E|}2 .
$$
故 $|E|=0$。以可数个有界区间覆盖实轴，得到全实轴上的结论。这里频率只需趋于无穷。若已先选定一个点再为它挑子列，有界数列总能抽出收敛子列，两个选择的次序不能互换。

> [[00 渐近分析与求和总览|09 · 渐近分析与求和]]　›　[[00 渐近分析与求和总览#07 · 振荡积分与周期平均|振荡积分与周期平均]]　·　专题内顺序 **01 / 09**

---
[[数学分析导读|数学分析导读]]　·　[[两端幂奇性的 Fourier 积分渐近展开|下一页]]
