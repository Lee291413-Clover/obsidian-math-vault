---
tags:
- math
- 拓扑
- 类型/定理
- 细讲
aliases:
- 贝尔纲定理
- 贝尔范畴定理
顺序: 288
出处: 拓扑.docx
原稿段: '504'
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## theorem

Baire范畴定理 紧致Hausdorff空间,完备度量空间是Baire空间

## 直观理解

面对可数个稠密开集所代表的条件，可以先在任意给定的非空开集 $W$ 中找到一片开集满足第一个条件，再在其中缩小一步满足第二个条件，如此无限进行下去。但每一步都能继续，并不自动保证最终存在一个公共点同时满足所有条件；紧致性或完备性正是用来封住这最后一步的。

## proof

任取稠密开集 $G_1,G_2,\ldots$ 及非空开集 $W$，令 $V_0:=W$。

**Step 1**　（紧 Hausdorff 空间情形）　归纳设非空开集 $V_{n-1}$ 已得，由 $G_n$ 稠密知 $V_{n-1}\cap G_n$ 为非空开集，再由[[13 由紧 Hausdorff 推正规性的证明|正则性]]取非空开集 $V_n$ 使其闭包完全落入其中：

$$
\begin{aligned}
\varnothing\neq V_n\text{ 开}, \qquad \overline{V_n} &\subseteq V_{n-1}\cap G_n\quad(n\ge 1), \\
\overline{V_1}\supseteq\overline{V_2}\supseteq\cdots\text{ 递降非空闭集} &\xrightarrow{\text{紧致性}} \exists\,p\in\bigcap_{n=1}^\infty \overline{V_n} \subseteq W\cap\bigcap_{n=1}^\infty G_n.
\end{aligned}
$$

**Step 2**　（完备度量空间情形：构造收缩开球套）　每一步将 $V_n$ 取为开球 $B(x_n,r_n)$，除满足闭包包含外额外控制半径 $0<r_n<2^{-n}$，从而球心列 $(x_n)$ 自动为 Cauchy 列：

$$
\begin{aligned}
V_n := B(x_n,r_n), \qquad \overline{V_n}\subseteq V_{n-1}\cap G_n, \qquad 0<r_n<2^{-n}, \\
m>n \implies x_m\in V_m\subseteq V_n = B(x_n,r_n) \implies d(x_m,x_n) < 2^{-n}.
\end{aligned}
$$

**Step 3**　（由完备性取极限点）　由完备性存在 $p=\lim_{m\to\infty} x_m\in X$；对每个固定的 $n\ge 1$，尾列均留在闭集 $\overline{V_n}$ 内：

$$
\forall\,m\ge n:\ x_m\in\overline{V_n} \implies p\in\overline{V_n}\subseteq G_n, \qquad p\in\overline{V_1}\subseteq W.
$$

故 $p\in W\cap\bigcap_{n=1}^\infty G_n$；由非空开集 $W$ 的任意性，即得 $\bigcap_{n=1}^\infty G_n$ 在 $X$ 中稠密。

![[拓扑05-32a 收缩球套怎样把每个稠密条件留到极限.svg]]

## 证明的直观思路

递推构造一列非空开集，每一步都将下一层的**闭包**收进上一层与新稠密开集的交集之中：在紧空间中直接由递降非空闭集套的有限交性质得到公共点；在完备度量空间中则额外要求各层开球的半径趋于零，使球心序列成为 Cauchy 列并收敛于所求公共点。

## 复盘

每一步都要求 $V_n$ 为开集，是为了下一步还能继续调用 $G_{n+1}$ 的稠密性；而要求其**闭包**包含于上一层，则是为了保证取极限后公共点不会逃出已经满足的开集条件。若只取递降开集而不取闭包，例如实线上的开区间列 $(0,1/n)$，虽每项非空且直径趋于零，交集却为空。

![[拓扑05-32 Baire 证明中的闭包与极限点.svg]]

紧空间的论证稍作调整即可推广到局部紧 Hausdorff 空间：利用[[70 局部紧 Hausdorff 空间的局部紧邻域基|局部紧 Hausdorff 空间的局部紧邻域基]]让第一层的闭包 $\overline V_1$ 紧致，此后只需在紧子空间 $\overline V_1$ 内使用有限交性质即可。

## 补充

### 怎样从逐点有界得到统一估计

设 $X$ 为 Banach 空间，$\mathcal T$ 为从 $X$ 映到某赋范空间的一族有界线性算子。若对每个 $x\in X$ 均有 $\sup_{T\in\mathcal T}\|Tx\|<\infty$，令

$$
A_m=\bigcap_{T\in\mathcal T}\{x:\|Tx\|\le m\},\qquad X=\bigcup_{m\ge1}A_m.
$$

每个 $A_m$ 均为闭集，由 Baire 范畴定理必有某个 $A_m$ 包含一个开球 $B(x_0,r)$。对任意满足 $\|u\|\le1$ 的向量，$x_0$ 与 $x_0+(r/2)u$ 同在该球内，由线性性与三角不等式可得

$$
(r/2)\|Tu\|\le\|T(x_0+(r/2)u)\|+\|Tx_0\|\le2m,
$$

从而 $\sup_{T\in\mathcal T}\|T\|\le4m/r$。这里 Baire 性质只负责提供一片具有一致上界的开球，再由线性性将开球上的界平移缩放为单位球上的一致界——这正是泛函分析中的一致有界原理。

## 应用和例子

- 把逐点上界按整数分层，便能用范畴定理得到[[46 Baire 空间中逐点有界族的局部一致有界性|Baire 空间中逐点有界族的局部一致有界性]]中的共同开集。
- 在递减开集的构造中再逐层满足定义子空间的开条件，便得到[[47 Baire 性的局部判据与 Gδ 子空间|Baire 性的局部判据与 Gδ 子空间]]。
- 线性算子只在一个剩余集上相对连续时，可借两个剩余集的交将估计推广到整个球，这便是[[29 剩余集上的相对连续性与线性算子的连续性|剩余集上的相对连续性与线性算子的连续性]]的关键。

若要区分哪些推理依赖线性，可以看[[Baire 闭覆盖与一致估计|下半连续半范数的一致估计]]。闭覆盖只需下半连续性，余下的取差和缩放只用到半范数的次可加性与齐次性。

---
[[44 Baire 空间的两种等价定义|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[46 Baire 空间中逐点有界族的局部一致有界性|下一页]]
