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
- "05 高斯与余弦的差商：分部积分把x平方降成高斯积分和Dirichlet积分"
- "16 高斯与余弦的差商：分部积分把x平方降成高斯积分和Dirichlet积分"
块内顺序: 16
块内总数: 62
知识大类: "积分计算与特殊函数"
大类序号: 6
专题: "Dirichlet 积分及其变式"
专题序号: 8
专题内顺序: 3
专题内总数: 3
---

## 命题

对 $\alpha,\beta>0$，考虑反常积分
$$
I(\alpha,\beta)=\int_0^\infty\frac{e^{-\alpha x^2}-\cos(\beta x)}{x^2}\,dx.
$$
该积分绝对收敛，且
$$
I(\alpha,\beta)=-\sqrt{\pi\alpha}+\frac{\pi\beta}{2}.
$$

## 直观理解：

这个积分的核心矛盾在于**原点处的二阶奇性与分子泰勒相消阶数之间的平衡，以及无穷远处指数衰减与周期振荡的竞争**。分母 $x^2$ 在 $x\to 0^+$ 处具有二阶奇性；如果将分子中的 $-\cos(\beta x)$ 换成 $+\cos(\beta x)$，分子在原点趋于 $2$，除以 $x^2$ 后积分在原点直接发散为 $+\infty$。而此处 $e^{-\alpha x^2}$ 与 $\cos(\beta x)$ 在 $x=0$ 处恰好同为 $1$，常数项相互抵消后只留下 $O(x^2)$ 的二阶无穷小，正好与分母的 $x^2$ 抵消，使原点成为可去奇点。

从参数结构上看，结果 $-\sqrt{\pi\alpha}+\frac{\pi\beta}{2}$ 完整反映了两种不同衰减机制的竞争：高斯项 $e^{-\alpha x^2}$ 随 $x$ 迅速衰减至零，在差商中相对 $1$ 产生负贡献 $-\sqrt{\pi\alpha}$；而余弦项 $\cos(\beta x)$ 持续振荡，在差商中相对 $1$ 产生正贡献 $\frac{\pi\beta}{2}$。因此积分的符号并非恒正——当 $\beta$ 较小而 $\alpha$ 较大时，原点附近分子为负且积分整体可为负；此外，在换元 $y=cx$（$c>0$）下，原积分满足非对称的齐次关系 $I(c^2\alpha,c\beta)=cI(\alpha,\beta)$，这与结果中 $\alpha$ 取平方根、$\beta$ 取一次方的尺度完全吻合。

## 证明的直观思路

面对 $\int_0^\infty \frac{e^{-\alpha x^2}-\cos(\beta x)}{x^2}\,dx$，最天真的第一反应是**直接拆开分子**，分别计算 $\int_0^\infty\frac{e^{-\alpha x^2}}{x^2}\,dx$ 与 $\int_0^\infty\frac{\cos(\beta x)}{x^2}\,dx$。但这一做法在原点处立刻撞墙：单独的 $e^{-\alpha x^2}/x^2$ 与 $\cos(\beta x)/x^2$ 在 $x\to 0^+$ 时都以 $1/x^2$ 的阶数发散，强行拆项只会制造出 $\infty-\infty$ 的无意义形式。

因此，破局的关键在于**保留整个分子 $u(x)=e^{-\alpha x^2}-\cos(\beta x)$ 不拆开，对 $1/x^2$ 做一次分部积分**，把分母的二阶奇性降为一阶奇性 $1/x$。由于 $u(x)=O(x^2)$（$x\to 0^+$）且在无穷远处有界，边界项 $u(x)/x$ 在两端都趋于零；而求导后的分子 $u'(x)=-2\alpha xe^{-\alpha x^2}+\beta\sin(\beta x)$ 不仅天然满足在原点为零，其中高斯项求导多出的因子 $x$ 还直接消去分母的 $x$ 成为标准高斯积分，余弦项则化为标准的 [[Frullani积分：缩放差商在对数尺度上读出两个端点值|Dirichlet 积分]]。

