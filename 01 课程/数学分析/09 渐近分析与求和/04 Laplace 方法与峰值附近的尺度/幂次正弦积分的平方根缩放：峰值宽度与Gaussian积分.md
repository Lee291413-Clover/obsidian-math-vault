---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
aliases:
  - 余弦高次幂的局部Gaussian渐近
  - 幂次积分的Laplace方法
  - "12 幂次正弦积分的平方根缩放：峰值宽度与Gaussian积分"
  - "43 幂次正弦积分的平方根缩放：峰值宽度与Gaussian积分"
理论块: 渐近分析理论
理论代码: A
块内顺序: 43
块内总数: 45
知识大类: "渐近分析与求和"
大类序号: 9
专题: "Laplace 方法与峰值附近的尺度"
专题序号: 4
专题内顺序: 7
专题内总数: 12
顺序: 388
---

## proposition

设 $I_n=\displaystyle\int_0^{\pi/2}\cos^{2n}t\,\mathrm{d}t$（$n\in\mathbb{N}^+$），则

$$
\lim_{n\to\infty}\sqrt{n}\int_0^{\pi/2}\cos^{2n}t\,\mathrm{d}t=\frac{\sqrt{\pi}}{2}.
$$

作变量替换 $x=\frac{\pi}{2}-t$，同样有 $\displaystyle\lim_{n\to\infty}\sqrt{n}\int_0^{\pi/2}\sin^{2n}x\,\mathrm{d}x=\frac{\sqrt{\pi}}{2}$。

## 直观理解

在端点线性衰减的情形（如 $x^n$ 在 $x=1$ 附近），对数 $\ln x \approx -(1-x)$ 具有非零一阶导数，因此 $n$ 次幂的有效集中区域宽度为 $n^{-1}$，需要乘以 $n$ 才能平衡积分的衰减。

而对于 $\cos^{2n}t$，最大值点 $t=0$ 恰是余弦函数的驻点，一阶导数为零，泰勒展开从二次项起步：$\ln(\cos^2 t)=-t^2+O(t^4)$。令指数 $nt^2$ 保持在常数数量级，便迫使有效峰宽扩张为 $n^{-1/2}$。经过 $u=\sqrt{n}\,t$ 的尺度拉伸后，余弦高次幂在局部渐近地化为标准 Gaussian 核 $e^{-u^2}$；由于积分区间 $[0,\pi/2]$ 只覆盖峰值的右半侧，最终收口于半轴 Gaussian 积分 $\frac{\sqrt{\pi}}{2}$。

从现代分析视角看，这正是局部 Laplace 方法在二次临界点处的典型体现：经 $n^{-1/2}$ 重标度后，归一化核族在弱星拓扑下趋向于 Gaussian 分布，从而由局部二阶曲率唯一决定全局渐近主项。

## proof

**Step 1**　局部对数展开与双侧指数夹逼

由于 $t\to 0$ 时 $\cos t = 1 - \frac{1}{2}t^2 + O(t^4)$，利用 $\ln(1+u)=u+O(u^2)$ 可得

$$
\ln(\cos^2 t) = 2\ln\left(1-\frac{t^2}{2}+O(t^4)\right) = -t^2 + O(t^4) \qquad (t\to 0),
$$

即 $\lim_{t\to 0^+}\dfrac{\ln(\cos^2 t)}{t^2} = -1$。任取固定参数 $\varepsilon\in(0,1)$，由极限定义存在 $\delta\in(0,\pi/2)$，使得对一切 $t\in[0,\delta]$ 均有

$$
-(1+\varepsilon)t^2 \le \ln(\cos^2 t) \le -(1-\varepsilon)t^2.
$$

两边同乘 $n$ 并取指数，便在 $[0,\delta]$ 上建立双侧 Gaussian 夹逼：

$$
e^{-(1+\varepsilon)nt^2} \le \cos^{2n}t \le e^{-(1-\varepsilon)nt^2} \qquad (t\in[0,\delta]).
$$

> [!note]- Remark
> 引入 $\varepsilon$ 的目的在于绕开高阶余项 $O(t^4)$ 的具体系数，用略宽松的纯二次指数函数在 $[0,\delta]$ 上完成一致控制。若仅取 $\varepsilon=0$，上界 $e^{-nt^2}$ 仍成立（因 $\cos t \le e^{-t^2/2}$），但下界无法直接成立，故双侧 $\varepsilon$ 夹逼更为通用。

**Step 2**　远处尾项的指数衰减

在剩余区间 $[\delta,\pi/2]$ 上，$\cos t$ 单调递减且非负，故恒有 $0\le \cos t \le \cos\delta < 1$。由此直接估计尾项积分：

