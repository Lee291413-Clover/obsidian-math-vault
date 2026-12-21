---
tags:
- math
- 拓扑
- 类型/反例
- 细讲
顺序: 130
来源: 补充推论与讲解
---

## 命题

在[[19 下限拓扑与 Sorgenfrey 平面|下限拓扑与 Sorgenfrey 平面]]中，$S^2$ 含有一条闭且离散的反对角线 $D=\{(t,-t):t\in\mathbb R\}$，因此 $D$ 的任意子集在 $S^2$ 中都是闭集；另一方面，$\mathbb Q^2$ 是 $S^2$ 的可数稠密子集。这两条性质结合起来，便会与正规性产生矛盾。

## proof

**Step 1**　（由正规性构造 $2^{\mathfrak c}$ 个互异连续函数）　反证：假设 $S^2$ 正规。因反对角线 $D=\{(t,-t):t\in\mathbb R\}$ 闭且离散，其任意子集 $A\subseteq D$ 与补集 $D\setminus A$ 均为 $S^2$ 中的不交闭集。由 [[15 Urysohn 引理|Urysohn 引理]]，对每个 $A\subseteq D$ 可取连续函数 $f_A\in C(S^2,\mathbb R)$：

$$
f_A|_A \equiv 0, \qquad f_A|_{D\setminus A} \equiv 1 \qquad (\forall\,A\subseteq D).
$$

显然 $A_1\neq A_2 \implies f_{A_1}\neq f_{A_2}$，于是连续函数空间的基数满足下界：

$$
|C(S^2,\mathbb R)| \ge |\mathcal P(D)| = 2^{|D|} = 2^{\mathfrak c} \qquad (\mathfrak c := |\mathbb R|).
$$

**Step 2**　（利用可分性估计 $|C(S^2,\mathbb R)|$ 的上界）　另一方面，若 $f,g\in C(S^2,\mathbb R)$ 在可数稠密集 $\mathbb Q^2$ 上相等，则差函数的零点集 $\{p\in S^2:f(p)-g(p)=0\}$ 是包含 $\mathbb Q^2$ 的闭集，必为整个 $S^2$。因此限制映射为单射：

$$
\Phi: C(S^2,\mathbb R) \hookrightarrow \mathbb R^{\mathbb Q^2}, \qquad f \longmapsto f|_{\mathbb Q^2}
$$

从而得到基数上界：

$$
|C(S^2,\mathbb R)| \le \bigl|\mathbb R^{\mathbb Q^2}\bigr| = \mathfrak c^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0\cdot\aleph_0} = 2^{\aleph_0} = \mathfrak c.
$$

**Step 3**　（基数矛盾）　合并两步得到 $2^{\mathfrak c}\le |C(S^2,\mathbb R)|\le\mathfrak c$，与 Cantor 定理 $2^{\mathfrak c}>\mathfrak c$ 矛盾。故 $S^2$ 不正规。

![[拓扑04-11 反对角线的二染色与连续函数的个数.svg]]

## 证明的直观思路

正规性会为反对角线的每一种二染色配出一个连续实函数；然而另一方面，一个连续实函数只要在可数稠密集上的取值确定，它在全空间上便唯一确定。比较两者的基数即可导出矛盾。

## 复盘

这个证明的核心在于用可数稠密集限制连续函数的总基数，再用闭离散子集迫使大量互不相同的连续函数存在；同时，它也为[[52 仿紧性对乘积不封闭的反例|仿紧性对乘积不封闭的反例]]提供了所需的反例。

若将 $D$ 的基数换为 $\kappa$，同一论证表明可分正规空间中的任一闭离散子空间都满足 $2^\kappa\le\mathfrak c$；仅凭“不可数”并不能直接推出此处所需的严格不等式。

---
[[10 序拓扑空间的分离性质|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[12 正则 Lindelöf 空间的正规性|下一页]]
