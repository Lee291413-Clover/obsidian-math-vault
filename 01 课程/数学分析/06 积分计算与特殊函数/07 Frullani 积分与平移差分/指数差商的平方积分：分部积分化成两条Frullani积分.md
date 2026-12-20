---
tags:
  - math
  - 数学分析
  - 定积分
  - 细讲
状态: 待审
created: 2026-12-18
updated: 2026-12-19
理论块: 定积分理论
理论代码: I
aliases:
- "04 指数差商的平方积分：分部积分化成两条Frullani积分"
- "17 指数差商的平方积分：分部积分化成两条Frullani积分"
块内顺序: 17
块内总数: 62
知识大类: "积分计算与特殊函数"
大类序号: 6
专题: "Frullani 积分与平移差分"
专题序号: 7
专题内顺序: 2
专题内总数: 3
---

## 命题

对 $\alpha,\beta>0$，考虑反常积分
$$
I(\alpha,\beta)=\int_0^\infty\left(\frac{e^{-\alpha x}-e^{-\beta x}}{x}\right)^2dx.
$$
该积分绝对收敛，且
$$
I(\alpha,\beta)=2\alpha\ln\frac{2\alpha}{\alpha+\beta}+2\beta\ln\frac{2\beta}{\alpha+\beta}.
$$

## 直观理解：

这个积分的核心矛盾在于**原点处的二阶奇性与分子相消阶数之间的平衡**。分母 $x^2$ 在 $x\to 0^+$ 时有二阶奇性，若分子不趋于零（或仅有一阶零点），积分必然在原点发散；而此处 $e^{-\alpha x}-e^{-\beta x}=(\beta-\alpha)x+O(x^2)$ 在平方后恰有 $O(x^2)$ 的零点阶数，正好抵消分母的 $x^2$，使被积函数在原点右极限为 $(\beta-\alpha)^2$。无穷远处则由指数衰减保证尾部绝对可积。

从结构上看，结果 $2\alpha\ln\frac{2\alpha}{\alpha+\beta}+2\beta\ln\frac{2\beta}{\alpha+\beta}$ 完整保留了原积分的全部对称性与齐次性：交换 $\alpha,\beta$ 不变；$\alpha=\beta$ 时积分为 $0$；将 $(\alpha,\beta)$ 同乘 $c>0$ 时，换元 $y=cx$ 表明 $I(c\alpha,c\beta)=cI(\alpha,\beta)$。同时，由于被积函数非负，该恒等式还直接给出了对数型的凸性不等式 $I(\alpha,\beta)\ge 0$（等号仅在 $\alpha=\beta$ 时成立）。

## 证明的直观思路

面对 $\int_0^\infty (e^{-\alpha x}-e^{-\beta x})^2/x^2\,dx$，最天真的第一反应是**直接展开平方**，拆成 $\int_0^\infty e^{-2\alpha x}/x^2\,dx$、$-2\int_0^\infty e^{-(\alpha+\beta)x}/x^2\,dx$ 与 $\int_0^\infty e^{-2\beta x}/x^2\,dx$ 三项分别计算。但这个做法在原点会立刻撞墙：单独的 $e^{-px}/x^2$ 在 $x\to 0^+$ 时发散，强行拆项只会制造出 $\infty - 2\infty + \infty$ 的无意义形式。

因此，破局的关键在于**保留整个分子 $u(x)=(e^{-\alpha x}-e^{-\beta x})^2$ 不拆开，先通过一次分部积分把分母从 $x^2$ 降成 $x$**。由于 $u(x)$ 在 $0^+$ 处是 $O(x^2)$，边界项 $u(x)/x$ 在两端依然趋于零；而求导后的分子 $u'(x)$ 不仅消去了常数项，还天然满足在 $x=0$ 处为 $0$，于是恰好可以按 $-2\alpha$ 与 $-2\beta$ 配对拆成两条独立的 [[Frullani积分：缩放差商在对数尺度上读出两个端点值|Frullani 积分]]。

## 证明

**Step 1**：验证反常积分的收敛性。

当 $x\to 0^+$ 时，由泰勒展开有
$$
\frac{e^{-\alpha x}-e^{-\beta x}}{x}=\frac{(\beta-\alpha)x+O(x^2)}{x}\to \beta-\alpha,
$$
故被积函数在原点处有可去奇点，趋于 $(\beta-\alpha)^2$。当 $x\to\infty$ 时，记 $m=\min(\alpha,\beta)>0$，则
$$
0\le\left(\frac{e^{-\alpha x}-e^{-\beta x}}{x}\right)^2\le\frac{e^{-2mx}}{x^2},
$$
尾部绝对可积，因此 $I(\alpha,\beta)$ 为普通收敛的正项反常积分。

**Step 2**：保留整体分子，做分部积分降去分母幂次。

令
$$
u(x)=\bigl(e^{-\alpha x}-e^{-\beta x}\bigr)^2,\qquad dv=\frac{dx}{x^2},\qquad v=-\frac{1}{x}.
$$
由 $u(x)=O(x^2)$（$x\to 0^+$）及 $u(x)=O(e^{-2mx})$（$x\to\infty$），边界项 $u(x)/x$ 在两端均趋于零。于是
$$
I(\alpha,\beta)=\int_0^\infty\frac{u(x)}{x^2}\,dx=\left[-\frac{u(x)}{x}\right]_0^\infty+\int_0^\infty\frac{u'(x)}{x}\,dx=\int_0^\infty\frac{u'(x)}{x}\,dx.
$$