$$
0 \le \sqrt{n}\int_\delta^{\pi/2}\cos^{2n}t\,\mathrm{d}t \le \sqrt{n}\left(\frac{\pi}{2}-\delta\right)(\cos\delta)^{2n} \le \frac{\pi}{2}\sqrt{n}\,(\cos\delta)^{2n}.
$$

因为 $0 < \cos\delta < 1$，指数衰减 $(\cos\delta)^{2n}$ 远快于多项式增长 $\sqrt{n}$，故当 $n\to\infty$ 时

$$
\lim_{n\to\infty}\sqrt{n}\int_\delta^{\pi/2}\cos^{2n}t\,\mathrm{d}t = 0.
$$

> [!note]- Remark
> 无论乘上 $\sqrt{n}$ 还是任意固定幂次 $n^k$，远离峰值点的闭区间上的贡献均呈指数级消失。这表明积分主项对全局区间长度 $\pi/2$ 毫不敏感，只取决于最大值点 $t=0$ 的任意小邻域。

**Step 3**　重标度极限与放缩收口

将 $I_n$ 拆分为 $[0,\delta]$ 与 $[\delta,\pi/2]$ 两段。对于上界，利用 Step 1 的右半不等式并将积分区间延拓至 $[0,\infty)$，再作换元 $u=\sqrt{n}\,t$：

$$
\sqrt{n}\int_0^\delta\cos^{2n}t\,\mathrm{d}t \le \sqrt{n}\int_0^\delta e^{-(1-\varepsilon)nt^2}\,\mathrm{d}t \le \int_0^\infty e^{-(1-\varepsilon)u^2}\,\mathrm{d}u = \frac{\sqrt{\pi}}{2\sqrt{1-\varepsilon}}.
$$

结合 Step 2 的尾项趋零，取上极限得

$$
\limsup_{n\to\infty}\sqrt{n}\,I_n \le \frac{\sqrt{\pi}}{2\sqrt{1-\varepsilon}}.
$$

对于下界，丢弃 $[\delta,\pi/2]$ 上的非负积分，仅保留 $[0,\delta]$ 并利用 Step 1 的左半不等式，作换元 $u=\sqrt{(1+\varepsilon)n}\,t$：

$$
\sqrt{n}\,I_n \ge \sqrt{n}\int_0^\delta e^{-(1+\varepsilon)nt^2}\,\mathrm{d}t = \frac{1}{\sqrt{1+\varepsilon}}\int_0^{\delta\sqrt{(1+\varepsilon)n}} e^{-u^2}\,\mathrm{d}u.
$$

当 $n\to\infty$ 时上限 $\delta\sqrt{(1+\varepsilon)n}\to\infty$，故下极限满足

$$
\liminf_{n\to\infty}\sqrt{n}\,I_n \ge \frac{1}{\sqrt{1+\varepsilon}}\int_0^\infty e^{-u^2}\,\mathrm{d}u = \frac{\sqrt{\pi}}{2\sqrt{1+\varepsilon}}.
$$

综合上下极限，对任意 $\varepsilon\in(0,1)$ 都有

$$
\frac{\sqrt{\pi}}{2\sqrt{1+\varepsilon}} \le \liminf_{n\to\infty}\sqrt{n}\,I_n \le \limsup_{n\to\infty}\sqrt{n}\,I_n \le \frac{\sqrt{\pi}}{2\sqrt{1-\varepsilon}}.
$$

令 $\varepsilon\downarrow 0$，夹逼两端同时趋于 $\dfrac{\sqrt{\pi}}{2}$，从而 $\lim_{n\to\infty}\sqrt{n}\,I_n=\dfrac{\sqrt{\pi}}{2}$。$\square$

> [!note]- Remark
> 在本证明中，换元 $u=\sqrt{n}\,t$ 与控制收敛定理（见补充部分）具有同等效果，但初等 $\varepsilon$-夹逼与区间延拓避免了提前引入测度论工具，同时将误差完全锁定在 $[0,\delta]$ 的局部常数中。

## 证明的直观思路

直接对 $\cos^{2n}t$ 在整个 $[0,\pi/2]$ 上作泰勒近似会因远离原点处余项失控而受阻。破局的关键在于先按“峰值邻域 $[0,\delta]$ + 远端尾项 $[\delta,\pi/2]$”切分积分：远端因底数严格小于 $1$ 而指数衰减，乘以 $\sqrt{n}$ 后依然归零；近端则借助 $\varepsilon$-夹逼用纯二次指数函数取代 $\cos^{2n}t$，再通过 $u=\sqrt{n}\,t$ 的重标度将变动的积分上限推向无穷，最终在 $\varepsilon\downarrow 0$ 中精确收口。

## 复盘

