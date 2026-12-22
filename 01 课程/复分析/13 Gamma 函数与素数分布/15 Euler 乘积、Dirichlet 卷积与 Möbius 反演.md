---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 283
---

## theorem

当 $\sigma=\Re s>1$，有

$$
\begin{aligned}
\zeta(s)&=\prod_{p}(1-p^{-s})^{-1}\ne0,\\
\log\zeta(s)&=\sum_{p,m\ge1}\frac{p^{-ms}}m,\qquad
-\frac{\zeta'(s)}{\zeta(s)}=\sum_{n\ge1}\Lambda_v(n)n^{-s}.
\end{aligned}
$$

这里 $p$ 遍历素数，$m$ 为正整数。von Mangoldt 函数 $\Lambda_v(n)$ 在 $n=p^m$ 时为 $\log p$，其余为零。对数取在实轴 $s>1$ 为实的分支。
若 $a,b$ 的 Dirichlet 级数在 $s$ 绝对收敛，乘积的系数是

$$
(a*b)(n)=\sum_{d\mid n}a(d)b(n/d).
$$

## 证明

**Step 1**　每个正整数有唯一素因子分解。存在性由合数分为两个更小因子归纳。若素数 $p\nmid a$，辗转相除并回代得 $up+va=1$，所以 $p\mid ab\Rightarrow p\mid b$，据此逐个约去两种分解中的素因子即得唯一性。有限个素因子的几何级数乘积满足

$$
\prod_{p\le y}(1-p^{-s})^{-1}
=\sum_{\substack{n\ge1\\p\mid n\Rightarrow p\le y}} n^{-s},\qquad
\left|\zeta(s)-\prod_{p\le y}(1-p^{-s})^{-1}\right|\le\sum_{n>y}n^{-\sigma}.
$$

**Step 2**　在 $\sigma\ge1+\delta$，$\delta>0$，

$$
\sum_p\sum_{m\ge1}\frac{p^{-m\sigma}}m
\le (1-2^{-1-\delta})^{-1}\sum_{n\ge2}n^{-1-\delta}<\infty .
$$

故和式定义全纯函数，其指数为第一步的极限，特别地极限无零点。由[[10 正规收敛全纯级数的逐项求导|逐项求导]]，

$$
-\big(\log\zeta(s)\big)'=\sum_p\sum_{m\ge1}(\log p)p^{-ms}.
$$

**Step 3**　若 $\sum_{j,k}|a(j)b(k)|(jk)^{-\sigma}<\infty$，由[[二重级数的矩形和与累次和|绝对收敛下的重排]]，按 $jk=n$ 分组，

$$
\left(\sum_j\frac{a(j)}{j^s}\right)\left(\sum_k\frac{b(k)}{k^s}\right)
=\sum_n\frac{\sum_{jk=n}a(j)b(k)}{n^s}.
$$

## 证明的直观思路

像幂级数那样按 $j+k$ 分组，会把基本项的乘法规律弄错。这里 $j^{-s}k^{-s}=(jk)^{-s}$，所以相同项由同一个整数的全部约数决定。先在有限个素数上展开，再估计漏掉的整数，避免了在复数之间写大小关系。

## 复盘

取常数系数 $1$ 与 $n^a$，分别得

$$
\zeta(s)^2=\sum d(n)n^{-s},\qquad
\zeta(s)\zeta(s-a)=\sum\sigma_a(n)n^{-s},
$$

其中 $d(n)=\#\{d:d\mid n\}$，$\sigma_a(n)=\sum_{d\mid n}d^a$。第二式要求 $\Re s>1$ 且 $\Re(s-a)>1$。

## 推广

令 $\mu(1)=1$，若 $n$ 含平方素因子则取 $\mu(n)=0$，其余取 $(-1)^r$，$r$ 为不同素因子个数。展开有限乘积 $\prod_{p\le y}(1-p^{-s})$ 并沿用第一步的尾估计，

$$
\frac1{\zeta(s)}=\sum_{n\ge1}\mu(n)n^{-s},\qquad
\sum_{d\mid n}\mu(d)=\prod_{p\mid n}(1-1)=\mathbf1_{\{n=1\}}.
$$

这里空积为一。若 $B(n)=\sum_{d\mid n}A(d)$，按 $d e\mid n$ 重排有限和，

$$
\sum_{d\mid n}\mu(d)B(n/d)
=\sum_{e\mid n} A(e)\sum_{d\mid n/e}\mu(d)=A(n).
$$

这就是 Möbius 反演。[[14 Dirichlet 级数的收敛、唯一性与周期系数|系数唯一性]]也可从乘积等于一推出同一卷积恒等式。

## 应用和例子

若 $\sum_p1/p<\infty$，则实数 $\sigma>1$ 时

$$
\log\zeta(\sigma)\le \sum_p \frac{p^{-\sigma}}{1-p^{-\sigma}}\le 2\sum_p\frac1p,
$$

与[[11 Riemann ζ 函数的亚纯延拓与函数方程|在一处有单极点]]矛盾。更精细的[[16 ζ 函数的无零点直线与倒数估计|无零点直线]]证明也只需要对数级数中各个系数非负。

$-\zeta'/\zeta$ 的系数只在素数幂处非零。将它代入[[18 Perron 积分与 Chebyshev 函数的平滑化|Perron 积分]]，分母中的 $s(s+1)$ 使所得量成为计数函数的一次积分。再由[[19 素数计数的等价形式与单调性估计|单调函数的两侧差商估计]]才能从积分的渐近式恢复原计数。

---
[[14 Dirichlet 级数的收敛、唯一性与周期系数|上一页]]　·　[[复分析导读|复分析目录]]　·　[[16 ζ 函数的无零点直线与倒数估计|下一页]]
