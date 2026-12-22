---
tags:
- math
- 拓扑
- 类型/命题
顺序: 140
出处: 拓扑.docx
原稿段: 217–218
同一原稿另引: '214'
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## proposition

Proposition:

局部紧H空间的闭(开)子集局部紧

## proof

设 $X$ 是局部紧 Hausdorff 空间。

**Step 1**　**闭子空间情形。** 设 $F\subseteq X$ 为闭集，任取 $x\in F$。先在 $X$ 中取 $x$ 的紧邻域 $K$（包含开邻域 $K^\circ\ni x$），将其与 $F$ 取交得 $K\cap F$：

$$
\begin{aligned}
x\in K^\circ\cap F &\subseteq K\cap F, \\
K\text{ 紧致},\ F\text{ 闭} &\implies K\cap F\text{ 是紧集 } K\text{ 的闭子集}\implies K\cap F\text{ 紧致}.
\end{aligned}
$$

由于 $K^\circ\cap F$ 是 $x$ 在 $F$ 中的相对开邻域，故 $K\cap F$ 是 $x$ 在 $F$ 中的紧邻域，从而 $F$ 局部紧。

**Step 2**　**开子空间情形。** 设 $U\subseteq X$ 为开集，任取 $x\in U$。此时 $U$ 是 $x$ 在 $X$ 中的开邻域，由[[70 局部紧 Hausdorff 空间的局部紧邻域基|局部紧 Hausdorff 空间的局部紧邻域基]]，存在 $X$ 中的开邻域 $V$ 使得

$$
x\in V\subseteq \overline V\subseteq U,\qquad \overline V\text{ 在 } X\text{ 中紧致}.
$$

因紧致性是内蕴性质且 $V\subseteq U$ 在 $U$ 中仍开，故 $\overline V$ 是 $x$ 在 $U$ 中的紧邻域，从而 $U$ 局部紧。

两种情形证明思路不同的根源在于：紧集与开集的交未必紧致（例如 $[-1,1]\cap(0,1)=(0,1)$），因此在开子空间情形必须先把紧邻域整体缩进 $U$ 内。至于一般子空间，则未必继承局部紧性，例如 $\mathbb Q\subseteq\mathbb R$ 就不是局部紧的。

## 证明的直观思路

闭子空间可以直接与原紧邻域取交，交集仍是紧集的闭子集；而开子空间不能直接取交，因为紧集与开集的交未必紧，必须先利用 Hausdorff 性将原空间的紧邻域整体缩入该开集内部。

## 复盘

闭子空间把紧邻域截成紧集，开子空间却可能将紧集截成开区间。对开子空间，要先选一个本来就包含在其中的紧邻域，因而用到了缩小邻域的结论。

---
[[74 乘积空间局部紧的条件|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[76 单点紧化|下一页]]
