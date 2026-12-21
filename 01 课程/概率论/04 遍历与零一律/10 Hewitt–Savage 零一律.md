---
tags:
- math
- 概率论
- 类型/定理
- 细讲
aliases:
- 休伊特–萨维奇零一律
顺序: 45
出处: 概率论.docx
原稿段: 160–162
原稿链接: "[概率论.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%A6%82%E7%8E%87%E8%AE%BA.docx)"
---

## 命题

Hewitt-Savage 0-1 law: given $(X,\mathcal{A},P)$ , $I$ is countable, $A\subset X^{I}$ is a measurable symmetric set

$P^{I}(A)=0$ or $1$

> [!note]- Remark
> 原稿中的 countable 在这里应当取**可数无限**。若只有两枚独立公平硬币，“恰有一次正面”对称，概率却为 $1/2$。

## 直观理解

对称事件 $A$ 并不在意观测值排列的具体顺序。如果只看前几项观测就能以很高精度判断是否发生 $A$，那么把这几项换成同样数量的一批新观测，同样可以以同等精度判断是否发生 $A$。两批彼此独立的观测都能以任意高精度预测同一个事件，这只能迫使该事件几乎必然发生或几乎必然不发生。

## proof

**Step 1**　用有限坐标事件逼近 $A$，并借有限置换将其搬至不相交的坐标集。记 $Q:=P^I$；由[[有限柱集逼近]]，对任意 $\varepsilon>0$，存在只依赖有限坐标集 $J\subseteq I$ 的事件 $B$，使得

$$
Q(A\triangle B) < \varepsilon.
$$

因 $I$ 可数无限，可在 $I\setminus J$ 中另取与 $J$ 等势的有限子集 $J'$（满足 $J\cap J'=\varnothing,\ |J'|=|J|$），构造将 $J$ 与 $J'$ 逐对互换、其余坐标保持不动的有限置换 $T:X^I\to X^I$，并令 $B':=T^{-1}(B)$。

**Step 2**　同时利用对称性、保测性与独立性。独立同分布保证有限置换 $T$ 保持乘积测度 $Q$，而 $A$ 的[[09 对称事件与有限置换|对称性]]保证 $T^{-1}(A)=A$，从而 $B'$ 以同等精度逼近 $A$：

$$
Q(A\triangle B') = Q\bigl(T^{-1}(A)\triangle T^{-1}(B)\bigr) = Q\bigl(T^{-1}(A\triangle B)\bigr) = Q(A\triangle B) < \varepsilon.
$$

又因为 $B$ 与 $B'$ 分别只依赖互不相交的坐标集 $J$ 与 $J'$，由坐标独立性与 $T$ 的保测性得：

$$
Q(B\cap B') = Q(B)Q(B') = Q(B)Q\bigl(T^{-1}(B)\bigr) = Q(B)^2.
$$

**Step 3**　估计 $|Q(A)-Q(A)^2|$ 并令 $\varepsilon\downarrow 0$。由包含关系 $A\triangle(B\cap B')\subseteq(A\triangle B)\cup(A\triangle B')$ 及 $|Q(B)-Q(A)|\le Q(A\triangle B)<\varepsilon$，分别控制两项误差：

$$
\begin{aligned}
|Q(A) - Q(B\cap B')| &\le Q\bigl(A\triangle(B\cap B')\bigr) \le Q(A\triangle B) + Q(A\triangle B') < 2\varepsilon, \\
|Q(B)^2 - Q(A)^2| &= |Q(B)+Q(A)|\cdot|Q(B)-Q(A)| \le 2|Q(B)-Q(A)| < 2\varepsilon.
\end{aligned}
$$

代入 $Q(B\cap B')=Q(B)^2$ 并由三角不等式合并：

$$
|Q(A) - Q(A)^2| \le |Q(A) - Q(B\cap B')| + |Q(B)^2 - Q(A)^2| < 4\varepsilon.
$$

令 $\varepsilon\downarrow 0$ 即得 $Q(A)=Q(A)^2$，从而 $Q(A)\in\{0,1\}$。

## 证明的直观思路

先用只依赖有限个坐标的事件 $B$ 逼近 $A$，再借一次有限置换构造出与 $B$ 独立、却以同等精度逼近 $A$ 的事件 $B'$。这样 $B\cap B'$ 一方面紧贴 $A$，另一方面由独立性满足 $Q(B\cap B')=Q(B)^2$，取极限即得 $Q(A)=Q(A)^2$。

## 复盘

整段证明的分工十分清晰：有限置换把逼近事件搬到不相交的新坐标上，对称性确保研究对象 $A$ 在置换下纹丝不动，保测性保证两次逼近误差相同，而独立性则把交事件拆成乘积。与[[06 尾事件与 Kolmogorov 零一律|尾事件与 Kolmogorov 零一律]]不同，这里并不需要 $A$ 与有限坐标事件独立，而是借两份独立的逼近直接导出 $Q(A)=Q(A)^2$。

## 应用和例子

**练习**

为什么只交换有限多个坐标就足够了？如果 $A$ 本身依赖无限多个坐标怎么办？

> [!question]- 提示
> 真正需要经置换移到新坐标集上的是哪一个事件？

> [!tip]- 答案
> 需要彼此独立的是逼近事件 $B$ 和 $B'$，而非直接拆分 $A$。由于 $B$ 只涉及有限个坐标，只需有限置换就能把它移到不相交的坐标集上；$A$ 完全可以依赖全部坐标，只要在这一次有限置换下保持不变就够了。

---
[[09 对称事件与有限置换|上一页]]　·　[[概率论导读|概率论目录]]　·　[[01 度量空间的 Borel 与 Baire σ 代数|下一页]]
