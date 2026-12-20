---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 方法/渐近分析
  - 细讲
aliases:
  - Dirichlet积分
  - 正弦积分尾项
  - "29 Dirichlet积分：Laplace正则化与分部积分尾项"
  - "27 Dirichlet积分：Laplace正则化与分部积分尾项"
理论块: 渐近分析理论
理论代码: A
块内顺序: 27
块内总数: 45
知识大类: "渐近分析与求和"
大类序号: 9
专题: "正弦积分的尾项与奇异积分的有限部分"
专题序号: 8
专题内顺序: 1
专题内总数: 3
---

## 命题

约定被积函数在 $y=0$ 处取连续延拓值 $1$。对 $x>0$ 定义正弦积分

$$
D(x):=\int_0^x\frac{\sin y}{y}\,\mathrm{d}y.
$$

则广义积分 $\lim_{x\to+\infty}D(x)=\frac{\pi}{2}$ 条件收敛；更精确地，当 $x\to+\infty$ 时成立渐近展开：

$$
D(x)=\frac{\pi}{2}-\frac{\cos x}{x}+O\!\left(\frac{1}{x^2}\right). \tag{1}
$$

一般地，对任意固定频率 $\lambda>0$，由换元 $u=\lambda y$ 得 $\int_0^x\frac{\sin(\lambda y)}{y}\,\mathrm{d}y=D(\lambda x)=\frac{\pi}{2}-\frac{\cos(\lambda x)}{\lambda x}+O(x^{-2})$。

## 直观理解

Dirichlet 积分之所以成为分析学中最经典的反常积分，是因为它在两个层面上都处在“临界边缘”：一方面 $\int_0^\infty\frac{|\sin y|}{y}\,\mathrm{d}y=+\infty$，被积函数并不绝对可积，积分收敛完全依赖正负半波振荡与 $1/y$ 单调衰减的精细抵消；另一方面，正因为缺乏绝对可积性，我们不能直接对参数积分 $\int_0^\infty e^{-sy}\frac{\sin y}{y}\,\mathrm{d}y$ 在 $s=0$ 处应用控制收敛定理把极限放进积分号内。

为跨越这一障碍，必须采用两段式策略：先用分部积分确认极限 $D_\infty$ 存在并把尾巴控到 $O(1/A)$，再借助 Laplace 衰减因子 $e^{-sy}$ 与 Abel 型截断估计，严格证明当 $s\to 0^+$ 时正则化积分 $J(s)=\arctan(1/s)$ 确实收敛到 $D_\infty$，最终再通过两次分部积分剥离出 $\frac{\cos x}{x}$ 的边界振荡主项。

![[07 数学插图/数学分析专题/数析-09-04 正弦积分围绕极限值的振荡.svg]]

## 证明

### Step 1：利用分部积分验证 Cauchy 收敛性与尾段界

对 $0<A<B$，对 $\sin y\,\mathrm{d}y=\mathrm{d}(-\cos y)$ 作分部积分：

$$
\int_A^B\frac{\sin y}{y}\,\mathrm{d}y
=\left[-\frac{\cos y}{y}\right]_A^B-\int_A^B\frac{\cos y}{y^2}\,\mathrm{d}y
=-\frac{\cos B}{B}+\frac{\cos A}{A}-\int_A^B\frac{\cos y}{y^2}\,\mathrm{d}y.
$$

两边取绝对值并利用 $|\cos y|\le 1$：

$$
\left|\int_A^B\frac{\sin y}{y}\,\mathrm{d}y\right|
\le\frac{1}{B}+\frac{1}{A}+\int_A^B\frac{\mathrm{d}y}{y^2}
=\frac{2}{A}.
$$

当 $A\to+\infty$ 时该上界一致趋于 $0$，故 $D(x)$ 满足 Cauchy 收敛准则；结合 $\frac{\sin y}{y}$ 在 $0$ 附近连续，极限 $D_\infty:=\lim_{x\to+\infty}D(x)$ 存在有限。

> [!note]- Remark
> 这里的本质机制不是粗略的“正负面积相消”，而是 $\frac{1}{y}$ 单调趋零且 $\sin y$ 的原函数 $-\cos y$ 一致有界，从而把不可积的 $1/y$ 降阶为绝对可积的 $1/y^2$。

### Step 2：引入 Laplace 因子并通过 Abel 控制确定 $D_\infty=\frac{\pi}{2}$

对 $s>0$，定义正则化积分

$$
J(s):=\int_0^\infty e^{-sy}\frac{\sin y}{y}\,\mathrm{d}y.
$$

因 $|\sin y/y|\le 1$，被积函数在 $(0,\infty)$ 上被 $e^{-sy}$ 控制，故积分绝对收敛且可在积分号下对 $s$ 求导：

$$
J'(s)=-\int_0^\infty e^{-sy}\sin y\,\mathrm{d}y=-\frac{1}{s^2+1}. \tag{2}
$$

又 $|J(s)|\le\int_0^\infty e^{-sy}\,\mathrm{d}y=\frac{1}{s}\to 0$（$s\to+\infty$），将 $(2)$ 式在 $[s,\infty)$ 上积分得

