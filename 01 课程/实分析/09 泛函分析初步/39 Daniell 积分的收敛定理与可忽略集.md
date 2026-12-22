---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 393
---

## theorem

设 $J$ 是[[38 Daniell 上下积分与可和函数|上下积分确定的可和函数积分]]。若 $\chi_N$ 可和且 $J(\chi_N)=0$，称 $N$ 为 **$J$ 可忽略集**。改变函数在这种集合上的值不影响可和性及积分。下列结论均无需预先构造测度。

1. 若 $0\le f_n\uparrow f$ 几乎处处，各 $f_n$ 可和，$\sup_n J(f_n)<\infty$，则 $f$ 可和且 $J(f_n)\uparrow J(f)$。
2. 若 $f_n\to f$ 几乎处处，$|f_n|\le H$ 几乎处处，$f_n,H$ 可和，则 $f$ 可和且 $J(f_n)\to J(f)$。

这里“几乎处处”指除去一个 $J$ 可忽略集。

## 证明

**Step 1**　先设 $0\le f_n\uparrow f$ 处处成立。选 $u_n\in V^\uparrow$ 使
$$
u_n\ge f_n,\qquad L^\uparrow(u_n)<J(f_n)+2^{-n}\varepsilon.
$$
令 $h_n=\bigvee_{j\le n}u_j$。因 $h_n\wedge u_{n+1}\ge f_n$，由格恒等式，
$$
\begin{aligned}
L^\uparrow(h_{n+1})
&=L^\uparrow(h_n)+L^\uparrow(u_{n+1})-L^\uparrow(h_n\wedge u_{n+1})\\
&\le L^\uparrow(h_n)+J(f_{n+1})-J(f_n)+2^{-n-1}\varepsilon.
\end{aligned}
$$
有限步均为有限量，因 $0\le h_n\le\sum_{j\le n}u_j$。故 $h_n\uparrow h\ge f$ 且
$$
\lim_nJ(f_n)\le\underline L(f)\le\overline L(f)
\le L^\uparrow(h)=\lim_n L^\uparrow(h_n)\le\lim_nJ(f_n)+\varepsilon.
$$

**Step 2**　先设处处收敛且 $H$ 处处有限。固定 $n$，对 $m\ge n$，
$$
0\le H+\bigvee_{k=n}^m f_k\uparrow_m H+\sup_{k\ge n} f_k\le2H.
$$
由第一步，尾上确界可和，对 $-f_k$ 同理。再用第一步于
$$
H+\inf_{k\ge n}f_k\uparrow H+f,\qquad
H-\sup_{k\ge n}f_k\uparrow H-f.
$$
于是 $f$ 可和，且
$$
J\left(\inf_{k\ge n}f_k\right)\le J(f_n)\le J\left(\sup_{k\ge n}f_k\right),
$$
两端均趋于 $J(f)$。

**Step 3**　由下界零可知 $N$ 可忽略当且仅当对任意 $\varepsilon>0$ 有
$$
u\in V^\uparrow,\qquad u\ge\chi_N,\qquad L^\uparrow(u)<\varepsilon.
$$
子集显然仍可忽略。对一列这样的 $N_j$，取误差 $2^{-j}\varepsilon$，则
$$
\sum_j u_j\in V^\uparrow,\quad
\sum_j u_j\ge\chi_{\bigcup_j N_j},\quad
L^\uparrow\left(\sum_j u_j\right)=\sum_j L^\uparrow(u_j)\le\varepsilon.
$$
若对同一个 $N$ 重复此构造，所得 $u=\sum_j u_j$ 在 $N$ 上为 $+\infty$。若 $g\le f\le h$ 且 $\tilde f=f$ 于 $N^c$，则
$$
g-u\le\tilde f\le h+u,\qquad
L^\uparrow((h+u)-(g-u))\le L^\uparrow(h-g)+2\varepsilon.
$$
令两项误差趋零得 $J(\tilde f)=J(f)$。

**Step 4**　对可和的 $f$ 取 $h\in V^\uparrow$，$h\ge |f|$ 且 $L^\uparrow(h)<\infty$。因
$$
\chi_{\{|f|=\infty\}}\le h/m,\qquad L^\uparrow(h/m)\to0,
$$
可和函数几乎处处有限。合并所有例外集，将其上的函数改为零，再用前两步即可。

## 证明的直观思路

对每个 $f_n$ 各选一个上逼近 $u_n$，它们未必递增。若把过去的上界全加起来，函数主体也会被重复计算。取有限最大值只会增加超出的部分，而两个上界的较小者仍然覆盖旧的 $f_n$，恰好能扣去重复的贡献。

## 复盘

单调收敛的核心是上逼近的总误差可求和。支配收敛只需对有限个函数取极值，再两次使用单调收敛。可忽略集上即使改成无穷大也无妨，因为可以用积分任意小、在该处却恒为无穷的函数覆盖它。

## 可提炼出的技术和思想

[[极值列的单调化]]要与格恒等式配合使用，才知道取最大值后增加的究竟是多少。[[几何级数误差分配法]]还能将任意小的代价叠成无穷高的上界。

---
[[38 Daniell 上下积分与可和函数|上一页]]　·　[[实分析导读|实分析目录]]　·　[[40 Daniell 可测性与测度的恢复|下一页]]
