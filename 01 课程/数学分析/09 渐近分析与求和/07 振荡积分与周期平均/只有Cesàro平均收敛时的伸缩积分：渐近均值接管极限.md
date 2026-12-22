---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
aliases:
  - 广义Riemann平均化定理
  - Cesàro均值下的伸缩平均
  - "18 只有Cesàro平均收敛时的伸缩积分：渐近均值接管极限"
  - "28 只有Cesàro平均收敛时的伸缩积分：渐近均值接管极限"
理论块: 渐近分析理论
理论代码: A
块内顺序: 28
块内总数: 45
知识大类: "渐近分析与求和"
大类序号: 9
专题: "振荡积分与周期平均"
专题序号: 7
专题内顺序: 7
专题内总数: 9
顺序: 406
---

## theorem

设 $g$ 在 $(0,+\infty)$ 上有界可测（记 $M=\|g\|_\infty<\infty$），且其 Cesàro 平均存在极限

$$
\lim_{x\to+\infty}\frac{1}{x}\int_0^x g(t)\,\mathrm{d}t = A \in \mathbb{R}. \tag{1}
$$

则对任意 $f\in L^1(0,+\infty)$，成立伸缩平均极限

$$
\lim_{x\to+\infty}\int_0^\infty f(y)g(xy)\,\mathrm{d}y = A\int_0^\infty f(y)\,\mathrm{d}y. \tag{2}
$$

作为特例，[[快速周期调制的平均：非零频率被平均掉|快速周期调制]]对应于 $g$ 为周期函数且 $A=m$ 的情形；而此处 $g$ 不必周期，也不必自身收敛。

## 直观理解

当参数 $x\to+\infty$ 时，函数 $y\mapsto g(xy)$ 把 $g$ 的图像沿横轴压缩 $x$ 倍。对 $y$ 轴上任意固定正区间 $[a,b]$（$0<a<b$），伸缩后的自变量 $u=xy$ 扫过长度急剧扩张的区间 $[xa,xb]$。

尽管 $g(xy)$ 本身没有逐点极限，甚至可能以越来越快或非周期的方式振荡，它在 $[xa,xb]$ 上的局部平均却被条件 $(1)$ 锁定：

$$
\frac{1}{x(b-a)}\int_{xa}^{xb} g(u)\,\mathrm{d}u = \frac{b\cdot\frac{1}{xb}\int_0^{xb}g(u)\,\mathrm{d}u - a\cdot\frac{1}{xa}\int_0^{xa}g(u)\,\mathrm{d}u}{b-a} \longrightarrow \frac{bA-aA}{b-a} = A.
$$

换言之，在高频伸缩尺度下，$g(xy)$ 的**宏观密度**在任意有限正区间上都收敛到常数 $A$。只要权函数 $f$ 绝对可积，且 $g$ 一致有界以防止局部尖峰破坏逼近，积分就只保留 $g$ 的渐近均值 $A$。

## proof

**Step 1**　剥离均值并构造次线性增长的原函数

令 $h(t)=g(t)-A$，并定义其原函数

$$
G(u)=\int_0^u h(t)\,\mathrm{d}t = \int_0^u g(t)\,\mathrm{d}t - Au \qquad (u\ge 0).
$$

由条件 $(1)$ 可得

$$
\lim_{u\to+\infty}\frac{G(u)}{u} = \lim_{u\to+\infty}\left(\frac{1}{u}\int_0^u g(t)\,\mathrm{d}t - A\right) = 0,
$$

即 $G(u)=o(u)$。同时，因 $g$ 有界，$h$ 亦有界，记 $B=\|h\|_\infty\le M+|A|<\infty$；并且 $G$ 在任意有限区间上绝对连续，几乎处处满足 $G'(u)=h(u)$。

> [!note]- Remark
> 减去常数 $A$ 是证明的起点：未中心化之前，原函数 $\int_0^u g(t)\,\mathrm{d}t \sim Au$ 呈线性增长 $O(u)$，在后续 $1/x$ 尺度下不会消失；中心化之后，残差原函数 $G(u)$ 降至 $o(u)$。与周期情形中零均值原函数有界（$O(1)$）相比，这里只需次线性增长 $o(u)$。

**Step 2**　对远离零点的光滑紧支撑权函数分部积分

