---
tags:
- math
- 数学分析
- 类型/定理
- 细讲
aliases:
- Stolz–Cesàro 定理
- 斯托尔茨定理
- "03 Stolz 定理"
- "17 Stolz 定理"
出处: 数分.docx
原稿段: 6–12
理论块: 数列理论
理论代码: S
块内顺序: 17
块内总数: 39
知识大类: "数列与迭代"
大类序号: 2
专题: "Stolz 定理与差分比"
专题序号: 1
专题内顺序: 1
专题内总数: 5
顺序: 25
原稿链接: "[数分.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%95%B0%E5%88%86.docx)"
---

## theorem

Stolz定理:

$\infty/\infty$ 型, $y_{n}<y_{n+1}$ , $\lim\frac{x_{n}}{y_{n}}=\lim\frac{x_{n}-x_{n-1}}{y_{n}-y_{n-1}}=L$

0/0型, $y_{n}>y_{n+1}$ , $\lim\frac{x_{n}}{y_{n}}=\lim\frac{x_{n}-x_{n+1}}{y_{n}-y_{n+1}}=L$

$\infty/\infty$ 一般形式： 

$$
\begin{aligned}&\underline{\lim}\frac{x_{n+1}-x_{n}}{y_{n+1}-y_{n}}\le\underline{\lim}\frac{x_{n}}{y_{n}}\\&\quad \le\overline{\lim}\frac{x_{n}}{y_{n}}\le\overline{\lim}\frac{x_{n+1}-x_{n}}{y_{n+1}-y_{n}}\end{aligned}
$$

> [!note]- Remark
> $\infty/\infty$ 型要求 $y_n$ 严格递增且趋于 $+\infty$，并不需要预先假设 $x_n\to+\infty$；$0/0$ 型则要求 $y_n$ 严格递减至 $0$，同时 $x_n\to0$。前两式均是由右侧差商极限的存在性推出左侧原比值的极限。

## 直观理解

计算 $\lim_{n\to\infty}(1^2+\cdots+n^2)/n^3$ 时，不必先套用平方和公式。下标从 $n$ 增至 $n+1$ 时，分子的增量是 $(n+1)^2$，分母的增量是 $3n^2+3n+1$，二者之比趋于 $1/3$。为什么单步增量的比值就能决定原比值的极限？

## proof

**Step 1**

$\mathrm{set}$ $\overline{\lim}\frac{x_{n+1}-x_{n}}{y_{n+1}-y_{n}}=L$ , $\frac{x_{n+1}-x_{n}}{y_{n+1}-y_{n}}<L+\varepsilon$ , $x_{n+1}-x_{n}<(L+\varepsilon)(y_{n+1}-y_{n})$

> [!note]- Remark
> 设 $L=\limsup r_n$ 有限。由[[确界与上下极限|确界与上下极限]]，给定 $\varepsilon>0$，存在 $N$ 使 $n\ge N$ 时 $r_n<L+\varepsilon$。在递增情形分母为正，
>
> $$
> x_{n+1}-x_n<(L+\varepsilon)(y_{n+1}-y_n).
> $$

**Step 2**

$\sum\limits_{n=N}^{m-1}(x_{n+1}-x_{n})<\sum\limits_{n=N}^{m-1}(L+\varepsilon)(y_{n+1}-y_{n})$ , $x_{m}<(L+\varepsilon)(y_{m}-y_{N})+x_{N}$

> [!note]- Remark
> 将上式从 $n=N$ 到 $m-1$ 累加，由[[望远镜求和]]，分子的中间项 $x_{N+1},\ldots,x_{m-1}$ 全部相消，$y$ 的增量同样只剩首尾两项。

**Step 3**

$\frac{x_{m}}{y_{m}}<(L+\varepsilon)(1-\frac{y_{N}}{y_{m}})+\frac{x_{N}}{y_{m}}\sim(L+\varepsilon)$ , $\varepsilon\to0$ , $\overline{\lim}\frac{x_{m}}{y_{m}}\le L$ $\text{下极限的证明类似}$

> [!note]- Remark
> 当 $m\to\infty$ 时右端趋于 $L+\varepsilon$（若 $L+\varepsilon=0$，写成极限箭头比用等价记号 $\sim$ 更严谨）。固定 $\varepsilon$ 与 $N$，先令 $m\to\infty$ 得 $\limsup(x_m/y_m)\le L+\varepsilon$，再令 $\varepsilon\downarrow0$ 即得所求上界；对 $\{-x_n\}$ 施用同一结论便得下界。若 $L=-\infty$，只需用任意实数 $c$ 替代 $L+\varepsilon$；若 $L=+\infty$，上界自动成立。

### 分母趋于零时为什么反过来减

**Step 1**

在 $0/0$ 型中，$y_n$ 严格递减至 $0$ 且 $x_n\to 0$。此时正向增量 $y_{k+1}-y_k<0$，为使乘到右端的分母保持正号，改用反向差分 $y_k-y_{k+1}>0$。设 $c > \limsup_{k\to\infty} r_k$，则存在 $N$ 使得对一切 $k\ge N$ 有

