---
tags:
- math
- 复分析
- 类型/命题
顺序: 61
出处: 复分析.docx
原稿段: 281–282
---

4\. $f_{j}(z):=\sum_{k=0}^{\infty} c_{jk}(z-a)^{k}$ be convergent in $U_{r}(a)$ , $\sum_{j=0}^{n} f_{j}\mathop{\to}\limits^{\mathrm{normal}}F$ in $U_{r}(a)$

$$
F=\sum_{k=0}^{\infty}\sum_{j=0}^{\infty} c_{jk}(z-a)^{k}
$$

## 证明思路

直接交换两个求和号需要验证二重级数的绝对收敛性；更省事的办法是先固定 $k$，利用 $k$ 阶导数恰好提取第 $k$ 个 Taylor 系数这一性质，将问题化为逐项求导。

## 补证

反复应用[[07 正规收敛全纯级数的逐项求导|正规收敛全纯级数的逐项求导]]，

$$
\frac{F^{(k)}(a)}{k!}=\sum_{j\ge0}\frac{f_j^{(k)}(a)}{k!}=\sum_{j\ge0}c_{jk}.
$$

再用 $F$ 在 $a$ 的 Taylor 展开即得结论。

例如 $f_j(z)=z^j/(1-z)$，$j\ge0$，在 $|z|\le\rho<1$ 上有 $|f_j|\le\rho^j/(1-\rho)$。它对 $z^k$ 的系数在 $j\le k$ 时为 $1$，其余为零。因此 $\sum_j f_j=(1-z)^{-2}$ 的系数为 $k+1$。

---
[[14 非零幂级数倒数的解析性|上一页]]　·　[[复分析导读|复分析目录]]　·　[[16 幂级数的重展开（更换中心）|下一页]]　·　[复分析.docx](file:///C:/Users/djh/Desktop/%E5%A4%8D%E5%88%86%E6%9E%90.docx)