## 证明

**Step 1**：验证反常积分的绝对收敛性。

在原点附近，由泰勒展开有
$$
e^{-\alpha x^2}=1-\alpha x^2+O(x^4),\qquad \cos(\beta x)=1-\frac{\beta^2}{2}x^2+O(x^4),
$$
从而分子满足
$$
e^{-\alpha x^2}-\cos(\beta x)=\left(\frac{\beta^2}{2}-\alpha\right)x^2+O(x^4).
$$
除以 $x^2$ 后，被积函数在 $x\to 0^+$ 时趋于有限常数 $\frac{\beta^2}{2}-\alpha$，因此原点是可去奇点。在无穷远处，分子一致有界（$|e^{-\alpha x^2}-\cos(\beta x)|\le 2$），除以 $x^2$ 后受 $\frac{2}{x^2}$ 控制，故尾部在 $[1,\infty)$ 上绝对可积，原积分绝对收敛。

**Step 2**：保留整体分子，通过分部积分降去分母幂次。

令
$$
u(x)=e^{-\alpha x^2}-\cos(\beta x),\qquad dv=\frac{dx}{x^2},\qquad v=-\frac{1}{x}.
$$
因为 $u(x)=O(x^2)$（$x\to 0^+$）且 $u(x)$ 在 $[1,\infty)$ 上有界，所以边界项 $u(x)/x$ 在 $x\to 0^+$ 与 $x\to\infty$ 两端均趋于零。分部积分得
$$
\begin{aligned}
I(\alpha,\beta)&=\left[-\frac{u(x)}{x}\right]_0^\infty+\int_0^\infty\frac{u'(x)}{x}\,dx\\
&=-2\alpha\int_0^\infty e^{-\alpha x^2}\,dx+\beta\int_0^\infty\frac{\sin(\beta x)}{x}\,dx.
\end{aligned}
$$

> [!note]- Remark
> 严格书写时，应先在有界闭区间 $[\varepsilon,R]$（$0<\varepsilon<R$）上执行分部积分，再令 $\varepsilon\to 0^+$ 与 $R\to\infty$：由于 $u(\varepsilon)/\varepsilon=O(\varepsilon)\to 0$ 且 $|u(R)|/R\le 2/R\to 0$，边界项在两端各自趋于零。此外，Dirichlet 积分 $\int_0^\infty\frac{\sin(\beta x)}{x}\,dx$ 本身仅条件收敛，此处能拆成两项相加，是因为第一项高斯积分绝对收敛、第二项由 Dirichlet 判别法收敛，且原组合积分本身绝对收敛。

**Step 3**：分别计算高斯积分与 Dirichlet 积分。

对第一项作变量代换 $t=\sqrt{\alpha}\,x$，利用高斯积分 $\int_0^\infty e^{-t^2}\,dt=\frac{\sqrt{\pi}}{2}$，得
$$
-2\alpha\int_0^\infty e^{-\alpha x^2}\,dx=-2\alpha\cdot\frac{1}{\sqrt{\alpha}}\int_0^\infty e^{-t^2}\,dt=-2\sqrt{\alpha}\cdot\frac{\sqrt{\pi}}{2}=-\sqrt{\pi\alpha}.
$$
对第二项作变量代换 $t=\beta x$（$\beta>0$），利用 $dx/x=dt/t$ 与 Dirichlet 积分 $\int_0^\infty\frac{\sin t}{t}\,dt=\frac{\pi}{2}$，得
$$
\beta\int_0^\infty\frac{\sin(\beta x)}{x}\,dx=\beta\int_0^\infty\frac{\sin t}{t}\,dt=\frac{\pi\beta}{2}.
$$
将两项相加，即得
$$
I(\alpha,\beta)=-\sqrt{\pi\alpha}+\frac{\pi\beta}{2}.
$$

## 复盘

- **整体分部降幂**：当分子在原点具有 $O(x^2)$ 阶零点以匹配分母 $x^2$ 时，切忌拆开分子；保留整体分子并对 $1/x^2$ 分部积分，既能让边界项在 $0^+$ 处自然消失，又能将分母降为 $1/x$（甚至对高斯项直接约去分母）。
- **参数竞争与符号核验**：结果的符号取决于 $\sqrt{\pi\alpha}$ 与 $\frac{\pi\beta}{2}$ 的大小比较——例如 $\alpha=1,\beta=2$ 时 $I=\pi-\sqrt{\pi}>0$，而 $\alpha=2,\beta=0.1$ 时 $I<0$。
- **边界退化与求导检验**：形式上令 $\alpha\to 0^+$，公式退化为非负绝对收敛积分 $\int_0^\infty\frac{1-\cos(\beta x)}{x^2}\,dx=\frac{\pi\beta}{2}$；将结果对 $\alpha$ 求导得 $\frac{\partial I}{\partial\alpha}=-\frac{\sqrt{\pi}}{2\sqrt{\alpha}}$，恰好等于 $\int_0^\infty(-e^{-\alpha x^2})\,dx$，可作双重核验。

## 补充

**另证思路（含参变量积分求导）**：在 $I(\alpha,\beta)$ 中将 $\alpha$ 视为参数在积分号下求导，求导产生的因子 $-x^2$ 恰好与分母 $x^2$ 完全抵消，直接化为高斯积分：
$$
\frac{\partial I}{\partial\alpha}=-\int_0^\infty e^{-\alpha x^2}\,dx=-\frac{1}{2}\sqrt{\frac{\pi}{\alpha}}.
$$
另一方面，当 $\alpha\to 0^+$ 时有初值 $I(0^+,\beta)=\int_0^\infty\frac{1-\cos(\beta x)}{x^2}\,dx=\frac{\pi\beta}{2}$（对 $u=1-\cos(\beta x)$ 作一次分部积分即化为 Dirichlet 积分）。对 $\alpha$ 从 $0$ 积分至 $\alpha$，同样得到 $I(\alpha,\beta)=\frac{\pi\beta}{2}-\sqrt{\pi\alpha}$。

## 自检

对 $\alpha,\beta>0$，计算反常积分
$$
J(\alpha,\beta)=\int_0^\infty\frac{\cos(\alpha x)-\cos(\beta x)}{x^2}\,dx.
$$

> [!question]- 提示
> 不要拆成两个 $\cos$ 积分相减。令 $u(x)=\cos(\alpha x)-\cos(\beta x)$，先检验 $x\to 0^+$ 时 $u(x)$ 的泰勒阶数，再对 $1/x^2$ 作一次分部积分，化为两条 Dirichlet 积分之差。

> [!tip]- 答案
> 在原点处 $u(x)=\frac{\beta^2-\alpha^2}{2}x^2+O(x^4)$，且 $u(x)$ 在 $[1,\infty)$ 上有界，故 $u(x)/x$ 在 $0^+$ 与 $\infty$ 处均趋于零。分部积分得
> $$
> J(\alpha,\beta)=\int_0^\infty\frac{-\alpha\sin(\alpha x)+\beta\sin(\beta x)}{x}\,dx=-\alpha\int_0^\infty\frac{\sin t}{t}\,dt+\beta\int_0^\infty\frac{\sin t}{t}\,dt=\frac{\pi(\beta-\alpha)}{2}.
> $$

---

> **知识大类**　[[00 积分计算与特殊函数总览|06 · 积分计算与特殊函数]]
> **所属专题**　[[00 积分计算与特殊函数总览#08 · Dirichlet 积分及其变式|Dirichlet 积分及其变式]]　·　专题内顺序 **03 / 03**
> **专题路线**　上一篇：[[sinc平方积分：分部积分归结为Dirichlet尾项|02 · sinc平方积分：分部积分归结为Dirichlet尾项]]　｜　下一篇：—　｜　[[数学分析导读|返回专题地图]]

## 相关页面

- [[含参积分的升维构造：微分闭环与坐标旋转]]