$$
J(s)=\int_s^\infty\frac{\mathrm{d}u}{u^2+1}=\frac{\pi}{2}-\arctan s=\arctan\frac{1}{s}. \tag{3}
$$

另一方面，注意到 $D'(y)=\frac{\sin y}{y}$ 且 $D(0)=0$、$D(y)$ 有界，对 $J(s)$ 作分部积分：

$$
J(s)=\int_0^\infty e^{-sy}\,\mathrm{d}D(y)
=s\int_0^\infty e^{-sy}D(y)\,\mathrm{d}y
=D_\infty+s\int_0^\infty e^{-sy}\bigl(D(y)-D_\infty\bigr)\,\mathrm{d}y, \tag{4}
$$

其中最后一步使用了 $s\int_0^\infty e^{-sy}\,\mathrm{d}y=1$。对任意 $\varepsilon>0$，取 $R>0$ 使 $y\ge R$ 时 $|D(y)-D_\infty|<\varepsilon$，并记 $C_R:=\max_{0\le y\le R}|D(y)-D_\infty|$。将 $(4)$ 式末项拆为 $[0,R]$ 与 $[R,\infty)$ 两段估计：

$$
\left|s\int_0^\infty e^{-sy}\bigl(D(y)-D_\infty\bigr)\,\mathrm{d}y\right|
\le s\int_0^R e^{-sy}C_R\,\mathrm{d}y+\varepsilon s\int_R^\infty e^{-sy}\,\mathrm{d}y
\le C_R(1-e^{-sR})+\varepsilon.
$$

先固定 $\varepsilon,R$ 令 $s\to 0^+$，得 $\limsup_{s\to 0^+}|J(s)-D_\infty|\le\varepsilon$；再令 $\varepsilon\downarrow 0$，即证 $\lim_{s\to 0^+}J(s)=D_\infty$。与 $(3)$ 式当 $s\to 0^+$ 时的极限 $\frac{\pi}{2}$ 比较，得 $D_\infty=\frac{\pi}{2}$。

> [!note]- Remark
> 由 $s\int_0^\infty e^{-sy}D(y)\,\mathrm{d}y\to D_\infty$ 这一步实质上是连续形式的 **Abel–Toeplitz 定理**：核函数 $K_s(y)=s e^{-sy}$ 满足总积分为 $1$ 且在 $s\to 0^+$ 时把质量推向无穷远，因此保留了被积函数 $D(y)$ 在无穷远处的极限。

### Step 3：对尾项两次分部积分导出 $O(x^{-2})$ 渐近展开

记尾项 $R(x):=\int_x^\infty\frac{\sin y}{y}\,\mathrm{d}y$，则 $D(x)=\frac{\pi}{2}-R(x)$。对 $R(x)$ 连续作两次分部积分：

$$
R(x)=\frac{\cos x}{x}-\int_x^\infty\frac{\cos y}{y^2}\,\mathrm{d}y
=\frac{\cos x}{x}+\frac{\sin x}{x^2}-2\int_x^\infty\frac{\sin y}{y^3}\,\mathrm{d}y. \tag{5}
$$

由于剩余积分已被绝对可积的 $y^{-3}$ 控制：

$$
\left|\int_x^\infty\frac{\sin y}{y^3}\,\mathrm{d}y\right|\le\int_x^\infty y^{-3}\,\mathrm{d}y=\frac{1}{2x^2},
$$

代回 $(5)$ 式即得 $R(x)=\frac{\cos x}{x}+O\bigl(\frac{1}{x^2}\bigr)$，从而 $D(x)=\frac{\pi}{2}-R(x)$ 证毕 $(1)$ 式。

> [!note]- Remark
> 只作一次分部积分时，剩余项 $\int_x^\infty\frac{\cos y}{y^2}\,\mathrm{d}y$ 若直接取绝对值只能得到 $O(1/x)$，不足以说明 $\frac{\cos x}{x}$ 是严格的主部；必须再分部一次把余项推进到 $O(x^{-2})$ 阶，才能分离出首项振荡 $\frac{\cos x}{x}$。

## 证明的直观思路

面对条件收敛积分 $\int_0^\infty\frac{\sin y}{y}\,\mathrm{d}y$，直接交换极限与积分或直接取绝对值都会失效。证明的突破口是“先用分部积分稳定极限，再用指数阻尼算值”：第一步用分部积分把 $1/y$ 降阶为 $1/y^2$，既确保 $D_\infty$ 存在，又为后面的渐近展开铺平道路；第二步乘上阻尼因子 $e^{-sy}$ 使积分绝对收敛从而能对参数 $s$ 求导，再通过分段截断的 Abel 控制保证退去阻尼（$s\to 0^+$）时不丢失极限值。

## 复盘

