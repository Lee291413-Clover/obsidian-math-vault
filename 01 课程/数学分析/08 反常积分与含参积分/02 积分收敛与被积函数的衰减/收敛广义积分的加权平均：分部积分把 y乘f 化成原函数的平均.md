---
tags:
  - math
  - 数学分析
  - 类型/命题
  - 方法/渐近分析
  - 细讲
aliases:
  - 收敛广义积分的加权平均
  - y乘f积分的平均极限
  - "03 收敛广义积分的加权平均：分部积分把 y乘f 化成原函数的平均"
  - "44 收敛广义积分的加权平均：分部积分把 y乘f 化成原函数的平均"
理论块: 定积分理论
理论代码: I
块内顺序: 44
块内总数: 62
知识大类: "反常积分与含参积分"
大类序号: 8
专题: "积分收敛与被积函数的衰减"
专题序号: 2
专题内顺序: 6
专题内总数: 7
---

## 命题

设 $f$ 是 $[0,\infty)$ 上的连续函数，反常积分

$$
\int_0^\infty f(y)\,\mathrm{d}y
$$

收敛于有限值（这里 $f$ 允许变号，且不要求 $f(y)$ 自身趋于零）。证明：

$$
\lim_{x\to\infty}\frac{1}{x}\int_0^x y f(y)\,\mathrm{d}y=0. \tag{1}
$$

## 直观理解：

这里的张力在于**反常积分收敛只控制整体累积量**，而**线性权重 $y$ 会不断放大远处的振荡**。因为 $f$ 自身不必趋于零，直接把 $y f(y)$ 放入积分中看似危险；但反常积分收敛意味着 $f$ 的正负波动在远处逐渐抵消，原函数 $F(x)=\int_0^x f(y)\,\mathrm{d}y$ 趋于一个稳定常数 $L$。一次幂加权平均的本质，正是考察“原函数当前值 $F(x)$”与“原函数历史平均值 $\frac{1}{x}\int_0^x F(y)\,\mathrm{d}y$”之间的偏差；只要 $F$ 本身收敛，它的历史平均也必收敛于同一极限，两者相减便完全抵消。

## 证明

**Step 1：引入原函数并作分部积分**

令

$$
F(x)=\int_0^x f(y)\,\mathrm{d}y,\qquad x\ge 0.
$$

由 $f$ 连续可知 $F$ 在 $[0,\infty)$ 上连续，在 $(0,\infty)$ 内可导且 $F'(x)=f(x)$，并且 $F(0)=0$。题设反常积分收敛，即存在有限数 $L$ 使得

$$
\lim_{x\to\infty}F(x)=L.
$$

对任意 $x>0$，分部积分（下端点边界项为 $0\cdot F(0)=0$）得到

$$
\int_0^x y f(y)\,\mathrm{d}y=\int_0^x y\,\mathrm{d}F(y)=\Big[yF(y)\Big]_0^x-\int_0^x F(y)\,\mathrm{d}y=xF(x)-\int_0^x F(y)\,\mathrm{d}y.
$$

两边除以 $x$，整理为

$$
\frac{1}{x}\int_0^x y f(y)\,\mathrm{d}y=F(x)-\frac{1}{x}\int_0^x F(y)\,\mathrm{d}y. \tag{2}
$$

**Step 2：证明原函数的 Cesàro 平均保持同一极限**

任给 $\varepsilon>0$，由 $F(y)\to L$，存在 $X>0$ 使得当 $y\ge X$ 时有 $|F(y)-L|<\varepsilon$。于是对任意 $x>X$，将积分区间拆为 $[0,X]$ 与 $[X,x]$：

$$
\left|\frac{1}{x}\int_0^x\bigl(F(y)-L\bigr)\,\mathrm{d}y\right|\le\frac{1}{x}\int_0^X|F(y)-L|\,\mathrm{d}y+\frac{x-X}{x}\varepsilon.
$$

固定 $X$ 后，右端第一项的分子为常数，除以 $x$ 后在 $x\to\infty$ 时趋于 $0$；第二项严格不超过 $\varepsilon$。因此

$$
\limsup_{x\to\infty}\left|\frac{1}{x}\int_0^x\bigl(F(y)-L\bigr)\,\mathrm{d}y\right|\le\varepsilon.
$$

由 $\varepsilon>0$ 的任意性，得 $\lim_{x\to\infty}\frac{1}{x}\int_0^x F(y)\,\mathrm{d}y=L$。将此极限与 $\lim_{x\to\infty}F(x)=L$ 一并代回 $(2)$，即证得 $(1)$：

