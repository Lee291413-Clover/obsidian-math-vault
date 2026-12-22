---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 409
---

## proposition

记 $M_R(h)=(2R)^{-1}\int_{-R}^Rh(t)\,dt$，$P(f)^2=\limsup_R M_R(|f|^2)$。在[[31 Besicovitch 平均半范数与完备化|平均半范数空间]]中，设 $A$ 是每个元素的平方平均都有极限的线性子空间。则商去 $P=0$ 的函数以后，
$$
(f,g)=\lim_{R\to\infty}M_R(f\bar g)
$$
为内积。所有实频率指数函数 $e_\lambda(t)=e^{i\lambda t}$ 的线性包在分离商中的闭包是 Hilbert 空间，等距同构于 $\ell^2(\mathbb R)$。

## 证明

**Step 1**

取 $q(f,g)=\limsup_R M_R(|fg|)$。则 $q$ 对称、对每一变量绝对齐次且次可加，且
$$
q(f,g)\le P(f)P(g),\qquad q(f,f)=P(f)^2 .
$$
这是对每个区间用 Cauchy–Schwarz 再取上极限的结果。换代表元时差项为零。对 $A$ 内的元素，复极化公式
$$
4M_R(f\bar g)=\sum_{j=0}^3 i^j M_R(|f+i^jg|^2)
$$
右边各项有极限，故得到所述内积。

**Step 2**

直接积分得
$$
M_R(e_\lambda\overline{e_\mu})=
\begin{cases}
1,&\lambda=\mu,\\
\sin((\lambda-\mu)R)/((\lambda-\mu)R),&\lambda\ne\mu .
\end{cases}
$$
故有限线性组合有平方平均极限，且各指数标准正交。若 $f_n$ 为这样的有限和，$P(f-f_n)\to0$，记 $m_R(g)=M_R(|g|^2)^{1/2}$。由反三角不等式，
$$
\begin{aligned}
|m_R(f)-m_R(f_n)|&\le m_R(f-f_n),\\
0\le\limsup_Rm_R(f)-\liminf_Rm_R(f)&\le2P(f-f_n)\longrightarrow0 .
\end{aligned}
$$
所以 $m_R(f)$ 有极限，平方平均也有极限。由第一步及分离商完备性，这个闭包是 Hilbert 空间，全体 $e_\lambda$ 的像构成标准正交基。由[[21 Hilbert 空间的正交基、维数与等距分类|等距分类]]，闭包等距同构于 $\ell^2(\mathbb R)$。

**Step 3**

若 $a\in\ell^2(\mathbb R)$，则
$$
\#\{\lambda:|a_\lambda|\ge1/k\}\le k^2\|a\|_2^2,\quad
\{\lambda:a_\lambda\ne0\}=\bigcup_{k\ge1}\{\lambda:|a_\lambda|\ge1/k\}.
$$
故每个元素都能用至多可数个不同频率表示为
$$
\sum_n a_ne^{i\lambda_nt},\qquad \lambda_n\text{ 互异},\quad\sum_n|a_n|^2<\infty .
$$
反之，平方可和的系数也都在平均范数下确定这样的和。

## 证明的直观思路

实数频率之间可能任意接近，在固定有限区间上它们谈不上正交。先把每一对频率固定，再让观察区间增长，非零频差的振荡才会完全抵消。

## 复盘

取 $a_n=1/n^2$ 时任意实频率都使级数一致绝对收敛。取 $a_n=1/n,\lambda_n=1/n$ 时仍按平均范数可和，但每个固定 $t$ 都有 $\cos(t/n)>1/2$ 最终成立，故实部逐点发散到正无穷。这里的和是商空间中的极限，并不要求某个代表元由逐点相加得到。

## 补充

一般地，若非负对称函数 $q$ 对每个变量绝对齐次、次可加且 $q(f,g)^2\le q(f,f)q(g,g)$，展开 $q(f+g,f+g)$ 的上界即知 $\sqrt{q(f,f)}$ 是半范数。若多个这样的 $q$ 相加，用标量 Cauchy–Schwarz 估计交叉项的和。逐点极限及逐点上确界也保留这些不等式，前提是各值有限。内积的绝对值是最简单的例子。

## 其它视角

既然每个实频率都出现，为什么单个函数仍能用一列三角多项式逼近？在正文得到的 Hilbert 空间里，令 $c_\lambda=(f,e_\lambda)$。由[[20 标准正交系、Bessel 不等式与 Parseval 等式|Bessel 不等式]]，对任意有限集 $F$ 有
$$
\sum_{\lambda\in F}|c_\lambda|^2\le P(f)^2,\qquad
\#\{\lambda:|c_\lambda|\ge1/m\}\le m^2P(f)^2 .
$$
因此每个固定 $f$ 的非零频率至多可数。但若预先指定一个可数频率集 $S$，选 $\mu\notin S$，则
$$
P\left(e_\mu-\sum_{\lambda\in F}a_\lambda e_\lambda\right)^2
=1+\sum_{\lambda\in F}|a_\lambda|^2\ge1\qquad(F\subseteq S\text{ 有限}).
$$
所以不存在一张对所有 $f$ 都有效的可数频率表。这里讨论的是实频率指数函数的闭线性包，并未断言所有平均半范数有限的函数都有这种展开。

---
[[24 周期连续函数的 Fourier 展开与均方收敛|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[26 正交多项式的实零点与三项递推|下一页]]
