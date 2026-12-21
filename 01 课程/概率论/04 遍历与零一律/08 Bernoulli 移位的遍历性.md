---
tags:
- math
- 概率论
- 类型/定理
- 细讲
顺序: 43
出处: 概率论.docx
原稿段: 154–156
原稿链接: "[概率论.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%A6%82%E7%8E%87%E8%AE%BA.docx)"
---

## 命题

**Theorem:**  for $I=\mathbb{N}$ or $\mathbb{Z}$ and any $(X,\mathcal{A},P)$ ,the shift $T$ is always ergodic with respect to

$P^{I}$ and $X^{I}$

## 直观理解

先看前十次掷硬币，再看从第两百次起的十次掷硬币：两段记录用到的坐标彼此不相交，因而相互独立。即便两个事件各自牵涉无穷多个坐标，也可先用只依赖有限个坐标的事件去逼近它们，再通过足够多次移位把两批坐标彻底推开。

## proof

记乘积概率测度为 $Q:=P^I$。

**Step 1**　对有限坐标事件验证移位足够远后的严格独立性。设 $A_0,B_0$ 分别只依赖有限坐标集 $J,K\subseteq I$，则 $T^{-n}B_0$ 只依赖平移后的坐标集 $K+n$。当 $n$ 充分大时 $J\cap(K+n)=\varnothing$，由各坐标独立以及移位的[[07 Bernoulli 移位与乘积概率|保测性]]立得：

$$
Q(A_0\cap T^{-n}B_0) = Q(A_0)Q(T^{-n}B_0) = Q(A_0)Q(B_0).
$$

**Step 2**　用有限坐标事件逼近一般事件，导出强混合性。对任意 $A,B\in\mathcal{A}^{\otimes I}$ 及 $\varepsilon>0$，由[[有限柱集逼近]]选取有限坐标事件 $A_0,B_0$ 满足：

$$
Q(A\triangle A_0) < \varepsilon, \qquad Q(B\triangle B_0) < \varepsilon.
$$

由保测性，对一切 $n\ge 1$ 均有 $Q(T^{-n}B\triangle T^{-n}B_0)=Q(T^{-n}(B\triangle B_0))<\varepsilon$。利用集合对称差界 $(E\cap F)\triangle(E_0\cap F_0)\subseteq(E\triangle E_0)\cup(F\triangle F_0)$ 及 $|Q(E)-Q(E_0)|\le Q(E\triangle E_0)$，可得：

$$
\begin{aligned}
|Q(A\cap T^{-n}B) - Q(A_0\cap T^{-n}B_0)| &\le Q(A\triangle A_0) + Q(T^{-n}B\triangle T^{-n}B_0) < 2\varepsilon, \\
|Q(A)Q(B) - Q(A_0)Q(B_0)| &\le |Q(A)-Q(A_0)|Q(B) + Q(A_0)|Q(B)-Q(B_0)| < 2\varepsilon.
\end{aligned}
$$

结合 Step 1，当 $n$ 充分大时 $Q(A_0\cap T^{-n}B_0)=Q(A_0)Q(B_0)$，由三角不等式得：

$$
|Q(A\cap T^{-n}B) - Q(A)Q(B)| < 4\varepsilon.
$$

令 $\varepsilon\downarrow 0$，即得强混合性 $\lim_{n\to\infty} Q(A\cap T^{-n}B) = Q(A)Q(B)$。

**Step 3**　由强混合性推出遍历性。若 $A$ 为 $T$-不变集，即 $T^{-1}A=A$，则对一切 $n\ge 1$ 均有 $T^{-n}A=A$。在强混合等式中取 $B=A$，得：

$$
Q(A) = Q(A\cap A) = Q(A\cap T^{-n}A) \xrightarrow{n\to\infty} Q(A)^2 \implies Q(A)\in\{0,1\}.
$$

由此即知 $T$ 具有[[02 遍历性与不变函数|遍历性]]。

## 证明的直观思路

一般事件会涉及无穷多个坐标，平移得再远也未必与另一个事件只涉及互不相交的坐标。先问能否容许任意小的概率误差，才有机会使用有限坐标的独立性。

先证明更强的**强混合**性质 $Q(A\cap T^{-n}B)\to Q(A)Q(B)$：先对有限坐标事件验证移位足够远后严格独立，再借助逼近与保测性把结论推广到一般事件。最后对不变事件取 $B=A$，左边恒为 $Q(A)$，由此导出 $Q(A)=Q(A)^2$，从而只能取 $0$ 或 $1$。

## 复盘

当 $I=\mathbb N$ 时还有一条更短的路径：不变事件满足 $A=T^{-m}A$，而右端只依赖从 $m$ 开始的坐标，故 $A$ 本身就是尾事件，直接套用[[06 尾事件与 Kolmogorov 零一律|尾事件与 Kolmogorov 零一律]]即可。但在双侧移位 $I=\mathbb Z$ 下，把整个 $\mathbb Z$ 平移后依然是 $\mathbb Z$，这一论证不再适用；而有限坐标逼近的强混合证法则对单侧和双侧移位一并有效。

将[[03 保测变换与遍历定理|保测变换与遍历定理]]应用于首坐标函数，所得时间平均恰好就是[[06 强大数定律|强大数定律]]里的样本均值。

---
[[07 Bernoulli 移位与乘积概率|上一页]]　·　[[概率论导读|概率论目录]]　·　[[09 对称事件与有限置换|下一页]]
