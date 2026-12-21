---
tags:
- math
- 拓扑
- 类型/定理
- 细讲
顺序: 74
出处: 拓扑.docx
原稿段: 175–176
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## 命题

紧致空间的任意积在积拓扑下是紧致的

任意一族紧空间的乘积 $\prod_i X_i$ 在积拓扑下仍为紧空间，指标集可以不可数（若某个因子为空，乘积为空，结论直接成立）。证明使用选择公理。

## 直观理解

要把各个因子的紧性拼到乘积空间上，最自然的想法是逐坐标选点，但不同坐标之间往往存在耦合约束。例如 $[0,1]^2$ 中的对角线 $\{(s,s):0\le s\le1\}$ 在两条坐标轴上的投影都是 $[0,1]$，若各自独立取 $0$ 和 $1$，拼出的点 $(0,1)$ 却不在对角线上。

## proof

记 $X:=\prod_{i\in I} X_i$。由[[31 紧致性的闭集判据|紧致性的闭集判据]]，只需对 $X$ 中任意具有有限交性质（FIP）的闭集族 $\mathcal C$，证明 $\bigcap_{C\in\mathcal C} C\neq\varnothing$。

**Step 1**　**用 Zorn 引理扩充为极大 FIP 族。** 考虑所有包含 $\mathcal C$ 且具 FIP 的**任意子集族**构成的偏序集（按包含排序）：

$$
\mathfrak F := \bigl\{\mathcal F\subseteq\mathcal P(X) : \mathcal C\subseteq\mathcal F,\ \mathcal F\text{ 具 FIP}\bigr\}.
$$

对 $\mathfrak F$ 中任意全序链 $\{\mathcal F_\alpha\}$，任意有限个成员 $A_1,\dots,A_n\in\bigcup_\alpha\mathcal F_\alpha$ 必同时落入某个 $\mathcal F_{\alpha_0}$ 中，从而交集非空：

$$
\bigcup_\alpha\mathcal F_\alpha\in\mathfrak F\text{ 是该链的上界} \xrightarrow{\text{Zorn 引理}} \exists\text{ 极大元 }\mathcal H\in\mathfrak F\quad(\mathcal H\supseteq\mathcal C).
$$

**Step 2**　**极大 FIP 族 $\mathcal H$ 的两条核心性质。** 往 $\mathcal H$ 中并入已有成员的有限交或与全族皆相交的集合，均不破坏 FIP；由极大性立得：

$$
\begin{aligned}
H_1,\dots,H_n\in\mathcal H &\implies \bigcap_{k=1}^n H_k \in \mathcal H, \\
\bigl(\forall H\in\mathcal H,\ E\cap H\neq\varnothing\bigr) &\implies E\in\mathcal H.
\end{aligned}
$$

**Step 3**　**投影到各紧因子上逐坐标选点。** 对每个坐标 $i\in I$，投影闭集族 $\{\overline{\pi_i(H)}:H\in\mathcal H\}$ 继承 FIP：

$$
\varnothing \neq \pi_i\!\left(\bigcap_{k=1}^n H_k\right) \subseteq \bigcap_{k=1}^n \pi_i(H_k) \subseteq \bigcap_{k=1}^n \overline{\pi_i(H_k)}.
$$

由 $X_i$ 紧致，存在共同点 $x_i\in\bigcap_{H\in\mathcal H}\overline{\pi_i(H)}$，由此拼出候选点 $x:=(x_i)_{i\in I}\in X$。

**Step 4**　**验证 $x$ 落在每个闭集 $C\in\mathcal C$ 内。** 对任意坐标 $i$ 与 $x_i$ 的任一开邻域 $U_i$，先由 $x_i\in\overline{\pi_i(H)}$ 将柱形子基邻域收入 $\mathcal H$：

$$
\forall H\in\mathcal H,\quad U_i\cap\pi_i(H)\neq\varnothing \iff \pi_i^{-1}(U_i)\cap H\neq\varnothing \xrightarrow{\text{Step 2}} \pi_i^{-1}(U_i)\in\mathcal H.
$$

于是 $x$ 的任一积拓扑基本开邻域 $W=\bigcap_{k=1}^m \pi_{i_k}^{-1}(U_{i_k})$ 作为有限交也属于 $\mathcal H$，从而与每个 $C\in\mathcal C\subseteq\mathcal H$ 相交：

$$
W\in\mathcal H,\ C\in\mathcal C\subseteq\mathcal H \implies W\cap C\neq\varnothing \implies x\in\overline C = C \quad(\forall C\in\mathcal C),
$$

即 $x\in\bigcap_{C\in\mathcal C} C\neq\varnothing$，得证。

![[拓扑02-32 极大有限交族与坐标邻域的相容性.svg]]

## 证明的直观思路

因此不能各自独立选点，而是先把给定的闭集族扩充成一个极大的有限交性质族。极大性意味着，任何与全族都相容的新集合其实早已在族中。随后在各坐标上用紧性选出点 $x_i$，其邻域拉回积空间后都属于这个极大族，从而可同时满足任意有限个坐标条件——而积拓扑的基本邻域恰好只限制有限个坐标。

## 复盘

第二步保证了不同坐标上的局部选择能够彼此兼容，最后一步则揭示了积拓扑的关键作用。若把 $\{0,1\}^{\mathbb N}$ 赋予箱拓扑，每个单点都是开集，空间变为无限离散空间，此时尽管每个因子都紧，乘积却不再紧。另见[[紧空间有限交法]]和[[54 Ascoli 定理的逐点相对紧性判据|从逐点紧性到函数族的相对紧性]]。

为什么要把极大族取在**全体子集**而非仅限闭集之中？因为第四步需要加入的是 $\pi_i^{-1}(U_i)$，它通常是开集；若只在闭集族里取极大，就无法仅凭相交性把这些开邻域纳入族中。

![[拓扑02-32b 极大性怎样把坐标邻域拼在一起.svg]]

---
[[31 紧致性的闭集判据|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[33 线性连续统闭区间的紧致性|下一页]]