> [!note]- Remark
> 严格写法应先在有界闭区间 $[\varepsilon,R]$（$0<\varepsilon<R$）上执行分部积分，再取 $\varepsilon\to 0^+$ 与 $R\to\infty$ 的极限。由于 $u(\varepsilon)/\varepsilon=O(\varepsilon)\to 0$，边界项在极限下直接消失，无需像处理单个 $e^{-px}/x$ 那样依赖截断端点处的相互抵消。

**Step 3**：展开 $u'(x)$ 并拆分为两条 Frullani 积分。

求导并整理分子，得
$$
\frac{u'(x)}{x}=\frac{-2\alpha e^{-2\alpha x}+2(\alpha+\beta)e^{-(\alpha+\beta)x}-2\beta e^{-2\beta x}}{x}.
$$
按 $-2\alpha e^{-2\alpha x}$ 与 $-2\beta e^{-2\beta x}$ 重新分组，拆成两项独立收敛的积分：
$$
\begin{aligned}
I(\alpha,\beta)={}&-2\alpha\int_0^\infty\frac{e^{-2\alpha x}-e^{-(\alpha+\beta)x}}{x}\,dx\\
&-2\beta\int_0^\infty\frac{e^{-2\beta x}-e^{-(\alpha+\beta)x}}{x}\,dx.
\end{aligned}
$$
由 [[Frullani积分：缩放差商在对数尺度上读出两个端点值|Frullani 公式]] $\int_0^\infty\frac{e^{-px}-e^{-qx}}{x}\,dx=\ln\frac{q}{p}$（$p,q>0$），代入即得
$$
I(\alpha,\beta)=-2\alpha\ln\frac{\alpha+\beta}{2\alpha}-2\beta\ln\frac{\alpha+\beta}{2\beta}=2\alpha\ln\frac{2\alpha}{\alpha+\beta}+2\beta\ln\frac{2\beta}{\alpha+\beta}.
$$

## 复盘

- **整体分部降幂**：当分子的零点阶数 $O(x^k)$ 恰好与分母 $x^k$ 匹配时，切忌直接拆开分子；应保留整体分子并对 $1/x^k$ 分部积分，利用高阶零点让边界项自然消失，将问题化归为更低阶奇性的积分。
- **与 Frullani 积分的衔接**：分部积分把二阶奇性降为一阶奇性 $1/x$，并将 $(e^{-\alpha x}-e^{-\beta x})^2$ 化为指数差的线性组合，从而恰好落入 [[Frullani积分：缩放差商在对数尺度上读出两个端点值|Frullani 积分]] 的适用范围。
- **特例校验**：取 $\alpha=1,\beta=2$，公式给出 $I(1,2)=2\ln\frac{2}{3}+4\ln\frac{4}{3}=2\ln\frac{32}{27}>0$，符号与正项积分一致。

## 补充

**另证思路（含参变量积分求导）**：在 $I(\alpha,\beta)$ 中将 $\alpha$ 视为参数求导，分母的 $x^2$ 会与求导多出的 $-x$ 消去一阶，同样得到一次奇性积分：
$$
\frac{\partial I}{\partial \alpha}=-2\int_0^\infty\frac{e^{-2\alpha x}-e^{-(\alpha+\beta)x}}{x}\,dx=-2\ln\frac{\alpha+\beta}{2\alpha}=2\ln\frac{2\alpha}{\alpha+\beta}.
$$
再结合初值条件 $I(\beta,\beta)=0$ 对 $\alpha$ 积分，亦可得到相同结果。

## 自检

计算反常积分
$$
J=\int_0^\infty\frac{(e^{-x}-e^{-2x})(e^{-x}-e^{-3x})}{x^2}\,dx.
$$

> [!question]- 提示
> 记分子为 $u(x)$，先检验 $x\to 0^+$ 时 $u(x)$ 的阶数，再对 $1/x^2$ 做一次分部积分，最后将 $u'(x)$ 配对成几条 Frullani 积分的线性组合。

> [!tip]- 答案
> 展开分子得 $u(x)=e^{-2x}-e^{-3x}-e^{-4x}+e^{-5x}$，满足 $u(x)=O(x^2)$（$x\to 0^+$）。分部积分后
> $$
> J=\int_0^\infty\frac{-2e^{-2x}+3e^{-3x}+4e^{-4x}-5e^{-5x}}{x}\,dx.
> $$
> 将分子改写为 $-2(e^{-2x}-e^{-5x})+3(e^{-3x}-e^{-5x})+4(e^{-4x}-e^{-5x})$，逐项应用 Frullani 公式得
> $$
> J=-2\ln\frac{5}{2}+3\ln\frac{5}{3}+4\ln\frac{5}{4}=\ln\frac{3125}{1728}.
> $$

---

> **知识大类**　[[00 积分计算与特殊函数总览|06 · 积分计算与特殊函数]]
> **所属专题**　[[00 积分计算与特殊函数总览#07 · Frullani 积分与平移差分|Frullani 积分与平移差分]]　·　专题内顺序 **02 / 03**
> **专题路线**　上一篇：[[Frullani积分：缩放差商在对数尺度上读出两个端点值|01 · Frullani积分：缩放差商在对数尺度上读出两个端点值]]　｜　下一篇：[[平移差分：无穷积分的值等于区间长度乘两端极限之差|03 · 平移差分：无穷积分的值等于区间长度乘两端极限之差]]　｜　[[数学分析导读|返回专题地图]]

## 相关页面

- [[含参积分的升维构造：微分闭环与坐标旋转]]