- **条件收敛下的极限交换必须有控制**：直接令 $s=0$ 属于形式操作；Step 2 中把积分在 $R$ 处截断，正是 [[Toeplitz定理：趋集中的加权平均保持极限|Toeplitz 加权平均]] 思想在连续 Laplace 核上的体现。
- **分离主项与余项需要多一步分部**：Step 3 揭示了渐近分析中的常见规律——要想证明某项确实是 $O(x^{-1})$ 主项，通常需要多展开一阶并把余项压到 $O(x^{-2})$。
- **尺度变换的物理意义**：换元 $u=\lambda y$ 表明频率提高为 $\lambda$ 倍时，总积分值仍为 $\pi/2$ 不变，但尾项振幅按 $1/\lambda$ 缩小、振荡频率按 $\lambda$ 加快。

## 补充

### 1. 更高阶渐近展开与正弦/余弦辅助积分

若对 $(5)$ 式继续重复分部积分，每次把 $\sin y$ 或 $\cos y$ 凑成微分并把 $y^{-k}$ 求导，可得到无限阶渐近级数：

$$
R(x)\sim\frac{\cos x}{x}\left(1-\frac{2!}{x^2}+\frac{4!}{x^4}-\cdots\right)+\frac{\sin x}{x^2}\left(1-\frac{3!}{x^2}+\frac{5!}{x^4}-\cdots\right).
$$

与 [[指数截断的积分：欧拉常数与指数积分余项]] 中的指数积分类似，该级数对任何固定 $x$ 均因阶乘分子而发散，但截断余项的绝对值严格不超过首个被丢弃的项。

### 2. Fubini 定理替代微分求参的另一条路径

在确立 $D_\infty$ 存在后，若不利用 $J'(s)$ 求导，也可把 $\frac{1}{y}=\int_0^\infty e^{-yt}\,\mathrm{d}t$ 代入 $J(s)$ 并用 Fubini 定理交换积分次序（对固定 $s>0$，$|e^{-(s+t)y}\sin y|$ 在 $(0,\infty)^2$ 上绝对可积）：

$$
J(s)=\int_0^\infty\left(\int_0^\infty e^{-(s+t)y}\sin y\,\mathrm{d}y\right)\mathrm{d}t=\int_0^\infty\frac{\mathrm{d}t}{(s+t)^2+1}=\frac{\pi}{2}-\arctan s.
$$

这条路径同样需要 Laplace 因子 $e^{-sy}$ 来保证二元积分的绝对可积性。

### 3. 联系

- [[正弦平方积分：余弦积分与欧拉常数的对数渐近]]：同为 $1/y$ 权函数，但 $\sin^2 y$ 非负不抵消，导致积分对数发散且尾项由余弦积分 $\operatorname{Ci}(2x)$ 主导。
- [[sinc平方积分：分部积分归结为Dirichlet尾项]]：通过一次分部积分直接把 $\int_0^x\frac{\sin^2 y}{y^2}\,\mathrm{d}y$ 化归为本节的 $D(2x)$。

## 自检

设 $\alpha>0$，求含参反常积分 $I(\alpha):=\int_0^\infty\frac{\sin(\alpha y)\cos y}{y}\,\mathrm{d}y$ 的值（讨论 $\alpha>1$、$\alpha=1$ 与 $0<\alpha<1$ 三种情形）。

> [!question]- 提示
> 利用积化和差公式 $\sin(\alpha y)\cos y=\frac{1}{2}\bigl[\sin((\alpha+1)y)+\sin((\alpha-1)y)\bigr]$，将积分拆成两个标准 Dirichlet 积分；注意当 $\alpha-1<0$ 时 $\sin$ 为奇函数。

> [!tip]- 答案
> 由积化和差得
> 
> $$
> I(\alpha)=\frac{1}{2}\int_0^\infty\frac{\sin\bigl((\alpha+1)y\bigr)}{y}\,\mathrm{d}y+\frac{1}{2}\int_0^\infty\frac{\sin\bigl((\alpha-1)y\bigr)}{y}\,\mathrm{d}y.
> $$
> 
> 利用 $\int_0^\infty\frac{\sin(cy)}{y}\,\mathrm{d}y=\frac{\pi}{2}\operatorname{sgn}(c)$（$c\in\mathbb{R}$），分三种情形：
> - 当 $\alpha>1$ 时，$I(\alpha)=\frac{1}{2}\left(\frac{\pi}{2}+\frac{\pi}{2}\right)=\frac{\pi}{2}$；
> - 当 $\alpha=1$ 时，第二项为零，$I(1)=\frac{\pi}{4}$；
> - 当 $0<\alpha<1$ 时，第二项为 $-\frac{\pi}{2}$，正负相消得 $I(\alpha)=0$。

---

> **知识大类**　[[00 渐近分析与求和总览|09 · 渐近分析与求和]]
> **所属专题**　[[00 渐近分析与求和总览#08 · 正弦积分的尾项与奇异积分的有限部分|正弦积分的尾项与奇异积分的有限部分]]　·　专题内顺序 **01 / 03**
> **专题路线**　上一篇：—　｜　下一篇：[[奇异积分的有限部分：正弦平方核的正则化|02 · 奇异积分的有限部分：正弦平方核的正则化]]　｜　[[数学分析导读|返回专题地图]]
