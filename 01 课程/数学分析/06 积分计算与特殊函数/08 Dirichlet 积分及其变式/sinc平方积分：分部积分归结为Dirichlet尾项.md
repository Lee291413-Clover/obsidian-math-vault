---
tags:
  - math
  - 数学分析
  - 类型/推论
  - 方法/渐近分析
  - 细讲
aliases:
  - sinc平方积分
  - sin²y/y²的积分
  - "34 sinc平方积分：分部积分归结为Dirichlet尾项"
  - "58 sinc平方积分：分部积分归结为Dirichlet尾项"
理论块: 定积分理论
理论代码: I
块内顺序: 58
块内总数: 62
知识大类: "积分计算与特殊函数"
大类序号: 6
专题: "Dirichlet 积分及其变式"
专题序号: 8
专题内顺序: 2
专题内总数: 5
顺序: 243
---

## proposition

约定被积函数 $\frac{\sin^2 y}{y^2}$ 在 $y=0$ 处取连续延拓值 $1$。对 $x>0$，定义 $\operatorname{sinc}^2$ 积分

$$
I(x):=\int_0^x\frac{\sin^2 y}{y^2}\,\mathrm{d}y.
$$

当 $x\to+\infty$ 时，广义积分收敛于 $\frac{\pi}{2}$，且成立带有一阶非振荡修正的渐近展开：

$$
I(x)=\frac{\pi}{2}-\frac{1}{2x}+O\!\left(\frac{1}{x^2}\right). \tag{1}
$$

特别地，$I(x)$ 在 $(0,\infty)$ 上一致有界且严格单调递增。

## 直观理解

虽然 $I(x)$ 的总质量 $\frac{\pi}{2}$ 可以通过分部积分直接归结为 [[Dirichlet积分：Laplace正则化与分部积分尾项|Dirichlet 积分]] $D(2x)$ 的极限，但 $(1)$ 式中最令人意外的是一阶尾项 $-\frac{1}{2x}$ 竟然是**纯单调、无振荡**的——要知道 $D(2x)$ 本身还带着 $-\frac{\cos(2x)}{2x}$ 的振荡尾巴！

这是因为分部积分产生的边界项 $-\frac{\sin^2 x}{x}=-\frac{1}{2x}+\frac{\cos(2x)}{2x}$ 中，恰好藏着一个同量级、反符号的振荡项 $\frac{\cos(2x)}{2x}$，它与 $D(2x)$ 的首个振荡尾项精确相消，只把纯平均趋势 $-\frac{1}{2x}$ 留到了 $O(x^{-1})$ 主部。

## proof

**Step 1**　分部积分将 $I(x)$ 归结为 Dirichlet 积分 $D(2x)$

注意到 $\mathrm{d}\bigl(-\frac{1}{y}\bigr)=\frac{\mathrm{d}y}{y^2}$ 且 $\frac{\sin^2 y}{y}\to 0$（$y\to 0^+$），对 $I(x)$ 作一次分部积分，并利用 $\sin(2y)=2\sin y\cos y$ 及换元 $u=2y$：

$$
\begin{aligned}
I(x)
&=\left[-\frac{\sin^2 y}{y}\right]_0^x+\int_0^x\frac{\sin(2y)}{y}\,\mathrm{d}y\\
&=-\frac{\sin^2 x}{x}+\int_0^{2x}\frac{\sin u}{u}\,\mathrm{d}u=-\frac{\sin^2 x}{x}+D(2x).
\end{aligned} \tag{2}
$$

**Step 2**　代入 $D(2x)$ 的尾项展开并验证振荡抵消

由 [[Dirichlet积分：Laplace正则化与分部积分尾项]]，当 $X\to+\infty$ 时，

$$
D(X)=\frac{\pi}{2}-\frac{\cos X}{X}+O\!\left(\frac{1}{X^2}\right). \tag{3}
$$

将 $X=2x$ 代入 $(3)$ 式，同时在边界项中使用倍角公式 $\sin^2 x=\frac{1-\cos(2x)}{2}$，代入 $(2)$ 式：

