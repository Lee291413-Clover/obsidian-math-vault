---
tags:
- math
- 实分析
- 类型/引理
- 细讲
顺序: 331
出处: 实分析.docx
原稿段: 1451（前半段）–1459
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## lemma

**Lemma:** LCH space is compactly generated;

同一句原稿的另一部分见[[39 第一可数空间的紧致生成性|第一可数空间的紧致生成性]]。

## proof

**Step 1**

def $E$ is open:= $E\in\tau$ , $E$ is closed:= $E\in\tau^{C}$

LCH: $\forall$ compact $K\subseteq X$ , $A\cap K\in\tau_{K}^{C}\iff A\in\tau_{X}^{C}$

if $A\in\tau_{X}^{C}$ ,then the proof is trivial

> [!note]- Remark
> 这里 $\tau_X^C$ 表示所有闭集组成的族，即 $\{X\setminus O:O\in\tau_X\}$。正向由子空间拓扑的定义立刻得到。

**Step 2**

if $A\cap K\in\tau_{K}^{C}$ ,let $x\in\overline{A}$ , $\mathop{\Rightarrow}\limits^{\mathrm{LCH}}\exists x\in U\subseteq K_{x}$ , $U\in\tau_{X}$

$$
A\cap K\in\tau_{K}^{C}=\tau_{X}^{C}\cap K\Rightarrow A\cap K\in\tau_{X}^{C}
$$

> [!note]- Remark
> 这里取 $K=K_x$。因为 $K_x$ 紧且 $X$ 为 Hausdorff 空间，故 $K_x$ 在 $X$ 中闭；而相对闭集 $A\cap K_x$ 可写作 $F\cap K_x$（$F$ 在 $X$ 中闭），作为两个闭集之交，$A\cap K_x$ 在 $X$ 中也闭。

**Step 3**

let $V$ be a neighborhood of $x$ , $\Rightarrow x\in U\cap V\Rightarrow(U\cap V)\cap A\ne\varnothing$ since $x\in\overline{A}$

for 

$$
\begin{aligned}&U\subseteq K_{x}\Rightarrow(V\cap U)\cap A\subseteq V\cap(K_{x}\cap A)\\&\quad \Rightarrow V\cap(K_{x}\cap A)\ne\varnothing\Rightarrow x\in\overline{K_{x}\cap A}\end{aligned}
$$

$K_{x}\cap A\in\tau_{X}^{C}\Rightarrow K_{x}\cap A=\overline{K_{x}\cap A}$ ,thus $x\in K_{x}\cap A\Rightarrow x\in A\Rightarrow A=\overline{A}$

> [!note]- Remark
> 仅要求 $x\in K_x$ 是不够的（例如取 $K_x=\{x\}$ 时，可能出现 $A\cap K_x=\varnothing$）；正因为 $K_x$ 包含 $x$ 的开邻域 $U$，才能把任意邻域 $V$ 缩小为 $V\cap U$ 而不失其邻域性质。

## 证明的直观思路

设 $X$ 为[[08 局部紧 Hausdorff 空间|局部紧 Hausdorff 空间]]。若 $A$ 与每个紧集的交都在该紧集中闭，要证明任意 $x\in\overline A$ 必属于 $A$，只需找一个能覆盖 $x$ 邻域的紧集，把局部闭包信息留在其中。

## 复盘

原稿借助 Hausdorff 性推出紧集 $K_x$ 闭，从而说明 $K_x\cap A$ 在 $X$ 中闭；若直接使用相对闭包，第二步便无须离开 $K_x$。

用公式写就是 

$$
x\in K_x\cap\overline{K_x\cap A}^{\,X}=\overline{K_x\cap A}^{\,K_x}=K_x\cap A\text{。}
$$

由此还能看出，结论只需每点都有紧邻域即可成立，甚至不必用到 Hausdorff 性。

---
[[37 紧致生成空间|上一页]]　·　[[实分析导读|实分析目录]]　·　[[39 第一可数空间的紧致生成性|下一页]]
