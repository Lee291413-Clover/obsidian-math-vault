---
tags:
- math
- 拓扑
- 类型/命题
顺序: 145
出处: 拓扑.docx
原稿段: 239–240
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## proposition

X是H空间,网最多收敛到一点

## proof

**Step 1**

**正向（Hausdorff $\implies$ 网极限唯一）**　反证：设网 $(x_\alpha)$ 同时收敛于 $x\neq y$，取不交开邻域 $U\ni x,\ V\ni y$，由有向性取共同上界 $\gamma$ 得矛盾：

$$
\begin{aligned}
\exists\,\alpha_1,\ \forall\,\alpha\ge\alpha_1:&\quad x_\alpha\in U, \\
\exists\,\alpha_2,\ \forall\,\alpha\ge\alpha_2:&\quad x_\alpha\in V, \\
\exists\,\gamma\ge\alpha_1,\alpha_2 &\implies x_\gamma\in U\cap V=\varnothing.
\end{aligned}
$$

**反向（网极限唯一 $\implies$ Hausdorff）**　取逆否命题：若 $X$ 非 Hausdorff，则存在 $x\neq y$ 使其任意开邻域对均相交。记 $\mathcal{N}_x,\mathcal{N}_y$ 为 $x,y$ 的开邻域族，构造有向下标集 $(\Lambda,\preceq)$：

$$
\begin{aligned}
\Lambda &= \mathcal{N}_x\times\mathcal{N}_y, \\
(U_1,V_1)\preceq (U_2,V_2) &\iff U_2\subseteq U_1 \ \text{且}\ V_2\subseteq V_1, \\
(U_1,V_1),(U_2,V_2) &\preceq (U_1\cap U_2,\,V_1\cap V_2)\in\Lambda.
\end{aligned}
$$

在每个非空交中任取一点 $z_{U,V}\in U\cap V$，则对任意 $(U_0,V_0)\in\Lambda$：

$$
(U,V)\succeq(U_0,V_0) \implies z_{U,V}\in U\cap V\subseteq U_0\cap V_0 \implies z_{U,V}\in U_0 \ \text{且}\ z_{U,V}\in V_0.
$$

从而网 $(z_{U,V})$ 同时收敛到 $x$ 与 $y$，故「每个网至多有一个极限」恰好刻画了 Hausdorff 空间。

例如平凡拓扑空间中任一点只有全集这一个开邻域，因此同一个常值网可以趋于所有点。

## 证明的直观思路

两个不同极限允许选两个不交邻域，网的有向性却能让同一项同时进入这两个邻域。

## 复盘

极限的唯一性依赖两种不同结构。空间中的不交邻域保证没有点能同时属于两者，下标集的有向性却要求两个最终成立的条件同时成立。

---
[[02 乘积空间中网的坐标收敛性|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[04 集合闭包的网刻画|下一页]]
