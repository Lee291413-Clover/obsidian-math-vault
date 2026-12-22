---
tags:
- math
- 拓扑
- 类型/命题
顺序: 164
出处: 拓扑.docx
原稿段: '267'
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## proposition

Lindelof空间的有限积不一定是Lindelof空间 (但Lindelof空间×紧致空间是Lindelof空间)

## proof

**Step 1**　（紧切片与管状邻域）　设 $\mathcal U$ 是 $X\times Y$ 的开覆盖。对每个 $x\in X$，因切片 $\{x\}\times Y\cong Y$ 紧致，先取有限子族 $\mathcal U_x\subseteq\mathcal U$ 覆盖切片，再由[[39 管状引理与紧因子投影的闭性|管状引理与紧因子投影的闭性]]得开邻域 $V_x\ni x$：

$$
\begin{aligned}
\{x\}\times Y &\subseteq W_x := \bigcup\mathcal U_x \qquad (|\mathcal U_x|<\infty), \\
V_x &:= X\setminus\pi_X\bigl((X\times Y)\setminus W_x\bigr) \implies x\in V_x\text{ 开},\quad V_x\times Y\subseteq W_x.
\end{aligned}
$$

**Step 2**　（利用 $X$ 的 Lindelöf 性合并）　从 $X$ 的开覆盖 $\{V_x:x\in X\}$ 中取可数子覆盖 $\{V_{x_j}\}_{j=1}^\infty$，合并对应的有限族即得 $\mathcal U$ 的可数子覆盖：

$$
\begin{aligned}
X = \bigcup_{j=1}^\infty V_{x_j} &\implies X\times Y = \bigcup_{j=1}^\infty (V_{x_j}\times Y) \subseteq \bigcup_{j=1}^\infty W_{x_j} = \bigcup\!\left(\bigcup_{j=1}^\infty \mathcal U_{x_j}\right), \\
\left|\bigcup_{j=1}^\infty \mathcal U_{x_j}\right| &\le \sum_{j=1}^\infty |\mathcal U_{x_j}| \le \aleph_0.
\end{aligned}
$$

故 $X\times Y$ 是 Lindelöf 空间。

## 证明的直观思路

先用有限个开集覆盖过 $x$ 的整条切片 $\{x\}\times Y$。若这有限个开集的并还能顺带覆盖附近的所有切片，就能把乘积空间上的覆盖问题化归为 $X$ 上的覆盖问题；$Y$ 的紧性（管状引理）恰好保证这一点。

## 复盘

紧因子让一整条切片只需有限个开集，因而覆盖还可延伸到切片附近。Lindelöf 因子再选出可数多个这样的邻域。只剩可数交时，切片附近未必还有开邻域。

## 补充

### 两个 Lindelöf 因子为什么不够

即使已经盖住整条竖线，左右可以挪动的距离也可能随高度趋于零。开集 $W=\{(s,t):|s|<1/(1+|t|)\}$ 包含 $\{0\}\times\mathbb R$，却不含任何 $(-\delta,\delta)\times\mathbb R$。这说明上面的证明会在哪一步中断。结论本身失败的例子见[[23 下限拓扑与 Sorgenfrey 平面|下限拓扑与 Sorgenfrey 平面]]。

---
[[21 Lindelöf 空间的闭子空间|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[23 下限拓扑与 Sorgenfrey 平面|下一页]]
