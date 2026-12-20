---
tags:
  - math
  - 数学分析
  - 反常积分
  - 细讲
aliases:
  - 周期零均值因子的条件收敛
  - "14 周期零均值因子的条件收敛：以指数三角复合为分子除以x"
  - "46 周期零均值因子的条件收敛：以指数三角复合为分子除以x"
状态: 已精修
created: 2026-12-18
updated: 2026-12-19
理论块: 定积分理论
理论代码: I
块内顺序: 46
块内总数: 62
知识大类: "反常积分与含参积分"
大类序号: 8
专题: "Abel 与 Dirichlet 判别、条件收敛"
专题序号: 3
专题内顺序: 3
专题内总数: 6
---

## 命题

记 $h(x)=e^{\cos x}\sin(\sin x)$，考察反常积分

$$
I=\int_0^\infty\frac{h(x)}{x}\,dx.
$$

则 $I$ **条件收敛**（即原积分收敛，但 $\int_0^\infty\left|\frac{h(x)}{x}\right|\,dx=+\infty$）。

## 直观理解

$h(x)=e^{\cos x}\sin(\sin x)$ 看起来是个极其棘手的复合振荡函数，但一旦把它放进复指数的视野，它瞬间现出原形——正是 $e^{e^{ix}}$ 的虚部！复幂级数展开不仅立刻证明了它在 $[0,2\pi]$ 上的平均值为零，而且说明其变上限积分 $H(t)=\int_0^t h(y)\,dy$ 也是以 $2\pi$ 为周期的有界函数。因此，尽管 $h(x)$ 不衰减导致绝对值积分按调和级数发散，乘上单调趋零的 $1/x$ 后却能借助 Dirichlet 判别法实现条件收敛；同时 $h(x)=O(x)$ 又刚好抹平了 $x=0$ 处的奇点。

## 证明

### Step 1：复指数展开证明周期零均值与原函数有界

对任意实数 $y$，利用指数函数的幂级数展开有

$$
e^{\cos y+i\sin y}=e^{e^{iy}}=\sum_{n=0}^\infty\frac{e^{iny}}{n!}.
$$

由于 $|e^{iny}/n!|=1/n!$ 且 $\sum_{n=0}^\infty\frac{1}{n!}=e<\infty$，级数在 $\mathbb{R}$ 上一致收敛。两边取虚部得

$$
h(y)=e^{\cos y}\sin(\sin y)=\sum_{n=1}^\infty\frac{\sin(ny)}{n!}.
$$

由一致收敛性可逐项积分，而每个 $\sin(ny)$ 在 $[0,2\pi]$ 上的积分为零，故

$$
\int_0^{2\pi}h(y)\,dy=\sum_{n=1}^\infty\frac{1}{n!}\int_0^{2\pi}\sin(ny)\,dy=0.
$$

定义变上限积分 $H(t)=\int_0^t h(y)\,dy$。利用 $h$ 的 $2\pi$-周期性与零均值，对一切 $t\in\mathbb{R}$ 有

$$
H(t+2\pi)-H(t)=\int_t^{t+2\pi}h(y)\,dy=\int_0^{2\pi}h(y)\,dy=0.
$$

因此 $H$ 连续且以 $2\pi$ 为周期，从而在 $[1,\infty)$ 上一致有界。

### Step 2：原点可延拓与无穷远端收敛

- **近端 $[0,1]$**：当 $x\to 0^+$ 时，$\cos x\to 1$ 且 $\sin(\sin x)\sim\sin x\sim x$，故 $\frac{h(x)}{x}\to e$，被积函数在 $x=0$ 处可连续延拓，$\int_0^1\frac{h(x)}{x}\,dx$ 为常义积分。
- **远端 $[1,\infty)$**：因 $H(t)$ 有界且 $1/x$ 在 $[1,\infty)$ 上单调递减趋于 $0$，由 [[Abel–Dirichlet判别法：部分积分有界乘单调趋零因子|Dirichlet 判别法]] 知 $\int_1^\infty\frac{h(x)}{x}\,dx$ 收敛。

两段合并即得 $I$ 收敛。

### Step 3：周期累积证明绝对值积分发散

记 $J=\int_0^{2\pi}|h(y)|\,dy$。因 $h$ 连续且 $h(\pi/2)=\sin 1>0$，故 $J>0$。在第 $k$ 个周期 $[2\pi k,2\pi(k+1)]$（$k\ge 1$）上作平移 $y=x-2\pi k$，得

