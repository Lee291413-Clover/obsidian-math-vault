---
tags:
  - math
  - 数学分析
  - 类型/例题
  - 反常积分
  - 细讲
aliases:
  - 分母含振荡扰动
  - "12 分母含振荡扰动：参数p以二分之一为临界值"
  - "61 分母含振荡扰动：参数p以二分之一为临界值"
状态: 已精修
created: 2026-12-18
updated: 2026-12-19
理论块: 定积分理论
理论代码: I
块内顺序: 61
块内总数: 62
知识大类: "反常积分与含参积分"
大类序号: 8
专题: "Abel 与 Dirichlet 判别、条件收敛"
专题序号: 3
专题内顺序: 6
专题内总数: 6
顺序: 249
---

## 命题

设 $p>0$，考察反常积分

$$
I_p=\int_0^\infty\frac{\sin x}{x^p+\sin x}\,dx.
$$

则：

1. 当 $p>1$ 时，$I_p$ **绝对收敛**；
2. 当 $\frac{1}{2}<p\le 1$ 时，$I_p$ **条件收敛**；
3. 当 $0<p\le\frac{1}{2}$ 时，$I_p=-\infty$（**发散**）。

## 直观理解

如果只看分母的主阶 $x^p$，很容易误以为分子是零均值振荡 $\sin x$，从而像 $\int_1^\infty\frac{\sin x}{x^p}\,dx$ 一样对所有 $p>0$ 都收敛。然而分母里的振荡扰动 $\sin x$ 会与分子产生**同频共振**：当 $\sin x>0$ 时分母变大（正贡献被压小），当 $\sin x<0$ 时分母变小（负贡献被放大），正负不再对称抵消，整体持续向负方向偏移！

代数上把商拆开后，二阶项 $-\frac{\sin^2 x}{x^p(x^p+\sin x)}$ 恒非正，其衰减阶数是 $x^{-2p}$，因此只有当 $2p>1$（即 $p>\frac{1}{2}$）时这股负向漂移才能被积分吸收。这就造就了两个截然不同的临界点：$p=1$ 控制绝对收敛，而 $p=\frac{1}{2}$ 控制条件收敛。

## proof

**Step 1**　原点与有限区间的正则性

在 $(0,\pi]$ 上 $\sin x\ge 0$ 且 $x^p>0$，故分母 $x^p+\sin x>0$；当 $x>\pi$ 时 $x^p>\pi^p>1$，故 $x^p+\sin x\ge x^p-1>0$。在 $x\to 0^+$ 时 $\sin x\sim x$：

- 若 $p>1$，被积函数 $\sim 1$；
- 若 $p=1$，被积函数 $\sim\frac{1}{2}$；
- 若 $0<p<1$，被积函数 $\sim x^{1-p}\to 0$。

因此被积函数在 $x=0$ 处可连续延拓，在 $[0,1]$ 上常义可积，只需研究 $[1,\infty)$ 上的尾部。

**Step 2**　$p>1$ 的情形——绝对收敛

当 $x\ge 2^{1/p}$ 时有 $x^p\ge 2$，故 $x^p+\sin x\ge x^p-1\ge\frac{1}{2}x^p$，从而

$$
\left|\frac{\sin x}{x^p+\sin x}\right|\le\frac{2}{x^p}.
$$

因为 $p>1$ 时 $\int_{2^{1/p}}^\infty\frac{dx}{x^p}<\infty$，由比较判别法，$I_p$ 绝对收敛。

**Step 3**　剥离主振荡与非负二阶项（判定 $p\le\frac{1}{2}$ 与 $\frac{1}{2}<p\le 1$ 的收敛性）

对一切 $x\ge 1$，分母严格为正，作代数恒等变形

$$
\frac{\sin x}{x^p+\sin x}=\underbrace{\frac{\sin x}{x^p}}_{A(x)}-\underbrace{\frac{\sin^2 x}{x^p(x^p+\sin x)}}_{B(x)}.
$$

- **主项 $A(x)$**：对一切 $p>0$，$\int_1^\infty\frac{\sin x}{x^p}\,dx$ 由 [[Abel–Dirichlet判别法：部分积分有界乘单调趋零因子|Dirichlet 判别法]] 收敛。
- **二阶项 $B(x)$**：当 $x\ge 2^{1/p}$ 时 $x^p\ge 2$，分母介于 $\frac{1}{2}x^p$ 与 $\frac{3}{2}x^p$ 之间，故
  $$
  \frac{2}{3}\frac{\sin^2 x}{x^{2p}}\le B(x)\le 2\frac{\sin^2 x}{x^{2p}}.
  $$
  利用 $\sin^2 x=\frac{1-\cos 2x}{2}$，其中 $\int_1^\infty\frac{\cos 2x}{x^{2p}}\,dx$ 对一切 $p>0$ 由 Dirichlet 判别法收敛，而 $\int_1^\infty\frac{dx}{x^{2p}}$ 收敛当且仅当 $2p>1$（即 $p>\frac{1}{2}$）。

因此：

