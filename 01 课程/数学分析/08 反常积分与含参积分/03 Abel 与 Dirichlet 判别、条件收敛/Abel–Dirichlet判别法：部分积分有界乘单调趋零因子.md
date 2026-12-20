---
tags:
  - math
  - 数学分析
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
---

## 命题

设 $f,g$ 在任意有限区间 $[a,A]$ 上可积：
1. **Abel 判别法**：若 $\int_a^\infty f(x)\,dx$ 收敛，且 $g$ 在 $[a,\infty)$ 上单调有界（$|g(x)|\le M$），则 $\int_a^\infty f(x)g(x)\,dx$ 收敛。
2. **Dirichlet 判别法**：若部分积分 $F(A)=\int_a^A f(x)\,dx$ 在 $[a,\infty)$ 上一致有界（$|F(A)|\le M$），且 $g$ 在 $[a,\infty)$ 上单调趋于 $0$（$\lim_{x\to+\infty}g(x)=0$），则 $\int_a^\infty f(x)g(x)\,dx$ 收敛。

## 直观理解：

处理振荡乘积 $\int_a^\infty f(x)g(x)\,dx$ 时，直接取绝对值 $\int|fg|$ 往往失效——只要衰减慢于 $1/x$，正负抵消的信息就会在取绝对值时被彻底抹掉。Abel 与 Dirichlet 判别法揭示了一种**不丢失振荡抵消的降维机制**：只要权函数 $g$ 单调，积分第二中值定理就能把 $g$ 从积分号内部“抽离”到区间两端点，从而把乘积积分的 Cauchy 尾部拆成“端点值 $\times$ 原函数区间积分”的乘积。

两者的分工极为对称：**Abel** 要求 $f$ 自身尾部足够小（收敛），因而只需 $g$ 有界；**Dirichlet** 把 $f$ 放宽到仅需“来回振荡而不跑远”（部分积分一致有界），代价则是要求 $g$ 在无穷远处衰减到零来抑制这种振荡。

## 证明

### Step 1：工具准备——积分第二中值定理

若 $g$ 在 $[u,v]$ 单调、$f$ 在 $[u,v]$ 可积，则存在 $\xi\in[u,v]$ 使得

$$
\int_u^v f(x)g(x)\,dx=g(u)\int_u^\xi f(x)\,dx+g(v)\int_\xi^v f(x)\,dx. \tag{1}
$$

（当 $g\in C^1$ 时，令 $F(t)=\int_u^t f(x)\,dx$，分部积分得 $\int_u^v fg=g(v)F(v)-\int_u^v F(x)g'(x)\,dx$，再对非负或非正权 $g'$ 用积分第一中值定理即可直接推出 (1)。）

> [!note]- Remark
> 积分第二中值定理只要求 $g$ **单调**（甚至允许 $g$ 有间断点），不要求 $g$ 可导；若在具体题目中 $g$ 本身光滑（如 $1/x$），直接分部积分通常更顺手。

### Step 2：Abel 判别法——尾积分小乘单调有界

因 $\int_a^\infty f(x)\,dx$ 收敛，由 Cauchy 准则，任给 $\varepsilon>0$，存在 $T\ge a$ 使得对任意 $T<A_1<A_2$ 都有 $\left|\int_{A_1}^{A_2}f(x)\,dx\right|<\varepsilon$（从而对 $[A_1,A_2]$ 的任意子区间 $[A_1,\xi]$ 与 $[\xi,A_2]$ 亦然）。应用 (1) 得

$$
\left|\int_{A_1}^{A_2}f(x)g(x)\,dx\right|\le |g(A_1)|\left|\int_{A_1}^\xi f(x)\,dx\right|+|g(A_2)|\left|\int_\xi^{A_2}f(x)\,dx\right|\le 2M\varepsilon,
$$

故 $\int_a^\infty fg$ 满足 Cauchy 准则而收敛。

### Step 3：Dirichlet 判别法——部分积分有界乘单调趋零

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

Abel–Dirichlet 判别法是处理本章所有条件收敛问题的核心引擎：无论是 [[泰勒展开到绝对可积阶：三次正切余项保住条件收敛]]、[[分母含振荡扰动：参数p以二分之一为临界值]] 还是 [[周期零均值因子的条件收敛：以指数三角复合为分子除以x]]，最终都将复杂分子剥离为“有界原函数的周期振荡 $\times$ 单调趋零因子”后由本节一锤定音。

## 补充

### 推广：有界变差函数（Du Bois–Reymond 判别法）与含参一致收敛

1. **用有界变差替代单调性**：其实证明中真正用到 $g$ 的地方，只是分部积分余项中的全变差 $\int_{A_1}^{A_2}|dg(x)|$ 有限。因此只要 $g$ 在 $[a,\infty)$ 上**有界变差**（即能写成两个单调函数之差，或当 $g\in C^1$ 时 $\int_a^\infty|g'(x)|\,dx<\infty$），Abel 与 Dirichlet 判别法依然成立！例如 $g(x)=\frac{1}{x}+\frac{\sin x}{x^2}$ 并不单调，但 $|g'(x)|\le Cx^{-2}$ 可积，因此 $\int_1^\infty g(x)\sin x\,dx$ 仍可由广义 Dirichlet 判别法直接判敛。
2. **含参反常积分的一致收敛**：将 $f(x),g(x)$ 推广为 $f(x,t),g(x,t)$（$t\in E$），上述证明中的尾部上界 $2M|g(A_1,t)|+2M|g(A_2,t)|$ 直接给出**含参积分的 Abel–Dirichlet 一致收敛判别法**（详见第 24 章 02 节撤去阻尼因子 $e^{-\varepsilon x}$ 的一致尾部估计）。

