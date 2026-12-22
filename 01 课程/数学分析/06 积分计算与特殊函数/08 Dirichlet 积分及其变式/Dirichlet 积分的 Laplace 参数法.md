---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 定积分
  - 细讲
aliases:
  - "Dirichlet积分：拉普拉斯参数化处理一除以x"
  - Dirichlet积分
  - 狄利克雷积分
  - "02 Dirichlet积分：拉普拉斯参数化处理一除以x"
  - "18 Dirichlet积分：拉普拉斯参数化处理一除以x"
状态: 已精修
created: 2026-12-18
updated: 2026-12-19
理论块: 定积分理论
理论代码: I
块内顺序: 18
块内总数: 62
知识大类: "积分计算与特殊函数"
大类序号: 6
专题: "Dirichlet 积分及其变式"
专题序号: 8
专题内顺序: 1
专题内总数: 5
顺序: 242
---

## theorem

在反常 Riemann 积分意义下，Dirichlet 积分收敛且成立

$$
\int_0^\infty\frac{\sin x}{x}\,dx=\frac{\pi}{2}.
$$

## 直观理解

函数 $\frac{\sin x}{x}$ 在 $x\to0^+$ 时趋于 $1$，原点处并无奇性；真正的难点在无穷远处——分子持续振荡，而分母只提供一阶衰减 $1/x$，导致它**仅条件收敛而不绝对可积**。

本命题要化解的核心矛盾，是**“形式换序需要绝对可积”与“原积分绝对值发散”之间的冲突**。把 $\frac1x$ 改写成拉普拉斯积分 $\int_0^\infty e^{-xy}\,dy$ 确实能消去分母，但如果直接交换积分次序，Fubini 定理的前提会立刻失效。唯一的出路是先人为乘上阻尼因子 $e^{-\varepsilon x}$（$\varepsilon>0$），在绝对收敛的保护区内完成换序与计算，再通过一致尾部估计安全地撤去阻尼（$\varepsilon\to0^+$）。

## proof

**Step 1**　原积分收敛

在 $x\to0^+$ 时 $\frac{\sin x}{x}\to1$，可连续延拓到 $x=0$。在 $[1,\infty)$ 上，$\sin x$ 的原函数一致有界：

$$
\left|\int_1^X\sin t\,dt\right|=|\cos1-\cos X|\le2,
$$

且 $\frac1x$ 单调递减趋于 $0$。由 Dirichlet 判别法，反常积分 $D_0=\int_0^\infty\frac{\sin x}{x}\,dx$ 收敛。

> [!note]- Remark
> 若还没有确认 $D_0$ 收敛，即使算出了 $\lim_{\varepsilon\to0^+}D_\varepsilon=\frac{\pi}{2}$，也无法直接断定 $D_0$ 存在（好比 Abel 和存在不自动推出原级数收敛）。

**Step 2**　阻尼积分的精确值

对 $\varepsilon>0$，定义带衰减因子的积分

$$
D_\varepsilon=\int_0^\infty e^{-\varepsilon x}\frac{\sin x}{x}\,dx.
$$

此时被积函数绝对可积：它在 $(0,1)$ 上被常数 $1$ 控制，在 $[1,\infty)$ 上被 $e^{-\varepsilon x}/x$ 控制，故

$$
\int_0^\infty\int_0^\infty e^{-(\varepsilon+y)x}|\sin x|\,dy\,dx
=\int_0^\infty e^{-\varepsilon x}\frac{|\sin x|}{x}\,dx<+\infty.
$$

于是可以合法地将 $\frac1x=\int_0^\infty e^{-xy}\,dy$（$x>0$）代入并应用 Fubini 定理交换积分次序：

$$
\begin{aligned}
D_\varepsilon
&=\int_0^\infty e^{-\varepsilon x}\sin x\left(\int_0^\infty e^{-xy}\,dy\right)dx\\
&=\int_0^\infty\left(\int_0^\infty e^{-(\varepsilon+y)x}\sin x\,dx\right)dy.
\end{aligned}
$$