- 当 $\frac{1}{2}<p\le 1$ 时，$\int_1^\infty B(x)\,dx<\infty$，从而 $I_p$ 收敛；
- 当 $0<p\le\frac{1}{2}$ 时，$\int_1^\infty B(x)\,dx=+\infty$，而 $\int_1^R A(x)\,dx$ 收敛，故 $\int_1^R(A(x)-B(x))\,dx\to -\infty$（$R\to+\infty$），即 $I_p=-\infty$。

**Step 4**　$0<p\le 1$ 时绝对值积分发散

在每个周期上取 $\sin x\ge\frac{1}{2}$ 的区间 $E_k=\left[2\pi k+\frac{\pi}{6},\,2\pi k+\frac{5\pi}{6}\right]$（$k\ge 1$）。在 $E_k$ 上 $x\ge 1$ 且 $x^p+\sin x\le x^p+1\le 2x^p$，故

$$
\left|\frac{\sin x}{x^p+\sin x}\right|\ge\frac{1}{4x^p}\ge\frac{1}{4\bigl(2\pi(k+1)\bigr)^p}.
$$

由于 $|E_k|=\frac{2\pi}{3}$，每段积分至少为常数倍的 $k^{-p}$。当 $p\le 1$ 时级数 $\sum_{k=1}^\infty k^{-p}=+\infty$，故 $\int_0^\infty\left|\frac{\sin x}{x^p+\sin x}\right|\,dx=+\infty$。结合 Step 3 即知 $\frac{1}{2}<p\le 1$ 时 $I_p$ 条件收敛。

> [!note]- Remark
> - **与 Taylor 展开的关系**：Step 3 的恒等变形 $A(x)-B(x)$ 本质上就是把 $\frac{u}{1+u}=u-\frac{u^2}{1+u}$（其中 $u=\frac{\sin x}{x^p}$）展开到**二阶精确余项**；这里无需继续展开到三阶，因为当 $p>\frac{1}{2}$ 时二阶余项自身已经绝对可积，而当 $p\le\frac{1}{2}$ 时二阶余项恰是非负发散项。
> - **两个临界点的机制彻底分离**：$p=1$ 控制一次项 $|\sin x|/x^p$ 的绝对面积是否有限；$p=1/2$ 控制二次共振项 $\sin^2 x/x^{2p}$ 的净偏置是否有限。

## 证明的直观思路

直接用 Dirichlet 判别法，需要验证 $1/(x^p+\sin x)$ 的单调性，而 $0<p<1$ 时分母的导数 $p x^{p-1}+\cos x$ 在尾部反复变号。先减去可判定的主项，恰有

$$
\frac{\sin x}{x^p+\sin x}-\frac{\sin x}{x^p}
=-\frac{\sin^2x}{x^p(x^p+\sin x)}.
$$

右端在尾部同号，分母与 $x^{2p}$ 等价。因此一次项的抵消与二次项的累积可以分开判断。

## 复盘

绝对收敛取决于 $|\sin x|/x^p$，通常收敛则取决于减去振荡主项后留下的 $\sin^2x/x^{2p}$。两者在每个周期上都有正的平均，因而临界值分别是 $1$ 与 $1/2$。[[正切复合积分的条件收敛与 Taylor 余项|正切复合积分]]也要检查余项的符号。若要从已知的非负可积量出发，[[单调非负函数可积的平方根加权判据|平方根加权判据]]中还可把未知函数拆成趋零因子与可积因子的乘积。

## 推广

### 推广：分母含一般有界振荡项 $\frac{\sin x}{x^p+g(x)}$

若将分母推广为 $x^p+g(x)$（其中 $g(x)$ 有界，$p>0$），同样做精确通分：

$$
\frac{\sin x}{x^p+g(x)}=\frac{\sin x}{x^p}-\frac{g(x)\sin x}{x^{2p}}+\frac{g(x)^2\sin x}{x^{2p}(x^p+g(x))}.
$$

- 当 $p>\frac{1}{3}$ 时第三项 $O(x^{-3p})$ 绝对可积，因此 $\frac{1}{3}<p\le 1$ 时的敛散性**完全取决于 $\int_1^\infty\frac{g(x)\sin x}{x^{2p}}\,dx$ 是否收敛**——即取决于 $g(x)$ 在基频 $\sin x$ 上是否有非零的 Fourier 投影系数！
- 例如取 $g(x)=\cos x$ 时，$\cos x\sin x=\frac{1}{2}\sin 2x$ 投影为零，从而 $p>\frac{1}{3}$ 必收敛（进一步展开到四阶仍无直流，实则对一切 $p>0$ 收敛）。

## 高阶/现代视角

### 高阶视角：信号整流与“对称破缺”的物理图像

从物理上看，$\sin x$ 在分母中扮演了**非线性调制器（或整流器）**的角色：原本均值为零的交流信号 $\sin x$ 经过非线性响应 $\frac{u}{1+u}$ 后，正半周被压缩（$\frac{|u|}{1+|u|}<|u|$），负半周被放大（$\frac{-|u|}{1-|u|}<-|u|$），导致每个周期的净积分严格为负。只要信号幅度按 $x^{-p}$ 衰减，二阶整流输出就按 $x^{-2p}$ 衰减，这正是物理中非线性器件“平方律检波（Square-law detection）”的数学原型。

