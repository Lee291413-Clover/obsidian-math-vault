---
tags:
- math
- 实分析
- 类型/定义
- 细讲
顺序: 190
出处: 实分析.docx
原稿段: 964–968
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## definition

if $E\subset\mathbb{R}^{n}$ ,def $\underline{A}(E,k)=\bigcup\{Q\in Q_{k}:Q\subset E\}$ ; $\overline{A}(E,k)=\bigcup\{Q\in Q_{k}:Q\cap E\ne\varnothing\}$

$\underline{A}(E)=\bigcup\limits_{1}^{\infty}\underline{A}(E,k)$ and $\overline{A}(E)=\bigcap\limits_{1}^{\infty}\overline{A}(E,k)$ $\in\mathcal{B}_{\mathbb{R}^{n}}$

![[Jordan 容度的内外网格.svg]]

Jordan content: inner $\underline{\kappa}=\mathop{\lim}\limits_{k\to\infty}m(\underline{A}(E,k))$ ,outer $\overline{\kappa}=\mathop{\lim}\limits_{k\to\infty}m(\overline{A}(E,k))$

## 直观理解

### 怎么读图

对有界集 $E\subset\mathbb R^n$，在[[24 二进网格与闭立方体|第 k 级网格]]中，将完全包含于 $E$ 的闭立方体并成 $L_k$，将所有与 $E$ 相交的闭立方体并成 $U_k$。于是

$$
\begin{aligned}&L_k=\bigcup_{Q\subset E}Q,\quad U_k=\bigcup_{Q\cap E\ne\varnothing}Q,\qquad L_k\\&\quad \subset L_{k+1}\subset E\subset U_{k+1}\subset U_k.\end{aligned}
$$

图中以椭圆及其内部为例。完全落在椭圆内的绿色方格组成 $L_k$，再加上与边界相交的浅橙色方格，就得到 $U_k$。把方格的边长减半，原先跨过边界的一些格子就能分出哪些小格完全在里面、哪些完全在外面。

## proof

### 极限为什么存在

**Step 1**

由此定义 Jordan 内容度 $\underline\kappa(E)=\lim_k m(L_k)$ 与外容度 $\overline\kappa(E)=\lim_k m(U_k)$，两者相等时称 $E$ 为 Jordan 可测。集合 $L=\bigcup_kL_k$ 与 $U=\bigcap_kU_k$ 均为 Borel 集；又因 $E$ 有界，第一层外包 $U_1$ 的测度有限，由测度的上下连续性即得两个极限分别等于 $m(L)$ 与 $m(U)$。

> [!note]- Remark
> $$
> L_k\subseteq L_{k+1}\subseteq E\subseteq U_{k+1}\subseteq U_k,\qquad m(L_k)\uparrow m(L),\quad m(U_k)\downarrow m(U).
> $$

## 证明的直观思路

跟踪同一个父立方体在下一级细分出的全部子块：父块完全含于 $E$ 时，每个子块自然也含于 $E$；反之，只要某个子块与 $E$ 相交，包含它的父块也必与 $E$ 相交。因此内并 $L_k$ 单调递增，外并 $U_k$ 单调递减。

## 复盘

递增、递减保证两个极限分别存在，内外两列的差才决定它们是否相等。因此定义内外容度时不必先假设 $E$ 可测。判断 Jordan 可测性时，只需追踪同时接触集合与补集的网格块。

## 应用和例子

例如取 $E=(0,1)$。第 $k$ 级闭网格左右两端的小区间均触及端点 $0$ 或 $1$，不能完全含于 $E$；于是对 $k\ge1$，内并长度为 $1-2^{1-k}$，外并长度为 $1$，两端缺口随网格加密趋于零。

---
[[24 二进网格与闭立方体|上一页]]　·　[[实分析导读|实分析目录]]　·　[[26 开集的内网格与紧集的外网格|下一页]]
