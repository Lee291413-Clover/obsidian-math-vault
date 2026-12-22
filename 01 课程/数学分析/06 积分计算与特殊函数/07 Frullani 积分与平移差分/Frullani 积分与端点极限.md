---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 定积分
  - 细讲
状态: 待审
created: 2026-12-18
updated: 2026-12-19
理论块: 定积分理论
理论代码: I
aliases:
- "Frullani积分：缩放差商在对数尺度上读出两个端点值"
- "03 Frullani积分：缩放差商在对数尺度上读出两个端点值"
- "19 Frullani积分：缩放差商在对数尺度上读出两个端点值"
块内顺序: 19
块内总数: 62
知识大类: "积分计算与特殊函数"
大类序号: 6
专题: "Frullani 积分与平移差分"
专题序号: 7
专题内顺序: 1
专题内总数: 3
顺序: 239
---

## theorem

设 $f$ 在 $(0,\infty)$ 上连续，且两个端点处的有限极限
$$
L=\lim_{x\to 0^+}f(x),\qquad M=\lim_{x\to +\infty}f(x)
$$
都存在。对任意 $a,b>0$，反常积分收敛，且有 Frullani 公式
$$
\int_0^\infty\frac{f(ax)-f(bx)}{x}\,dx=(L-M)\ln\frac{b}{a}.
$$
也可以等价地写成 $(M-L)\ln(a/b)$；两种写法只是把正负号同时翻过来，符号必须保持一致。

## 直观理解

一条在 $(0,\infty)$ 上的积分，为什么最终只取决于 $0^+$ 和 $+\infty$ 两个端点的极限，而与 $f$ 在中间如何起伏毫无关系？

关键在于积分测度 $\frac{dx}{x}=d(\ln x)$ 具有伸缩不变性。换到对数坐标 $t=\ln x$ 上来看，把自变量乘上常数 $a$ 或 $b$，对应的不过是把函数图像整体平移 $\ln a$ 或 $\ln b$。于是 $\int_0^\infty\frac{f(ax)-f(bx)}{x}\,dx$ 实际上是在对数轴上把同一个函数与其平移后的副本相减：中间无限长的部分完全重叠并相互抵消，唯一留下的只有左端靠近 $0^+$ 和右端靠近 $+\infty$ 的两小段“错位尾巴”。

无论 $a$ 和 $b$ 具体取多少，这两段错位尾巴在对数尺度上的宽度都恰好是 $|\ln b-\ln a|=|\ln(b/a)|$。由于 $f$ 在两端分别趋于常数 $L$ 与 $M$，把几乎常数的函数对 $d(\ln x)$ 积分，自然就只剩下左端的 $L\ln(b/a)$ 减去右端的 $M\ln(b/a)$。

![[07 数学插图/数学分析专题/数析-06-02 对数轴上的两个平移区间.svg]]

## proof

**Step 1**　先在有限闭区间 $[\delta,A]$ 上截断并拆分

先设 $b>a>0$。取 $0<\delta<A$ 且使 $aA>b\delta$，记截断积分为
$$
I(\delta,A)=\int_\delta^A\frac{f(ax)-f(bx)}{x}\,dx.
$$
因为 $f$ 在 $(0,\infty)$ 上连续且 $x$ 远离 $0$，被积函数的两项在 $[\delta,A]$ 上各自可积。分别作换元 $u=ax$ 与 $u=bx$，并利用 $\frac{dx}{x}=\frac{du}{u}$，得到
$$
\begin{aligned}
I(\delta,A)
&=\int_{a\delta}^{aA}\frac{f(u)}{u}\,du-\int_{b\delta}^{bA}\frac{f(u)}{u}\,du\\
&=\left(\int_{a\delta}^{b\delta}\frac{f(u)}{u}\,du+\int_{b\delta}^{aA}\frac{f(u)}{u}\,du\right)
-\left(\int_{b\delta}^{aA}\frac{f(u)}{u}\,du+\int_{aA}^{bA}\frac{f(u)}{u}\,du\right)\\
&=\int_{a\delta}^{b\delta}\frac{f(u)}{u}\,du-\int_{aA}^{bA}\frac{f(u)}{u}\,du.
\end{aligned}
$$

**Step 2**　用积分第一中值定理提取两端的剩余窗口

