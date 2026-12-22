---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 228
---

## theorem

设 $\mu$ 是 $\sigma$ 有限正测度，$\nu$ 是任意正测度且 $\nu\ll\mu$。则存在可测 $g:X\to[0,\infty]$，使
$$
\nu(A)=\int_A g\,d\mu\qquad(A\in\mathcal M).
$$
$g$ 在几乎处处相等意义下唯一。它几乎处处有限当且仅当 $\nu$ 是 $\sigma$ 有限测度。

## 证明

**Step 1**　先设 $\mu(X)<\infty$。对 $\nu-n\mu$ 作[[05 Hahn 分解定理|Hahn 分解]] $(P_n,N_n)$。令
$$
S=\bigcap_n P_n,\qquad X\setminus S=\bigcup_nN_n,\qquad
\nu(N_n)\le n\mu(N_n)<\infty.
$$
由[[16 Lebesgue–Radon–Nikodym 定理|通常的密度表示]]，$S^c$ 上有几乎处处有限的非负密度 $g_0$。

**Step 2**　对可测 $A\subseteq S$，
$$
\nu(A)\ge n\mu(A)\quad(n\ge1)
\quad\Longrightarrow\quad
\nu(A)=
\begin{cases}0,&\mu(A)=0,\\+\infty,&\mu(A)>0.\end{cases}
$$
第一种情形用绝对连续性。令 $g|_S=+\infty,\ g|_{S^c}=g_0$，即得所求。一般情形在 $\mu$ 有限的可数分块上分别构造，再拼接。

**Step 3**　若 $g,h$ 表示同一测度，取 $\mu$ 有限的穷竭集 $X_k$。对 $r<s$ 两个非负有理数及 $E=X_k\cap\{g\le r<s\le h\}$，
$$
s\mu(E)\le\nu(E)\le r\mu(E)<\infty.
$$
故 $\mu(E)=0$。取可数并，再交换 $g,h$ 得唯一性。

**Step 4**　若 $g<\infty$ 几乎处处，则 $\nu(X_k\cap\{g\le j\})\le j\mu(X_k)$，余下的 $\mu$ 零集也是 $\nu$ 零集。反向在每个 $\nu$ 有限块上密度可积，必然几乎处处有限。

## 证明的直观思路

若 $\nu$ 没有有限测度的可数覆盖，就无法直接在每块上找通常密度。先逐个尝试上界 $n\mu$，在比较成立的负集上可以恢复有限性。在每次比较都偏大的部分，任何正测度子集的质量都只能是无穷。

## 复盘

这里放宽的是被表示的正测度，代价是允许密度取无穷值。基准测度的条件仍有作用，[[15 任意基准测度下的 Lebesgue 分解|计数测度的例子]]说明即使允许无穷值也不能随意撤掉它。

## 应用和例子

### 几乎处处有限的密度也能使每个开区间都有无穷质量

将所有有理数枚举为 $r_n$。令 $I_n$ 为以 $r_n$ 为中心、长度 $2^{-n}$ 的闭区间，取 $h_n=2^n\chi_{I_n}$。由[[25 Borel–Cantelli 引理|Borel–Cantelli 引理]]，
$$
\sum_n m(I_n)<\infty\quad\Longrightarrow\quad
h=\sum_n h_n<\infty\quad\text{几乎处处}.
$$
所以 $\nu=h\,dm$ 是 $\sigma$ 有限的。每个非空开集 $U$ 都含有闭区间 $J$，其长度为正且与 $U^c$ 有正距离。无穷多个 $r_n\in J$，下标充分大时 $I_n\subset U$，故
$$
\nu(U)\ge\sum_{I_n\subset U}\int h_n\,dm=\infty.
$$
可数个有限测度可测集能覆盖实线，有限测度的开集却连一个点也无法覆盖。

---
[[16 Lebesgue–Radon–Nikodym 定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[18 Radon–Nikodym 导数|下一页]]
