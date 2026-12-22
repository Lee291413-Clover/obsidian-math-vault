---
tags:
  - math
  - 数学分析
  - 类型/命题
  - 方法/极限定理
  - 细讲
aliases:
  - 函数Stolz定理
  - 离散洛必达定理
  - "06 函数Stolz定理：等距差分的比值决定函数比值"
  - "09 函数Stolz定理：等距差分的比值决定函数比值"
理论块: 极限理论
理论代码: L
块内顺序: 9
块内总数: 53
知识大类: "数列与迭代"
大类序号: 2
专题: "Stolz 定理与差分比"
专题序号: 1
专题内顺序: 5
专题内总数: 5
顺序: 29
---

## theorem

设 $T>0$，函数 $f,g$ 在 $[0,\infty)$ 上有定义，且在每个有限区间上有界。假设等距差分比

$$
\lim_{x\to\infty}\frac{f(x+T)-f(x)}{g(x+T)-g(x)}=A\in\mathbb{R}.
$$

则在下面任一情形下，都有 $\lim_{x\to\infty}\frac{f(x)}{g(x)}=A$：

1. $g(x+T)>g(x)$ 对充分大的 $x$ 成立，且 $\lim_{x\to\infty}g(x)=+\infty$（$\infty/\infty$ 型）；
2. $0<g(x+T)<g(x)$ 对充分大的 $x$ 成立，且 $\lim_{x\to\infty}f(x)=\lim_{x\to\infty}g(x)=0$（$0/0$ 型）。

## 直观理解

这里的张力在于**不假定函数可导甚至连续，仅靠固定步长的离散增量比，去推断连续变量的比值极限**。数列的 Stolz 定理用相邻两项的差分比确定通项比值的极限；将整数下标推广到实数 $x$、步长 $1$ 推广到任意 $T>0$，就得到函数的离散洛必达法则。只要分母沿步长严格单调且整体趋于无穷（或分子分母共同趋于零），有限区间上的局部有界性就足以将离散网格上的误差控制推广到整个连续射线 $[0,\infty)$。

## proof

**Step 1**　尺度归一化与零极限归约

令 $F(x)=f(Tx)$、$G(x)=g(Tx)$，则 $F(x+1)-F(x)=f(Tx+T)-f(Tx)$，分母同理，且 $x\to\infty$ 等价于 $Tx\to\infty$，因此不失一般性可设 $T=1$。再令 $u(x)=f(x)-A g(x)$，由于

$$
\frac{u(x+1)-u(x)}{g(x+1)-g(x)}=\frac{f(x+1)-f(x)}{g(x+1)-g(x)}-A\to 0, \tag{1}
$$

只需证明 $u(x)/g(x)\to 0$，即可推出 $f(x)/g(x)=u(x)/g(x)+A\to A$。以下设 $T=1$、$A=0$，并记 $\Delta u(x)=u(x+1)-u(x)$。

**Step 2**　第一类（$\infty/\infty$ 型）——向回望远镜求和

任给 $\varepsilon>0$，由 $(1)$ 及 $g(x)\to+\infty$，存在充分大的整数 $N$，使得当 $x\ge N$ 时同时满足 $g(x)>0$、$g(x+1)-g(x)>0$ 以及

$$
|\Delta u(x)|\le\varepsilon\bigl(g(x+1)-g(x)\bigr). \tag{2}
$$

对任意 $x>N+1$，记 $m=\lfloor x\rfloor-N\ge 1$，则起始点 $x-m=N+\{x\}\in[N,N+1)$，且从 $x-m$ 到 $x$ 的 $m$ 步均位于 $[N,\infty)$ 内。将 $u(x)-u(x-m)$ 写成这 $m$ 步增量的望远镜求和并应用 $(2)$：

