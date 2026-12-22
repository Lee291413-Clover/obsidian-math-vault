---
tags:
- math
- 实分析
- 类型/命题
- 细讲
顺序: 339
出处: 实分析.docx
原稿段: 1479–1482
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Proposition:** LCH: Lindelof $\iff$ $\sigma$ -compact

## proof

**Step 1**

$\forall x\in X$ ,choose an open neighborhood $U_{x}$ such that $\overline{U_{x}}$ is compact

> [!note]- Remark
> 由[[09 局部紧 Hausdorff 空间的紧邻域收缩|局部紧 Hausdorff 空间的紧邻域收缩]]可直接取到这样的 $U_x$；也可先取 $x$ 的一个紧邻域 $N_x$ 并令 $U_x=N_x^\circ$，由于 $N_x$ 在 Hausdorff 空间中闭，$\overline{U_x}\subseteq N_x$ 必为紧集。

**Step 2**

$\{U_{x}\}_{x\in X}$ covers $X$ $\mathop{\Rightarrow}\limits^{Lindelof}$ $\exists\bigcup\limits_{1}^{\infty} U_{n}=X$ ,let $K_{n}=\overline{U_{n}}$ ,thus $X=\bigcup\limits_{1}^{\infty} K_{n}$

> [!note]- Remark
> $U_{x_n}\subseteq\overline{U_{x_n}}\subseteq X$，取闭包只会扩大覆盖，因而得到可数个紧集的覆盖。

> [!note]- Remark
> $$
> X=\bigcup_{n\ge1}U_{x_n}=\bigcup_{n\ge1}\overline{U_{x_n}},\qquad \overline{U_{x_n}}\text{ 紧}.
> $$

## 证明的直观思路

充分性已由[[45 σ-紧空间的 Lindelöf 性|σ-紧空间的 Lindelöf 性]]证明；反向则先利用局部紧性构造一个特殊的开覆盖，使其中每个开集的闭包都是紧集，再用 Lindelöf 性抽取可数子覆盖。

## 复盘

为什么要先自行构造开覆盖？Lindelöf 性只能把开覆盖缩减到可数个，却不能凭空产生紧性；若任取一组开集，它们的闭包未必紧，参看[[00 可分、Lindelöf 与第二可数|可分、Lindelöf 与第二可数]]。

例如实直线上的开覆盖 $\{(-n,\infty):n\ge1\}$ 本身已经可数，但每项的闭包都无界；改用 $\{(x-1,x+1):x\in\mathbb R\}$，才能在抽出可数子覆盖后直接取闭包得到可数个紧集。

---
[[45 σ-紧空间的 Lindelöf 性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[47 局部紧空间的可数基与度量化|下一页]]
