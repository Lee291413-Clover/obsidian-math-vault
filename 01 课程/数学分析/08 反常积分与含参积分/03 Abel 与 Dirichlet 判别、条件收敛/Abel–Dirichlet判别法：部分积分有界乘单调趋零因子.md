---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 反常积分
  - 细讲
aliases:
  - Abel判别法
  - Dirichlet判别法
  - "04 Abel–Dirichlet判别法：部分积分有界乘单调趋零因子"
  - "42 Abel–Dirichlet判别法：部分积分有界乘单调趋零因子"
状态: 已精修
created: 2026-12-18
updated: 2026-12-19
理论块: 定积分理论
理论代码: I
块内顺序: 42
块内总数: 62
知识大类: "反常积分与含参积分"
大类序号: 8
专题: "Abel 与 Dirichlet 判别、条件收敛"
专题序号: 3
专题内顺序: 1
专题内总数: 6
顺序: 315
---

## theorem

设 $f,g$ 在任意有限区间 $[a,A]$ 上可积：
1. **Abel 判别法**：若 $\int_a^\infty f(x)\,dx$ 收敛，且 $g$ 在 $[a,\infty)$ 上单调有界（$|g(x)|\le M$），则 $\int_a^\infty f(x)g(x)\,dx$ 收敛。
2. **Dirichlet 判别法**：若部分积分 $F(A)=\int_a^A f(x)\,dx$ 在 $[a,\infty)$ 上一致有界（$|F(A)|\le M$），且 $g$ 在 $[a,\infty)$ 上单调趋于 $0$（$\lim_{x\to+\infty}g(x)=0$），则 $\int_a^\infty f(x)g(x)\,dx$ 收敛。

## 直观理解

取绝对值后，正负振荡的抵消就看不出来了。Abel 判别法利用的是 $\int f$ 的尾部已经很小，所以乘一个单调有界的权即可。Dirichlet 判别法只知道部分积分有界，因而还要让权趋于零。

## proof

**Step 1**　工具准备——积分第二中值定理

若 $g$ 在 $[u,v]$ 单调、$f$ 在 $[u,v]$ 可积，则存在 $\xi\in[u,v]$ 使得

$$
\int_u^v f(x)g(x)\,dx=g(u)\int_u^\xi f(x)\,dx+g(v)\int_\xi^v f(x)\,dx. \tag{1}
$$

（当 $g\in C^1$ 时，令 $F(t)=\int_u^t f(x)\,dx$，分部积分得 $\int_u^v fg=g(v)F(v)-\int_u^v F(x)g'(x)\,dx$，再对非负或非正权 $g'$ 用积分第一中值定理即可直接推出 (1)。）

> [!note]- Remark
> 积分第二中值定理只要求 $g$ **单调**（甚至允许 $g$ 有间断点），不要求 $g$ 可导；若在具体题目中 $g$ 本身光滑（如 $1/x$），直接分部积分通常更顺手。

**Step 2**　Abel 判别法——尾积分小乘单调有界

因 $\int_a^\infty f(x)\,dx$ 收敛，由 Cauchy 准则，任给 $\varepsilon>0$，存在 $T\ge a$ 使得对任意 $T<A_1<A_2$ 都有 $\left|\int_{A_1}^{A_2}f(x)\,dx\right|<\varepsilon$（从而对 $[A_1,A_2]$ 的任意子区间 $[A_1,\xi]$ 与 $[\xi,A_2]$ 亦然）。应用 (1) 得

$$
\left|\int_{A_1}^{A_2}f(x)g(x)\,dx\right|\le |g(A_1)|\left|\int_{A_1}^\xi f(x)\,dx\right|+|g(A_2)|\left|\int_\xi^{A_2}f(x)\,dx\right|\le 2M\varepsilon,
$$

故 $\int_a^\infty fg$ 满足 Cauchy 准则而收敛。

**Step 3**　Dirichlet 判别法——部分积分有界乘单调趋零

对任意 $a\le A_1<A_2$，将 (1) 改写为原函数 $F(A)=\int_a^A f(x)\,dx$ 的差：

$$
\int_{A_1}^{A_2}f(x)g(x)\,dx=g(A_1)\bigl(F(\xi)-F(A_1)\bigr)+g(A_2)\bigl(F(A_2)-F(\xi)\bigr).
$$