对任意 $a>0$，两次分部积分算得 $\int_0^\infty e^{-ax}\sin x\,dx=\frac{1}{a^2+1}$。令 $a=\varepsilon+y$，便得到

$$
D_\varepsilon
=\int_0^\infty\frac{dy}{(\varepsilon+y)^2+1}
=\left[\arctan(\varepsilon+y)\right]_0^\infty
=\frac{\pi}{2}-\arctan\varepsilon. \tag{1}
$$

> [!note]- Remark
> 加了 $e^{-\varepsilon x}$ 后，$\int_0^\infty e^{-\varepsilon x}|\sin x|/x\,dx$ 不仅有限，而且可导，这也允许用“对参数 $\alpha$ 求导”来算 $\int_0^\infty e^{-\varepsilon x}\frac{\sin(\alpha x)}{x}\,dx$。

**Step 3**　一致尾部估计与撤去阻尼（$\varepsilon\to0^+$）

接下来必须严格证明 $\lim_{\varepsilon\to0^+}D_\varepsilon=D_0$，而不能形式地令 $\varepsilon=0$。先估计与 $\varepsilon$ 无关的尾部界：固定 $A>1$，对 $\varepsilon\in[0,1]$ 置 $g_\varepsilon(x)=\frac{e^{-\varepsilon x}}{x}$（$x\ge A$）。该函数非负、单调递减且可微；对任意 $B>A$ 分部积分（$\varepsilon=0$ 同样适用）：

$$
\int_A^B g_\varepsilon(x)\sin x\,dx
=g_\varepsilon(A)\cos A-g_\varepsilon(B)\cos B
+\int_A^B g_\varepsilon'(x)\cos x\,dx.
$$

由 $g_\varepsilon'\le0$，得

$$
\left|\int_A^B g_\varepsilon(x)\sin x\,dx\right|
\le g_\varepsilon(A)+g_\varepsilon(B)+\int_A^B|g_\varepsilon'(x)|\,dx
=2g_\varepsilon(A).
$$

令 $B\to\infty$，即得对所有 $\varepsilon\in[0,1]$ 一致成立的尾部估计：

$$
\left|\int_A^\infty\frac{e^{-\varepsilon x}\sin x}{x}\,dx\right|
\le\frac{2e^{-\varepsilon A}}{A}\le\frac{2}{A}. \tag{2}
$$

现在将 $D_\varepsilon-D_0$ 拆为有限前段 $[0,A]$ 与两条尾部 $[A,\infty)$。在 $(0,A]$ 上，利用 $1-e^{-\varepsilon x}\le\varepsilon x$ 与 $|\sin x|\le x$，有

$$
\left|\int_0^A\frac{(1-e^{-\varepsilon x})\sin x}{x}\,dx\right|
\le\int_0^A(1-e^{-\varepsilon x})\,dx
\le\int_0^A\varepsilon x\,dx=\frac{\varepsilon A^2}{2}.
$$

结合 (2) 对 $\varepsilon$ 与 $0$ 各用一次，得

$$
|D_\varepsilon-D_0|\le\frac{\varepsilon A^2}{2}+\frac{4}{A}.
$$

任给 $\eta>0$，先取足够大的 $A$ 使 $\frac{4}{A}<\frac{\eta}{2}$，再取充分小的 $\varepsilon>0$ 使 $\frac{\varepsilon A^2}{2}<\frac{\eta}{2}$，便证得 $\lim_{\varepsilon\to0^+}D_\varepsilon=D_0$。于是由 (1) 立即得出

$$
D_0=\lim_{\varepsilon\to0^+}D_\varepsilon
=\lim_{\varepsilon\to0^+}\left(\frac{\pi}{2}-\arctan\varepsilon\right)
=\frac{\pi}{2}. \qquad\square
$$

