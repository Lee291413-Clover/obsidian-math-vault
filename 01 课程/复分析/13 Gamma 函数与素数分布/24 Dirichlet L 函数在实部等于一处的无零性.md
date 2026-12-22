---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 292
---

## theorem

对固定模 $q$ 的[[23 Dirichlet 特征的正交性与剩余类筛选|Dirichlet 特征]] $\chi$，$L(s,\chi)$ 在 $\Re s=1$ 无零点。只有主特征在 $s=1$ 有单极点。对 $\sigma\ge1,\ |t|\ge1$，记 $H=\log(2+|t|)$，则

$$
|L(\sigma+it,\chi)|\le C_q H,\qquad
|L'(\sigma+it,\chi)|\le C_q H^2,\qquad
|1/L(\sigma+it,\chi)|\le C_q H^7 .
$$

## 证明

**Step 1**　在 $\sigma>1$ 由完全乘法性和[[15 Euler 乘积、Dirichlet 卷积与 Möbius 反演|Euler 乘积]]，

$$
L(s,\chi)=\prod_{p\nmid q}(1-\chi(p)p^{-s})^{-1}.
$$

用 $3+4\cos\theta+\cos2\theta\ge0$，取 $e^{i\theta}=\chi(p)^m p^{-imt}$，逐项相加得

$$
|\zeta(\sigma)^3 L(\sigma+it,\chi)^4 L(\sigma+2it,\chi^2)|\ge1.
$$

$p\mid q$ 时仅有第一项，仍非负。若 $t\ne0$，或 $t=0$ 且 $\chi^2\ne\chi_0$，最后一因子在 $\sigma\downarrow1$ 有界，故与[[16 ζ 函数的无零点直线与倒数估计|ζ 的无零点证明]]相同，四次零点不能由三次极点抵消。

**Step 2**　余下非主实特征。若 $L(1,\chi)=0$，则 $P=\zeta L(\,\cdot\,,\chi)$ 整。写 $P(s)=\sum b_n n^{-s}$，$\sigma>1$，

$$
b_n=\sum_{d\mid n}\chi(d)=\prod_{p^a\parallel n}(1+\chi(p)+\cdots+\chi(p)^a)\ge0,\qquad b_{m^2}\ge1 .
$$

这里 $p^a\parallel n$ 表示 $p^a$ 整除 $n$ 而 $p^{a+1}$ 不整除 $n$。每个因子逐一代入 $0,1,-1$ 即可核验。在 $s=2$ 逐阶求导，由 $P$ 整，$P(2-z)$ 的 Taylor 级数在 $z=3/2$ 收敛，各项非负，故

$$
P(1/2)=\sum_{k\ge0}\frac{(3/2)^k}{k!}
\sum_{n\ge1}\frac{b_n(\log n)^k}{n^2}
=\sum_{n\ge1}\frac{b_n}{\sqrt n}\ge\sum_{m\ge1}\frac1m=\infty ,
$$

矛盾。主特征在 $1$ 有极点，已由周期平均值确定。

> [!note]- Remark
> 逐阶求导只在绝对收敛域的内点进行，$b_n\le d(n)$，任意固定的 $(\log n)^k$ 可用 $C_kn^{1/4}$ 估计，$\sum d(n)n^{-7/4}=\zeta(7/4)^2$。随后使用非负双重和，未预设原 Dirichlet 级数在 $1/2$ 收敛。

**Step 3**　主特征时 $L(s,\chi_0)=\zeta(s)\prod_{p\mid q}(1-p^{-s})$，有限乘积及导数有界。非主特征有 $|\sum_{n\le x}\chi(n)|\le q$。在 $1\le\sigma\le2$，令 $N=\lceil2+|t|\rceil$，由[[14 Dirichlet 级数的收敛、唯一性与周期系数|分部求和]]，

$$
\begin{aligned}
\left|\sum_{n>N}\chi(n)n^{-s}\right|&\le C_q(1+|s|)N^{-\sigma},\\
\left|\sum_{n>N}\chi(n)(\log n)n^{-s}\right|
&\le C_q(1+|s|)(1+\log N)N^{-\sigma}.
\end{aligned}
$$

第二式用 $(x^{-s}\log x)'=x^{-s-1}(1-s\log x)$，尾界在右半平面各紧集上趋零，故表示导数的负值。前段用 $\sum_{n\le N}1/n$ 和 $\sum_{n\le N}(\log n)/n$ 即得前两界。

**Step 4**　由第一步，$0<h\le1$ 时

$$
|L(1+h+it,\chi)|\ge c_q h^{3/4}H^{-1/4}.
$$

取 $h_0=A_q H^{-9}$，$A_q\in(0,1]$ 使 $C_qA_q\le c_q A_q^{3/4}/2$。在 $h\ge h_0$ 直接代入，在 $0\le h<h_0$ 从 $h_0$ 向左移动至多损失 $C_q h_0H^2$，都得下界 $c'_qH^{-7}$。$\sigma\ge2$ 时用绝对收敛级数及倒数的 Euler 乘积。

## 证明的直观思路

用三角不等式组合三个 $L$ 值时，若特征为实且 $t=0$，平方特征变成主特征，于是最后一项也有极点。四次零点恰好可能被四次极点抵消。改看 $\zeta L$，假设中的零点会使乘积成为整函数，可乘积系数为非负数，并且每个平方数上至少为一，向左展开时便无法发生抵消。

## 复盘

真实困难只剩下实特征在实点的情形，恰好也是卷积系数能够逐个判号的情形。现在每个对数导数在边界上至多有主特征在 $1$ 处的一个极点，这就够用于[[25 等差数列中的素数定理|剩余类中的素数定理]]。

---
[[23 Dirichlet 特征的正交性与剩余类筛选|上一页]]　·　[[复分析导读|复分析目录]]　·　[[25 等差数列中的素数定理|下一页]]