由 $|F|\le M$，两个括号的绝对值均不超过 $2M$，因此

$$
\left|\int_{A_1}^{A_2}f(x)g(x)\,dx\right|\le 2M|g(A_1)|+2M|g(A_2)|\longrightarrow0\qquad(A_1,A_2\to+\infty).
$$

由 Cauchy 准则即知 $\int_a^\infty fg$ 收敛。$\square$

> [!note]- Remark
> - **幂衰减振荡积分的临界**：对 $\int_a^\infty x^{-p}\sin x\,dx$（$a>0$），Dirichlet 判别法保证对一切 $p>0$ 收敛；但由 $|\sin x|\ge\sin^2 x=\frac{1-\cos 2x}{2}$ 可知，当 $0<p\le 1$ 时绝对值积分发散（仅条件收敛），只有 $p>1$ 时才绝对收敛。
> - **单调性不可替换为“有界且趋零”**：取 $f(x)=\sin x$ 与 $g(x)=\frac{1+\sin x}{\sqrt{x}}$（$x\ge 1$），$g$ 非负连续且趋于零但不单调；此时 $fg=\frac{\sin x}{\sqrt{x}}+\frac{\sin^2 x}{\sqrt{x}}$，第一项收敛而第二项发散，总积分发散。这证明了 $g$ 与 $f$ 的同频振荡会破坏正负抵消。

## 证明的直观思路

如果 $g$ 可微，分部积分 $\int_{A_1}^{A_2}fg = [Fg]_{A_1}^{A_2}-\int_{A_1}^{A_2}Fg'$ 已经清楚地揭示了本质：余项积分被 $|F|\le M$ 与 $\int_{A_1}^{A_2}|g'|=|g(A_2)-g(A_1)|$ 控制。积分第二中值定理的作用正是把这一分部积分技巧推广到**无需可微的一般单调函数**上。

## 复盘

Abel–Dirichlet 判别法是处理本章所有条件收敛问题的核心引擎：无论是 [[正切复合积分的条件收敛与 Taylor 余项]]、[[分母含振荡扰动：参数p以二分之一为临界值]] 还是 [[周期零均值因子的条件收敛判别]]，最终都将复杂分子剥离为“有界原函数的周期振荡 $\times$ 单调趋零因子”后由本节一锤定音。

## 推广

### 有界变差权与含参积分

单调性可以放宽为整个半轴上的总变差有限。此时 $g$ 可写成两个有界单调函数之差。Abel 判别法可分别用于这两项。Dirichlet 判别法仍须假设 $g(x)\to0$，可先从两个单调分量中各减去自己的极限，再分别应用判别法。

若 $g\in C^1$，有限总变差等价于 $\int_a^\infty |g'|<\infty$。例如 $g(x)=1/x+\sin x/x^2$ 在 $[1,\infty)$ 上不单调，但 $|g'(x)|\le Cx^{-2}$ 且 $g(x)\to0$，故 $\int_1^\infty g(x)\sin x\,dx$ 收敛。

对含参积分，设 $g(\cdot,t)$ 对每个参数都单调。Abel 情形要求 $\int_a^\infty f(x,t)\,dx$ 一致收敛，且 $g$ 对 $x,t$ 一致有界。Dirichlet 情形要求所有部分积分都以同一个 $M$ 为界，且 $g(A,t)$ 关于 $t$ 一致趋零。此时对 $A_2>A_1$ 有

$$
\left|\int_{A_1}^{A_2} f(x,t)g(x,t)\,dx\right|
\le 2M\bigl(|g(A_1,t)|+|g(A_2,t)|\bigr).
$$

[[Dirichlet 积分的 Laplace 参数法|Dirichlet 积分的参数法]]中撤去 $e^{-\varepsilon x}$ 时，正是这种与参数无关的尾部估计保证了极限交换。

## 高阶/现代视角

### 怎样把单调性放宽成有界变差