$$
\int_{2\pi k}^{2\pi(k+1)}\frac{|h(x)|}{x}\,dx=\int_0^{2\pi}\frac{|h(y)|}{2\pi k+y}\,dy\ge\frac{J}{2\pi(k+1)}.
$$

对 $k\ge 1$ 求和，因调和级数 $\sum_{k=1}^\infty\frac{1}{k+1}=+\infty$，故 $\int_1^\infty\left|\frac{h(x)}{x}\right|\,dx=+\infty$。综上，$I$ 条件收敛。

> [!note]- Remark
> - **实变量对称性也能直接看出零均值**：其实不用复幂级数也可直接证明 $\int_0^{2\pi}h(y)\,dy=0$——利用 $h(-y)=-h(y)$（奇函数）与 $2\pi$-周期性，有 $\int_0^{2\pi}h(y)\,dy=\int_{-\pi}^\pi h(y)\,dy=0$！不过复指数级数不仅给出了零均值，还顺便给出了整个 Fourier 展开 $\sum\frac{\sin(ny)}{n!}$ 并能直接算出积分值。
> - **为什么近端不能换成 $e^{\sin x}\cos(\cos x)$**：后者虽然也周期零均值，但在 $x=0$ 处不趋于 $0$，除以 $x$ 后在原点不可积；而本例的 $h(0)=0$ 正好保住了近端。

## 证明的直观思路

处理“周期函数 $\times$ 单调趋零函数”的无穷积分，核心只需检验两件事：**周期函数在一个周期上的积分是否为零**（等价于其原函数是否一致有界），以及**下限奇点处被积函数是否局部可积**。一旦确认原函数有界，剩下就完全交给 Dirichlet 判别法与逐周期绝对值下界即可。

## 复盘

本节把 Dirichlet 判别法从简单的 $\sin x$ 推广到了一般的“周期零均值函数”。接下来在第 15–18 节中，我们将分别探讨导数有界下的平方可积极限、平移差分、周期函数 Laplace 积分以及高频振荡的分部积分消去。

## 补充

### 实例对照：一般周期函数 $p(x)$ 除以 $x^\alpha$ 的敛散性分类

设 $p(x)$ 是非零的连续 $T$-周期函数，均值 $\bar{p}=\frac{1}{T}\int_0^T p(x)\,dx$，考察 $\int_1^\infty\frac{p(x)}{x^\alpha}\,dx$（$\alpha>0$）：

| 周期均值 $\bar{p}$ | 参数 $\alpha$ 范围 | 原积分敛散性 | 绝对值积分敛散性 |
| --- | --- | --- | --- |
| $\bar{p}=0$（零均值） | $\alpha>1$ | **绝对收敛** | 收敛 |
| $\bar{p}=0$（零均值） | $0<\alpha\le 1$ | **条件收敛** | 发散 |
| $\bar{p}\neq 0$（非零均值） | $\alpha>1$ | **绝对收敛** | 收敛 |
| $\bar{p}\neq 0$（非零均值） | $0<\alpha\le 1$ | **发散**（至 $\operatorname{sgn}(\bar{p})\cdot\infty$） | 发散 |

当 $\bar{p}\neq 0$ 时，只需拆成 $p(x)=\bar{p}+(p(x)-\bar{p})$：零均值部分乘 $x^{-\alpha}$ 依然收敛，而常数均值部分 $\int_1^\infty\frac{\bar{p}}{x^\alpha}\,dx$ 直接决定 $0<\alpha\le 1$ 时发散。

### 推广：用 Fourier 级数直接求出本积分的精确值

不仅能判定收敛，利用 Step 1 的一致收敛级数与经典 Dirichlet 积分 $\int_0^\infty\frac{\sin(nx)}{x}\,dx=\frac{\pi}{2}$（$n\ge 1$），还可以算出 $I$ 的精确闭式（需在有限区间 $[0,R]$ 逐项积分后利用 Abel 均匀界取极限，或由复分析留数定理在上下半平面闭合围道）：

$$
\int_0^\infty\frac{e^{\cos x}\sin(\sin x)}{x}\,dx=\sum_{n=1}^\infty\frac{1}{n!}\int_0^\infty\frac{\sin(nx)}{x}\,dx=\frac{\pi}{2}\sum_{n=1}^\infty\frac{1}{n!}=\frac{\pi}{2}(e-1).
$$

