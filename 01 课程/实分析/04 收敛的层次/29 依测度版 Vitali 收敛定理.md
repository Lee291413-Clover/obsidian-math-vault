---
tags:
- math
- 实分析
- 类型/证明
顺序: 136
出处: 实分析.docx
原稿段: 819–820
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## 命题

**Remark:** 将 $f_{n}\to f$ a.e.换成 $f_{n}\mathop{\to}\limits^{\mu}f$ 结论依然成立,证明方法是反证+Riesz子列

## proof

**Step 1**　**先确认极限函数 $f\in L^p$。** 在[[28 Vitali 收敛定理|Vitali 收敛定理]]的两条一致控制条件下，由[[17 Riesz 子列定理|Riesz 子列定理]]抽出几乎处处收敛的子列；该子列继承同一套控制条件，直接套用几乎处处版本即得：

$$
f_n\xrightarrow{\mu} f \implies \exists\,\{f_{n_k}\}:\ f_{n_k}\to f\ \text{a.e.} \implies \|f_{n_k}-f\|_p\to 0,\quad f\in L^p.
$$

**Step 2**　**反证原序列 $L^p$ 收敛。** 若 $\|f_n-f\|_p\not\to 0$，则存在正下界 $\eta>0$ 与子列 $\{f_{n_k}\}$；该子列仍依测度收敛到 $f$，再对其应用 Riesz 子列定理抽出几乎处处收敛的子子列，套用几乎处处版本导出矛盾：

$$
\begin{aligned}
\|f_n-f\|_p\not\to 0 &\implies \exists\,\eta>0,\ \{f_{n_k}\}:\quad \|f_{n_k}-f\|_p\ge\eta\quad (\forall\,k) \\
&\implies \exists\,\{f_{n_{k_j}}\}:\quad f_{n_{k_j}}\to f\ \text{a.e.} \implies \lim_{j\to\infty}\|f_{n_{k_j}}-f\|_p=0,
\end{aligned}
$$

与 $\|f_{n_{k_j}}-f\|_p\ge\eta>0$ 矛盾，故 $\lim_{n\to\infty}\|f_n-f\|_p=0$。

这就是典型的[[子列反证法]]：一致可积性与紧性不随子列抽取而破坏，因而无论抽多少次子列都不必重新寻找上界。

## 证明的直观思路

[[28 Vitali 收敛定理|Vitali 收敛定理]]的两条一致控制条件对任意子列依然成立，因此从任何一条子列出发，都能再抽出一条几乎处处收敛、从而在 $L^p$ 中收敛的子子列。若原序列不在 $L^p$ 中收敛，便可事先取一条误差始终大于某个正数的子列来导出矛盾。

## 复盘

充分性可以沿子列转化为几乎处处收敛，因为一致可积性和紧性都会传给子列。必要性直接来自 $L^p$ 收敛产生的统一误差估计，无须为每条子列重新选择控制集。

---
[[28 Vitali 收敛定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[30 一致可积性的高阶范数（Lr）判别法|下一页]]