设 $F(x)=\int_a^x f(t)\,dt$ 满足 $|F|\le M$，$g$ 在半轴上有有限总变差并且 $g(x)\to0$。对 $a\le R<S$，分部积分得
$$
\int_R^S fg=F(S)g(S)-F(R)g(R)-\int_R^S F\,dg.
$$
最后一项是[[Riemann–Stieltjes 积分的振幅判据与跳跃点|Riemann–Stieltjes 积分]]。因 $F$ 连续、$g$ 有界变差，它的绝对值不超过 $M\operatorname{Var}_{[R,S]}g$。若 $f$ 只按局部 Lebesgue 可积理解，同一式可由 $F$ 的绝对连续性和 Stieltjes 测度换序得到。因此
$$
\left|\int_R^S fg\right|\le
M\left(2\sup_{x\ge R}|g(x)|+\operatorname{Var}_{[R,\infty)}g\right)\longrightarrow0.
$$
尾部变差趋零是因为 $\operatorname{Var}_{[a,R]}g$ 递增到有限总变差。$g$ 若局部绝对连续，$\int_a^\infty|g'|<\infty$ 就足以控制总变差。

还须单独检查边界值。取 $g=1$、$f(x)=\sin x$，则 $g'=0$，$F$ 也有界，但 $\int_a^\infty fg$ 发散。若 $F$ 自己有极限，边界乘积就只需 $g$ 有有限极限，这与 Abel 判别法的条件相符。

## 可提炼出的技术和思想

- [[Dirichlet 积分的 Laplace 参数法]]：不仅直接用本节证明收敛性，Step 3 的一致尾部界 $\left|\int_A^\infty\frac{e^{-\varepsilon x}\sin x}{x}\,dx\right|\le\frac{2}{A}$ 本质上就是 Dirichlet 判别法的定量版。
- [[正切复合积分的条件收敛与 Taylor 余项]] 与 [[分母含振荡扰动：参数p以二分之一为临界值]]：当直接套用 Dirichlet 失败（因为分母或复杂因子不单调）时，先用代数拆分或 Taylor 展开分离出标准单调因子，再回到本节收尾。

- [[分部求和法（Abel 变换）]]　将单调权的差分移到原函数的部分积分上，比较各段贡献时只需控制权的总变化。
- [[头尾分段与上极限截断法]]　判定反常积分时，先对任意有限尾段估计，再用与右端点无关的上界验证柯西准则。
- [[无穷积分尾部控制与对数尺度判别]]　单调权的总变化量由端点控制，振荡项只需有一致有界的部分积分。

## 注意

### 边界对照：四项条件缺一不可的反例

| 被破坏的条件 | 反例（$x\ge 1$） | 乘积 $fg$ 的积分行为 |
| --- | --- | --- |
| Dirichlet 中去掉 $g\to0$ | $f(x)=\sin x,\ g(x)=1+\frac1x$ | 积分发散（振动不减） |
| Dirichlet 中去掉 $g$ 单调 | $f(x)=\sin x,\ g(x)=\frac{\sin x}{x^{1/2}}$ | $\int\frac{\sin^2 x}{\sqrt{x}}\,dx=+\infty$（同频共振） |
| Dirichlet 中去掉 $F$ 有界 | $f(x)=1,\ g(x)=\frac1x$ | $\int\frac{dx}{x}=+\infty$ |
| Abel 中去掉 $g$ 有界 | $f(x)=\frac{\sin x}{x},\ g(x)=\ln x$ | $g$ 无界增长；虽本例仍收敛，取 $f=\frac{\sin x}{x},g=x$ 则发散 |

## 应用和例子

### 应用：快速判定含参振荡积分收敛域

考察 $\int_1^\infty \frac{\sin(x^\alpha)}{x^\beta}\,dx$（$\alpha>0,\ \beta\in\mathbb{R}$）：作换元 $u=x^\alpha$，化为 $\frac{1}{\alpha}\int_1^\infty u^{\frac{1-\beta}{\alpha}-1}\sin u\,du$。由 Dirichlet 判别法，只要指数严格小于 $0$ 即收敛，立得收敛门槛 $\beta>1-\alpha$（例如 Fresnel 积分 $\alpha=2,\beta=0$ 落在 $0>1-2=-1$ 内部，故收敛）。

反之，若 $\beta\le1-\alpha$，变换后的幂指数非负。在每个周期内选取 $\sin u\ge1/2$ 的等长区间，这些区间上的积分都不趋于零，违反 Cauchy 收敛准则。

**练习**

判断反常积分 $\int_1^\infty \frac{\sin x}{x}\arctan x\,dx$ 是否收敛，并说明理由。

> [!question]- 提示
> $\int_1^\infty\frac{\sin x}{x}\,dx$ 本身是否收敛？$\arctan x$ 的单调性与有界性如何？

