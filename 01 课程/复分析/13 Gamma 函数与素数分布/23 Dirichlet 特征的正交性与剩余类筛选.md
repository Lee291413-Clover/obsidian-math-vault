---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 291
---

## definition

令 $q\ge2$ 为整数，$G=(\mathbb Z/q\mathbb Z)^\times$ 为可逆剩余类乘法群，$\varphi(q)=|G|$。群同态 $\chi:G\to\{z:|z|=1\}$ 称为特征。按模 $q$ 延为整数上的周期函数，在与 $q$ 不互素处令其为零。主特征 $\chi_0$ 在 $G$ 上恒为一。
模 $q$ 恰有 $\varphi(q)$ 个这样的特征。若 $(\ell,q)=1$，

$$
\mathbf1_{\{n\equiv\ell\pmod q\}}
=\frac1{\varphi(q)}\sum_\chi \overline{\chi(\ell)}\chi(n).
$$

## 证明

**Step 1**　设 $H\le G$，$g\notin H$，$m$ 为使 $g^m\in H$ 的最小正整数。$G$ 交换，故

$$
\langle H,g\rangle=\bigsqcup_{j=0}^{m-1}Hg^j .
$$

已知 $H$ 上的特征 $\eta$，取 $u^m=\eta(g^m)$，令

$$
\chi(hg^j)=\eta(h)u^j\qquad(0\le j<m).
$$

相乘时每减少 $m$ 个 $g$，多出的 $\eta(g^m)$ 正好等于 $u^m$，故乘法相容。不同根对应全部 $m$ 种延拓。从 $\{1\}$ 逐次扩大，特征数与群阶每次同乘 $m$。

**Step 2**　对 $a\in G,\ a\ne1$，先在循环子群 $\langle a\rangle$ 上把 $a$ 映为同阶本原单位根，再由第一步延拓为 $\eta$。乘以 $\eta$ 置换全部特征，故

$$
\sum_\chi\chi(a)=\sum_\chi(\chi\eta)(a)=\eta(a)\sum_\chi\chi(a)=0.
$$

$a=1$ 时和为 $\varphi(q)$。取 $a=n\ell^{-1}$ 即得公式。若 $n$ 不可逆，两边均为零。

**Step 3**　对 $\chi\ne\chi_0$，取 $\chi(b)\ne1$。因 $a\mapsto ba$ 为置换，

$$
\sum_{a\in G}\chi(a)=\chi(b)\sum_{a\in G}\chi(a)=0.
$$

故由[[14 Dirichlet 级数的收敛、唯一性与周期系数|周期系数的留数公式]]，$L(s,\chi)=\sum \chi(n)n^{-s}$ 对非主特征可延拓为整函数。主特征在 $1$ 的留数为 $\varphi(q)/q$。

## 证明的直观思路

按加法余数分组可以用普通单位根筛选，但素因子分解关心的是乘法。所选权重必须满足 $\chi(ab)=\chi(a)\chi(b)$，否则无法转成 Euler 乘积。把群逐次扩大时，所缺的恰好只是某个复数的全部 $m$ 次根。

## 复盘

在普通[[21 正多边形平均与单位根筛选|单位根筛选]]里，非平凡的几何级数相加为零。在这里，把整组特征乘以同一特征后，和既不变又多了一个非一的因子。两种正交性的依据相同。

选取哪一组权重取决于下一步运算。[[周期权重的单位根筛选法|旋转自变量的筛选法]]适合从幂级数挑出指定次数。要让筛选后的各个级数仍能写成 Euler 乘积，就先在可逆剩余类上改用乘法特征，再逐项处理。

## 高阶/现代视角

### 平移算子的共同特征向量

在 $G$ 上的复值函数空间中，沿用第一变量线性的内积。写 $m=|G|$，对 $a\in G$ 定义

$$
\langle u,v\rangle=\frac1m\sum_{x\in G}u(x)\overline{v(x)},\qquad
(T_a u)(x)=u(ax).
$$

乘以 $a$ 只置换求和项，所以 $T_a$ 是酉算子。又因 $G$ 交换，这些算子两两可交换。每个特征 $\chi$ 满足 $T_a\chi=\chi(a)\chi$。反之，若 $u\ne0$ 满足 $T_a u=\lambda_a u$ 对所有 $a$ 成立，则

$$
u(a)=\lambda_a u(1),\qquad
\lambda_{ab}=\lambda_a\lambda_b,\qquad |\lambda_a|=1.
$$

第一式迫使 $u(1)\ne0$，所以 $u/u(1)$ 恰是群特征。不同特征在某个 $a$ 上取值不同，因而是同一酉算子不同特征值的特征向量，彼此正交。由本页的计数恰有 $m$ 个，遂成一组标准正交基。这是[[09 可交换算子的共同特征向量与同时对角化|同时对角化]]的具体实现。

任意函数都能写成 $u=\sum_\chi\langle u,\chi\rangle\chi$。取 $u=\mathbf1_{\{\ell\}}$，系数正是 $\overline{\chi(\ell)}/m$，筛选公式中的共轭由此而来。主特征方向的系数则是 $u$ 的平均值。

## 应用和例子

模四的可逆类为 $1,3$。非主特征满足 $\chi(1)=1,\chi(3)=-1$。于是

$$
\mathbf1_{\{n\equiv1\pmod4\}}=\tfrac12(\chi_0(n)+\chi(n)),\qquad
\mathbf1_{\{n\equiv3\pmod4\}}=\tfrac12(\chi_0(n)-\chi(n)).
$$

主特征产生共同的主项，[[24 Dirichlet L 函数在实部等于一处的无零性|非主特征的无零性]]决定误差能否降到更低阶。

---
[[22 素数计数误差与 ζ 函数的无零区域|上一页]]　·　[[复分析导读|复分析目录]]　·　[[24 Dirichlet L 函数在实部等于一处的无零性|下一页]]