先取检验函数 $\varphi\in C_c^1(0,+\infty)$，设其支撑集含于闭区间 $[a,b]$，其中 $0<a<b<+\infty$。作变量替换 $u=xy$（$\mathrm{d}y=\mathrm{d}u/x$），再利用 $G'=h$ 分部积分：

$$
\begin{aligned}
\int_0^\infty \varphi(y)h(xy)\,\mathrm{d}y
&= \int_a^b \varphi(y)h(xy)\,\mathrm{d}y \\
&= \frac{1}{x}\int_{xa}^{xb}\varphi\!\left(\frac{u}{x}\right)G'(u)\,\mathrm{d}u \\
&= \frac{1}{x}\left[\varphi\!\left(\frac{u}{x}\right)G(u)\right]_{xa}^{xb} - \frac{1}{x^2}\int_{xa}^{xb}\varphi'\!\left(\frac{u}{x}\right)G(u)\,\mathrm{d}u.
\end{aligned}
$$

其中边界项可改写为

$$
\frac{1}{x}\left[\varphi\!\left(\frac{u}{x}\right)G(u)\right]_{xa}^{xb} = \varphi(b)\frac{G(xb)}{xb}\,b - \varphi(a)\frac{G(xa)}{xa}\,a \longrightarrow 0 \qquad (x\to+\infty),
$$

因为当 $x\to+\infty$ 时 $xa,xb\to+\infty$ 且 $G(w)/w\to 0$（事实上当 $\operatorname{supp}\varphi\subset(a,b)$ 时边界项直接为零）。对剩余积分项再次作代换 $u=xv$，得