> [!note]- Remark
> - **为何 $\sin x/x$ 不是 Lebesgue 可积的**：在每个半周期区间 $[k\pi,(k+1)\pi]$（$k\ge1$）上，$|\sin x|$ 的积分为 $2$ 且 $\frac1x\ge\frac{1}{(k+1)\pi}$，从而
> $$
> \int_0^\infty\frac{|\sin x|}{x}\,dx\ge\sum_{k=1}^\infty\frac{2}{(k+1)\pi}=+\infty.
> $$
> 这说明 $\sin x/x$ 的正部与负部积分同时发散，$\frac{\pi}{2}$ 完全来源于上限截断下的正负抵消。
> - **参数缩放规律**：对任意实数 $a\ne0$，作换元 $u=|a|x$ 并利用奇偶性，立即可得
> $$
> \int_0^\infty\frac{\sin(ax)}{x}\,dx=\frac{\pi}{2}\operatorname{sgn}(a).
> $$

## 证明的直观思路

面对 $\int_0^\infty\frac{\sin x}{x}\,dx$，最天真的想法是直接套用恒等式 $\frac1x=\int_0^\infty e^{-xy}\,dy$ 并交换 $x$ 与 $y$ 的积分次序；然而绝对值二重积分发散使这一步在逻辑上非法。即使加了 $e^{-\varepsilon x}$ 算出了 $D_\varepsilon=\frac{\pi}{2}-\arctan\varepsilon$，如果直接把 $\varepsilon\to0^+$ 塞进无穷区间积分号内，也会因为区间无界、缺少统一控制函数而撞墙（事实上 $e^{-\varepsilon x}|\sin x|/x$ 并没有可积的公共控制函数）。

破局的关键在于用**一致尾部估计（Abel 型极限）**绕开控制收敛定理：虽然整体没有绝对可积的公共控制函数，但利用分部积分把单调权 $\frac{e^{-\varepsilon x}}{x}$ 转移到端点，就能得到与 $\varepsilon$ 无关的尾部界 $\frac{2}{A}$，从而把“无穷区间的极限交换”安全地拆成“有限区间上的一致逼近 + 一致小尾部”。

## 复盘

Dirichlet 积分是处理“振荡分子配一阶衰减分母”的典范：先用拉普拉斯表示把有理分母 $1/x$ 变成指数核，再用 $e^{-\varepsilon x}$ 换取 Fubini 合法性，最后以一致尾部控制收回极限。这一套“加阻尼 $\to$ 换序计算 $\to$ 一致估计撤阻尼”的流程，也是后续含参反常积分一致收敛与积分变换的标准模板。

## 补充

若 $f$ 是周期为 $\pi$ 的偶函数，在一个周期上黎曼可积，按[[Lobachevsky 积分与周期折叠|半周期配对]]可得
$$
\int_0^\infty \frac{\sin x}{x}f(x)\,dx=\int_0^{\pi/2} f(t)\,dt.
$$
折回同一区间后，带交错符号的倒数按对称次序合成 $\csc t$，恰好和 $\sin t$ 抵消。只假设周期性并不够。例如 $f(x)=\sin(2x)$ 同样以 $\pi$ 为周期，右端为 $1$。左端先在 $[\varepsilon,R]$ 上积化和差，再将第二项换元，得到
$$
\frac12\int_\varepsilon^R\frac{\cos x-\cos(3x)}x\,dx
=\frac12\left(\int_\varepsilon^{3\varepsilon}-\int_R^{3R}\right)\frac{\cos t}t\,dt
\longrightarrow\frac12\ln3.
$$
第一段用 $\cos t=1+O(t^2)$，第二段由 Dirichlet 判别趋零。

将 $1/x$ 换成一般幂权后，[[幂权正弦、余弦积分与正弦乘积积分|幂权三角积分]]仍可用指数核求出。乘积情形要先保留余弦之差在零点的二阶消失。

## 推广