在闭区间 $[a\delta,b\delta]$ 上，$f$ 连续且正权函数 $\frac{1}{u}>0$ 不变号。由积分第一中值定理，存在 $\xi_\delta\in[a\delta,b\delta]$，使得
$$
\int_{a\delta}^{b\delta}\frac{f(u)}{u}\,du
=f(\xi_\delta)\int_{a\delta}^{b\delta}\frac{du}{u}
=f(\xi_\delta)\ln\frac{b}{a}.
$$
同理，在 $[aA,bA]$ 上存在 $\eta_A\in[aA,bA]$，使得
$$
\int_{aA}^{bA}\frac{f(u)}{u}\,du
=f(\eta_A)\ln\frac{b}{a}.
$$

**Step 3**　分别取 $\delta\to 0^+$ 与 $A\to +\infty$ 验证反常积分收敛

当 $\delta\to 0^+$ 时，由 $a\delta\le\xi_\delta\le b\delta$ 可知 $\xi_\delta\to 0^+$，从而 $f(\xi_\delta)\to L$；当 $A\to +\infty$ 时，由 $\eta_A\ge aA\to +\infty$ 可知 $f(\eta_A)\to M$。由此得到两个独立的单侧极限：
$$
\lim_{\delta\to 0^+}I(\delta,A)=L\ln\frac{b}{a}-\int_{aA}^{bA}\frac{f(u)}{u}\,du,
\qquad
\lim_{A\to +\infty}I(\delta,A)=\int_{a\delta}^{b\delta}\frac{f(u)}{u}\,du-M\ln\frac{b}{a}.
$$
再对上式分别取 $A\to +\infty$ 与 $\delta\to 0^+$，两侧都收敛到同一个有限值 $(L-M)\ln\frac{b}{a}$。因此反常积分 $\int_0^\infty\frac{f(ax)-f(bx)}{x}\,dx$ 收敛，且
$$
\int_0^\infty\frac{f(ax)-f(bx)}{x}\,dx=(L-M)\ln\frac{b}{a}.
$$

**Step 4**　补全 $b<a$ 与 $a=b$ 的情形

若 $b<a$，交换 $a$ 与 $b$ 后，积分号内改变符号，右端的 $\ln\frac{b}{a}=-\ln\frac{a}{b}$ 也同时改变符号，公式仍然成立；若 $a=b$，被积函数恒为零，两边都等于 $0$。

> [!note]- Remark　为什么必须分别取极限，以及如何快速核对符号
> 1. **双端反常积分的严格定义**：$\int_0^\infty$ 收敛要求下限 $\delta\to 0^+$ 与上限 $A\to +\infty$ 彼此独立存在，而不能只看成某种对称截断的柯西主值。上面 Step 1 把 $I(\delta,A)$ 拆成了只含 $\delta$ 的一项与只含 $A$ 的一项，正好保证了两个极限可以完全独立地取。
> 2. **符号快速验算**：记忆公式时容易把 $(L-M)\ln(b/a)$ 的正负号记反。只需想一个直观例子：若 $b>a$ 且 $f$ 单调递减，则 $f(ax)>f(bx)$，被积函数为正，积分必然为正；此时 $L>M$ 且 $\ln(b/a)>0$，恰好与 $(L-M)\ln(b/a)>0$ 一致。

## 证明的直观思路

初看这个积分，最容易想到的做法是直接拆成两项 $\int_0^\infty\frac{f(ax)}{x}\,dx-\int_0^\infty\frac{f(bx)}{x}\,dx$，再分别作换元 $u=ax$ 与 $u=bx$。但这步一出手就会撞墙：只要 $L\neq 0$ 或 $M\neq 0$，单侧积分 $\int_0^\infty\frac{f(u)}{u}\,du$ 在 $0^+$ 或 $+\infty$ 处通常各自发散（例如 $f(u)=e^{-u}$ 时，虽然无穷远收敛，但 $\int_0^\varepsilon\frac{e^{-u}}{u}\,du=+\infty$），不能把两个发散积分直接相减。

解决这个矛盾的办法很简单：先不在两端取极限，而是把积分截断在有限闭区间 $[\delta,A]$（$0<\delta<A$）上。在 $[\delta,A]$ 上两项都是正常的定积分，拆分与换元完全合法；等它们在 $u$ 轴上合并消去重叠的中间段 $[b\delta,aA]$ 之后，再分别让 $\delta\to 0^+$ 和 $A\to +\infty$。

## 复盘

Frullani 积分的本质是在对数尺度 $d(\ln x)=dx/x$ 上比较函数与其缩放副本的差，利用重叠抵消把全局积分压成两端窗口的极限差。

