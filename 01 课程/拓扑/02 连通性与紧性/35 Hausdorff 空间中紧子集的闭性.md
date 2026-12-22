---
tags:
- math
- 拓扑
- 类型/定理
顺序: 100
出处: 拓扑.docx
原稿段: '173'
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## theorem

豪斯多夫空间的紧致子空间是闭的

若 $K$ 是 Hausdorff 空间 $X$ 的紧子集，则 $K$ 在 $X$ 中闭。要证明其补集 $X\setminus K$ 是开集，只需对任取的 $x\notin K$，找到一个避开整个 $K$ 的开邻域。

## proof

任取 $x\in X\setminus K$，目标是构造含 $x$ 且与 $K$ 不交的开邻域。

**Step 1**　**逐点分离并用 $K$ 的紧性压成有限族。** 对每个 $y\in K$，由 Hausdorff 性取不交开邻域 $U_y,V_y$：

$$
x\in U_y,\qquad y\in V_y,\qquad U_y\cap V_y = \varnothing.
$$

此时 $\{V_y\}_{y\in K}$ 是 $K$ 的开覆盖，由 $K$ 紧致取出有限子覆盖：

$$
K \subseteq \bigcup_{i=1}^n V_{y_i}.
$$

**Step 2**　**对另一侧有限个开邻域取交。** 令 $U := \bigcap_{i=1}^n U_{y_i}$，它是有限个开集之交，因而是含 $x$ 的开邻域，且与 $K$ 整体分离：

$$
U \cap K \subseteq \left(\bigcap_{i=1}^n U_{y_i}\right) \cap \left(\bigcup_{i=1}^n V_{y_i}\right) = \bigcup_{i=1}^n \bigl(U \cap V_{y_i}\bigr) \subseteq \bigcup_{i=1}^n (U_{y_i}\cap V_{y_i}) = \varnothing.
$$

从而 $x\in U\subseteq X\setminus K$，由 $x$ 的任意性知 $X\setminus K$ 开，即 $K$ 在 $X$ 中闭。

紧性在这里的作用，是将无穷多个逐点分离条件压缩为有限个。若去掉 Hausdorff 性，[[33 有限补拓扑和离散拓扑中的紧集|有限补拓扑和离散拓扑中的紧集]]中可以看到紧而不闭的例子。

## 证明的直观思路

Hausdorff 性每次只能把 $x$ 与单个点 $y\in K$ 分开；若想让 $x$ 的邻域避开整个 $K$，直接对所有这些邻域取交未必仍是开集。因此先利用 $K$ 的紧性，将另一侧覆盖 $K$ 的开集族化为有限子覆盖，再对对应的有限个 $x$ 的邻域取交即可。

## 复盘

对每个 $y\in K$，分离公理只产生一对邻域。紧致性使其中有限对就够用，在 $x$ 一侧取有限交仍开，这正是能一次避开整个 $K$ 的原因。

## 应用和例子

把两个紧集的积放入对角线的补集，就能用[[39 管状引理与紧因子投影的闭性#两个紧集的矩形邻域|两个紧集的矩形邻域]]同时分离两个紧集。

---
[[34 紧空间闭子空间的紧致性|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[36 紧致性在连续映射下的保持|下一页]]
