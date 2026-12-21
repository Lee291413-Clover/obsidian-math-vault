---
tags:
- math
- 实分析
- 类型/命题
顺序: 269
出处: 实分析.docx
原稿段: 1476–1478
---

**Proposition:**  $\sigma$ -compact $\Rightarrow$ Lindelof

Lindelöf 性指每个开覆盖都有可数子覆盖。若 $X=\bigcup_{n\ge1}K_n$，各 $K_n$ 紧，则 $X$ 具有这一性质。

## 证明思路

对每一块紧集各自抽取有限子覆盖；由于全空间可由可数块紧集覆盖，合并得到的开集族至多可数。

## Proof:

**Step 1**

This is trivial.

> [!note]- Remark
> 设 $\mathcal U$ 为开覆盖。对每个 $n$ 取有限 $\mathcal U_n\subseteq\mathcal U$，使 $K_n\subseteq\bigcup\mathcal U_n$。则 $\mathcal V=\bigcup_{n\ge1}\mathcal U_n$ 至多可数，且 $X=\bigcup\mathcal V$。

## 例子

例如实直线的任意开覆盖都能这样缩减为可数子覆盖，但覆盖 $\{(-n,n):n\ge1\}$ 无法进一步缩减为有限子覆盖，可见 Lindelöf 性严格弱于紧性。

---
[[42 局部紧空间中的紧耗尽|上一页]]　·　[[实分析导读|实分析目录]]　·　[[44 LCH 空间中 Lindelöf 与 σ-紧等价|下一页]]　·　[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)
