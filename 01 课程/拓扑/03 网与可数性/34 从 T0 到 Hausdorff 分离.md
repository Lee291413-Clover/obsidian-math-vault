---
tags:
- math
- 拓扑
- 类型/定义
- 细讲
顺序: 176
出处: 拓扑.docx
原稿段: 278–281
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## definition

分离公理

T0: $x\ne y$ $\exists$ 开集 $U$ 只包含其中一个点

T1: $x\ne y$ $\exists$ 开集 $U$ $x\in U,y\notin U$ $\exists$ 开集 $V$ $y\in V,x\notin V$ $\iff$ 单点集是闭集

T2(Hausdorff):能用开集分离两个不同点

对两个不同的点 $x,y$，开集把它们区别到什么程度？

- $T_0$ 要求有一个开集恰含其中一点，允许只从一个方向区分。
- $T_1$ 要求能找 $U$ 含 $x$ 而不含 $y$，也能找 $V$ 含 $y$ 而不含 $x$。这等价于每个单点都闭，因为对固定 $y$，所有避开它的开集的并就能盖住整个 $X\setminus\{y\}$。
- $T_2$ 或 Hausdorff 要求进一步做到 $U\cap V=\varnothing$。由此得到极限唯一性，见[[03 Hausdorff 空间中网极限的唯一性|Hausdorff 空间中网极限的唯一性]]。

## 直观理解

### 两个区分这些条件的例子

两点集 $\{0,1\}$ 上取 $\{\varnothing,\{1\},\{0,1\}\}$ 为拓扑，能单独认出 $1$，却不能单独认出 $0$，所以满足 $T_0$ 而不满足 $T_1$。无限集上的有限补拓扑满足 $T_1$，但任意两个非空开集都相交，所以不满足 $T_2$。

## proof

**Step 1**

**正向（$T_1 \implies$ 单点集闭）**　固定任一点 $y\in X$。对每个 $x\neq y$，由 $T_1$ 性存在开集 $U_x$ 含 $x$ 而避开 $y$，将其对所有 $x\neq y$ 取并即覆盖 $y$ 的补集：

$$
\forall\,x\neq y,\ \exists\,U_x\text{ 开}:\quad x\in U_x\subseteq X\setminus\{y\} \implies X\setminus\{y\}=\bigcup_{x\neq y} U_x\text{ 开},
$$

故单点集 $\{y\}$ 为闭集。

**反向（单点集闭 $\implies T_1$）**　若所有单点集均闭，则对任意 $x\neq y$，直接取单点补集即得分离两点的开集：

$$
U := X\setminus\{y\}, \quad V := X\setminus\{x\} \implies x\in U,\ y\notin U,\quad y\in V,\ x\notin V.
$$

但只要 $|X|\ge 3$，便有 $U\cap V = X\setminus\{x,y\}\neq\varnothing$，因而这种构造本身只能说明 $T_1$ 而推不出 $T_2$。

## 证明的直观思路

要看清 $T_1$ 中为什么出现闭集，先固定要避开的点 $y$，再让 $x$ 遍历其余所有点。

## 复盘

$T_1$ 允许每一方各自选一个避开另一点的开邻域，$T_2$ 还要求这两个邻域互不相交。无限集的有限补拓扑中，单点闭而任意两个非空开集相交，恰能区分两者。

## 应用和例子

[[33 Hausdorff 性的闭对角线判据与连续延拓的唯一性|Hausdorff 性的闭对角线判据与连续延拓的唯一性]]把两点能否分开，化为积空间中一个集合的闭性。

---
[[33 第一可数拓扑群中的可分性与 Lindelöf 性|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[01 正则空间与缩小点的邻域|下一页]]
