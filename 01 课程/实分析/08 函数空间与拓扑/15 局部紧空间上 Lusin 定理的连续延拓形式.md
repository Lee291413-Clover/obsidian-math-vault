---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 308
---

## theorem

设 $X$ 为局部紧 Hausdorff 空间，$\mu$ 是一个测度，开集可测，紧集测度有限，有限测度可测集可由紧集内逼近。若复值可测函数 $f$ 在有限测度的可测集 $E$ 外为零，则对每个 $\varepsilon>0$，存在 $g\in C_c(X)$ 满足
$$
\mu\{x:f(x)\ne g(x)\}<\varepsilon.
$$
若 $|f|\le M$，可再要求 $\|g\|_\infty\le M$。

## 证明

**Step 1**　由内逼近取紧集 $K\subseteq E$ 和相对紧开集 $V\supseteq K$，使 $\mu(E\setminus K)<\varepsilon/3$。因 $\mu(V)\le\mu(\overline V)<\infty$，可取紧集 $H\subseteq V\setminus K$ 使

$$
U:=V\setminus H\supseteq K,\qquad
\mu(U\setminus K)=\mu((V\setminus K)\setminus H)<\varepsilon/3.
$$

> [!note]- Remark
> 这里只假设可以从内侧选紧集。若要从外侧控制 $K$，可先在有限测度的 $V$ 内逼近 $V\setminus K$，再取相对补。这样无需额外假定外正则性。

**Step 2**　在 $K$ 上取可测简单函数 $s_n\to f$ 逐点成立。写 $K=\bigsqcup_{j=1}^{r_n}E_{nj}$ 为 $s_n$ 的水平集分割。取紧集 $F_{nj}\subseteq E_{nj}$，使

$$
\begin{aligned}
\mu(E_{nj}\setminus F_{nj})&<2^{-n}\varepsilon/(6r_n),\\
K_n:=\bigcup_j F_{nj},\qquad
\mu(K\setminus K_n)&<2^{-n}\varepsilon/6,\qquad s_n|_{K_n}\in C(K_n).
\end{aligned}
$$

各 $F_{nj}$ 在 $K_n$ 中既开又闭。由[[19 Egorov 定理]]，取 $A\subseteq K$ 使 $\mu(K\setminus A)<\varepsilon/12$ 且 $s_n$ 在 $A$ 上一致收敛。令 $B=A\cap\bigcap_n K_n$，取紧集 $L\subseteq B$ 使 $\mu(B\setminus L)<\varepsilon/12$。则

$$
\begin{aligned}
\mu(K\setminus L)&<\frac{\varepsilon}{12}+\sum_{n\ge1}2^{-n}\frac\varepsilon6
+\frac{\varepsilon}{12}=\frac\varepsilon3,\\
s_n|_L&\rightrightarrows f|_L\quad\Longrightarrow\quad f|_L\in C(L).
\end{aligned}
$$

**Step 3**　由[[14 紧集连续函数的紧支集延拓]]及[[12 局部紧空间的截断函数|连续截断函数]]，取 $h,\varphi\in C_c(X)$ 满足

$$
h|_L=f|_L,\quad\varphi|_L=1,\quad\operatorname{supp}\varphi\subseteq U.
$$

令 $g=\varphi h$，则

$$
\begin{aligned}
\{f\ne g\}&\subseteq(E\setminus K)\cup(K\setminus L)\cup(U\setminus K),\\
\mu\{f\ne g\}&<\varepsilon.
\end{aligned}
$$

若 $|f|\le M$，以 $P_M\circ g$ 代替 $g$，其中

$$
P_M(z)=\begin{cases}z,&|z|\le M,\\ Mz/|z|,&|z|>M.\end{cases}
$$

$P_M$ 连续，固定零点和 $f$ 的全部取值，故支集与改值集均不扩大。$\square$

## 证明的直观思路

只在大紧集上获得连续性后任意延拓，可能改变紧集外一大片原本为零的函数值。因此除了要从内部找好集，还要在它外面预留一个测度很小的过渡区域。先选 $U$ 再作截断，恰好能控制这部分误差。

## 复盘

有限性约束的是非零集可以放在哪个可测集内。若 $f(x)=e^{-|x|}$ 在整条实线上处处非零，则对任一紧支集函数 $g$，都有 $m\{f\ne g\}=\infty$，尽管 $f$ 可积且连续。与[[03 L1 连续逼近与改值集测度的联合控制|积分误差和改值范围]]对照，两种要求不能混同。

## 其它视角

### 用逐层修正代替连续延拓定理

设 $A$ 为有限测度集，$f$ 为任意实值或复值可测函数。只要求在 $A$ 中一个测度损失小于 $\varepsilon$ 的紧集 $K$ 上有 $g=f$。

**Step 1**　将值域按细网格分块，取可数值函数 $s_n$ 使 $|s_n-f|\le2^{-n}$，置 $d_1=s_1,\ d_n=s_n-s_{n-1}$。则
$$
f=\sum_{n\ge1}d_n,\qquad |d_n|\le3\cdot2^{-n}\quad(n\ge2).
$$

**Step 2**　对每个 $n$，因 $\mu(A)<\infty$，从 $d_n$ 的可数个水平集中先选有限个，使余下部分与 $A$ 的交测度小于 $\varepsilon2^{-n-1}$。在选中的各层与 $A$ 的交内取紧集，使总损失再小于 $\varepsilon2^{-n-1}$。记这些紧集之并为 $K_n$。由[[14 紧集连续函数的紧支集延拓|不交紧集插值]]可取 $g_n\in C_c(X)$，使
$$
g_n|_{K_n}=d_n|_{K_n},\qquad
\|g_n\|_\infty\le3\cdot2^{-n}\quad(n\ge2).
$$
第一项只有有限多个指定值，故也有界。空集时可取零函数。

**Step 3**　令 $K=\bigcap_nK_n$，则 $\mu(A\setminus K)<\varepsilon$，$h=\sum_n g_n$ 一致收敛，$h|_K=f|_K$。乘以在 $K$ 上等于一的紧支连续截断函数即得 $g$。若 $|f|\le M$ 于 $A$，再用正文中的径向截断 $P_M$ 即可。

可数值近似能在不先假设 $f$ 有界的情形下一致控制每次修正的大小。整个过程只需在有限个紧集上指定常数。

## 可提炼出的技术和思想

把改值集合写出来，就能反推[[连续截断法]]需要多大的过渡区域。设 $K\subseteq E\cap U$，$g=f$ 于 $K$，而 $g$ 在 $U$ 外为零，则
$$
\{f\ne g\}\subseteq(E\setminus K)\cup(U\setminus K).
$$
第一项是保留原值时舍去的部分，第二项是延拓后可能多出来的部分。只让第一项小，仍不足以控制整个改值集。

## 应用和例子

在上述紧集内逼近条件下，$C_c(X)$ 在 $L^p(\mu)$ 中稠密，$1\le p<\infty$。事实上对 $\mu(E)<\infty$，由正文选 $0\le g\le1$ 使 $\mu\{\chi_E\ne g\}<\varepsilon^p$，必要时将实函数截到 $[0,1]$。于是 $\|\chi_E-g\|_p\le\mu\{\chi_E\ne g\}^{1/p}<\varepsilon$，再用[[36 Lp 空间中简单函数与连续函数的稠密性|可积简单函数的稠密性]]即可。

---
[[14 紧集连续函数的紧支集延拓|上一页]]　·　[[实分析导读|实分析目录]]　·　[[16 紧支撑与无穷远消失|下一页]]