### 推广：$\int_0^\infty\frac{\sin^p x}{x^q}\,dx$ 与含参阻尼的 Abel 连续性

1. **高次幂情形**：利用三角恒等式 $\sin^3 x=\frac{3\sin x-\sin 3x}{4}$，立刻算得 $\int_0^\infty\frac{\sin^3 x}{x}\,dx=\frac{3}{4}\cdot\frac{\pi}{2}-\frac{1}{4}\cdot\frac{\pi}{2}=\frac{\pi}{4}$；而对于 $\frac{\sin^2 x}{x^2}$（见下方自检），由于分母变为 $x^2$，它已经**绝对可积**。
2. **一般无穷积分的 Abel 定理**：Step 3 的一致尾部估计实际上证明了一个普遍原理——只要 $\int_0^\infty f(x)\,dx$ 条件收敛，则对任意 $\varepsilon>0$ 积分 $\int_0^\infty e^{-\varepsilon x}f(x)\,dx$ 必收敛，且当 $\varepsilon\to0^+$ 时极限必等于原反常积分（类比幂级数的 Abel 第二定理）。

## 其它视角

### 其它视角：复围道积分与周期化归约

除了拉普拉斯参数化，还有两条完全不同的经典路线也能算出 $\frac{\pi}{2}$：

1. **复平面挖洞围道（Jordan 引理）**：考虑 $\frac{e^{iz}}{z}$ 沿上半平面大圆弧 $\Gamma_R$（半径 $R\to\infty$）、绕过原点的小半圆 $\gamma_r$（半径 $r\to0^+$）及实轴两段 $[-R,-r]\cup[r,R]$ 构成的闭路。由 Cauchy 定理闭路积分为零；大圆弧由 Jordan 引理趋于 $0$，小半圆顺时针绕过一阶极点贡献 $-i\pi\operatorname{Res}_{z=0}\frac{e^{iz}}{z}=-i\pi$，实轴主值取虚部即得 $\int_{-\infty}^\infty\frac{\sin x}{x}\,dx=\pi$。
2. **实分析周期叠加（Lobachevsky 公式思路）**：把 $[0,\infty)$ 按 $\pi$ 切段利用 $\sin(x+k\pi)=(-1)^k\sin x$ 合并，或直接用 $\sum_{k=0}^\infty\frac{(-1)^k}{x+k\pi}$ 的部分分式展开与 $\frac{1}{\sin x}$ 对照，也能把无穷积分化为有限区间 $[0,\pi/2]$ 上的积分。

## 可提炼出的技术和思想

- [[高斯积分的极坐标证法]]：高斯积分绝对可积，换序只需 Tonelli；Dirichlet 积分仅条件收敛，必须先加 $e^{-\varepsilon x}$ 才能用 Fubini。
- [[Abel–Dirichlet判别法：部分积分有界乘单调趋零因子]]：本节 Step 1 收敛性与 Step 3 一致尾部界，本质上都是 Dirichlet 判别法的定量版。
- **Fourier 级数与 Gibbs 现象**：方波函数 $\operatorname{sgn}(x)$ 的 Fourier 部分和在跳跃点 $x=0$ 附近的过冲极限，恰好等于 $\frac{2}{\pi}\int_0^\pi\frac{\sin t}{t}\,dt\approx 1.17898$，其中 $\frac{2}{\pi}\int_0^\infty\frac{\sin t}{t}\,dt=1$ 保证了远离跳跃点处收敛到阶跃高度 $1$。

- [[含参积分的升维构造：微分闭环与坐标旋转]]　把 $1/x$ 写成指数核对参数的积分。换序之前先加阻尼，最后再一致估计尾项。

## 应用和例子

### 应用：信号处理中的 sinc 滤波器与阶跃响应

在数字信号处理中，$\operatorname{sinc}(t)=\frac{\sin(\pi t)}{\pi t}$ 是理想低通滤波器的冲激响应。将矩形窗函数 $\mathbf{1}_{[-W,W]}(\omega)$ 作 Fourier 逆变换，就得到时间域的 $\operatorname{sinc}$ 核；其全轴积分

