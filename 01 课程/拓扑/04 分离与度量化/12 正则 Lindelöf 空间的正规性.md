---
tags:
- math
- 拓扑
- 类型/定理
- 细讲
顺序: 131
出处: 拓扑.docx
原稿段: 299–302
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## 命题

定理 Lindelof+T3 $\Rightarrow$ T4 (第二可数+T3 $\Rightarrow$ T6)

## 直观理解

正则性保证 $A$ 中的每一点都有一个连闭包也避开 $B$ 的小邻域。将这些邻域取并虽然能覆盖 $A$，但无穷并的闭包却可能重新触及 $B$。原稿的做法是为两个闭集各选出一列开邻域，再成对消除它们之间的交叠。

## proof

**Step 1**

取两个无交闭集AB,由T3公理可以对A中每一个点找到一个开邻域 $W\cap B=\varnothing$ ,且每个 $W$ 有 $W\supset\overline{U}\supset U$ ,所以存在A的一个闭覆盖 $\{\overline{U_{i}}\}_{i\in I}$ 和开覆盖 $\{U\}_{i\in I}$ ,由Lindelof,存在可数开子覆盖 $\{U_{n}\}_{1}^{\infty}$ ,同理可以找到B的覆盖 $\{V_{n}\}_{1}^{\infty}$ , $\bigcup\limits_{1}^{\infty}\overline{U_{i}}\cap B=\varnothing$ , $\bigcup\limits_{1}^{\infty}\overline{V_{i}}\cap A=\varnothing$

> [!note]- Remark
> 这里对闭子空间 $A,B$ 用了[[17 Lindelöf 空间的闭子空间|Lindelöf 空间的闭子空间]]。抽取可数子覆盖时必须从开集族 $\{U_i\}$ 中选取，而不能直接从闭覆盖里挑选；若某一侧只需有限个开集，将最后一项重复编号即可。

**Step 2**

define: $U_{n}{}^{\prime}=U_{n}-\bigcup\limits_{1}^{n}\overline{V_{i}}$ 和 $V_{n}{}^{\prime}=V_{n}-\bigcup\limits_{1}^{n}\overline{U_{i}}$ ,于是 $\bigcup\limits_{1}^{\infty} U_{n}{}^{\prime}\supset A$ 和 $\bigcup\limits_{1}^{\infty} V_{n}{}^{\prime}\supset B$ 是两个无交开集

![[拓扑04-12 两列开集的交叠如何逐对消除.svg]]

> [!note]- Remark
> 此时每一项仍为开集，且被挖去的闭集原本就避开了己方要覆盖的闭集，因此两列开集依然分别覆盖 $A$ 与 $B$。
>
> 任取 $m,n$：若 $m\le n$，则 $U'_n$ 已避开 $V_m$；若 $n\le m$，则 $V'_m$ 已避开 $U_n$。由此可见任意一对 $U'_n$ 与 $V'_m$ 均不相交，各自取并即得所求的不交开邻域。

> [!note]- Remark
> 若 $n\ge m$，左侧已避开 $\overline{V_m}$。若 $m>n$，右侧已避开 $\overline{U_n}$。每次只去掉有限多个闭集，余下的集合仍开。
>
> $$
> U'_n=U_n\setminus\bigcup_{i\le n}\overline{V_i},\quad V'_m=V_m\setminus\bigcup_{j\le m}\overline{U_j}\quad\Longrightarrow\quad U'_n\cap V'_m=\varnothing.
> $$

## 证明的直观思路

把 $U_n$ 与 $V_m$ 的交叠交由编号较大的一方挖去：每一步只需减去有限个闭集，剩下的集合自然仍为开集；同时任意一对编号均可比较大小，因此不会漏掉任何一对交叠。

## 复盘

若直接改写为 $U_n\setminus\bigcup_{i\ge1}\overline V_i$，可数个闭集的并未必闭，所得集合也就未必开。这里把避开要求分摊给双方，使每一项都只需作有限次删减。

两组集合之间虽然有无穷多对潜在冲突，但每一对只需由编号较大的那一项负责避开。这一技巧同样用于[[32 可数局部有限基推正规性与闭 Gδ 性|可数局部有限基推正规性与闭 Gδ 性]]。

原稿括号内的结论还需说明每个闭集都是 $G_\delta$ 集，详见[[13 正则第二可数空间的完美正规性|正则第二可数空间的完美正规性]]。

---
[[11 Sorgenfrey 平面的非正规性|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[13 正则第二可数空间的完美正规性|下一页]]
