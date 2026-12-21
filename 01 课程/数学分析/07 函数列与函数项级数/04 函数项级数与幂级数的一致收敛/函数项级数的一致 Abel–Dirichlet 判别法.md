---
tags:
- math
- 数学分析
- 类型/判别
- 细讲
出处: 数分.docx
原稿段: 278–280
理论块: 极限理论
理论代码: L
aliases:
- "04 函数项级数的一致 Abel–Dirichlet 判别法"
- "29 函数项级数的一致 Abel–Dirichlet 判别法"
块内顺序: 29
块内总数: 53
知识大类: "函数列与函数项级数"
大类序号: 7
专题: "函数项级数与幂级数的一致收敛"
专题序号: 4
专题内顺序: 2
专题内总数: 3
顺序: 223
原稿链接: "[数分.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%95%B0%E5%88%86.docx)"
---

## 命题

AD判别法: $\sum\limits_{1}^{\infty} a_{n}(x)b_{n}(x)$ 一致收敛,if

A: $\forall x_{0}$ , $\{a_{n}(x_{0})\}$ 关于 $n$ 单调, $\{a_{n}(x)\}$ 一致有界, $\sum\limits_{1}^{\infty} b_{n}(x)$ 一致收敛

D: $\forall x_{0}$ , $\{a_{n}(x_{0})\}$ 关于 $n$ 单调, $\{a_{n}(x)\}\rightrightarrows0$ , $\sum\limits_{1}^{N} b_{n}(x)$ 一致有界

## proof

固定任意点 $x$ 及下标 $m>n$，对尾段和 $\sum_{k=n+1}^m a_k(x)b_k(x)$ 施用[[Abel 引理与部分和估计|Abel 引理与部分和估计]]，并将上界中所有依赖 $x$ 的因子替换为一致上界。

**Step 1**　（Abel 情形）　设一致有界 $|a_n(x)|\le C$ 且 $\sum b_n(x)$ 一致收敛，记尾段部分和的一致上确界：

$$
M_n := \sup_{x,\; m>n} \left|\sum_{k=n+1}^{m} b_k(x)\right| \xrightarrow{n\to\infty} 0.
$$

对固定点 $x$，由 $\{a_k(x)\}$ 关于 $k$ 单调得全变差估计：

$$
\sum_{k=n+1}^{m-1}|a_{k+1}(x)-a_k(x)| = |a_m(x)-a_{n+1}(x)| \le 2C.
$$

代入 Abel 引理消去 $x$ 依赖：

$$
\begin{aligned}
\left|\sum_{k=n+1}^{m} a_k(x)b_k(x)\right|
&\le \Bigl(|a_m(x)| + |a_m(x)-a_{n+1}(x)|\Bigr) M_n \\
&\le (C + 2C)\,M_n = 3C\,M_n \xrightarrow{n\to\infty} 0.
\end{aligned}
$$

右端与 $x,m$ 无关，由一致柯西准则知 $\sum a_n(x)b_n(x)$ 一致收敛。

**Step 2**　（Dirichlet 情形）　设 $a_n(x)\rightrightarrows 0$ 且部分和一致有界 $\left|\sum_{k=1}^N b_k(x)\right|\le M$，则任意尾段和一致受控：

$$
\left|\sum_{k=n+1}^{m} b_k(x)\right| = \left|\sum_{k=1}^{m} b_k(x) - \sum_{k=1}^{n} b_k(x)\right| \le 2M.
$$

对固定点 $x$，因实数列 $\{a_k(x)\}$ 单调且趋于 $0$，其各项同号且绝对值递减：

$$
|a_{n+1}(x)| \ge |a_{n+2}(x)| \ge \cdots \ge |a_m(x)| \ge 0.
$$

对非负递减权重施用 Abel 引理的精细估计（$a_k(x)\le 0$ 时先同乘 $-1$），得

$$
\left|\sum_{k=n+1}^{m} a_k(x)b_k(x)\right| \le 2M\,|a_{n+1}(x)| \le 2M \sup_{y} |a_{n+1}(y)| \xrightarrow{n\to\infty} 0.
$$

右端与 $x,m$ 无关，同样由一致柯西准则知 $\sum a_n(x)b_n(x)$ 一致收敛。

> [!note]- Remark
> 在 Dirichlet 情形下，若在某个 $x$ 处 $a_n(x)$ 从负侧单调递增趋于 $0$，只需在该点把 $a_n(x)$ 与 $b_n(x)$ 同时取相反数即可。不同点 $x$ 处允许有不同的单调方向，最终得到的上界都只涉及 $|a_{n+1}(x)|$。

## 证明的直观思路

设 $a_n(x)$ 为实值权重函数，$b_n(x)$ 为实值或复值函数，且对每个固定的 $x$，序列 $\{a_n(x)\}$ 关于 $n$ 单调。要证明 $\sum a_n(x)b_n(x)$ 一致收敛，仍可对每个固定点套用数项级数的[[Abel 引理与部分和估计|Abel 引理与部分和估计]]，关键在于最后得到的尾和上界能否彻底摆脱对 $x$ 的依赖。

## 复盘

Abel 判别依赖无权级数的尾和一致地小，权重只需一致有界。Dirichlet 判别只知道部分和一致有界，因而必须由权重一致趋零来使乘积变小。两者都用单调性控制权重的变差。

## 补充

### 同一条级数换一个区间会怎样

以 $\sum \sin(nx)/n$ 为例。任取固定的 $0<\delta<\pi$，在 $[\delta,2\pi-\delta]$ 上有 $\left|\sum_{k=1}^N e^{ikx}\right|\le 1/\sin(\delta/2)$，其虚部即 $\sin(kx)$ 的部分和也一致有界，因而可由 Dirichlet 判别法推出一致收敛。但若把区间延伸到端点 $0$，令 $x=1/N$，此时 $k\in[N+1,2N]$ 对应的角 $k/N$ 落在 $(1,2]$ 内，每一项的正弦都不小于 $\min(\sin 1,\sin 2)>0$，于是

$$
\sum_{k=N+1}^{2N}\frac{\sin(k/N)}{k}\ge N\cdot\frac{\min(\sin1,\sin2)}{2N}>0.
$$

无论起始下标取多大，都能构造出这样带有固定正下界的尾段与取值点（即[[漂移点列反证法]]），因此级数在 $(0,2\pi)$ 上不满足一致柯西准则。

> [[00 函数列与函数项级数总览|07 · 函数列与函数项级数]]　›　[[00 函数列与函数项级数总览#04 · 函数项级数与幂级数的一致收敛|函数项级数与幂级数的一致收敛]]　·　专题内顺序 **02 / 03**

---
[[函数项级数与一致判别|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[幂级数的内闭一致收敛|下一页]]