注意：在实分析中验证最后一步 $\lim_{R\to\infty}\sum_{n=1}^\infty\frac{1}{n!}\int_0^R\frac{\sin(nx)}{x}\,dx=\sum_{n=1}^\infty\frac{1}{n!}\frac{\pi}{2}$ 的依据是：由于 $\left|\int_0^R\frac{\sin(nx)}{x}\,dx\right|=\left|\int_0^{nR}\frac{\sin u}{u}\,du\right|\le\pi$ 对一切 $n,R$ 一致有界，且 $\sum\frac{\pi}{n!}<\infty$，由控制收敛定理（或级数的 Weierstrass 一致收敛判别法）即可安全交换 $\lim_{R\to\infty}$ 与 $\sum_{n=1}^\infty$！

### 高阶视角：Fejér/Riemann–Lebesgue 引理的弱极限视角

从测度论与泛函分析的角度看，当 $T$-周期函数 $p(x)$ 沿高频缩放 $p(\lambda x)$（$\lambda\to\infty$）作用于局部可积权函数 $\varphi(x)$ 时，有弱收敛极限

$$
\lim_{\lambda\to\infty}\int_a^b p(\lambda x)\varphi(x)\,dx=\bar{p}\int_a^b\varphi(x)\,dx.
$$

在本节的无穷积分 $\int_1^\infty\frac{p(x)}{x^\alpha}\,dx$ 中，把 $p(x)$ 写为 $\bar{p}+(p(x)-\bar{p})$ 本质上就是把函数正交分解为**零频均值投影 $\bar{p}$** 与**零均值振荡余项**。零频部分在尺度变化下直接积累出 $\bar{p}\int x^{-\alpha}dx$，而所有非零频的周期振荡均在积分号下相互抵消。

### 联系

- [[Abel–Dirichlet判别法：部分积分有界乘单调趋零因子]]：零均值周期函数原函数一致有界，是 Dirichlet 判别法最经典的适用对象。
- [[周期函数的拉普拉斯积分：相邻周期按几何比衰减]]：当衰减因子从幂函数 $1/x$ 换成指数函数 $e^{-sx}$（$s>0$）时，不再需要周期均值为零即可绝对收敛，且能化为几何级数求和。

### 应用：快速处理复合三角积分的敛散性与闭式

遇到形如 $\int_0^\infty\frac{\sin(\sin x)}{x}\,dx$ 或 $\int_0^\infty\frac{e^{\cos x}\sin(\sin x)}{x^p}\,dx$（$p>0$）时，第一步只需检验分子是否满足周期零均值（奇函数性或复展开常数项为零）以及 $x\to 0$ 时的局部可积性（分子为 $O(x^\beta)$ 且 $\beta-p>-1$），即可直接给出条件收敛区间与精确级数和。

## 自检

利用本节的复指数思路（或奇偶性），直接判断 $\int_0^\infty\frac{e^{\cos x}\cos(\sin x)-1}{x}\,dx$ 在无穷远端是否收敛。

> [!question]- 提示
> $e^{\cos x}\cos(\sin x)$ 是 $e^{e^{ix}}=\sum_{n=0}^\infty\frac{e^{iny}}{n!}$ 的实部！它的 $n=0$ 常数项恰好是多少？

> [!tip]- 答案
> **收敛（甚至在 $x=0$ 处也正则）。** 因为 $e^{\cos x}\cos(\sin x)=\operatorname{Re}(e^{e^{ix}})=1+\sum_{n=1}^\infty\frac{\cos(nx)}{n!}$，减掉常数 $1$ 后恰好是一个周期均值为零的周期函数 $\sum_{n=1}^\infty\frac{\cos(nx)}{n!}$，其原函数有界，乘 $1/x$ 由 Dirichlet 判别法在 $[1,\infty)$ 收敛；且在 $x\to 0$ 时分子 $=O(x^2)$，原点亦常义可积。

---

> **知识大类**　[[00 反常积分与含参积分总览|08 · 反常积分与含参积分]]
> **所属专题**　[[00 反常积分与含参积分总览#03 · Abel 与 Dirichlet 判别、条件收敛|Abel 与 Dirichlet 判别、条件收敛]]　·　专题内顺序 **03 / 06**
> **专题路线**　上一篇：[[积分第二中值定理的应用：反常积分的Dirichlet与Abel判别法|02 · 积分第二中值定理的应用：反常积分的Dirichlet与Abel判别法]]　｜　下一篇：[[分部积分消去高阶振荡：sin x^4乘sin x的可积性|04 · 分部积分消去高阶振荡：sin x^4乘sin x的可积性]]　｜　[[数学分析导读|返回专题地图]]

## 相关页面

- [[无穷积分尾部控制与对数尺度判别]]