$$
\frac{x_k - x_{k+1}}{y_k - y_{k+1}} < c \implies x_k - x_{k+1} < c(y_k - y_{k+1}).
$$

固定任意 $n\ge N$，取 $m>n$ 并将上式从 $k=n$ 累加到 $m-1$，由望远镜相消得

$$
x_n - x_m = \sum_{k=n}^{m-1}(x_k - x_{k+1}) < c\sum_{k=n}^{m-1}(y_k - y_{k+1}) = c(y_n - y_m).
$$

这一回固定左端下标 $n$，令 $m\to\infty$，利用 $x_m\to 0$ 与 $y_m\to 0$（同时 $y_n>0$）可得

$$
x_n \le c y_n \implies \frac{x_n}{y_n} \le c \quad (\forall n \ge N).
$$

对 $n$ 取上极限再令 $c\downarrow \limsup r_k$，即证 $\limsup_{n\to\infty}(x_n/y_n)\le\limsup_{n\to\infty} r_n$；对 $\{-x_n\}$ 重复同样推理即得下极限方向的不等式。

若漏掉 $x_n\to 0$ 这一条件，上述令 $m\to\infty$ 的一步将失效。反例可取 $x_n=1,\ y_n=1/n$，此时

$$
\frac{x_n - x_{n+1}}{y_n - y_{n+1}} \equiv 0, \qquad \text{但} \qquad \frac{x_n}{y_n} = n \to +\infty.
$$

> [!note]- Remark　另证 · 把差商写成加权平均
> 令 $h_k=|y_{k+1}-y_k|$。分母递增时，两点之间的斜率是沿途各段斜率的加权平均。
>
> $$
> \frac{x_n-x_1}{y_n-y_1}=\sum_{k=1}^{n-1}\frac{h_k}{y_n-y_1}r_k.
> $$
>
> 分母递减到零且 $x_n\to0$ 时，先加到有限项，再令终点趋于无穷，得到
>
> $$
> \frac{x_n}{y_n}=\sum_{k=n}^\infty\frac{h_k}{y_n}r_k.
> $$
>
> 两式的权重均非负且总和为 $1$：第一式中任何有限开头的权重之和都随 $n\to\infty$ 趋于 $0$，第二式则直接只保留尾部，因此尾部的上下界都会传递到加权平均上。第一式乘以 $1-y_1/y_n$ 再加上 $x_1/y_n$，即还原为 $x_n/y_n$。这正是 [[局部增量比控制整体比值|Toeplitz 平均原理]]的一个特例。

若递推的增量随当前位置而变，[[递推数列的微分方程比拟法]] 说明怎样先找一个函数 $H$，使 $H(x_{n+1})-H(x_n)\to1$，再用本定理求主阶。

可顺手练习[[平方倒数级数余项的渐近估计]]——在那道题里，从级数尾和中减去相邻项反而比直接求和简单得多。

## 证明的直观思路

记单步差商 $r_n=(x_{n+1}-x_n)/(y_{n+1}-y_n)$。若尾部每一步的斜率都不超过某个常数，将这些步首尾累加后，从起点到终点的整体斜率也不会超过该常数。其中，分母严格递增保证了每步不等式方向一致、可以同向相加，而分母趋于 $+\infty$ 则让前面有限项的影响在取极限时消失。

## 复盘

这里从 $N$ 而非 $1$ 开始累加，是因为前面有限多个差商可能远大于 $L+\varepsilon$。同时必须先固定 $\varepsilon$ 从而固定 $N$，再令 $m\to\infty$，这样 $x_N/y_m$ 与 $y_N/y_m$ 才会趋于 $0$。

## 补充

[[几何平均的增长率与相邻差|几何平均的相邻差]]先用差分比确定增长率，再利用相邻乘积的消去求出差值的极限。

## 可提炼出的技术和思想

若只知道隔 $k$ 步的差，先把数列拆成 $k$ 条余数类子列，分别累加。与[[固定块长与带余分解|固定块长的估计]]一样，固定 $k$ 才能把有限种起始偏差同时吸收。若步长也随下标变动，余数类的数目就不再固定。

## 应用和例子

### 固定步长差分

若 $p\ge1$ 为整数且 $x_n-x_{n-p}\to a$，则 $x_n/n\to a/p$。对每个余数 $0\le r<p$，由 Stolz 定理，
$$
\lim_{k\to\infty}\frac{x_{kp+r}}{kp+r}
=\lim_{k\to\infty}\frac{x_{(k+1)p+r}-x_{kp+r}}p=\frac ap.
$$
余数类只有有限个，故这些极限确定全列极限。特别地，若 $x_n-x_{n-2}\to0$，则 $(x_n-x_{n-1})/n\to0$，即便 $x_n-x_{n-1}$ 本身未必收敛。

> [[00 数列与迭代总览|02 · 数列与迭代]]　›　[[00 数列与迭代总览#01 · Stolz 定理与差分比|Stolz 定理与差分比]]　·　专题内顺序 **01 / 05**

---
[[数学分析导读|数学分析导读]]　·　[[几何平均的增长率与相邻差|下一页]]