- **局部曲率决定缩放指数**：峰值处一阶导数为零而二阶导数非零，导致 $\ln a(t)\sim -ct^2$，从而缩放尺度必然是 $n^{1/2}$ 而非端点线性情形的 $n^1$。
- **半峰与全峰的常数差异**：积分区间 $[0,\pi/2]$ 仅取 $t=0$ 的单侧，极限为半轴 Gaussian 积分 $\frac{\sqrt{\pi}}{2}$；若在对称区间 $[-\pi/2,\pi/2]$ 上积分，极限值则加倍为 $\sqrt{\pi}$。
- **局部化与重标度的协同**：切分邻域消除远端干扰，尺度变换将 $n$-依赖性转移至积分上限与逐点收敛的被积函数中。

## 补充

由奇偶幂积分的夹逼确定归一化常数，再对阶乘取对数作差，可得[[Wallis 公式的修正项与 Stirling 公式|Wallis 与 Stirling 公式的首个修正项]]。

### 与 Wallis 公式的经典联系

利用分部积分递推，可精确算出 $I_n = \dfrac{\pi}{2}\cdot\dfrac{(2n-1)!!}{(2n)!!}$。将本命题的渐近结果 $\sqrt{n}\,I_n\to\frac{\sqrt{\pi}}{2}$ 代入，立即推出著名的 Wallis 乘积渐近式：

$$
\frac{(2n-1)!!}{(2n)!!} \sim \frac{1}{\sqrt{\pi n}} \qquad (n\to\infty),
$$

这同时也是推导 Stirling 公式 $n!\sim\sqrt{2\pi n}(n/e)^n$ 中确定常数 $\sqrt{2\pi}$ 的经典桥梁。

## 推广

### 推广：一般二次峰 Laplace 渐近

将 $\cos^2 t$ 替换为任意在 $[0,T]$ 上连续的非负函数 $a(t)$，若 $a(0)=1$、在 $(0,T]$ 上严格满足 $a(t)<1$，且在右邻域内满足 $\ln a(t) = -ct^2 + o(t^2)$（其中 $c>0$），则完全相同的 $\varepsilon$-夹逼证明表明

$$
\lim_{n\to\infty}\sqrt{n}\int_0^T a(t)^n\,\mathrm{d}t = \frac{\sqrt{\pi}}{2\sqrt{c}}.
$$

若函数 $a(t)$ 在内点 $t_0\in(a,b)$ 达到唯一最大值 $1$ 且两侧均满足 $\ln a(t)=-c(t-t_0)^2+o((t-t_0)^2)$，则左右两侧各贡献 $\frac{\sqrt{\pi}}{2\sqrt{c}}$，总极限加倍为 $\sqrt{\dfrac{\pi}{c}}$。

## 高阶/现代视角

### 现代分析视角：控制收敛定理（DCT）与测度集中

若在积分 $\sqrt{n}\,I_n$ 中直接作变量替换 $t=u/\sqrt{n}$，可将其改写为半轴 $\mathbb{R}_+$ 上的积分：

$$
\sqrt{n}\,I_n = \int_0^\infty f_n(u)\,\mathrm{d}u, \qquad f_n(u) := \cos^{2n}\!\left(\frac{u}{\sqrt{n}}\right)\mathbf{1}_{\left[0,\,\frac{\pi}{2}\sqrt{n}\right]}(u).
$$

对每个固定的 $u\ge 0$，当 $n$ 充分大时 $u/\sqrt{n}\in[0,\pi/2]$，且 $\lim_{n\to\infty} f_n(u) = e^{-u^2}$。另一方面，利用 Jordan 不等式 $\sin x \ge \frac{2}{\pi}x$（$x\in[0,\pi/2]$）或二阶导数估计，在 $[0,\pi/2]$ 上恒有 $\cos t \le 1 - \frac{2}{\pi^2}t^2 \le e^{-2t^2/\pi^2}$（更精细地，实际有 $\cos t \le e^{-t^2/2}$）。由此在全半轴上一致满足控制不等式

$$
0 \le f_n(u) \le e^{-4u^2/\pi^2} \in L^1([0,\infty)).
$$

由 Lebesgue 控制收敛定理（DCT）直接交换极限与积分，立得 $\lim_{n\to\infty}\sqrt{n}\,I_n = \int_0^\infty e^{-u^2}\,\mathrm{d}u = \frac{\sqrt{\pi}}{2}$。从概率测度角度看，归一化后的分布 $\mathrm{d}\mu_n(t) = \frac{1}{I_n}\cos^{2n}t\,\mathrm{d}t$ 在 $[0,\pi/2]$ 上弱星收敛于 Dirac 测度 $\delta_0$，而缩放后的测度则在 $[0,\infty)$ 上弱收敛于半正态分布。

## 可提炼出的技术和思想

