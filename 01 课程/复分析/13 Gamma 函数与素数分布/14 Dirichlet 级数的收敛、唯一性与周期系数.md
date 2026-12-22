---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 282
---

## theorem

对复数列 $a_n$ 记 $A_n=\sum_{j\le n}a_j$，$D(s)=\sum_{n\ge1}a_nn^{-s}$。
- 若 $A_n$ 有界，则级数在 $\Re s>0$ 局部一致收敛，$D$ 全纯。
- 若 $\sum|a_n|n^{-\sigma}<\infty$，则

$$
\lim_{T\to\infty}\frac1{2T}\int_{-T}^T|D(\sigma+it)|^2dt
=\sum_{n\ge1}|a_n|^2n^{-2\sigma}.
$$

- 若 $a_n$ 以 $q$ 为周期，则 $D$ 在 $\Re s>1$ 的和可亚纯延拓到全平面，仅可能在 $1$ 有单极点，留数为 $q^{-1}\sum_{r=1}^q a_r$。

## 证明

**Step 1**　由[[分部求和法（Abel 变换）|分部求和]]，对 $\sigma=\Re s>0$，

$$
\sum_{n=1}^N a_nn^{-s}=A_N N^{-s}
+\sum_{n<N} A_n s\int_n^{n+1}x^{-s-1}dx .
$$

紧集上 $\sigma\ge\delta>0,\ |s|\le M$。首项为 $O(N^{-\delta})$，和式各项模为 $O(n^{-1-\delta})$，由[[04 全纯函数列的局部一致极限|全纯极限定理]]得结论。

**Step 2**　平方模展开在所有实 $t$ 上绝对一致收敛，双重控制和为 $(\sum|a_n|n^{-\sigma})^2$。因

$$
\frac1{2T}\int_{-T}^Te^{it\log(m/n)}dt=
\begin{cases}1,&m=n,\\
\dfrac{\sin(T\log(m/n))}{T\log(m/n)},&m\ne n,\end{cases}
$$

且模至多一，逐项取极限只余对角线。

**Step 3**　周期情形，令 $Q(x)=\sum_{r=1}^q a_re^{(q-r)x}$。对 $\sigma>1$，

$$
\Gamma(s)D(s)=\int_0^\infty \frac{Q(x)}{e^{qx}-1}x^{s-1}dx,\qquad
\frac{Q(x)}{e^{qx}-1}=\sum_{n\ge1}a_n e^{-nx}.
$$

换序由 $\Gamma(\sigma)\sum |a_n|n^{-\sigma}<\infty$。取 $0<r_0<2\pi/q$，在 $[0,r_0]$ 展开 $xQ(x)/(e^{qx}-1)=\sum c_jx^j$，

$$
\Gamma(s)D(s)=\sum_{j\ge0}\frac{c_j r_0^{s+j-1}}{s+j-1}
+\int_{r_0}^\infty \frac{Q(x)}{e^{qx}-1}x^{s-1}dx .
$$

尾积分整，级数与[[12 Bernoulli 数与 ζ 函数的整数值|零端展开]]一样局部正规收敛于非极点处。乘 $1/\Gamma(s)$ 消去非正整数处的候选极点，只剩 $c_0=Q(0)/q$。

## 证明的直观思路

取绝对值会丢掉系数之间的抵消。把每一项改写成相邻部分和之差后，差分就可以转到 $n^{-s}$ 上，多出一个可求和所必需的 $n^{-1}$。反过来要分辨各系数，竖直方向的频率是 $\log n$，它们没有共同周期，需让平均区间逐渐增长，才能逐一消去所有不同频率的交叉项。

## 复盘

若 $|a_n|\le Cn^k$，取 $\sigma>k+1$，均方恒等式说明 $D\equiv0$ 必有每个 $a_n=0$。这与[[17 圆周 Fourier 系数与全纯边界值|圆周 Fourier 正交性]]相似，只是正交由长时间平均实现。绝对收敛还允许按乘积指标重排，见[[15 Euler 乘积、Dirichlet 卷积与 Möbius 反演|Dirichlet 卷积]]。

## 应用和例子

取 $a_n=(-1)^{n+1}$，则 $\eta(s)=\sum a_n n^{-s}$ 在 $\Re s>0$ 全纯，可延拓为整函数。在 $\Re s>1$ 从总和中减去两倍偶数项，由延拓唯一性，

$$
\eta(s)=(1-2^{1-s})\zeta(s).
$$

当 $0<s<1$ 为实数，成对相加得 $\eta(s)>0$，故 $\zeta(s)<0$。再由[[11 Riemann ζ 函数的亚纯延拓与函数方程|原点处的延拓值]] $\zeta(0)=-1/2$，实区间 $[0,1)$ 上无零点。$s=1$ 是极点，$\eta(1)=\log2$。

模 $q$ 的[[23 Dirichlet 特征的正交性与剩余类筛选|非主 Dirichlet 特征]]在一个周期中的均值为零，所以相应的 $L$ 函数整。只有主特征产生一个单极点，对应[[25 等差数列中的素数定理|等差数列中的素数主项]]。

---
[[13 ζ 函数的截断公式与竖带增长估计|上一页]]　·　[[复分析导读|复分析目录]]　·　[[15 Euler 乘积、Dirichlet 卷积与 Möbius 反演|下一页]]