### 边界对照：四项条件缺一不可的反例

| 被破坏的条件 | 反例（$x\ge 1$） | 乘积 $fg$ 的积分行为 |
| --- | --- | --- |
| Dirichlet 中去掉 $g\to0$ | $f(x)=\sin x,\ g(x)=1+\frac1x$ | 积分发散（振动不减） |
| Dirichlet 中去掉 $g$ 单调 | $f(x)=\sin x,\ g(x)=\frac{\sin x}{x^{1/2}}$ | $\int\frac{\sin^2 x}{\sqrt{x}}\,dx=+\infty$（同频共振） |
| Dirichlet 中去掉 $F$ 有界 | $f(x)=1,\ g(x)=\frac1x$ | $\int\frac{dx}{x}=+\infty$ |
| Abel 中去掉 $g$ 有界 | $f(x)=\frac{\sin x}{x},\ g(x)=\ln x$ | $g$ 无界增长；虽本例仍收敛，取 $f=\frac{\sin x}{x},g=x$ 则发散 |

### 高阶视角：乘子理论与分部积分（Summation by Parts）的连续化

离散级数中的 Abel 变换（分部求和）与积分中的分部积分完全同构：它们都把两个序列/函数之一替换为“差分/导数”（要求变差小），另一个替换为“部分和/原函数”（要求有界）。在调和分析中，满足 $\int|g'|<\infty$ 的函数 $g$ 正属于全变差空间 $BV([a,\infty))$，它是所有局部原函数有界函数（含全部周期零均值函数）的可靠**收敛乘子**。

### 联系

- [[Dirichlet积分：拉普拉斯参数化处理一除以x]]：不仅直接用本节证明收敛性，Step 3 的一致尾部界 $\left|\int_A^\infty\frac{e^{-\varepsilon x}\sin x}{x}\,dx\right|\le\frac{2}{A}$ 本质上就是 Dirichlet 判别法的定量版。
- [[泰勒展开到绝对可积阶：三次正切余项保住条件收敛]] 与 [[分母含振荡扰动：参数p以二分之一为临界值]]：当直接套用 Dirichlet 失败（因为分母或复杂因子不单调）时，先用代数拆分或 Taylor 展开分离出标准单调因子，再回到本节收尾。

### 应用：快速判定含参振荡积分收敛域

考察 $\int_1^\infty \frac{\sin(x^\alpha)}{x^\beta}\,dx$（$\alpha>0,\ \beta\in\mathbb{R}$）：作换元 $u=x^\alpha$，化为 $\frac{1}{\alpha}\int_1^\infty u^{\frac{1-\beta}{\alpha}-1}\sin u\,du$。由 Dirichlet 判别法，只要指数严格小于 $0$ 即收敛，立得收敛门槛 $\beta>1-\alpha$（例如 Fresnel 积分 $\alpha=2,\beta=0$ 落在 $0>1-2=-1$ 内部，故收敛）。

## 自检

判断反常积分 $\int_1^\infty \frac{\sin x}{x}\arctan x\,dx$ 是否收敛，并说明理由。

> [!question]- 提示
> $\int_1^\infty\frac{\sin x}{x}\,dx$ 本身是否收敛？$\arctan x$ 的单调性与有界性如何？

> [!tip]- 答案
> **收敛。** 取 $f(x)=\frac{\sin x}{x}$ 与 $g(x)=\arctan x$。由 Dirichlet 判别法已知 $\int_1^\infty\frac{\sin x}{x}\,dx$ 收敛；又 $g(x)=\arctan x$ 在 $[1,\infty)$ 上单调递增且一致有界（$|\arctan x|<\frac{\pi}{2}$）。由 **Abel 判别法**直接得出 $\int_1^\infty \frac{\sin x}{x}\arctan x\,dx$ 收敛。

---

> **知识大类**　[[00 反常积分与含参积分总览|08 · 反常积分与含参积分]]
> **所属专题**　[[00 反常积分与含参积分总览#03 · Abel 与 Dirichlet 判别、条件收敛|Abel 与 Dirichlet 判别、条件收敛]]　·　专题内顺序 **01 / 06**
> **专题路线**　上一篇：—　｜　下一篇：[[积分第二中值定理的应用：反常积分的Dirichlet与Abel判别法|02 · 积分第二中值定理的应用：反常积分的Dirichlet与Abel判别法]]　｜　[[数学分析导读|返回专题地图]]

## 相关页面

- [[分部求和法（Abel 变换）]]、[[头尾分段与上极限截断法]]
- [[无穷积分尾部控制与对数尺度判别]]