| 关键步骤 | 作用 | 如果跳过会怎样 |
| --- | --- | --- |
| 先截断到 $[\delta,A]$ | 使两项成为有限定积分，可合法拆分换元 | 直接拆分会出现 $\infty-\infty$ 的无意义运算 |
| 消去重叠区间 $[b\delta,aA]$ | 把积分压成 $[a\delta,b\delta]$ 与 $[aA,bA]$ 两段 | 无法分离出 $0^+$ 与 $+\infty$ 两个独立端点 |
| 积分第一中值定理 | 用连续性与 $\frac{1}{u}>0$ 抽出 $f(\xi_\delta),f(\eta_A)$ | 难以把非单调、不可导的 $f$ 统一纳入证明 |

## 补充

### 常见特例

1. **指数差商**：取 $f(x)=e^{-x}$，则 $L=1$、$M=0$，于是
   $$
   \int_0^\infty\frac{e^{-ax}-e^{-bx}}{x}\,dx=\ln\frac{b}{a}.
   $$
2. **反正切差商**：取 $f(x)=\arctan x$，$a=2,b=1$，则 $L=0$、$M=\frac{\pi}{2}$，于是
   $$
   \int_0^\infty\frac{\arctan(2x)-\arctan x}{x}\,dx=\left(0-\frac{\pi}{2}\right)\ln\frac{1}{2}=\frac{\pi}{2}\ln 2>0.
   $$
   从 $x>0$ 时 $\arctan(2x)>\arctan x$ 也可以直接看出积分值为正。

### 端点极限是充分条件，而非必要条件

证明只用到了 $f$ 在 $(0,\infty)$ 内的连续性与两端的有限极限，并没有假设 $f$ 单调或可导。同时，端点极限存在只是收敛的**充分条件**：

- 取 $f(x)=\sin x$，它在 $+\infty$ 处没有极限，但由 Dirichlet 判别法可知 $\int_0^\infty\frac{\sin(ax)-\sin(bx)}{x}\,dx$ 依然条件收敛（且两项分别收敛到 $\frac{\pi}{2}$，相减为 $0$）。
- 反过来，若没有这种高频振荡抵消，端点极限缺失时积分通常不再收敛。

## 推广

### 端点没有函数极限时

设 $f$ 在正半轴局部可积，$a,b>0$。令 $0<\delta<R$，分别换元得
$$
\int_\delta^R\frac{f(ax)-f(bx)}x\,dx
=W(\delta)-W(R),\qquad W(A)=\int_{aA}^{bA}\frac{f(t)}t\,dt .
$$
故在任一端点，只需知道这一段的极限。若在该端点有局部绝对连续的原函数 $F$ 满足 $F'=f$ 几乎处处且 $F(t)/t\to M$，记 $G(t)=F(t)-Mt$。分部积分得
$$
W(A)-M\ln\frac ba
=\left[\frac{G(t)}t\right]_{aA}^{bA}
+\int_{aA}^{bA}\frac{G(t)}{t^2}\,dt .
$$
右端绝对值不超过 $(2+|\ln(b/a)|)$ 乘以这段上 $|G(t)/t|$ 的上确界，故趋于零。两端分别有平均极限 $M_0,M_\infty$ 时，整个差的积分为 $(M_0-M_\infty)\ln(b/a)$。零端的原函数须选取趋零的那一个。

特别地，周期函数在无穷远处的平均极限就是一个周期的均值，因为整周期外的剩余积分有界。另一个常用条件是 $\int_1^\infty f(t)\,dt/t$ 收敛，这时 Cauchy 准则直接推出 $W(A)\to0$。例如 $f(t)=\cos t$ 在无穷远没有函数极限，但周期平均为零，故 $\int_0^\infty(\cos ax-\cos bx)\,dx/x=\ln(b/a)$。

## 可提炼出的技术和思想

- [[无穷积分尾部控制与对数尺度判别]]　在对数坐标下，乘法缩放变成平移。中间部分相消，剩下两个端点附近等长的积分。
- [[含参积分的升维构造：微分闭环与坐标旋转]]　两个参数只通过比例 $b/a$ 进入结果。先比较截断积分能避免把两个发散积分分开计算。

## 应用和例子

**练习**

不看正文，试着回答下面两个问题：

1. 为什么计算 $\int_0^\infty\frac{f(ax)-f(bx)}{x}\,dx$ 时，不能直接拆成 $\int_0^\infty\frac{f(ax)}{x}\,dx-\int_0^\infty\frac{f(bx)}{x}\,dx$ 再分别换元？
2. 对于 $f(x)=\cos x$，积分 $\int_0^\infty\frac{\cos(ax)-\cos(bx)}{x}\,dx$ 还能直接套用 Frullani 公式吗？如果不能，该如何求出它的值？