- [[Laplace 方法的渐近分析]]：将本文二次驻点（$p=2,\ k=0$）的 $\varepsilon$-夹逼与重标度机制推广至一般 $(p,k)$ 标度律与 Gamma 函数公式。

- [[端点Laplace集中：n倍的幂次加权积分趋于端点值]]：对比一阶非零导数（线性衰减）带来的 $n^1$ 缩放与本文二阶曲率带来的 $n^{1/2}$ 缩放。
- [[端点高阶消失时的幂权积分渐近式]]：振幅本身在峰值处高阶消失时，额外幂次因子如何进一步改变缩放阶数。
- [[两个等高的边界峰：曲率阶数决定谁主导]]：当区间两端同时出现等高最大值点时，曲率阶数较低（峰更宽）的端点如何接管积分主项。
- [[多个线性峰：绝对正弦幂的积分质量]]：周期内出现多个等高孤立峰时，总积分如何按各峰局部贡献线性叠加。
- 若在峰顶开始等距取样，间距与 $1/\sqrt n$ 同阶时，高斯积分会换成高斯级数。[[峰的宽度与网格取样|峰宽与网格的比较]]中保留了这一临界情形的推导。

## 应用和例子

**练习**

若将积分中的 $\cos^{2n}t$ 替换为满足 $\ln a(t) = -c t^4 + o(t^4)$（$c>0$，且在 $(0,\pi/2]$ 上 $0\le a(t)<1$）的函数 $a(t)^n$，使得峰值处的二阶曲率也消失，此时 $\displaystyle\int_0^{\pi/2} a(t)^n\,\mathrm{d}t$ 应当乘以 $n$ 的多少次幂才能得到非零有限极限？该极限对应的积分表达式是什么？

> [!question]- 提示
> 观察指数 $n\cdot c t^4$ 在何种变量替换 $u = n^\alpha t$ 下能消去参数 $n$，并据此确定缩放因子 $n^\alpha$。

> [!tip]- 答案
> 令 $nt^4 = u^4$，即作重标度 $u = n^{1/4}t$（此时 $\mathrm{d}t = n^{-1/4}\mathrm{d}u$），因此应当乘以 **$n^{1/4}$**。仿照本文的 $\varepsilon$-夹逼与区间延拓步骤，可得非零有限极限为
>
> $$
> \lim_{n\to\infty} n^{1/4}\int_0^{\pi/2} a(t)^n\,\mathrm{d}t = \int_0^\infty e^{-cu^4}\,\mathrm{d}u = \frac{\Gamma(1/4)}{4c^{1/4}}.
> $$
>
> 这说明局部展开的最低非零阶数 $k$ 直接决定了有效峰宽 $n^{-1/k}$ 与全局缩放因子 $n^{1/k}$。

### 峰值位置移向无穷远

固定 $a>0$，求 $J(t)=\int_0^\infty x^{-ax}t^x\,dx$ 在 $t\to\infty$ 时的主项。先令指数 $x\log t-ax\log x$ 的导数为零，得峰位 $r=t^{1/a}/e$。作 $x=ru$，则
$$
J(t)=r e^{ar}\int_0^\infty e^{-ar\phi(u)}du,\qquad
\phi(u)=u\log u-u+1 .
$$
$\phi(1)=\phi'(1)=0,\ \phi''(1)=1$。对任意 $0<\varepsilon<1$，在 $1$ 附近用 $(1\pm\varepsilon)(u-1)^2/2$ 夹逼 $\phi(u)$，再以 $v=\sqrt{ar}(u-1)$ 换元。远离该邻域的有界段上 $\phi$ 有正下界，$u\ge e^2$ 时 $\phi(u)\ge u$。故由高斯积分，
$$
J(t)\sim e^{ar}\sqrt{2\pi r/a}.
$$
同样地，对固定实数 $\beta$，令 $x=tu$ 后
$$
e^{-t}t^{1/2-\beta}\int_1^\infty x^{\beta-1}(te/x)^x\,dx
=\sqrt t\int_{1/t}^\infty u^{\beta-1}e^{-t\phi(u)}du\to\sqrt{2\pi}.
$$
在 $[1/t,1/2]$ 上，幂权的积分至多按 $t$ 的某次幂增长，指数因子至多为 $e^{-t\phi(1/2)}$。在 $u\ge e^2$ 上，$e^{-tu}\le e^{-te^2/2}e^{-u/2}$（$t\ge1$），故两端均可忽略。

> [[00 渐近分析与求和总览|09 · 渐近分析与求和]]　›　[[00 渐近分析与求和总览#04 · Laplace 方法与峰值附近的尺度|Laplace 方法与峰值附近的尺度]]　·　专题内顺序 **07 / 12**

---
[[复合幂积分的边界层与对数矩|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[Wallis 公式的修正项与 Stirling 公式|下一页]]
