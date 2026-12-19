---
tags:
- math
- 复分析
- 类型/命题
顺序: 59
出处: 复分析.docx
原稿段: '278'
---

2\. 

$$
(\sum_{0}^{\infty} a_{n}z^{n})\cdot(\sum_{0}^{\infty} b_{n}z^{n})=\sum_{n=0}^{\infty}\sum_{i=0}^{n} a_{i}b_{n-i}z^{n}
$$

for $|z|<R=\min(r_{a},r_{b})$

## 证明思路

乘积中 $z^n$ 项的系数由所有满足 $i+j=n$ 的乘积项 $a_i b_j$ 汇集而成；要按这种对角线方式重排二重级数，只需先验证级数在共同收敛圆内绝对收敛。

## 补证

在共同收敛圆内，

$$
\sum_{i,j\ge0}|a_i b_jz^{i+j}|=\left(\sum_i|a_iz^i|\right)\left(\sum_j|b_jz^j|\right)<\infty.
$$

按 $i+j=n$ 重排，得到题中公式。参见[[20 重排、二重级数与柯西乘积|重排、二重级数与柯西乘积]]。

例如 $(1-z)^{-2}$ 是两个几何级数 $\sum_{n\ge0}z^n$ 的乘积；要凑出 $z^n$，共有 $1\cdot z^n,z\cdot z^{n-1},\ldots,z^n\cdot1$ 这 $n+1$ 种配对，因此 $z^n$ 的系数为 $n+1$。

---
[[12 Taylor 展开与全纯的等价刻画|上一页]]　·　[[复分析导读|复分析目录]]　·　[[14 非零幂级数倒数的解析性|下一页]]　·　[复分析.docx](file:///C:/Users/djh/Desktop/%E5%A4%8D%E5%88%86%E6%9E%90.docx)
