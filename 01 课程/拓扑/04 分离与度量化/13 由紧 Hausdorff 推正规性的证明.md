---
tags:
- math
- 拓扑
- 类型/定理
- 细讲
顺序: 189
出处: 拓扑.docx
原稿段: 303–305
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## theorem

定理 紧+T2 $\Rightarrow$ T4 (局部紧+T2 $\Rightarrow$ T3.5)

## proof

### 分离的次序

**Step 1**

先证明紧+T2 $\Rightarrow$ T3再证明紧+T3 $\Rightarrow$ T4,两个证明过程完全一样

### 点与闭集、闭集与闭集

**Step 1**　先分离点 $a$ 与不含它的闭集 $B$。对每个 $b\in B$，由 Hausdorff 性取不交开集 $U_b\ni a$ 与 $V_b\ni b$。因 $B$ 是紧空间的闭子集从而紧致，可从 $\{V_b\}$ 中抽取有限子覆盖 $V_{b_1},\ldots,V_{b_n}$ 覆盖 $B$，并将相应的 $U_{b_j}$ 取交，便得到分离 $a$ 与 $B$ 的不交开邻域。

具体地，令 $U=\bigcap_{j=1}^n U_{b_j}$、$V=\bigcup_{j=1}^n V_{b_j}$，则 $a\in U$、$B\subseteq V$ 且 $U\cap V=\varnothing$。

**Step 2**　再分离两个不交闭集 $A,B$。对每个 $a\in A$，由第一步取不交开集 $U_a\ni a$ 与 $V_a\supseteq B$。利用 $A$ 的紧性从 $\{U_a\}$ 中抽出有限子覆盖，再将相应的 $V_a$ 取交，即得分离 $A$ 与 $B$ 的不交开邻域。

> [!note]- Remark
> $$
> A\subseteq \bigcup_{j=1}^kU_{a_j},\quad B\subseteq\bigcap_{j=1}^kV_{a_j},\qquad \left(\bigcup_{j=1}^kU_{a_j}\right)\cap\left(\bigcap_{j=1}^kV_{a_j}\right)=\varnothing.
> $$

## 证明的直观思路

固定其中一侧，利用另一侧的紧性抽取有限多个局部分离：要同时满足有限个避开条件便取交，要覆盖所有被选中的部分便取并。如此先把一侧的单点推进到闭集，再对另一侧重复同样论证即可。

## 复盘

两步中固定不动的一侧分别是 $\{a\}$ 与 $B$，每次都将固定侧的邻域取交、对侧的邻域取并。这一论证实际上证明了更一般的结论：Hausdorff 空间中任意两个不交紧集都有不交开邻域，并不要求整个环境空间紧致。

若空间仅局部紧，给定 $a\notin B$ 时，可先将 $a$ 的紧邻域缩进 $X\setminus B$ 中，在该紧邻域内应用 [[03 Urysohn 引理|Urysohn 引理]]，再在外部补以常值；详见[[12 局部紧空间的截断函数|局部紧空间的截断函数]]与[[13 局部紧 Hausdorff 空间的完全正则性|局部紧 Hausdorff 空间的完全正则性]]。

---
[[12 正则 Lindelöf 空间的正规性|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[14 闭满射与完美映射保持的分离性质|下一页]]
