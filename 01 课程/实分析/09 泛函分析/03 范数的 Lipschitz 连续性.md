---
tags:
- math
- 实分析
- 类型/命题
顺序: 287
出处: 实分析.docx
原稿段: 1629–1631
---

**Proposition:**  any norm is continuous

在赋范空间中，范数之差不会超过向量之差的范数，

$$
\bigl|\|x\|-\|y\|\bigr|\le\|x-y\|.
$$

## 证明思路

把 $x_n$ 写成 $x+(x_n-x)$，三角不等式即得范数差的一侧上界；交换 $x_n$ 与 $x$ 的位置得到另一侧，从而可直接利用 $x_n\to x$ 的误差估计。

## Proof:

**Step 1**

let $x_{n}\to x$ ,thus $n>N$ 

$$
\left.\left|||x_{n}||-||x||\right.\right|\le||x_{n}-x||<\varepsilon\Rightarrow||x_{n}||\to||x||
$$

> [!note]- Remark
> 原式外层的绝对值是对两个实数范数之差取绝对值。由三角不等式可得 $\|x\|-\|y\|\le\|x-y\|$，交换 $x,y$ 即得反三角不等式；这实际上比连续性更强，表明范数是常数为 $1$ 的 Lipschitz 函数。

## 反向能否成立

反向一般不成立，例如实数列 $x_n=(-1)^n$ 的绝对值恒为 $1$，原列却不收敛。若空间还配有内积结构且已知弱收敛，则可结合范数收敛恢复强收敛，见[[Riesz–Scheffé 强收敛定理]]。

---
[[02 Banach 空间的级数判别|上一页]]　·　[[实分析导读|实分析目录]]　·　[[04 乘积空间的范数|下一页]]　·　[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)