$$
\begin{aligned}
|u(x)|&\le |u(x-m)|+\sum_{k=0}^{m-1}\bigl|u(x-k)-u(x-k-1)\bigr|\\
&\le |u(x-m)|+\varepsilon\sum_{k=0}^{m-1}\bigl(g(x-k)-g(x-k-1)\bigr)\\
&=|u(x-m)|+\varepsilon\bigl(g(x)-g(x-m)\bigr).
\end{aligned}
$$

两边同除以 $g(x)>0$。因 $g(x-m)>0$，有 $1-g(x-m)/g(x)<1$，故

$$
\left|\frac{u(x)}{g(x)}\right|\le\frac{|u(x-m)|}{g(x)}+\varepsilon\left(1-\frac{g(x-m)}{g(x)}\right)\le\frac{|u(x-m)|}{g(x)}+\varepsilon. \tag{3}
$$

当 $x$ 变化时，$x-m$ 始终位于有界区间 $[N,N+1]$ 内。由 $f,g$ 在有限区间上有界可知 $|u(x-m)|$ 有界，而 $g(x)\to+\infty$，故 $(3)$ 式右端第一项趋于 $0$，从而 $\limsup_{x\to\infty}|u(x)/g(x)|\le\varepsilon$。由 $\varepsilon>0$ 任意，得 $u(x)/g(x)\to 0$。

**Step 3**　第二类（$0/0$ 型）——向前望远镜求和

此时 $0<g(x+1)<g(x)$。任给 $\varepsilon>0$，取整数 $N$ 使当 $x\ge N$ 时成立

$$
|\Delta u(x)|\le\varepsilon\bigl(g(x)-g(x+1)\bigr). \tag{4}
$$

固定任意 $x\ge N$，对任意正整数 $n$，将 $u(x)$ 向前展开至 $x+n$：

$$
u(x)=\sum_{k=1}^{n}\bigl(u(x+k-1)-u(x+k)\bigr)+u(x+n).
$$

因每一步起点 $x+k-1\ge N$，逐项应用 $(4)$ 得

$$
|u(x)|\le\varepsilon\sum_{k=1}^{n}\bigl(g(x+k-1)-g(x+k)\bigr)+|u(x+n)|=\varepsilon\bigl(g(x)-g(x+n)\bigr)+|u(x+n)|.
$$

两边同除以固定的正数 $g(x)$，并利用 $g(x+n)>0$，可得

$$
\left|\frac{u(x)}{g(x)}\right|\le\varepsilon+\frac{|u(x+n)|}{g(x)}. \tag{5}
$$

保持 $x$ 固定，令 $n\to\infty$。由 $f(x+n)\to 0$ 与 $g(x+n)\to 0$ 知 $u(x+n)\to 0$，而分母 $g(x)$ 与 $n$ 无关，因此对每个 $x\ge N$ 都有 $|u(x)/g(x)|\le\varepsilon$。由 $\varepsilon>0$ 任意，即得 $u(x)/g(x)\to 0$。

> [!note]- Remark
> 若等距差分比的极限为 $+\infty$ 或 $-\infty$，结论同样成立。在第一类中，对任意 $K>0$ 最终有差分比 $>K$（或 $<-K$），向回累加后除以 $g(x)$，有界区间 $[N,N+1]$ 上的初值项仍趋于 $0$，从而推出 $f(x)/g(x)\to\pm\infty$；第二类则先固定起点向前求和至 $x+n$，再令 $n\to\infty$ 利用分子分母趋于 $0$ 收尾，同样可得 $f(x)/g(x)\to\pm\infty$。

## 证明的直观思路

连续变量 $x$ 的难点在于它不属于任何单一的整数步长网格——如果只沿 $x_n=x_0+nT$ 取数列 Stolz 定理，只能覆盖可数个点列，无法保证不同余数轨迹之间的一致收敛。

破局的关键在于**将实数 $x$ 分解为“有限基准区间 $[N,N+1)$ 内的余数”与“整数步数 $m$”的组合**。在第一类中，把所有 $x$ 的尾部向回拉到同一个紧区间 $[N,N+1]$，借助题设的“有限区间有界性”统一控制初值误差，再由 $g(x)\to+\infty$ 将其抹平；在第二类中，则反过来固定 $x$ 并向前推进到无穷远，用 $f,g\to 0$ 消去远端余项。

