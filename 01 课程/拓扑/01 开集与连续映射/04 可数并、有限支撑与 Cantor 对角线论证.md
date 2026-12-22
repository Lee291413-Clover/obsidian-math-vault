---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 4
---

## theorem

设 $I=\{1,2,\ldots\}$，$A_n$ 均至多可数。则
$$
\bigcup_{n\ge1} A_n,\qquad \prod_{j=1}^m A_j,\qquad
\{F\subseteq I:F\text{ 有限}\}
$$
均至多可数。相比之下，$\{0,1\}^I$ 与 $\mathcal P(I)$ 等势，且不可数。

## 直观理解

二进制序列既可以只有有限个 $1$，也可以有无穷多个。前一种序列只需写出有限张下标表。若允许后一种情形，哪怕每个坐标只有两种选择，也无法把所有序列列成一张清单。

## 证明

**Step 1**

由可数选择，同时取单射 $u_n:A_n\to I$。令 $p_j$ 为第 $j$ 个素数，$k(x)=\min\{n:x\in A_n\}$。由素因数分解的唯一性，下列映射均为单射。
$$
\begin{aligned}
\bigcup_{n\ge1}A_n&\longrightarrow I,&
x&\longmapsto 2^{k(x)}3^{u_{k(x)}(x)},\\
\prod_{j=1}^m A_j&\longrightarrow I,&
(x_j)_{j=1}^m&\longmapsto\prod_{j=1}^m p_j^{u_j(x_j)},\\
\{F\subseteq I:F\text{ 有限}\}&\longrightarrow I,&
F&\longmapsto\prod_{j\in F}p_j .
\end{aligned}
$$

> [!note]- Remark
> 从一个编码中读出首次出现的层号 $k(x)$ 后，只须在这一层还原 $x$。这里取最小下标无须作任意选择。若每层已经附有编号，也就不必再为整族选择单射。例如已知满射 $s_n:I\to A_n$ 时，直接取
> $$
> u_n(x)=\min\{j:s_n(j)=x\}.
> $$

**Step 2**

子集 $E\subseteq I$ 与示性函数 $\mathbf1_E$ 一一对应。任给 $g:I\to\mathcal P(I)$，令
$$
B=\{n\in I:n\notin g(n)\}.
$$
若 $B=g(k)$，则 $k\in B\iff k\notin B$，矛盾。将 $I$ 换成任意集合 $S$，同一证明表明 $S$ 到 $\mathcal P(S)$ 没有满射。

## 证明的直观思路

每一列都可数，并不能据此排列所有的行。可数并中的一个元素只要说明“在哪一列、排在第几位”就已确定。无穷积中的一个元素却要在每一列各作一次选择。要反驳一份枚举，恰好可以让第 $n$ 个坐标专门与第 $n$ 行不同。

## 复盘

[[17 第一与第二可数性的可数积保持|可数积的第二可数性]]只需数清基本开集，每个基本开集只限制有限个坐标。积空间的点要指定所有坐标，两者的基数可以相差很大。

## 注意

### Cantor 对角线论证与 Russell 悖论

**Step 1**

若有集合 $U$ 包含所有集合，则 $\mathcal P(U)\subseteq U$。令
$$
g:U\longrightarrow\mathcal P(U),\qquad
g(x)=
\begin{cases}
x,&x\subseteq U,\\
\varnothing,&x\not\subseteq U .
\end{cases}
$$
任取 $A\subseteq U$，都有 $A\in U$ 且 $g(A)=A$。这就构造了一个与 Cantor 对角线论证矛盾的满射。

**Step 2**

也可直接考察 $R=\{x\in U:x\notin x\}$。因 $R\in U$，代入 $x=R$ 就有
$$
R\in R\ \Longleftrightarrow\ R\notin R,
$$
矛盾。一般地，对任意集合 $S$，同样定义的 $R_S$ 是 $S$ 的子集，却不可能是 $S$ 的元素。

## 应用和例子

所有有理系数的一元多项式由有限系数列确定，故至多可数。每个非零多项式只有有限多个根，于是实代数数至多可数。再用单射 $(b_n)\mapsto\sum_{n\ge1}2b_n3^{-n}$。若第一个不同的下标为 $k$，两数之差的绝对值至少是 $2\cdot3^{-k}-\sum_{j>k}2\cdot3^{-j}=3^{-k}$。故实数不可数，实超越数也不可数。

如何由两个方向的编码得到精确的基数相等，见[[05 Schröder–Bernstein 定理与连续统的基数|Schröder–Bernstein 定理与连续统的基数]]。

---
[[03 选择公理、非空积与满射的右逆|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[05 Schröder–Bernstein 定理与连续统的基数|下一页]]
