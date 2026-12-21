---
tags:
- math
- 数学分析
- 类型/判别
- 细讲
出处: 数分.docx
原稿段: 216–219
理论块: 级数理论
理论代码: R
aliases:
- "17 Abel 与 Dirichlet 判别法"
- "13 Abel 与 Dirichlet 判别法"
块内顺序: 13
块内总数: 19
知识大类: "数项级数与无穷乘积"
大类序号: 3
专题: "交错级数、Abel 变换与振荡求和"
专题序号: 4
专题内顺序: 4
专题内总数: 6
---

A: $\{a_{n}\}$ 单调有界, $\sum\limits b_{n}$ 收敛 $\Rightarrow\sum\limits_{n=1}^{\infty} a_{n}b_{n}$ 收敛

D: $a_{n}\searrow0$ , $\sum\limits_{1}^{n} b_{k}$ 有界 $\Rightarrow\sum\limits_{n=1}^{\infty} a_{n}b_{n}$ 收敛

## 直观理解

要证明 $\sum a_k b_k$ 收敛，[[Abel 引理与部分和估计|Abel 引理与部分和估计]]已将任意尾段和界定为「权重大小」与「尾段部分和大小」的乘积；两者只要其一趋零、另一有界，尾段和便一致趋零。

## 证明思路

依原稿提到的 Cauchy 收敛原则，对从第 $n+1$ 项起的任意有限段施用[[Abel 变换与振荡求和|尾段上的 Abel 变换]]。由于需要同时控制所有段长 $p$，所得上界必须与 $p$ 无关。

## Proof:

**Step 1**

证明部分和收敛或利用Cauchy收敛原则

## 补证

记 $B_k=\sum_{j=1}^k b_j$。对任意 $n\ge 1$ 与任意段长 $p\ge 1$，利用[[Abel 引理与部分和估计|Abel 引理与部分和估计]]控制尾段和 $\sum_{k=n+1}^{n+p} a_k b_k$。

**Step 1（Abel 判别法）**　设实数列 $\{a_k\}$ 单调且一致有界 $|a_k|\le C$，级数 $\sum b_k$ 收敛。记尾段部分和的上界为

$$
M_n := \sup_{m > n} |B_m - B_n| = \sup_{p \ge 1} \left|\sum_{k=n+1}^{n+p} b_k\right|.
$$

由 $\sum b_k$ 收敛的 Cauchy 准则知 $M_n\to 0$（$n\to\infty$）。对 $n+1$ 至 $n+p$ 一段施用单调权重的 Abel 引理（$|a_{n+p}| + \sum_{k=n+1}^{n+p-1}|a_{k+1}-a_k| = |a_{n+p}| + |a_{n+p}-a_{n+1}| \le 3C$），得

$$
\left|\sum_{k=n+1}^{n+p} a_k b_k\right| \le \Bigl(|a_{n+p}| + |a_{n+p}-a_{n+1}|\Bigr) M_n \le 3C\,M_n \xrightarrow{n\to\infty} 0.
$$

上界与 $p$ 无关，由 Cauchy 收敛准则知 $\sum a_k b_k$ 收敛。

> [!note]- Remark
> 例如 $\sum_{k\ge1}(1+1/k)(-1)^k/\sqrt k$：原交错级数已收敛，乘以单调有界权重 $1+1/k$ 后仍收敛。

**Step 2（Dirichlet 判别法）**　设 $a_k\downarrow 0$ 且部分和有界 $|B_k|\le M$。由三角不等式，对一切 $m>n$ 有

$$
|B_m - B_n| \le |B_m| + |B_n| \le 2M.
$$

对非负递减权重施用 Abel 引理的精细形式（$a_{n+p} + \sum_{k=n+1}^{n+p-1}(a_k - a_{k+1}) = a_{n+1}$），得

$$
\left|\sum_{k=n+1}^{n+p} a_k b_k\right| \le 2M\,a_{n+1} \xrightarrow{n\to\infty} 0.
$$

上界同样与 $p$ 无关，由 Cauchy 收敛准则知 $\sum a_k b_k$ 收敛。

> [!note]- Remark
> 例如当 $t\notin2\pi\mathbb Z$ 时，$\left|\sum_{k=1}^n e^{ikt}\right|\le2/|1-e^{it}|$ 一致有界，故 $\sum e^{ikt}/k$ 收敛；取 $t=\pi$ 即回到[[Leibniz 交错级数判别法|Leibniz 交错级数判别法]]的典型情形。需注意 $t$ 趋近于 $0$ 时该上界会发散，讨论一致收敛时须另作界定。

## 回看证明

两条判别法彼此相通：若 $a_n$ 单调有界，记 $a=\lim a_n$，则可拆为 $\sum a_nb_n=a\sum b_n+\sum(a_n-a)b_n$。前者已知收敛，后者权重单调趋零（必要时取负号），直接套用 Dirichlet 判别法即可——由此便从 D 推出了 A。

---

> **知识大类**　[[00 数项级数与无穷乘积总览|03 · 数项级数与无穷乘积]]
> **所属专题**　[[00 数项级数与无穷乘积总览#04 · 交错级数、Abel 变换与振荡求和|交错级数、Abel 变换与振荡求和]]　·　专题内顺序 **04 / 06**
> **专题路线**　上一篇：[[Abel 引理与部分和估计|03 · Abel 引理与部分和估计]]　｜　下一篇：[[加权级数收敛：Abel变换把未加权部分和压到趋零因子|05 · 加权级数收敛：Abel变换把未加权部分和压到趋零因子]]　｜　[[数学分析导读|返回专题地图]]
> **原稿**　[数分.docx](file:///C:/Users/djh/Desktop/%E6%95%B0%E5%88%86.docx)
