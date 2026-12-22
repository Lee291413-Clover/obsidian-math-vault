---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 384
---

## proposition

设 $A$ 为带单位元 $e$ 的实或复 Banach 代数。标量幂级数 $f(z)=\sum a_nz^n$ 与 $g(z)=\sum_{n\ge1}b_nz^n$ 的半径为 $R,S>0$。在 $\|x\|<R$ 时，$f(x)$ 绝对收敛且连续。若
$$
\|u\|<S,\qquad B=\sum_{n\ge1}|b_n|\|u\|^n<R,
$$
则形式复合 $f(g(z))=\sum c_nz^n$ 可在 $u$ 处代入，$\sum c_nu^n=f(g(u))$。

令 $\exp x=e+\sum_{n\ge1}x^n/n!$，$\log(e+u)=\sum_{n\ge1}(-1)^{n+1}u^n/n$。指数在 $\|x\|<1/2$ 上是到 $e$ 的一个开邻域的同胚，复数域上该映射与逆映射都全纯。

## 证明

**Step 1**

约定 $x^0=e$。在 $\|x\|\le r<R$ 上有 $\sum_{n\ge1}\|a_nx^n\|\le\sum_{n\ge1}|a_n|r^n<\infty$，故一致收敛。代入时除常数项外的绝对控制和为
$$
\sum_{m\ge1}|a_m|\sum_{j_1,\ldots,j_m\ge1}
\prod_{\ell=1}^m |b_{j_\ell}|\|u\|^{j_\ell}
=\sum_{m\ge1}|a_m|B^m<\infty .
$$
由[[02 非负族的广义和与可和族的分组|绝对可和族的分组]]可按 $j_1+\cdots+j_m$ 合并。对两个同变量幂级数的乘积同理，系数为 $\sum_{i+j=n}a_ib_j$。

**Step 2**

标量恒等式在零点附近成立，故对应的形式系数相同。第一步使下列代入合法，
$$
\begin{aligned}
\|u\|<1&\Longrightarrow
\sum_{n\ge1}\|u\|^n/n<\infty,\quad
\exp(\log(e+u))=e+u,\\
\|x\|<1/2&\Longrightarrow
\sum_{n\ge1}\|x\|^n/n!<1,\quad \log(\exp x)=x .
\end{aligned}
$$
像集恰为 $\{y:\|y-e\|<1,\ \|\log y\|<1/2\}$，故为开集。

**Step 3**

若 $A$ 为复代数，在 $\|x\|+\|h\|\le r<R$ 时展开每个有序乘积，
$$
\begin{aligned}
Df(x)h&=\sum_{n\ge1}a_n\sum_{j=0}^{n-1}x^jh x^{n-1-j},\\
\|f(x+h)-f(x)-Df(x)h\|
&\le\|h\|^2\sum_{n\ge2}\binom n2 |a_n|r^{n-2}.
\end{aligned}
$$
一次项的范数和至多 $\|h\|\sum n|a_n|r^{n-1}$。余项中任选两个 $h$ 的位置，其他位置用 $\|x\|+\|h\|$ 估计。两标量级数均收敛，故导数有界且复线性。

> [!note]- Remark
> 例如 $(x+h)^3$ 中恰含一个 $h$ 的项是
> $$
> x^2h+xhx+hx^2.
> $$
> 不交换时无法合并成 $3x^2h$。余项估计中先标出两个 $h$ 的位置，再对其余位置求和。含 $k\ge2$ 个 $h$ 的有序乘积会被计入 $\binom{k}{2}$ 次，取范数后各项非负，多计仍是上界。

## 证明的直观思路

乘法不交换时，把 $h$ 放在 $x$ 的左侧和右侧通常得到不同的项。但代入只涉及同一个 $u$ 的幂，所有次序都化为同一幂。需要证明的是可以按次数重新求和。

## 复盘

若 $xy=yx$，按总次数分组并用二项式定理得 $\exp(x+y)=\exp x\exp y$，故 $(\exp x)^{-1}=\exp(-x)$。若 $xy\ne yx$，比较二阶项就可看出障碍。

## 其它视角

设 $J=\lambda I+N$，$N$ 是仅有右上角为 $1$ 的二阶矩阵。由于 $N^2=0$，对每个部分和多项式 $p_m(z)=\sum_{n=0}^m a_nz^n$ 都有
$$
p_m(J)=p_m(\lambda)I+p_m'(\lambda)N
=\begin{pmatrix}p_m(\lambda)&p_m'(\lambda)\\0&p_m(\lambda)\end{pmatrix}.
$$
因此在收敛圆上，仅检验特征值处的级数还不够。比如 $p_m(z)=\sum_{n=1}^m z^n/n^2$ 在 $\lambda=1$ 收敛，而右上角 $p_m'(1)=\sum_{n=1}^m1/n$ 发散。$I$ 与 $I+N$ 的谱相同，代入这个级数的结果却不同。

一般的[[矩阵幂级数在谱半径边界上何时收敛|边界级数与 Jordan 块的检验]]也来自这个有限展开。大小为 $k$ 的块要检查到 $p_m^{(k-1)}(\lambda)$，全程只对多项式求导，不预设边界上的逐项求导合法。

## 注意

$\|x\|<R$ 是充分条件。若 $x$ 为严格上三角的二阶矩阵，则 $x^2=0$，任意幂级数在 $tx$ 处只剩 $a_0e+ta_1x$，不受 $\|tx\|$ 大小限制。

---
[[27 Banach 代数与可逆元群的开性|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[01 半正定 Hermite 型、零空间与内积商空间|下一页]]