## 可提炼出的技术和思想

- [[正切复合积分的条件收敛与 Taylor 余项]]：11 节的外层函数 $\tan u$ 是奇函数所以二阶直流消失，本节的外层函数 $\frac{u}{1+u}$ 非奇非偶所以二阶直流主导。
- [[Abel–Dirichlet判别法：部分积分有界乘单调趋零因子]]：负责收走展开后的主项 $\frac{\sin x}{x^p}$ 与倍频项 $\frac{\cos 2x}{x^{2p}}$。

- [[无穷积分尾部控制与对数尺度判别]]　展开分母后，二次项出现非零的周期平均，收敛条件因此涉及 $2p$。

## 应用和例子

### 实例对照：分子与分母振荡频率不同时的共振 vs. 失谐

考察更一般的分式振荡积分 $I(p;\omega_1,\omega_2)=\int_1^\infty\frac{\sin(\omega_1 x)}{x^p+\sin(\omega_2 x)}\,dx$（$p>0$）：

| 分子 / 分母组合 | 二阶交叉项 | 是否有直流净漂移 | 条件收敛临界点 |
| --- | --- | --- | --- |
| $\frac{\sin x}{x^p+\sin x}$（同频 $\omega_1=\omega_2$） | $-\frac{\sin^2 x}{x^{2p}}$ | 有（$-\frac{1}{2x^{2p}}$） | $p=\frac{1}{2}$ |
| $\frac{\sin x}{x^p+\cos x}$（正交同频，相位差 $\pi/2$） | $-\frac{\sin x\cos x}{x^{2p}}=-\frac{\sin 2x}{2x^{2p}}$ | **无**（二阶项仍是零均值振荡！） | 看三阶项 $\frac{\sin x\cos^2 x}{x^{3p}}$，零均值！**所有 $p>0$ 均收敛** |
| $\frac{\sin x}{x^p+\sin(2x)}$（倍频） | $-\frac{\sin x\sin 2x}{x^{2p}}$ | 无（积化和差为 $\cos x-\cos 3x$）；但**三阶项**含 $\sin x\sin^2(2x)$ 也零均值 | 若出现 $\sin^2 x\sin(2x)$ 或奇偶匹配（如分子 $\sin 2x$、分母 $\sin x$），三阶项 $\frac{\sin 2x\sin^2 x}{x^{3p}}$ 仍零均值；而若分子 $\cos 2x$、分母 $\sin x$，三阶项 $\frac{\cos 2x\sin^2 x}{x^{3p}}$ 含直流 $-\frac{1}{4x^{3p}}$，临界变为 $p=\frac{1}{3}$！ |

### 应用：快速判别分式三角反常积分的绝对/条件收敛区间

对于同类带参积分 $\int_1^\infty\frac{\cos x}{x^p+a\cos x+b\sin x}\,dx$（$a,b\neq 0,p>0$），直接心算通分后的二阶项 $-\frac{\cos x(a\cos x+b\sin x)}{x^{2p}}$：因 $\cos^2 x$ 直流为 $1/2$ 而 $\cos x\sin x$ 直流为 $0$，立即得出条件收敛区间为 $p\in(\frac{1}{2},1]$、绝对收敛为 $p>1$、$p\in(0,\frac{1}{2}]$ 时发散至 $-\operatorname{sgn}(a)\cdot\infty$。

**练习**

若将本题分子与分母中的 $\sin x$ 符号改变，考察 $J_p=\int_0^\infty\frac{\sin x}{x^p-\sin x}\,dx$（$p>0$），在 $0<p\le\frac{1}{2}$ 时它是发散到 $+\infty$ 还是 $-\infty$？

> [!question]- 提示
> 做同样的通分分解 $\frac{\sin x}{x^p-\sin x}=\frac{\sin x}{x^p}+\frac{\sin^2 x}{x^p(x^p-\sin x)}$，注意第二项前面的正负号。

> [!tip]- 答案
> **发散到 $+\infty$。** 此时二阶共振项 $+\frac{\sin^2 x}{x^p(x^p-\sin x)}$ 在 $x$ 充分大时**恒非负**（正半周分母变小被放大，负半周分母变大被压小），当 $0<p\le\frac{1}{2}$ 时其积分为 $+\infty$，而一次项 $\int_1^\infty\frac{\sin x}{x^p}\,dx$ 收敛，故 $J_p=+\infty$。

> [[00 反常积分与含参积分总览|08 · 反常积分与含参积分]]　›　[[00 反常积分与含参积分总览#03 · Abel 与 Dirichlet 判别、条件收敛|Abel 与 Dirichlet 判别、条件收敛]]　·　专题内顺序 **06 / 06**

---
[[正切复合积分的条件收敛与 Taylor 余项|上一页]]　·　[[数学分析导读|数学分析导读]]