$$
\begin{aligned}
\frac{1}{x^2}\left|\int_{xa}^{xb}\varphi'\!\left(\frac{u}{x}\right)G(u)\,\mathrm{d}u\right|
&\le \frac{\|\varphi'\|_\infty}{x^2}\int_{xa}^{xb}|G(u)|\,\mathrm{d}u \\
&= \|\varphi'\|_\infty \int_a^b v\left|\frac{G(xv)}{xv}\right|\mathrm{d}v.
\end{aligned}
$$

由于 $v\in[a,b]$ 且 $a>0$，当 $x\to+\infty$ 时 $xv\ge xa\to+\infty$ 一致成立，从而 $\sup_{v\in[a,b]}\left|\frac{G(xv)}{xv}\right|\to 0$。于是右端积分趋于零，即

$$
\lim_{x\to+\infty}\int_0^\infty \varphi(y)h(xy)\,\mathrm{d}y = 0. \tag{3}
$$

> [!note]- Remark
> 要求 $\varphi$ 紧支撑在 $(0,+\infty)$ 内（即 $a>0$）至关重要：这保证了分部积分的两个端点 $xa,xb$ 随 $x\to+\infty$ 同步趋于无穷，并且 $v\in[a,b]$ 上 $xv\to+\infty$ 一致成立，从而单纯依靠 $G(w)=o(w)$ 即可完成估计。

**Step 3**　利用 $L^1$ 稠密性与有界性推广到一般权函数

任取 $\varepsilon>0$。因为 $C_c^1(0,+\infty)$ 在 $L^1(0,+\infty)$ 中稠密，存在 $\varphi\in C_c^1(0,+\infty)$ 使得 $\|f-\varphi\|_{L^1}=\int_0^\infty|f(y)-\varphi(y)|\,\mathrm{d}y<\varepsilon$。结合 $|h(xy)|\le B$，有

$$
\begin{aligned}
\left|\int_0^\infty f(y)h(xy)\,\mathrm{d}y\right|
&\le \int_0^\infty |f(y)-\varphi(y)|\,|h(xy)|\,\mathrm{d}y + \left|\int_0^\infty \varphi(y)h(xy)\,\mathrm{d}y\right| \\
&\le B\varepsilon + \left|\int_0^\infty \varphi(y)h(xy)\,\mathrm{d}y\right|.
\end{aligned}
$$

先固定 $\varepsilon$ 令 $x\to+\infty$，由 $(3)$ 得

$$
\limsup_{x\to+\infty}\left|\int_0^\infty f(y)h(xy)\,\mathrm{d}y\right| \le B\varepsilon.
$$

再令 $\varepsilon\downarrow 0$，即得

$$
\lim_{x\to+\infty}\int_0^\infty f(y)h(xy)\,\mathrm{d}y = 0. \tag{4}
$$

最后将 $g(xy)=A+h(xy)$ 代回，加上常数部分 $A\int_0^\infty f(y)\,\mathrm{d}y$，由 $(4)$ 即证得 $(2)$。$\qquad\square$

> [!note]- Remark
> $B=\|h\|_\infty<\infty$ 的一致有界性在此处发挥决定性作用：该条件将 $L^1$ 逼近误差 $\|f-\varphi\|_{L^1}<\varepsilon$ 转化为与 $x$ 无关的 $B\varepsilon$ 控制。若 $g$ 无界，则从 $C_c^1$ 延拓到全体 $L^1$ 可能会失效。

## 证明的直观思路

证明分三步推进：先从 $g$ 中减去渐近均值 $A$，将问题化归为零均值有界函数 $h$，其原函数 $G(u)$ 满足次线性条件 $G(u)=o(u)$；随后先对远离零点的光滑紧支撑权 $\varphi\in C_c^1(0,\infty)$ 作变量替换与分部积分，利用 $xa,xb\to+\infty$ 把积分转化为 $G(xv)/(xv)$ 在紧区间 $[a,b]$ 上的一致趋零；最后凭借 $h$ 的一致有界性与 $C_c^1(0,\infty)$ 在 $L^1(0,\infty)$ 中的稠密性，将极限推广到任意 $L^1$ 权函数。

## 复盘

- **核心机制**：Cesàro 收敛 $(1)$ 等价于中心化原函数 $G(u)=o(u)$，这比周期情形下的有界原函数 $O(1)$ 更弱，但仍足以在 $1/x$ 尺度的分部积分中消去。
- **双条件缺一不可**：$G(u)=o(u)$ 保证光滑紧支撑检验函数端趋于零，而 $\|g\|_\infty<\infty$ 保证逼近误差对 $x$ 一致受控。
- **极限顺序**：先固定 $\varepsilon$ 取 $x\to+\infty$ 消去 $\varphi$ 项，再令 $\varepsilon\downarrow 0$ 消去 $B\varepsilon$。

## 补充

### 典型例子：周期振荡与非周期次线性增长

1. **不收敛但 Cesàro 可平均的函数**：取 $g(t)=1+\sin t$。显然 $\lim_{t\to+\infty}g(t)$ 不存在，但

$$
\frac{1}{x}\int_0^x (1+\sin t)\,\mathrm{d}t = 1 + \frac{1-\cos x}{x} \longrightarrow 1,
$$

故 $A=1$，对任意 $f\in L^1(0,+\infty)$ 都有 $\int_0^\infty f(y)(1+\sin(xy))\,\mathrm{d}y \to \int_0^\infty f(y)\,\mathrm{d}y$。

2. **非周期且原函数无界的情形**：取 $g(t)=\sin\sqrt{t}$。作代换 $t=u^2$ 并分部积分：

$$
\int_0^x \sin\sqrt{t}\,\mathrm{d}t = 2\int_0^{\sqrt{x}} u\sin u\,\mathrm{d}u = 2(-\sqrt{x}\cos\sqrt{x}+\sin\sqrt{x}) = O(\sqrt{x}) = o(x).
$$

因此 $A=0$，对任意 $f\in L^1(0,+\infty)$ 均成立 $\lim_{x\to+\infty}\int_0^\infty f(y)\sin\sqrt{xy}\,\mathrm{d}y = 0$。这里的原函数按 $O(\sqrt{x})$ 无界增长，超越了周期调制的有界原函数框架，充分体现了 $G(u)=o(u)$ 条件的宽容度。

### 反例边界：为何不能去掉 $g$ 的有界性

若只假设 $\frac{1}{x}\int_0^x g(t)\,\mathrm{d}t\to A$ 而允许 $g$ 无界，定理对一般 $f\in L^1(0,+\infty)$ 未必成立。例如在每个整数 $t=n\ge 1$ 附近构造宽度为 $n^{-2}$、高度为 $n$ 的狭窄脉冲，其积分贡献之和满足 $\int_0^x g(t)\,\mathrm{d}t = O(\ln x) = o(x)$（故 $A=0$），且对 $C_c^1$ 函数仍有 $\int \varphi(y)g(xy)\,\mathrm{d}y\to 0$；但由于 $\|g\|_\infty=+\infty$，可以构造在伸缩脉冲位置附近集中质量的 $L^1$ 函数 $f$，使 $\int_0^\infty f(y)g(xy)\,\mathrm{d}y$ 不趋于零。可见一致有界性正是从稠密子空间延拓到整个 $L^1$ 的安全阀。

### 两侧的平均值及其逆命题

若 $g$ 在实轴上有界可测，$A_\pm=\lim_{t\to\pm\infty}t^{-1}\int_0^t g$ 均存在，则对 $f\in L^1(\mathbb R)$，
$$
\lim_{\lambda\to+\infty}\int_{\mathbb R} f(x)g(\lambda x)\,dx
=A_-\int_{-\infty}^0f+A_+\int_0^\infty f .
$$
负半轴作 $x=-u$ 即得。只知正半轴的均值时，取 $g=\mathbf1_{(0,\infty)}$ 即能看出不能用一个常数代替两者。

反过来，若在某一 $[a,b]$（$a<b,\ b>0$）上对所有连续权都有极限 $A\int_a^b f$，则 $A_+=A$。取 $\max(a,0)<c<d<b$，用两端线性过渡的连续函数逼近 $\mathbf1_{[c,d]}$。因 $g$ 有界，误差不超过 $\|g\|_\infty$ 乘权的 $L^1$ 误差。故令 $G(t)=t^{-1}\int_0^t(g-A)$，$r=c/d$，有
$$
G(t)-rG(rt)=\frac1{d}\int_c^d(g(tx/d)-A)\,dx\to0 .
$$
由 $G$ 有界，$L=\limsup_{t\to\infty}|G(t)|$ 满足 $L\le rL$。因 $0<r<1$，必有 $L=0$。

## 推广

### Abel 平均与 Cesàro 平均

设 $f\ge0$ 在半轴局部可积，$M(T)=T^{-1}\int_0^T f$，$A(\lambda)=\lambda\int_0^\infty e^{-\lambda t}f(t)\,dt$。非负换序给出
$$
A(\lambda)=\lambda^2\int_0^\infty e^{-\lambda T}T M(T)\,dT
=\int_0^\infty ue^{-u}M(u/\lambda)\,du .
$$
权的积分为一。固定 $R>0$，第一式在 $[0,R]$ 部分至多为 $\lambda^2R\int_0^R f$，因而趋于零。在剩余部分用 $\inf_{T\ge R}M(T)$ 和 $\sup_{T\ge R}M(T)$ 夹住平均，剩余权重趋于一。先令 $\lambda\downarrow0$ 再令 $R\to\infty$，便有
$$
\liminf_{T\to\infty}M(T)\le\liminf_{\lambda\downarrow0}A(\lambda)
\le\limsup_{\lambda\downarrow0}A(\lambda)\le\limsup_{T\to\infty}M(T).
$$
允许出现无穷大。与[[Cesàro 平均、对数平均与慢振荡条件|数列的平均法]]相同，关键在于固定的前段所占权重趋于零。

## 高阶/现代视角

### 每个固定权重看见平均值，随参数改变的权重却未必

令 $g_x(y)=g(xy)$、$T_x(f)=\int_0^\infty f(y)g_x(y)\,dy$。对 $x>0$，伸缩保持零测集，故 $\|g_x\|_\infty=\|g\|_\infty=M$。由[[杨氏不等式与赫尔德积分不等式|Hölder 不等式与对偶范数]]，$\|T_x\|\le M$。当 $0<\varepsilon<M$ 时，$\{|g_x|>M-\varepsilon\}$ 总有一个正且有限测度的子集，取这个子集上的归一化符号函数就得反向估计 $\|T_x\|\ge M-\varepsilon$。正文的结论正是
$$
g_x\rightharpoonup^* A\mathbf1\quad\text{于 }L^\infty(0,\infty).
$$
所谓弱星收敛，是对每个固定的 $L^1$ 检验函数取极限。若已在稠密的一类 $\varphi$ 上算出极限，对一般 $f$ 只需
$$
\left|\int f(g_x-A)\right|
\le (M+|A|)\|f-\varphi\|_1+\left|\int\varphi(g_x-A)\right|.
$$
先选好 $\varphi$ 再令 $x\to\infty$ 即可。这里已经知道范数一致有界，无须再从逐点有界推出它。

若 $g(t)=\sin t$，平均值为零，却有 $\|g_x\|_\infty=1$。取随参数改变的 $f_x(y)=\mathbf1_{[0,1]}(y)\sin(xy)$，则 $\|f_x\|_1\le1$，而
$$
T_x(f_x)=\int_0^1\sin^2(xy)\,dy
=\frac12-\frac{\sin(2x)}{4x}\to\frac12.
$$
所以不能把“对每个固定权重收敛”改成“在全部单位球权重上一致收敛”。

## 可提炼出的技术和思想

- [[Riemann–Lebesgue引理：绝对可积函数的振荡积分趋零]]：高频三角振荡的特殊零均值机制。
- [[快速周期调制的平均：非零频率被平均掉]]：原函数有界（$O(1)$）的周期特例。
- [[Toeplitz定理：趋集中的加权平均保持极限]]：一致有界线性泛函在稠密子集上收敛的统一泛函框架。

## 应用和例子

**练习**

计算极限：

$$
\lim_{x\to+\infty}\int_0^\infty e^{-y}\bigl(3+\sin\sqrt{xy}\bigr)\,\mathrm{d}y.
$$

> [!question]- 提示
>
> 验证函数 $g(t)=3+\sin\sqrt{t}$ 有界，利用变量替换 $t=u^2$ 求出其 Cesàro 平均极限 $A$，再结合 $f(y)=e^{-y}\in L^1(0,+\infty)$ 应用本页定理。

> [!tip]- 答案
>
> $3$。
>
> 记 $g(t)=3+\sin\sqrt{t}$，显然 $|g(t)|\le 4$ 在 $(0,+\infty)$ 上有界。对任意 $x>0$，令 $t=u^2$，得
>
> $$
> \int_0^x g(t)\,\mathrm{d}t = 3x + 2\int_0^{\sqrt{x}} u\sin u\,\mathrm{d}u = 3x + 2(-\sqrt{x}\cos\sqrt{x}+\sin\sqrt{x}).
> $$
>
> 除以 $x$ 并令 $x\to+\infty$，有 $\frac{1}{x}\int_0^x g(t)\,\mathrm{d}t \to 3$，即 $A=3$。又 $f(y)=e^{-y}$ 满足 $\int_0^\infty |f(y)|\,\mathrm{d}y = 1 < \infty$，由广义 Riemann 平均化定理得
>
> $$
> \lim_{x\to+\infty}\int_0^\infty e^{-y}\bigl(3+\sin\sqrt{xy}\bigr)\,\mathrm{d}y = 3\int_0^\infty e^{-y}\,\mathrm{d}y = 3.
> $$

### 用平滑权求和

设 $S_n=\sum_{j=0}^na_j$ 有界，且 $(S_0+\cdots+S_n)/(n+1)\to A$。若 $w\in C^1[0,\infty)$，$w(0)=1,\ w(\infty)=0,\ w'\in L^1$，则
$$
\lim_{t\downarrow0}\sum_{n\ge0}a_n w(nt)=A .
$$
令 $g(x)=S_{\lfloor x\rfloor}$。其积分平均也趋于 $A$，因为最后一个不足一的区间只贡献有界的误差。对每个 $t>0$ 分部求和，末项由 $S_n$ 有界且 $w(nt)\to0$ 消去，
$$
\sum_{n\ge0}a_nw(nt)
=\sum_{n\ge0}S_n\big[w(nt)-w((n+1)t)\big]
=-\int_0^\infty g(y/t)w'(y)\,dy .
$$
中间级数的绝对值之和至多为 $\sup_n|S_n|\int|w'|$，也就证明了左边本身收敛。应用本页的伸缩平均，极限为 $-A\int_0^\infty w'=A$。例如 $w(y)=e^{-y}$ 给出 Abel 求和。

> [[00 渐近分析与求和总览|09 · 渐近分析与求和]]　›　[[00 渐近分析与求和总览#07 · 振荡积分与周期平均|振荡积分与周期平均]]　·　专题内顺序 **07 / 09**

---
[[快速周期调制的平均：非零频率被平均掉|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[周期尖峰核的平均：离散化后的Riemann逼近|下一页]]