> [!tip]- 答案
> **收敛。** 取 $f(x)=\frac{\sin x}{x}$ 与 $g(x)=\arctan x$。由 Dirichlet 判别法已知 $\int_1^\infty\frac{\sin x}{x}\,dx$ 收敛；又 $g(x)=\arctan x$ 在 $[1,\infty)$ 上单调递增且一致有界（$|\arctan x|<\frac{\pi}{2}$）。由 **Abel 判别法**直接得出 $\int_1^\infty \frac{\sin x}{x}\arctan x\,dx$ 收敛。

### 振荡积分的收敛与原函数的存在

设 $f(0)=0,\ f(x)=x^\alpha\sin(1/x)$（$x>0$）。令 $p=\alpha+2$。若存在一直到 $0$ 都以 $f$ 为导数的原函数 $F$，则
$$
F(x)-F(0)=\int_0^x f(t)\,dt=\int_{1/x}^{\infty}\frac{\sin u}{u^p}\,du.
$$
当 $p\le0$ 时，在 $[2k\pi+\pi/6,2k\pi+5\pi/6]$ 上积分不趋于零，违背 Cauchy 准则。当 $p>0$ 时分部积分，并在余项中再分部积分一次，
$$
\begin{aligned}
&\int_R^\infty u^{-p}\sin u\,du\\
&\quad =R^{-p}\cos R-p\int_R^\infty u^{-p-1}\cos u\,du\\
&\quad =R^{-p}\cos R+O(R^{-p-1}).
\end{aligned}
$$
最后一个积分的绝对值至多为 $2R^{-p-1}$。因此差商为 $x^{p-1}(\cos(1/x)+O(x))$，恰在 $\alpha>-1$ 时趋于零。必要性可沿 $1/x=2k\pi$ 检查。此时以积分本身为原函数即可。特别地，$\alpha=0$ 时积分在 $1/x=k\pi$ 处最终交替变号，在原点附近有无穷多个零点。

### 分部积分前先消去无穷远的边界项

设 $f\in C^1[0,\infty)$，$f(\infty)=0$，$\alpha>-1$，且 $\int_0^\infty t^{\alpha+1}f'(t)\,dt$ 收敛。仅从 $f\to0$ 不能断言 $x^{\alpha+1} f(x)\to0$。记
$$
\eta(x)=\sup_{y\ge x}\left|\int_x^y t^{\alpha+1}f'(t)\,dt\right|.
$$
由 Cauchy 准则，$\eta(x)\to0$。对 $t^{-\alpha-1}$ 用积分第二中值定理，或对上述部分积分作分部积分，得
$$
\left|\int_x^y f'(t)\,dt\right|\le x^{-\alpha-1}\eta(x).
$$
令 $y\to\infty$ 即得 $x^{\alpha+1}|f(x)|\le\eta(x)$。现在两端的边界项都消失，所以
$$
\int_0^\infty t^\alpha f(t)\,dt
=-\frac1{\alpha+1}\int_0^\infty t^{\alpha+1}f'(t)\,dt .
$$

### 一列越来越短的积分

令 $I_n=\int_0^{1/n}\sin(x^\alpha)/(1+x)\,dx$。若 $\alpha>0$，$|I_n|\le n^{-1-\alpha}/(1+\alpha)$。若 $\alpha=0$，$I_n=(\sin1)\ln(1+1/n)$，级数发散。

若 $\alpha=-p<0$，直接估计被积函数的绝对值只得 $1/n$。令 $u=x^{-p}$，则
$$
I_n=\frac1p\int_{n^p}^\infty\frac{\sin u}{u^{1+1/p}+u}\,du.
$$
因权重递减到零，且 $\left|\int_{n^p}^t\sin u\,du\right|\le2$，得 $|I_n|\le2/[p(n^{p+1}+n^p)]$。故 $\sum I_n$ 在 $\alpha\ne0$ 时均绝对收敛。

> [[00 反常积分与含参积分总览|08 · 反常积分与含参积分]]　›　[[00 反常积分与含参积分总览#03 · Abel 与 Dirichlet 判别、条件收敛|Abel 与 Dirichlet 判别、条件收敛]]　·　专题内顺序 **01 / 06**

---
[[数学分析导读|数学分析导读]]　·　[[积分第二中值定理的应用：反常积分的Dirichlet与Abel判别法|下一页]]
