---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/定理
  - 细讲
顺序: 212
---

## theorem

设 $(M,\rho)$ 为完备的度量线性空间，$\rho$ 平移不变，$X$ 为非空集合。若 $f_k:X\to M$ 满足 $\rho(f_k(z),0)\le b_k$ 对所有 $z\in X,\ k\ge0$ 成立，且 $\sum_{k\ge0}b_k<\infty$，则存在 $S:X\to M$ 使

$$
\sup_{z\in X}\rho\left(S(z),\sum_{k=0}^Nf_k(z)\right)\le\sum_{k>N}b_k\xrightarrow[N\to\infty]{}0.
$$

若 $X$ 为度量空间且每个 $f_k$ 连续，和函数 $S$ 也连续。

## 证明

**Step 1**　记 $|B|=\rho(B,0)$。平移不变性给出 $\rho(u+v,u)=|v|$。对部分和反复用三角不等式，得到

$$
\rho\left(\sum_{k=0}^nB_k,\sum_{k=0}^{m-1}B_k\right)=\left|\sum_{k=m}^nB_k\right|\le\sum_{k=m}^n|B_k|\qquad(n\ge m\ge1).
$$

> [!note]- Remark　平移不变性怎样给出三角估计
> 对两个增量，先用三角不等式，再把第一项的两个端点同时平移 $-u$，得
>
> $$
> \begin{gathered}
> \rho(u+v,0)\le\rho(u+v,u)+\rho(u,0) \\[3pt]
> =|v|+|u|.
> \end{gathered}
> $$
>
> 迭代即得有限和的界。这里没有假设一般度量都满足 $|\lambda u|=|\lambda||u|$，最后这个齐次性只有在范数诱导的度量中自动成立。

^r212-1

**Step 2**　把 $B_k$ 取为 $f_k(z)$。右端可统一控制在 $\sum_{k=m}^\infty b_k$ 以下。由完备性每点都有极限，再令 $n\to\infty$，得到与 $z$ 无关的余项界。

**Step 3**　固定 $z_0$，取有限部分和 $S_N$ 使余项处处小于 $\epsilon/3$。在 $z_0$ 附近，$\rho(S_N(z),S_N(z_0))<\epsilon/3$，再加两处的余项界即可。

> [!note]- Remark　先固定截断阶数，再选择邻域
> 若 $S_N$ 为部分和，则
>
> $$
> \rho(S(z),S(z_0))\le 2\sum_{k>N}b_k+\rho(S_N(z),S_N(z_0)).
> $$
>
> 先按 $\epsilon$ 把尾和压到 $\epsilon/3$ 以下，再用这个固定的 $S_N$ 的连续性选择邻域。若截断阶数还取决于 $z$，就不能直接用同一个有限和的连续性。

^r212-2

## 证明的直观思路

无限和中只有有限部分需要实际考察自变量的变化。把剩余各项先用同一个数项级数压住，就能沿用有限和的连续性。

## 复盘

完备性给出极限存在，一致的尾和界负责把连续性传给极限。

---
[[11 完备空间里的级数与优级数|← 完备空间里的级数与优级数]]　·　[[ode导读|课程导读]]　·　[[13 算子指数的级数定义|算子指数的级数定义 →]]
