---
tags:
- math
- 实分析
- 类型/命题
- 细讲
顺序: 310
出处: 实分析.docx
原稿段: 1391–1397
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Proposition:**  $X$ is LCH with uniform metric $\rho$ $\Rightarrow\overline{C_{c}(X)}=C_{0}(X)$

## 直观理解

在 $\mathbb R$ 上作图观察 $e^{-|x|}$：当容许误差为 $1/n$ 时，只需在 $[-\log n,\log n]$ 上保留原值；区间外部的原函数本就小于 $1/n$，哪怕乘上一个逐渐降至零的截断因子，误差也不会超标。

## proof

**Step 1**

$\{f_{n}\}\subset C_{c}(X)$ , $f_{n}\rightrightarrows f\in C(X)$ , $\forall\varepsilon>0$ $\exists n$ such that $\rho(f_{n},f)<\varepsilon$

then $|f(x)|<\varepsilon$ if $x\notin\sup p(f_{n})\Rightarrow f\in C_{0}(X)$

> [!note]- Remark
> 由一致误差小于 $\varepsilon$ 可知 $\{|f|\ge\varepsilon\}\subseteq\operatorname{supp} f_n$；又因一致极限 $f$ 连续，左侧是紧集 $\operatorname{supp} f_n$ 中的闭子集，因而必紧。

**Step 2**

Conversely if $f\in C_{0}(X)$ ,let $K_{n}=\{x:|f(x)|\ge n^{-1}\}$ ,then $K_{n}$ is compact,use Urysohn Lemma

$\exists g_{n}\in C_{c}(X)$ with $0\le g_{n}\le1$ and $g(K_{n})=\{1\}$ ,let $f_{n}=g_{n}f\Rightarrow f_{n}\in C_{c}(X)$ and

> [!note]- Remark
> 这里原稿的 $g(K_n)$ 实指 $g_n(K_n)$。直接乘以示性函数 $\mathbf1_{K_n}$ 虽也能满足误差估计，却会在边界处破坏连续性；借助 $g_n$ 才能保证截断后的函数依然连续。

**Step 3**

$\rho(f_{n},f)\le n^{-1}\to0$ ,thus $f_{n}\mathop{\to}\limits^{\rho}f$

> [!note]- Remark
> $$
> \begin{aligned}&|f(x)-f_n(x)|\\&\quad =\begin{cases}0,&x\in K_n,\\ |f(x)|\,|1-g_n(x)|\le1/n,&x\notin K_n.\end{cases}\end{aligned}
> $$

## 证明的直观思路

把函数在一个大紧集外直接截为零，边界上可能失去连续性。要在保留主要函数值的同时连续过渡到零，就要把截断位置选在函数本来已经很小的地方。

正向先选一个足够接近极限的 $C_c$ 函数，用它的紧支集包住极限函数的大值集合；反向则按误差要求反推必须保留原值的紧集，再借助[[12 局部紧空间的截断函数|局部紧空间的截断函数]]构造连续截断。

## 复盘

**为什么不先选一列递增的紧集？** 一般的局部紧空间未必是 $\sigma$ 紧的（例如不可数离散空间的紧集全是有限集）。这里只需覆盖 $\{f\ne0\}=\bigcup_n K_n$，这一可数紧集族直接由 $f$ 自身确定，完全无须覆盖整个 $X$。

**稠密性还说明了什么？** 由[[04 有界连续函数空间的一致完备性|有界连续函数空间的一致完备性]]可知，$C_0(X)$ 作为闭子空间是完备的，因此它恰好是 $C_c(X)$ 关于一致范数的完备化；而开头的例子 $e^{-|x|}$ 正说明 $C_c(\mathbb R)$ 自身并不完备。

## 补充

### 完备性与可分性

若 $f_n\in C_0(X)$ 一致趋于 $f$，取 $\|f-f_n\|_\infty<\varepsilon/2$，则
$$
\{|f|\ge\varepsilon\}\subseteq\{|f_n|\ge\varepsilon/2\}.
$$
左侧闭，右侧紧，故 $f\in C_0(X)$。由[[04 有界连续函数空间的一致完备性|有界连续函数空间的完备性]]，$C_0(X)$ 是 Banach 空间。

若 $X$ 为第二可数的局部紧 Hausdorff 空间，由[[47 局部紧空间的可数基与度量化|单点紧化的可度量性]]和[[58 Stone–Weierstrass 定理|连续函数空间的可分性]]，$C(X^*)$ 有可数稠密族 $(h_n)$。将每个 $h_n$ 换为 $h_n-h_n(\infty)$ 再限制到 $X$，就得到 $C_0(X)$ 的可数稠密族，因为对 $f^*(\infty)=0$ 有
$$
\|h_n-h_n(\infty)-f^*\|_\infty\le2\|h_n-f^*\|_\infty.
$$
紧空间可直接使用 $C(X)$ 的结论。

## 高阶/现代视角

### 质量向无穷远移动时，哪些检验函数还能看见它

在实线上取单位点质量 $\mu_n=\delta_n$。每个紧支集连续函数 $g$ 都满足 $\int g\,d\mu_n=g(n)=0$ 对充分大的 $n$ 成立。由本页定理，把检验范围扩大到 $C_0(\mathbb R)$，结论仍不变。事实上对任意 $f\in C_0$ 与 $g\in C_c$，
$$
\left|\int f\,d\mu_n\right|\le\|f-g\|_\infty+\left|\int g\,d\mu_n\right|.
$$
先固定 $g$ 令 $n\to\infty$，再令 $\|f-g\|_\infty\to0$。因此把 $\mu_n$ 视为 $C_0$ 上的积分泛函时，它们弱星收敛于零，即对每个固定的 $C_0$ 函数，积分都趋于零。

若检验所有有界连续函数，常函数 $1$ 立刻测出 $\mu_n(\mathbb R)=1$。在[[76 单点紧化|单点紧化]]后的空间上，$\delta_n$ 则弱收敛于 $\delta_\infty$。三种说法的差别在于，允许的函数在无穷远处必须趋零、可以任意变化，还是必须有一个有限极限。

这里从稠密子空间推广到全空间还用到了总质量一致有界。若换成 $n\delta_n$，每个紧支集函数的积分仍最终为零，但 $f(x)=1/(1+|x|)$ 属于 $C_0$，其积分却趋于 $1$。

## 可提炼出的技术和思想

对给定的 $\varepsilon>0$，先取 $K=\{|f|\ge\varepsilon\}$，再选 $\varphi\in C_c(X)$ 使 $0\le\varphi\le1$ 且在 $K$ 上等于 $1$。[[连续截断法]]在这里控制的是 $\|(1-\varphi)f\|_\infty$。因此选择过渡区域时只看函数值的大小，无需在空间上指定测度。

## 应用和例子

**练习**

常函数 $1$ 到 $C_c(\mathbb R)$ 的一致距离是多少？

> [!question]- 提示
> 固定一个紧支集函数，先只看它的支集外。

> [!tip]- 答案
> 距离是 $1$。对任意 $h\in C_c(\mathbb R)$，支集外 $|1-h|=1$，故距离至少为 $1$。取 $h=0$ 即达到。

---
[[16 紧支撑与无穷远消失|上一页]]　·　[[实分析导读|实分析目录]]　·　[[18 有向集与网的五个例子|下一页]]