$$
\begin{aligned}
I(x)
&=-\frac{1-\cos(2x)}{2x}+\frac{\pi}{2}-\frac{\cos(2x)}{2x}+O\!\left(\frac{1}{x^2}\right)\\
&=\frac{\pi}{2}-\frac{1}{2x}+O\!\left(\frac{1}{x^2}\right).
\end{aligned}
$$

这就确立了 $(1)$ 式，取极限 $x\to+\infty$ 亦即得到 $\int_0^\infty\frac{\sin^2 y}{y^2}\,\mathrm{d}y=\frac{\pi}{2}$。

> [!note]- Remark
> 若仅使用极限 $D(2x)\to\frac{\pi}{2}$ 而忽略 $D(2x)$ 中的 $-\frac{\cos(2x)}{2x}$ 项，则无法消除边界项中的 $\frac{\cos(2x)}{2x}$，也就得不到精确的 $-\frac{1}{2x}$ 主部。

## 证明的直观思路

如果直接把尾部 $R(x):=\int_x^\infty\frac{\sin^2 y}{y^2}\,\mathrm{d}y$ 中的 $\sin^2 y$ 粗略替换为周期平均值 $\frac{1}{2}$，虽能猜出主项 $\frac{1}{2x}$，却无法严格控制振荡误差是否为 $O(x^{-2})$。通过先作一次分部积分把 $y^{-2}$ 降阶为 $y^{-1}$，将问题整体归结为 $D(2x)$，再用倍角公式展开边界项，就能让两个同频振荡项 $\pm\frac{\cos(2x)}{2x}$ 在代数上显式抵消。

## 复盘

- **渐近等价不能随意求导**：从尾部看，$R(x)=\frac{\pi}{2}-I(x)=\frac{1}{2x}+O(x^{-2})$ 确实光滑到 $O(x^{-1})$ 阶；但不能对 $R(x)\sim\frac{1}{2x}$ 直接求导，因为实际导数 $R'(x)=-\frac{\sin^2 x}{x^2}=-\frac{1}{2x^2}+\frac{\cos(2x)}{2x^2}$ 在 $0$ 与 $-\frac{1}{x^2}$ 之间振荡，与 $-\frac{1}{2x^2}$ 之比并不存在极限。
- **绝对可积与条件收敛的桥梁**：$\frac{\sin^2 y}{y^2}$ 本身在 $[0,\infty)$ 上绝对可积，分部积分却把它变成了一个条件收敛的 Dirichlet 积分外加边界项，体现出奇异核降阶后“用振荡收敛换取阶数信息”的技巧。

## 补充

若再乘以周期为 $\pi$ 的偶函数，[[Lobachevsky 积分与周期折叠|Lobachevsky 积分公式]]说明一次与平方两种核仍产生相同的积分值，原因在于余割和余切导数的部分分式。

[[幂权正弦、余弦积分与正弦乘积积分|两种频率的正弦乘积积分]]在幂次为二时只取决于较小的频率，令两频率相等便回到平方积分。

让第二个正弦商平移 $y$，[[正弦商的自卷积与三个正弦商的二重积分|平方积分便成为自卷积公式]]。把第三个因子配上后还可算出一个二重积分。

### 尾部 $R(x)$ 的高阶渐近结构

利用 $(2)$ 式与 $(3)$ 式之后更高阶的 $D(2x)$ 展开，也可继续写出 $R(x)$ 的下一阶振荡项：

$$
R(x)=\frac{1}{2x}-\frac{\sin(2x)}{4x^2}+O\!\left(\frac{1}{x^3}\right).
$$

可见 $O(x^{-2})$ 阶的振荡并未完全消失，正是这一项在求导后贡献了导数中的 $\frac{\cos(2x)}{2x^2}$ 振荡主部。

## 可提炼出的技术和思想