$$
\int_{-\infty}^\infty\frac{\sin(\pi t)}{\pi t}\,dt=1
$$

保证了理想低通滤波器对直流分量（常值信号）的增益恰好为 $1$，不会发生幅度漂移。

**练习**

利用 Dirichlet 积分的结果，计算反常积分 $\int_0^\infty\frac{\sin^2 x}{x^2}\,dx$。

> [!question]- 提示
> 在有限区间 $[\delta,R]$ 上对 $\frac{1}{x^2}\,dx=-d\!\left(\frac{1}{x}\right)$ 作分部积分，再用二倍角公式化回 Dirichlet 积分的缩放形式。

> [!tip]- 答案
> 对 $0<\delta<R$ 分部积分，得
> $$
> \int_\delta^R\frac{\sin^2 x}{x^2}\,dx
> =\left[-\frac{\sin^2 x}{x}\right]_\delta^R+\int_\delta^R\frac{2\sin x\cos x}{x}\,dx
> =\frac{\sin^2\delta}{\delta}-\frac{\sin^2 R}{R}+\int_\delta^R\frac{\sin(2x)}{x}\,dx.
> $$
> 令 $\delta\to0^+$、$R\to\infty$，两个边界项均趋于 $0$，而最后一项经 $u=2x$ 化为 $\int_0^\infty\frac{\sin u}{u}\,du=\frac{\pi}{2}$。因此
> $$
> \int_0^\infty\frac{\sin^2 x}{x^2}\,dx=\frac{\pi}{2}.
> $$

在[[Dirichlet 积分的频率参数与指数阻尼|频率与阻尼的比较]]中，直接对频率求导会破坏尾部衰减。反过来，若先把正频率下的 Dirichlet 积分算成常数，就可以继续对[[柯西核的余弦变换与零点单侧导数|柯西核余弦变换]]的余项求导。

### 方波的第一处过冲

令 $0<x<\pi$，
$$
S_n(x)=\frac2\pi\int_0^x\frac{\sin(2nt)}{\sin t}\,dt
=\frac4\pi\sum_{k=1}^n\frac{\sin((2k-1)x)}{2k-1}.
$$
等号由 $2\sin t\sum_{k=1}^n\cos((2k-1)t)=\sin(2nt)$ 得到。因 $1/\sin t-1/t$ 在零点可光滑延拓为 $0$（展开 $\sin t$ 即得），固定 $x$ 时该差乘 $\sin(2nt)$ 后积分趋零（分部积分一次即可），故
$$
S_n(x)=\frac2\pi\int_0^{2nx}\frac{\sin u}u\,du+o(1)\to1 .
$$
又 $S_n(\pi-x)=S_n(x)$，只需考虑 $0<x\le\pi/2$。在此区间上 $1/\sin t$ 递减，正弦各半波的积分绝对值依次递减，相邻极大值之差为先负后正的两段之和，严格小于零。故首个极大点 $\pi/(2n)$ 也是全局最大点。换元 $u=2nt$，由 $t/\sin t$ 在缩小区间上一致趋于 $1$，
$$
S_n\!\left(\frac{\pi}{2n}\right)\to\frac2\pi\int_0^\pi\frac{\sin u}u\,du>1.
$$
最后一个严格不等式来自 $\pi$ 以后的交错半波，首段为负且绝对值递减。最大点趋向跳跃点，过冲的高度却不趋零。

> [[00 积分计算与特殊函数总览|06 · 积分计算与特殊函数]]　›　[[00 积分计算与特殊函数总览#08 · Dirichlet 积分及其变式|Dirichlet 积分及其变式]]　·　专题内顺序 **01 / 05**

---
[[数学分析导读|数学分析导读]]　·　[[sinc平方积分：分部积分归结为Dirichlet尾项|下一页]]
