---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 166
---

## proposition

$X$ 为 Lindelöf 空间，当且仅当每当集合族 $\mathcal A$ 的任一至多可数子族的交都非空时，就有
$$
\bigcap_{A\in\mathcal A}\overline A\ne\varnothing .
$$
与有限交族不同，有可数交性质的族不一定可以扩张到仍有此性质的极大族。

## 证明

**Step 1**

若 $X$ 为 Lindelöf 空间且 $\bigcap_{A\in\mathcal A}\overline A=\varnothing$，则
$$
X=\bigcup_{A\in\mathcal A}(X\setminus\overline A)
=\bigcup_{n\ge1}(X\setminus\overline{A_n})
\ \Longrightarrow\ \bigcap_{n\ge1} A_n=\varnothing.
$$
反向，对没有至多可数子覆盖的开覆盖 $\mathcal V$ 取 $\mathcal A=\{X\setminus V:V\in\mathcal V\}$。则每个至多可数子族的交非空，但所有成员闭且总交为空，矛盾。空空间的结论直接成立。

**Step 2**

设 $\mathcal D$ 是具有可数交性质的极大族。任取 $D_n\in\mathcal D$，加入 $D=\bigcap_nD_n$ 仍有该性质，因为
$$
\mathcal F\subseteq\mathcal D\text{ 至多可数}
\quad\Longrightarrow\quad
D\cap\bigcap\mathcal F=\bigcap(\mathcal F\cup\{D_n:n\ge1\})\ne\varnothing .
$$
故 $D\in\mathcal D$，空交 $X$ 也属 $\mathcal D$。因此
$$
(\forall D\in\mathcal D,\ B\cap D\ne\varnothing)
\ \Longrightarrow\ \mathcal D\cup\{B\}\text{ 有可数交性质}
\ \Longrightarrow\ B\in\mathcal D .
$$

**Step 3**

反设总能极大扩张。令 $X=\prod_i X_i$，各 $X_i$ 为 Lindelöf 空间。任给有可数交性质的 $\mathcal A$，扩张为极大族 $\mathcal D$。因
$$
\varnothing\ne\pi_i\left(\bigcap_nD_n\right)\subseteq\bigcap_n\pi_i(D_n),
$$
逐坐标用第一步，取 $x_i\in\bigcap_{D\in\mathcal D}\overline{\pi_i(D)}$。对任意开邻域 $U_i\ni x_i$，
$$
\forall D\in\mathcal D,\quad U_i\cap\pi_i(D)\ne\varnothing
\ \Longrightarrow\ \pi_i^{-1}(U_i)\in\mathcal D
$$
这里用第二步。故 $x=(x_i)$ 的任一基本邻域作为有限个柱集的交也属于 $\mathcal D$，于是
$$
x\in\bigcap_{D\in\mathcal D}\overline D\subseteq\bigcap_{A\in\mathcal A}\overline A .
$$
由第一步，任意这样的积都为 Lindelöf 空间，与[[23 下限拓扑与 Sorgenfrey 平面|Sorgenfrey 平面]]矛盾。

## 证明的直观思路

照搬[[10 超滤子的二择性与紧致性判据|超滤子的证明]]时，最容易忽略的是链并的那一步。有限多个集合一定能在链的某一项中同时出现，一列集合却可能依次来自越来越大的成员，永远找不到共同的那一项。

## 复盘

在正整数上取 $T_k=\{n:n\ge k\}$，令 $\mathcal A_m=\{T_1,\ldots,T_m\}$。每个 $\mathcal A_m$ 都有可数交性质，链并却包含交为空的整列尾集。这个例子只说明链并法失败，不能极大扩张本身还需第三步的反证。

若一条链另有条件保证每个可数子族都在链内有共同上界，那么[[有限特征与极大扩张|有限特征的链并论证]]仍可逐字推广到可数交。难点就在于 Zorn 引理要求检查任意链，递增的可数链也在其中。

---
[[23 下限拓扑与 Sorgenfrey 平面|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[25 可分空间与稠密子集|下一页]]
