---
tags:
- math
- 拓扑
- 类型/定理
顺序: 117
出处: 拓扑.docx
原稿段: 274–275
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## 命题

定理 第二可数 $\Rightarrow$ 可分和Lindelof

## proof

设 $\mathcal B$ 是 $X$ 的一组可数基（$|\mathcal B|\le\aleph_0$）。

**Step 1**　（第二可数 $\implies$ 可分）　在每个非空基成员 $B\in\mathcal B$ 中任取一点 $x_B\in B$；对任一非空开集 $U\subseteq X$，由基的定义嵌入非空基成员即得稠密性：

$$
\begin{aligned}
D &:= \{x_B : B\in\mathcal B,\ B\neq\varnothing\}, \qquad |D|\le|\mathcal B|\le\aleph_0, \\
\forall\,U\neq\varnothing\text{ 开},\ \exists\,B\in\mathcal B:\ \varnothing\neq B\subseteq U &\implies x_B\in D\cap U\neq\varnothing.
\end{aligned}
$$

**Step 2**　（第二可数 $\implies$ Lindelöf）　给定开覆盖 $\mathcal U$，筛选含于某个 $U\in\mathcal U$ 的基成员子族 $\mathcal B'$，并为每个 $B\in\mathcal B'$ 选定一个包含它的 $U_B\in\mathcal U$：

$$
\begin{aligned}
\mathcal B' &:= \{B\in\mathcal B : \exists\,U\in\mathcal U,\ B\subseteq U\}, \qquad B\subseteq U_B\in\mathcal U, \\
\forall\,x\in X,\ \exists\,U\in\mathcal U,\ \exists\,B\in\mathcal B:\ x\in B\subseteq U &\implies B\in\mathcal B' \implies x\in B\subseteq U_B, \\
\bigl|\{U_B:B\in\mathcal B'\}\bigr| &\le |\mathcal B'|\le |\mathcal B|\le\aleph_0.
\end{aligned}
$$

故 $\{U_B : B\in\mathcal B'\}$ 是 $\mathcal U$ 的可数子覆盖。

即便全空间的点或原开覆盖的成员有不可数多个，这里作选择的次数仍被可数基 $\mathcal B$ 的基数限制为至多可数。反向推论在一般拓扑空间中不成立，反例见[[19 下限拓扑与 Sorgenfrey 平面|下限拓扑与 Sorgenfrey 平面]]。

## 证明的直观思路

设 $\mathcal B$ 是 $X$ 的一组可数基，两条结论都只需对每个基成员各作一次选择：证明可分时，在每个非空基成员**内部**选一个点；证明 Lindelöf 时，为每个被覆盖成员包含的基成员在原覆盖中选一个**包含**它的开集。

## 复盘

同一组可数基可以作两种选择。为证明可分性，从每个非空基本开集中选一个点。为证明 Lindelöf 性，只对能包含在某个覆盖成员中的基本开集，各选一个这样的覆盖成员。

## 应用和例子

**练习**

Step 2 为什么只处理能含于原覆盖某个成员的基成员 $B$？这样做会不会漏掉空间中的某一点？

> [!question]- 提示
> 基的定义允许在任意点与包含它的开集之间插入一个基成员。

> [!tip]- 答案
> 不会漏点：每个 $x\in X$ 已被某个 $U\in\mathcal U$ 覆盖，因此存在 $B\in\mathcal B$ 满足 $x\in B\subseteq U$，这个 $B$ 必然被纳入处理；为它选定的 $U_B$ 虽不必等于原来的 $U$，但仍包含 $B$，从而包含 $x$。

---
[[22 可分空间可数积的可分性|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[24 度量空间中可分、Lindelöf 与第二可数的等价性|下一页]]
