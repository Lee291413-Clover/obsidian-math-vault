---
tags:
- math
- 复分析
- 类型/推论
顺序: 125
出处: 复分析.docx
原稿段: 434–436
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Corollary:**  $f(z)=\sum_{-\infty}^{\infty} a_{n}(z-a)^{n}$ for $z\in A:=\{z\in\mathbb{C}:r<|z-a|<R\}$

$a_{n}=\frac{1}{2\pi i}\oint_{|\zeta-a|=\rho}\frac{f(\zeta)}{(\zeta-a)^{n+1}}d\zeta$ , $n\in\mathbb{Z}$ , $r<\rho<R$

这里 $f$ 在题中的圆环上全纯。

## proof

**Step 1**　通过平移将展开中心移至原点。令 $w=z-a$，对全纯函数 $g(w):=f(a+w)$（$r<|w|<R$）应用[[08 圆环上的 Laurent 分解|零中心分解]]，回代 $w=z-a$ 即得：

$$
f(z)=\sum_{k=-\infty}^{\infty} a_k(z-a)^k \qquad (r<|z-a|<R),
$$

且其正幂部分与负幂部分在任意较小闭环带 $r<r_1\le|z-a|\le R_1<R$ 上均一致绝对收敛。

**Step 2**　沿圆周 $|\zeta-a|=\rho$（$r<\rho<R$）逐项积分以提取系数。由于 $(\zeta-a)^{-n-1}$ 在该圆周上有界，乘以此因子后级数仍一致收敛，可交换求和与积分；再由[[11 圆周上整数次幂的积分|圆周上整数次幂的积分]]（仅当 $k-n-1=-1$ 即 $k=n$ 时积分为 $2\pi i$，其余皆为 $0$），得：

$$
\begin{aligned}
\frac{1}{2\pi i}\oint_{|\zeta-a|=\rho}\frac{f(\zeta)}{(\zeta-a)^{n+1}}\,d\zeta &= \sum_{k=-\infty}^{\infty} a_k\,\frac{1}{2\pi i}\oint_{|\zeta-a|=\rho}(\zeta-a)^{k-n-1}\,d\zeta \\
&= \sum_{k=-\infty}^{\infty} a_k\,\delta_{kn} = a_n.
\end{aligned}
$$

特别地，取 $n=-1$ 时无需再乘幂因子：

$$
a_{-1}=\frac{1}{2\pi i}\oint_{|\zeta-a|=\rho} f(\zeta)\,d\zeta.
$$

当内半径 $r=0$ 时，这正是[[10 孤立奇点处的留数|孤立奇点处的留数]]。

## 证明的直观思路

对 Taylor 级数可在中心求导读出系数。圆环可能完全不含中心，所以要把“在一点取值”换成“沿一圈积分”。圆周积分只保留指数为 $-1$ 的一项，对正负次幂同样有效。

先将展开中心平移至原点以得到 Laurent 级数。为了单独提取第 $n$ 项系数，将级数乘以 $(\zeta-a)^{-n-1}$ 后沿圆周 $|\zeta-a|=\rho$ 积分——此时仅有 $k=n$ 一项的指数为 $-1$，其余各项的积分全部为零。

## 复盘

选择积分圆周只要求它位于同一个解析圆环内。若越过一处奇点，Laurent 展开可能改变。因此只指定中心还不足以确定系数，还要指定所在的圆环。

## 应用和例子

若 $0<|z-a|<R$ 上 $|f|\le M$，则对 $m\ge1$，

$$
|c_{-m}|=\left|\frac1{2\pi i}\int_{|z-a|=r}(z-a)^{m-1}f(z)\,dz\right|
\le Mr^m\longrightarrow0.
$$

系数与 $r$ 无关，故所有负幂都为零。这是[[02 可去奇点定理|可去奇点定理]]的另一种证明。若只有 $|f|\le Mr^{-k}$，同一估计恰好排除所有 $m>k$ 的项。

---
[[09 圆环上的 Laurent 分解与唯一性|上一页]]　·　[[复分析导读|复分析目录]]　·　[[11 孤立奇点的 Laurent 主部判别|下一页]]