> [!question]- 提示
> 第 1 问检查 $\int_0^\infty\frac{f(u)}{u}\,du$ 在 $0^+$ 和 $+\infty$ 的敛散性；第 2 问沿用“先截断 $[\delta,A]$ 再消重叠”的步骤，对无穷远窗口 $[aA,bA]$ 使用分部积分或 Dirichlet 判别法。

> [!tip]- 答案
> 1. 因为只要 $L\neq 0$ 或 $M\neq 0$，单侧积分 $\int_0^\infty\frac{f(u)}{u}\,du$ 在 $0^+$ 或 $+\infty$ 处通常发散，不能把发散积分直接拆开相减；必须先在 $[\delta,A]$ 上截断，消去重叠区间 $[b\delta,aA]$ 后再分别让 $\delta\to 0^+$ 与 $A\to +\infty$。
> 2. 不能直接套用公式结论，因为 $\lim_{x\to +\infty}\cos x$ 不存在。但仍可在 $[\delta,A]$ 上化为 $\int_{a\delta}^{b\delta}\frac{\cos u}{u}\,du-\int_{aA}^{bA}\frac{\cos u}{u}\,du$：当 $\delta\to 0^+$ 时，由 $\cos 0=1$ 得前一项趋于 $\ln\frac{b}{a}$；当 $A\to +\infty$ 时，分部积分可得 $\int_{aA}^{bA}\frac{\cos u}{u}\,du=\left.\frac{\sin u}{u}\right|_{aA}^{bA}+\int_{aA}^{bA}\frac{\sin u}{u^2}\,du\to 0$。因此该积分收敛且仍等于 $\ln\frac{b}{a}$。

指数核下的两个尺度可以由[[正切换元与指数差商积分|正切换元]]自然产生。若再令 $u=e^{-t}$，就得到[[对数分母的幂差积分与多项式积分|对数分母的幂差积分]]，也能直接从幂指数求导证明。

### 根号端点与双曲正弦同时出现时

对 $\alpha>0$ 记 $\delta=\pi\alpha$。要算
$$
\lim_{\alpha\downarrow0}\left(
\frac1{2\alpha}-\int_1^\infty\frac{dx}{\sinh(\delta x)\sqrt{x^2-1}}
\right),
$$
先把第一项也写在相同的积分号里。由 $x=\sec\theta$ 有 $\int_1^\infty dx/(x\sqrt{x^2-1})=\pi/2$，所以括号内为
$$
\int_1^\infty\left(\frac1{\delta x}-\frac1{\sinh(\delta x)}\right)
\frac{dx}{\sqrt{x^2-1}}
=\int_0^\infty G\big(\sqrt{y^2+\delta^2}\big)\,dy ,
$$
其中令 $y=\delta\sqrt{x^2-1}$，$G(u)=(1/u-1/\sinh u)/u$。这样变换把会移动的端点固定在零处，根号也不再出现在分母的奇异位置。

由 $\sinh u=u+u^3/6+O(u^5)$ 有 $G(0+)=1/6$，而 $u\ge1$ 时 $0\le G(u)\le1/u^2$。因而在任意有限区间上一致收敛到 $G(y)$，上限 $R\ge1$ 以外的尾部至多为 $1/R$。极限就是 $\int_0^\infty G(y)\,dy$。

最后利用 $\coth(y/2)-\coth y=1/\sinh y$。令 $F(y)=\coth y-1/y$，则 $F(0+)=0,\ F(\infty)=1$，故
$$
\begin{aligned}
\int_\varepsilon^R G(y)\,dy
&=\int_\varepsilon^R \frac{F(y)-F(y/2)}y\,dy\\
&=\int_{R/2}^R\frac{F(t)}t\,dt
-\int_{\varepsilon/2}^{\varepsilon}\frac{F(t)}t\,dt
\longrightarrow(1-0)\ln2 .
\end{aligned}
$$
两段上 $dt/t$ 的总质量都等于 $\ln2$，而 $F$ 分别一致趋于一和零。

> [[00 积分计算与特殊函数总览|06 · 积分计算与特殊函数]]　›　[[00 积分计算与特殊函数总览#07 · Frullani 积分与平移差分|Frullani 积分与平移差分]]　·　专题内顺序 **01 / 03**

---
[[数学分析导读|数学分析导读]]　·　[[指数差商的平方积分：分部积分化成两条Frullani积分|下一页]]
