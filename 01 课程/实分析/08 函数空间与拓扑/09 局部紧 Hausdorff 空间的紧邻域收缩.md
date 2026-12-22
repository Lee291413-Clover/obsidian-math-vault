---
tags:
- math
- 实分析
- 类型/命题
- 细讲
顺序: 302
出处: 实分析.docx
原稿段: 1352–1358
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Proposition:**  $X$ is LCH, $U$ is open,then $\forall x\in U$ $\exists$ compact $N\ni x$ , $N\subset U$

题意中的 $N$ 应理解为紧**邻域**（若只要一个含 $x$ 的紧集，取单点集 $\{x\}$ 就平凡成立）。下面的证明实际上得到了更强也更有用的结论：

设 $X$ 为局部紧 Hausdorff 空间，$x\in U$，$U$ 开。存在开集 $V$ 使 $x\in V\subset\overline V\subset U$，且 $\overline V$ 紧。

## 直观理解

在实直线上，若 $U=(0,1)$、$x=1/2$，直接取 $V=(1/4,3/4)$ 即可；一般拓扑空间没有半径可用，需要借助两个不相交的开集将 $x$ 与边界隔开。

## proof

**Step 1**

1.标准化假设,assume $\overline{U}$ is compact because let ${U'}=U\cap F^{\circ}$ , $F$ is a compact neighborhood

of $x$ , $\overline{{U'}}\subset F\Rightarrow\overline{{U'}}$ is compact

> [!note]- Remark
> 取 $x$ 的一个紧邻域 $F$，令 $U'=U\cap F^\circ$。因 $F$ 在 Hausdorff 空间中闭，$C=\overline{U'}\subset F$ 紧。
>
> 注意此时还不能断言 $C\subset U$：即便在实直线上对 $(0,1)$ 取闭包，也会多出两个端点。

**Step 2**

2.use LCH分离点与边界, $\overline{U}$ is LCH $\Rightarrow\overline{U}$ is T4, $\partial U$ is closed,then $\exists$ open sets $V\ni x$ , $W\subset\overline{U}$

$V\cap U=\varnothing$ ,thus $N=\overline{V}$

> [!note]- Remark
> 原稿末尾的不交关系应为 $V\cap W=\varnothing$（$V$ 与 $U$ 都含 $x$，不可能不相交），且还需补充 $W\supseteq\partial U$。这里真正用到的是 $\overline U$ 紧且 Hausdorff，单靠局部紧 Hausdorff 并推不出正规性。回到第一步的记号：在紧 Hausdorff 空间 $C$ 中，单点 $\{x\}$ 与闭集 $C\setminus U'$ 不相交，由[[06 紧 Hausdorff 空间的正规性|紧 Hausdorff 空间的正规性]]可取不相交的相对开集 $V,W$ 分别包含它们，于是 $\overline V^{\,C}\subset C\setminus W\subset U'$。

> [!note]- Remark
> 选取的 $V$ 位于紧邻域 $C$ 的内部，所以在 $X$ 中也开。又因 $C$ 在 Hausdorff 空间中闭，两个闭包相同。
>
> $$
> x\in V\subseteq\overline V^{\,X}=\overline V^{\,C}\subseteq U\cap C\subseteq U.
> $$

## 证明的直观思路

局部紧性只保证了存在某个紧邻域，它未必包含在给定的 $U$ 内。先将 $U$ 与该紧邻域的内部取交，便可把问题限定在一个紧 Hausdorff 空间中；再在该空间内将点 $x$ 与边界分离，从而确保取闭包后仍不触及边界。

## 复盘

**相对开集为什么够用？** 写 $V=O\cap C$（$O$ 在 $X$ 中开），由 $V\subset U'\subset C$ 立得 $V=O\cap U'$，故 $V$ 在 $X$ 中也是开集。又因 $C$ 在 $X$ 中闭，有 $\overline V^X=\overline V^C$，它是紧集 $C$ 的闭子集，因而紧。

**分离时为什么要在边界一侧也套上开集？** 即使 $V$ 本身不碰边界，它的闭包 $\overline V$ 仍可能触及边界；而现在 $C\setminus W$ 是包含 $V$ 的闭集，取闭包自然也出不去。这种先找开集、再确保其闭包留在规定范围内的做法，下一页将从单点推广到[[11 紧集的相对紧开邻域|整个紧集]]。

---
[[08 局部紧 Hausdorff 空间|上一页]]　·　[[实分析导读|实分析目录]]　·　[[10 局部紧子空间与局部闭集|下一页]]
