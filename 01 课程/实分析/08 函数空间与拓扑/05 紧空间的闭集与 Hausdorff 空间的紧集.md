---
tags:
- math
- 实分析
- 类型/命题
顺序: 298
出处: 实分析.docx
原稿段: '1346'
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Proposition:** Hausdorff空间的紧子集是闭集;紧空间的闭子集是紧集

## proof

**Step 1**　**Hausdorff 空间的紧子集必闭。** 设 $X$ 为 Hausdorff 空间且 $K\subseteq X$ 紧；任取 $x\in X\setminus K$，对每个 $y\in K$ 用 Hausdorff 性取不相交开邻域 $U_y\ni x$ 与 $V_y\ni y$，再由 $K$ 的紧性抽有限子覆盖并取有限交：

$$
\begin{aligned}
K\subseteq\bigcup_{y\in K} V_y &\implies \exists\,y_1,\dots,y_n\in K:\quad K\subseteq\bigcup_{i=1}^{n} V_{y_i}, \\
U := \bigcap_{i=1}^{n} U_{y_i} &\text{ 为开邻域},\qquad x\in U,\qquad U\cap K\subseteq U\cap\bigcup_{i=1}^{n} V_{y_i}=\varnothing.
\end{aligned}
$$

由此 $x\in U\subseteq X\setminus K$，故 $X\setminus K$ 开，即 $K$ 闭。

**Step 2**　**紧空间的闭子集必紧。** 设 $X$ 紧且 $F\subseteq X$ 闭；任取 $F$ 的开覆盖 $\{U_\alpha\}$（各 $U_\alpha$ 在 $X$ 中开），补上开集 $X\setminus F$ 构成 $X$ 的开覆盖，由 $X$ 紧抽出有限子覆盖后去掉 $X\setminus F$：

$$
F\subseteq\bigcup_{\alpha}U_\alpha \implies X=(X\setminus F)\cup\bigcup_{\alpha}U_\alpha \implies X=(X\setminus F)\cup\bigcup_{j=1}^{m} U_{\alpha_j} \implies F\subseteq\bigcup_{j=1}^{m} U_{\alpha_j}.
$$

故 $F$ 紧。

## 证明的直观思路

要由紧性推出闭性，需为紧集外的每一点构造一个避开整个紧集的开邻域：先用 Hausdorff 性逐点分离，再借助紧性把无限多个分离条件缩减为有限个。反向则给闭集的开覆盖补上它的开补集，直接套用全空间的紧性。

## 复盘

任意多个开邻域的交未必仍为开集（例如 $\bigcap_{n\ge1}(-1/n,1/n)=\{0\}$），因此第一步必须先利用紧性抽出有限子覆盖，才能对对应的 $U_y$ 取有限交。相比之下，第二步只用到紧性，完全不依赖任何分离公理。

若去掉 Hausdorff 条件，在赋予平凡拓扑的两点集 $\{a,b\}$ 中，单点集 $\{a\}$ 紧却不闭，参见[[00 分离公理与缩小邻域|分离公理与缩小邻域]]。

---
[[04 有界连续函数空间的一致完备性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[06 紧 Hausdorff 空间的正规性|下一页]]
