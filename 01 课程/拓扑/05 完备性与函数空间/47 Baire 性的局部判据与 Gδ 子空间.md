---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 290
---

## proposition

若 $X$ 的每点都有一个作为子空间为 Baire 空间的邻域，则 $X$ 为 Baire 空间。局部紧 Hausdorff 空间是 Baire 空间。紧 Hausdorff 空间或完备度量空间中的每个 $G_\delta$ 子空间也是 Baire 空间。

## 证明

**Step 1**

若 $X$ 是 Baire 空间，$U$ 开，$V_n$ 在 $U$ 中开且稠密，则 $V_n$ 在 $X$ 中也开，且 $\overline{V_n}=\overline U$。令
$$
G_n=V_n\cup(X\setminus\overline U),\qquad
\overline{G_n}=X,\qquad U\cap G_n=V_n.
$$
对 $U$ 中任一非空开集 $W$，有 $W\cap\bigcap_n V_n=W\cap\bigcap_n G_n\ne\varnothing$。故 $U$ 也是 Baire 空间。

**Step 2**

若每点有 Baire 邻域，取这些邻域的内部，由第一步得到 Baire 开覆盖 $(U_i)$。设 $(O_n)$ 在 $X$ 中各自开且稠密。任给非空开集 $W$，取 $i$ 使 $W\cap U_i\ne\varnothing$。因 $U_i$ 开，各 $U_i\cap O_n$ 在 $U_i$ 中开且稠密，所以
$$
W\cap U_i\cap\bigcap_n O_n\ne\varnothing .
$$
故 $X$ 是 Baire 空间。局部紧 Hausdorff 空间有紧 Hausdorff 邻域，由[[45 Baire 范畴定理|范畴定理]]适用此结论。

**Step 3**

完备度量空间的 $G_\delta$ 子集由[[08 完全可度量空间的可数积与 Gδ 子空间|完全可度量性]]和范畴定理得证。现设 $X$ 紧 Hausdorff，$Y=\bigcap_n W_n$，各 $W_n$ 开。给定 $Y$ 中非空相对开集 $Y\cap U_0$ 及稠密相对开集 $Y\cap G_n$，其中 $U_0,G_n$ 在 $X$ 中开。依次用相对稠密性与正则性选取
$$
x_n\in Y\cap U_{n-1}\cap G_n,\qquad
x_n\in U_n\subseteq\overline U_n\subseteq U_{n-1}\cap G_n\cap W_n .
$$
由紧性，
$$
\varnothing\ne\bigcap_{n\ge1}\overline U_n
\subseteq U_0\cap\bigcap_{n\ge1}(G_n\cap W_n)
=Y\cap U_0\cap\bigcap_{n\ge1}G_n.
$$
故 $Y$ 是 Baire 空间。

## 证明的直观思路

若只在大空间里逐步缩小，最后的公共点可能离开子空间。需要每一步仍遇到子空间，且从第 $n$ 步起已满足第 $n$ 个开条件。这样取交后便无须再证明点属于哪里。

## 复盘

无理数集是实线的 $G_\delta$ 子集，因而具有 Baire 性。相反，有理数集是可数个无内点的相对闭单点的并，故在自身拓扑中不是 Baire 空间。稠密性并不能代替 $G_\delta$ 条件。

## 应用和例子

稠密开集的可数交可以同时具有零测度，见[[53 Liouville 数的稠密性与零测性|Liouville 数的稠密性与零测性]]。

---
[[46 Baire 空间中逐点有界族的局部一致有界性|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[48 下限直线与实直线各类乘积的 Baire 性|下一页]]