$$
\lim_{x\to\infty}\frac{1}{x}\int_0^x y f(y)\,\mathrm{d}y=L-L=0.
$$

> [!note]- Remark
> 这里不能直接对 $\frac{1}{x}\int_0^x y f(y)\,\mathrm{d}y$ 套用洛必达法则：分子未必存在有限极限（甚至可能不趋于无穷），题目真正提供的条件是原函数 $F$ 的极限，而不是加权积分的极限。

## 证明的直观思路

面对 $\frac{1}{x}\int_0^x y f(y)\,\mathrm{d}y$，直接从逐点大小去估计 $y f(y)$ 会立刻碰壁，因为反常积分收敛并不意味着 $y f(y)\to 0$。

破局的关键在于**用分部积分把微弱的积分收敛条件“提纯”为原函数 $F(x)$ 的逐点收敛**。把 $y f(y)$ 视作 $y F'(y)$ 并实施一次分部积分后，被积函数降阶为收敛于常数的 $F(y)$，问题随之转化为标准的连续函数 Cesàro 平均保极限性质，从而轻松收尾。

## 复盘

反常积分收敛的前提不能省去。取 $f(y)=\sin y$，则 $\int_0^\infty\sin y\,\mathrm{d}y$ 发散，$F(x)=1-\cos x$ 没有极限；此时

$$
\frac{1}{x}\int_0^x y\sin y\,\mathrm{d}y=-\cos x+\frac{\sin x}{x}
$$

持续振荡不收敛。值得注意的是，这里 $F(y)$ 的历史平均值其实仍趋于 $1$，但由于 $F(x)$ 本身不收敛，无法在 $(2)$ 中实现相消。

另一方面，即便加强条件至 $f\ge 0$ 且 $\int_0^\infty f<\infty$，结论仍然只能控制加权累计平均，而不能推出逐点的 $xf(x)\to 0$。例如在每个整数 $n\ge 2$ 附近放置一个底宽 $2n^{-5}$、高 $n^2$ 的连续三角尖峰，总面积仅为 $\sum n^{-3}<\infty$，但在峰顶 $x=n$ 处却有 $xf(x)=n^3\to\infty$。尖峰足够窄，积分仍可收敛；平均极限看不见任何一个单独的尖峰。

## 自检

如果把权重 $y$ 换成任意正幂 $y^\alpha$（$\alpha>0$），即考察极限 $\lim_{x\to\infty}\frac{1}{x^\alpha}\int_0^x y^\alpha f(y)\,\mathrm{d}y$，结论是否仍然等于 $0$？

> [!question]- 提示
> 仿照 Step 1 对 $\int_0^x y^\alpha\,\mathrm{d}F(y)$ 作分部积分，并验证新出现的积分项是否为 $F$ 在 $[0,x]$ 上的归一化正权平均。

> [!tip]- 答案
> 仍然等于 $0$。对任意 $\alpha>0$，分部积分得到 $\frac{1}{x^\alpha}\int_0^x y^\alpha f(y)\,\mathrm{d}y=F(x)-\frac{\alpha}{x^\alpha}\int_0^x y^{\alpha-1}F(y)\,\mathrm{d}y$。由于 $\int_0^x \alpha y^{\alpha-1}\,\mathrm{d}y=x^\alpha$，后一项是 $F$ 的总权重为 $1$ 的正权平均；对任意 $X>0$，头部 $[0,X]$ 的贡献为 $O(X^\alpha/x^\alpha)\to 0$，尾部 $[X,x]$ 的权重趋于 $1$，故该平均仍趋于 $L$，与 $F(x)\to L$ 相消为 $0$。

---

> **知识大类**　[[00 反常积分与含参积分总览|08 · 反常积分与含参积分]]
> **所属专题**　[[00 反常积分与含参积分总览#02 · 积分收敛与被积函数的衰减|积分收敛与被积函数的衰减]]　·　专题内顺序 **06 / 07**
> **专题路线**　上一篇：[[去掉连续性的反例：倒数分点区间上的交错常值函数|05 · 去掉连续性的反例：倒数分点区间上的交错常值函数]]　｜　下一篇：[[倒数的积分收敛：原函数的平均必然发散到正无穷|07 · 倒数的积分收敛：原函数的平均必然发散到正无穷]]　｜　[[数学分析导读|返回专题地图]]
