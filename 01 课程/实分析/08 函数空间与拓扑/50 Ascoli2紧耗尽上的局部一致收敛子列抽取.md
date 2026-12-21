---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 276
出处: 实分析.docx
原稿段: 1525–1530
同一原稿另引: 1507–1511
---

Arzela-Ascoli Theorem:def点态像集 $\forall a\in X$ , $F_{a}=\{f(a):f\in F\}$

Version2:紧开拓扑+ $\sigma$ -compact LCH $X$ + $\{f_{n}\}\subset C(X)$ 等度连续+ $F_{a}$ 有界

$\Rightarrow$ $\exists f$ and $\{f_{n_{k}}\}\subset\{f_{n}\}$ such that $f_{n_{k}}\mathop{\to}\limits^{\text{紧开拓扑}}f$

## 直观理解

考虑实直线上的 $f_n(x)=\max(1-|x-n|,0)$：它们满足统一的 $1$-Lipschitz 条件且逐点有界，在每个有界闭区间上最终都恒为零；但由于 $f_n(n)=1$，这一列函数不可能有在全实直线上一致收敛的子列，最多只能期待在每个紧集上一致收敛。

## 证明思路

在每个固定的紧集上都能单独抽出一致收敛子列，真正的难点在于找到**同一条**子列，使它在所有紧集上同时一致收敛。先借紧耗尽将紧集要求归约到可数个紧集，再令每一步都在上一步抽出的子列中继续筛选，最后取对角线。

## 原证

**Step 1**

Proof2:by proposition, $\exists$ sequence $\{U_{k}\}$ of precompact open sets such that $\overline{U_{k}}\subset U_{k+1}$ and

$X=\bigcup\limits_{1}^{\infty} U_{k}$ .by Ascoli theorem version1, $\exists$ subsequence $\{f_{n_{j}}\}_{j=1}^{\infty}$ of $\{f_{n}\}$ that is uniformly

Cauchy on $\overline{U_{1}}$ ,denote by $\{f_{j}^{1}\}_{j=1}^{\infty}$ .

> [!note]- Remark
> 由[[42 局部紧空间中的紧耗尽|局部紧空间中的紧耗尽]]记 $K_j=\overline U_j$。将函数列限制到 $K_1$ 上后，逐点有界性与等度连续性依然成立，因此可直接应用[[49 Ascoli1紧定义域 Ascoli 定理的有限 ε-网证法|紧定义域 Ascoli 定理的有限 ε-网证法]]抽得在 $K_1$ 上一致柯西的子列。

**Step 2**

归纳递推, $k\in\mathbb{N}$ ,choose subsequence $\{f_{j}^{k}\}_{j=1}^{\infty}$ of $\{f_{j}^{k-1}\}_{j=1}^{\infty}$

that is uniformly Cauchy on $\overline{U_{k}}$ .

> [!note]- Remark
> 上标表示第几次抽取。第 $k$ 行不仅在 $K_k$ 上一致柯西，作为前一行的子列，也自动继承了前 $k-1$ 行在各自紧集上的一致柯西性。

**Step 3**

def对角线子列 $g_{k}=f_{k}^{k}$ , $\{g_{k}\}\subset\{f_{n}\}$ is uniformly Cauchy on

$\forall\overline{U_{j}}$ .let $f=\lim g_{k}$ ,then $f\in C(X)$ and $g_{k}\mathop{\to}\limits^{\text{紧开拓扑}}f$ by proposition.

> [!note]- Remark
> 取 $g_k=f_k^k$。由于第 $k+1$ 行是第 $k$ 行的子列，它的第 $k+1$ 项在原列中的下标严格大于第 $k$ 行的第 $k$ 项，故 $(g_k)$ 确为原列的子列；固定任意 $j$，所有 $k\ge j$ 的项都出自第 $j$ 行，从而在 $K_j$ 上一致柯西。这就是[[对角线抽取]]。
>
> 在每个 $K_j$ 上，$(g_k)$ 都有连续的一致极限；在重叠区域上，它们都是同一子列的逐点极限，因而彼此相容，拼接为一个定义在全空间 $X$ 上的函数 $f$。又因每一点都位于某个开集 $U_j$ 内，$f$ 局部连续从而整体连续；再由[[45 紧致收敛的紧耗尽判别|紧致收敛的紧耗尽判别]]可知，$g_k$ 在每个紧集上一致收敛于 $f$。

![[实分析08-50 对角线的尾巴为什么留在每一行.svg]]

## 回看证明

如果每一行只是在 $K_j$ 上各自独立地抽取子列，而不要求逐行嵌套，对角线就未必收敛。例如原列为交替取 $0,1$ 的常值函数列，若奇数行全取常值 $0$、偶数行全取常值 $1$，每一行自身都收敛，对角线却仍交替振荡。

## 可以怎样迁移

要在单位开圆盘 $|z|<1$ 上为局部一致有界的全纯函数族抽取局部一致收敛子列（Montel 定理），可取紧耗尽 $K_j=\{|z|\le 1-1/(j+1)\}$：在更大一层 $K_{j+1}$ 上应用 Cauchy 估计，即可控住 $K_j$ 上的导数从而获得等度连续性；随后照搬此处的对角线抽取，并由[[04 全纯函数列的局部一致极限|全纯函数列的局部一致极限]]确证极限全纯。

---
[[49 Ascoli1紧定义域 Ascoli 定理的有限 ε-网证法|上一页]]　·　[[实分析导读|实分析目录]]　·　[[51 Ascoli3从逐点紧性到函数族的相对紧性|下一页]]　·　[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)
