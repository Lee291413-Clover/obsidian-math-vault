---
tags:
- math
- 数学分析
- 类型/引理
顺序: 54
出处: 数分.docx
原稿段: 213–215
---

12.A-D判别法:

Abel引理: $\{a_{k}\}$ 单调, $\{B_{k}\}$ 有界 $\Rightarrow\left|\sum\limits_{k=1}^{p} a_{k}b_{k}\right|\le M(|a_{1}|+2|a_{p}|)$

这里 $a_k$ 为单调实数列，$B_j=\sum_{k=1}^j b_k$，$|B_j|\le M$。

## 证明思路

先施用[[15 Abel 变换与振荡求和|Abel 变换与振荡求和]]，再逐项取绝对值。由于 $a_k$ 单调，所有相邻差分同号，它们的绝对值之和恰好伸缩为首尾之差的绝对值。

## Proof:

**Step 1**

$$
\begin{aligned}&\left|\sum\limits_{k=1}^{p} a_{k}b_{k}\right|\le|a_{p}B_{p}|+\sum\limits_{k=1}^{p-1}|a_{k+1}-a_{k}|\cdot|B_{k}|\\&\quad \le M(|a_{1}|+2|a_{p}|)\end{aligned}
$$

> [!note] Remark
> 中间省去的等式是 $\sum_{k=1}^{p-1}|a_{k+1}-a_k|=|a_p-a_1|$。因此原式先被 $M(|a_p|+|a_p-a_1|)$ 控制，最后才放大为原稿的上界。

## 可以保留的更精确估计

若 $a_k$ 非负递减，则 $|a_p|+|a_p-a_1|=a_p+(a_1-a_p)=a_1$，上界可进一步收紧为 $Ma_1$。例如 $\left|\sum_{k=n}^m(-1)^k/k\right|\le1/n$，因为从第 $n$ 项起的交错符号部分和模不超过 $1$。

单调性本身也可放宽：只要总变差 $\sum|a_{k+1}-a_k|$ 有界，原证第一行的估计依然有效，这与[[02 从 Lipschitz 到有界变差|有界变差]]控制函数总振荡的思路如出一辙。

---
[[15 Abel 变换与振荡求和|上一页]]　·　[[数学分析导读|数学分析目录]]　·　[[17 Abel 与 Dirichlet 判别法|下一页]]　·　[数分.docx](file:///C:/Users/djh/Desktop/%E6%95%B0%E5%88%86.docx)