## 复盘

两类情形的条件各自精确对应于误差项的消去机制：在第一类中，若仅要求 $g(x+T)>g(x)>0$ 而不要求 $g(x)\to+\infty$，结论不再成立。例如取 $f(x)\equiv 1$ 与 $g(x)=1-\frac{1}{x+2}$，则 $g(x+1)>g(x)>0$ 且有界，等距差分比恒为 $0$，但 $f(x)/g(x)\to 1\ne 0$。此外，第一类只要求 $g$ 沿步长 $T$ 严格递增，并不要求 $g$ 在整个 $[0,\infty)$ 上单调或连续。

## 补充

### 只知道单侧差分界时

沿用本页两种假设，记 $\Delta_Tv(x)=v(x+T)-v(x)$。若 $\Delta_T f/\Delta_Tg\to+\infty$，固定 $M>0$，取 $X$ 使 $x\ge X$ 时该差分比大于 $M$，令 $H=f-Mg$。

**Step 1**　在 $\Delta_Tg>0$、$g\to+\infty$ 的情形，对 $x=X+s+nT$，$0\le s<T$，有
$$
H(x)=H(X+s)+\sum_{j=0}^{n-1}\Delta_T H(X+s+jT)
\ge\inf_{[X,X+T]} H>-\infty .
$$
故 $\liminf f/g\ge M$。在 $\Delta_T g<0$、$g>0$、$f,g\to0$ 的情形，
$$
H(x)\ge H(x+nT)\to0,\qquad f(x)/g(x)\ge M.
$$
令 $M\to\infty$ 得两种情形下 $f/g\to+\infty$。对 $-f$ 同理可得负无穷的结论。

**Step 2**　若 $f$ 在半轴上连续有界，则每个 $T>0$ 都有 $x_n\to\infty$ 使 $\Delta_T f(x_n)\to0$。否则 $|\Delta_T f|$ 在某条尾区间 $[X,\infty)$ 不小于 $\varepsilon>0$。由连续性差分同号，故
$$
2\|f\|_\infty\ge|f(X+nT)-f(X)|
=\sum_{j=0}^{n-1}|\Delta_T f(X+jT)|\ge n\varepsilon ,
$$
矛盾。

## 应用和例子

**练习**

在第一类情形中，如果去掉“$f,g$ 在每个有限区间上有界”这一条件，仅保留 $g(x+T)>g(x)$ 与 $g(x)\to+\infty$，结论是否还成立？

> [!question]- 提示
> 考虑在 $f$ 上叠加一个周期为 $T$ 但在 $[0,T)$ 上无界的函数，观察差分与比值各自如何变化。

> [!tip]- 答案
> 不一定成立。取 $T=1$、$g(x)=x$、$f(x)=Ax+h(x)$，其中 $h(x)$ 在 $[0,1)$ 上定义为 $h(0)=0$、$h(x)=1/x$（$0<x<1$），并按周期 $1$ 延拓到 $[0,\infty)$。此时 $f(x+1)-f(x)\equiv A$，差分比恒为 $A$，且 $g$ 满足全部条件；但沿点列 $x_k=k+k^{-2}$ 有 $h(x_k)=k^2$，从而 $f(x_k)/g(x_k)=A+k^2/(k+k^{-2})\to+\infty$。可见“有限区间上有界”是保证不同余数轨迹上的初值项被 $g(x)$ 一致压平的必要条件。

> [[00 数列与迭代总览|02 · 数列与迭代]]　›　[[00 数列与迭代总览#01 · Stolz 定理与差分比|Stolz 定理与差分比]]　·　专题内顺序 **05 / 05**

---
[[倒序求和配合Stolz：指数衰减加权和|上一页]]　·　[[数学分析导读|数学分析导读]]
