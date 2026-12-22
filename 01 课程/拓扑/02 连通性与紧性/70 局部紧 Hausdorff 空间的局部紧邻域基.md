---
tags:
- math
- 拓扑
- 类型/定理
顺序: 135
出处: 拓扑.docx
原稿段: 212–213
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## theorem

定理 X是H空间,X在x处局部紧iff对任何x的邻域U,存在x的邻域V,使得 $\overline{V}$ 紧致且 $\overline{V}\subset U$

在 Hausdorff 空间中，$X$ 在 $x$ 处局部紧，当且仅当对 $x$ 的任意邻域 $U$，都存在开邻域 $V$ 使得 $\overline V$ 紧致且 $\overline V\subset U$。

## proof

**Step 1**　**把 $x$ 与紧边界层 $K\setminus W$ 用不交开集分离。** 取 $x$ 的紧邻域 $K$，令开集 $W:=U^\circ\cap K^\circ\ni x$。因为 $K$ 紧且 $W$ 开，差集 $K\setminus W$ 是紧集 $K$ 的闭子集，因而紧致且不含 $x$。沿用[[35 Hausdorff 空间中紧子集的闭性|Hausdorff 空间中紧子集的闭性]]中的逐点分离论证，取开集 $O,P\subseteq X$ 满足：

$$
x\in O, \qquad K\setminus W \subseteq P, \qquad O\cap P = \varnothing.
$$

**Step 2**　**截入 $K^\circ$ 并把闭包夹进 $K\setminus P\subseteq U$。** 令开邻域 $V:=O\cap K^\circ$。由于 $K$ 在 Hausdorff 空间 $X$ 中闭，且闭集 $X\setminus P$ 包含 $O\supseteq V$，故

$$
x \in V \subseteq \overline V \subseteq K \cap (X\setminus P) = K\setminus P \subseteq W \subseteq U.
$$

于是 $\overline V$ 是紧集 $K$ 的闭子集（从而紧致），且满足 $\overline V\subseteq U$。

**Step 3**　**充分性。** 反之，对 $U=X$ 应用条件即得开邻域 $V\ni x$ 使其闭包 $\overline V$ 紧致，故 $\overline V$ 为 $x$ 的紧邻域。注意这一刻画只需假设 $X$ 在单点 $x$ 处局部紧；实分析中的[[09 局部紧 Hausdorff 空间的紧邻域收缩|局部紧 Hausdorff 空间的紧邻域收缩]]则将其推广到全空间逐点使用，进而构造出[[12 局部紧空间的截断函数|局部紧空间的截断函数]]。

## 证明的直观思路

定义本身只保证存在某一个紧邻域 $K$，它未必包含在给定的 $U$ 中。为了把紧邻域缩进 $U$ 里，先取 $W=U^\circ\cap K^\circ$，再将 $x$ 与紧集 $K\setminus W$ 用不交开集分离；同时把新邻域限制在 $K^\circ$ 内，就能保证其闭包既留在 $K$ 中（从而紧致），又避开 $K\setminus W$（从而落入 $U$）。

## 复盘

先在固定紧邻域的内部工作，才能把所得的相对开集视作全空间的开集。Hausdorff 性与紧致性使这一步可以在紧邻域中使用正则性，连同闭包一起缩进指定邻域。

---
[[69 局部紧与紧邻域|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[71 局部紧性在连续开映射下的保持|下一页]]