- [[Dirichlet积分：Laplace正则化与分部积分尾项]]：本页通过一次分部积分直接归结为其 $D(2x)$ 尾项展开。
- [[正弦平方积分：余弦积分与欧拉常数的对数渐近]]：同为 $\sin^2 y$ 分子，分母为 $y$ 时积分对数发散，分母为 $y^2$ 时积分绝对收敛于 $\frac{\pi}{2}$。
- [[周期尖峰核的平均：离散化后的Riemann逼近]]：同样探讨振荡平方核的平均行为与积分极限。

## 应用和例子

**练习**

求积分 $J(x):=\int_0^x\frac{\sin^2(3y)}{y^2}\,\mathrm{d}y$ 当 $x\to+\infty$ 时精确到 $O(x^{-2})$ 的渐近展开。

> [!question]- 提示
> 作变量替换 $v=3y$，注意 $\frac{\mathrm{d}y}{y^2}=3\,\frac{\mathrm{d}v}{v^2}$，将 $J(x)$ 化为 $3I(3x)$。

> [!tip]- 答案
> 令 $v=3y$，则 $\mathrm{d}y=\frac{\mathrm{d}v}{3}$ 且 $y^2=\frac{v^2}{9}$，故
> 
> $$
> J(x)=3\int_0^{3x}\frac{\sin^2 v}{v^2}\,\mathrm{d}v=3I(3x).
> $$
> 
> 代入 $(1)$ 式得
> 
> $$
> J(x)=3\left[\frac{\pi}{2}-\frac{1}{6x}+O\!\left(\frac{1}{x^2}\right)\right]=\frac{3\pi}{2}-\frac{1}{2x}+O\!\left(\frac{1}{x^2}\right).
> $$

这里的平方出现在振幅上。若平方改在相位里，[[Dirichlet 积分的频率参数与指数阻尼|平方相位的正弦积分]]只需换元 $t=x^2$，微元 $dx/x$ 随之变为 $dt/(2t)$。

### 差的幂为何总是圆周率的有理倍数

对正整数 $n$，令
$$
I_n=\int_0^\infty\left(1-x^2\sin^2(1/x)\right)^n\,dx
=\int_0^\infty\frac{(1-(\sin t/t)^2)^n}{t^2}\,dt .
$$
零点处分子为 $O(t^{2n})$，无穷远处分子有界。不能将二项式逐项拆成积分，因为各项在零点发散。利用 $\sum_{k=0}^n(-1)^k\binom nk=0$，先从每项减去相同的常数，得到
$$
I_n=\sum_{k=1}^n(-1)^{k+1}\binom nk
\int_0^\infty\frac{t^{2k}-\sin^{2k} t}{t^{2k+2}}\,dt .
$$
对第 $k$ 个积分连续分部积分 $2k+1$ 次，记 $P(t)=t^{2k}-\sin^{2k}t$。所产生的边界项均为常数乘 $P^{(j)}(t)/t^{2k+1-j}$（$0\le j\le 2k$）。零点处 $P^{(j)}=O(t^{2k+2-j})$，无穷远处为 $O(t^{2k-j})$，故各项都趋零。剩下
$$
\frac1{(2k+1)!}\int_0^\infty\frac{P^{(2k+1)}(t)}t\,dt .
$$
由[[三角幂积分与复指数降阶|三角幂降阶]]，$\sin^{2k} t$ 是常数与 $\cos(2jt)$（$1\le j\le k$）的有理线性组合。奇数次求导后只剩整数频率的正弦，系数仍为有理数。每个正频率的[[Dirichlet 积分的 Laplace 参数法|Dirichlet 积分]]都等于 $\pi/2$，故 $I_n/\pi$ 为有理数。例如 $n=1$ 时 $P'''=4\sin(2t)$，得到 $I_1=\pi/3$。

> [[00 积分计算与特殊函数总览|06 · 积分计算与特殊函数]]　›　[[00 积分计算与特殊函数总览#08 · Dirichlet 积分及其变式|Dirichlet 积分及其变式]]　·　专题内顺序 **02 / 05**

---
[[Dirichlet 积分的 Laplace 参数法|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[Lobachevsky 积分与周期折叠|下一页]]
