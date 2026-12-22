---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 256
---

## proposition

固定 $\tau\in\mathbb H$，记 $t=\Im\tau$。下列两个整函数的增长阶均为二。

$$
\Theta(z\mid\tau)=\sum_{n\in\mathbb Z}e^{\pi i n^2\tau+2\pi inz},\qquad
P_t(z)=\prod_{n\ge1}(1-e^{-2\pi nt+2\pi iz}).
$$

$P_t$ 的单零点恰为 $m-int$，$m\in\mathbb Z,\ n\ge1$。其倒幂和对实指数 $s$ 当且仅当 $s>2$ 时收敛。

## 证明

**Step 1**　当 $|z|\le R$，

$$
-\pi tn^2+2\pi |n|R\le-\pi tn^2/2+2\pi R^2/t.
$$

级数正规收敛且模至多为 $C_te^{2\pi R^2/t}$。沿实轴一个周期积分得 $1$，故存在 $z_0\in[0,1]$ 使 $\Theta(z_0\mid\tau)\ne0$。把指标换成 $n+j$，$j\in\mathbb Z$，

$$
\Theta(z_0+j\tau\mid\tau)
=e^{-\pi ij^2\tau-2\pi ijz_0}\Theta(z_0\mid\tau).
$$

左边的模为 $e^{\pi tj^2}|\Theta(z_0\mid\tau)|$，而 $|z_0+j\tau|=O(|j|+1)$，故阶不能小于二。

**Step 2**　由[[05 全纯函数的无穷乘积与对数导数|乘积收敛判据]]，$P_t$ 整且只有各因子的单零点。由 $e^{-2\pi nt+2\pi iz}=1$ 得 $z=m-int$。取 $N=\lceil R/t\rceil$，则

$$
|P_t(z)|\le (2e^{2\pi R})^N\exp\left(\sum_{n>N}e^{-2\pi nt+2\pi R}\right)
\le \exp(C_t(1+R^2)).
$$

**Step 3**　取 $1\le n\le R/(2t),\ |m|\le R/2$，得到至少 $c_t R^2$ 个模小于 $R$ 的零点（$R$ 充分大）。由[[04 整函数的增长阶、Taylor 系数与零点密度|零点密度估计]]阶至少为二，$s>2$ 时倒幂和收敛。临界时

$$
\sum_{n\ge1}\sum_{|m|\le n}\frac1{m^2+n^2t^2}
\ge \sum_{n\ge1}\frac{2n+1}{(1+t^2)n^2}=\infty .
$$

## 证明的直观思路

对级数逐项取绝对值和对乘积逐项估计都只能证明阶至多为二。要找下界，前者有相位抵消，正好可以沿整周期平移，把和式还原到一个已知非零的点。后者的零点显式可见，只需在圆内数一个矩形。

## 复盘

同一二次幂有两种来历。级数中的 $n^2$ 决定平移时的指数，乘积的根则在两条独立方向上等距排列。[[10 Jacobi Theta 函数、准周期与模变换|Theta 函数的变换公式]]说明这种级数如何随格子的参数变化。

## 应用和例子

[[11 Jacobi 三重乘积公式与 Theta 零点|三重乘积公式]]中的两个含 $z$ 的因子各负责半张格点表。它们的单零点接成一个完整的平移格，恰与二阶增长相称。

---
[[10 Hadamard 因子分解定理与有限阶整函数|上一页]]　·　[[复分析导读|复分析目录]]　·　[[01 Fourier 变换的频率约定与高斯积分的平移|下一页]]
