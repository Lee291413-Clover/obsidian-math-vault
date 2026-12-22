---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 265
出处: 实分析.docx
原稿段: 1214–1221
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

Theorem:

1\. $F\in BV\iff\Re F\in BV,\Im F\in BV$

2.if $F\in BV$ then $\exists F(x+)=\mathop{\lim}\limits_{y\searrow x}F(y)$ , $F(x-)=\mathop{\lim}\limits_{y\nearrow x}F(y)$ , $F(\pm\infty)=\mathop{\lim}\limits_{y\to\pm\infty}F(y)$

3.if $F\in BV$ ,then $F$ 的不连续点集可数

4.if $F\in BV$ and $G(x)=F(x+)$ ,then ${F'}={G'}$ a.e.

5\. $F\in BV$ iff $F$ =两个单增有界函数之差(Jordan decomposition)

> [!note]- Remark
> 第 5 条的两个有界不减函数针对实值 $F$。复值函数分别处理实、虚部。

## 直观理解

实值函数 $F$ 在实线上有界变差，当且仅当它能写成两个有界不减函数之差。这一分解把函数总的上升与总的下降彻底分开，从而使单调函数关于左右极限、间断点可数性与几乎处处可导性的结论都能直接推广到 $BV$ 函数上。

## proof

**Step 1**

1.is obvious.(234:let $F=\frac{1}{2}(T_{F}+F)-\frac{1}{2}(T_{F}-F)$ use单调有界定理...

> [!note]- Remark
> 第 1 条用 $|\Delta\Re F|,|\Delta\Im F|\le|\Delta F|\le|\Delta\Re F|+|\Delta\Im F|$，再对所有分割取上确界。

### 其余性质

**Step 1**　证明第 5 条（实值情形的 Jordan 分解）。当 $F\in BV$ 时，固定一点 $x_0\in\mathbb R$，由单步分割估计知 $F$ 与 $T_F$ 均有界：

$$
|F(x)-F(x_0)|\le T_F(\infty)<\infty \implies |F(x)|\le |F(x_0)|+T_F(\infty),\qquad 0\le T_F(x)\le T_F(\infty).
$$

由[[29 总变差函数的单调分解引理（TF ± F）|总变差函数的单调分解引理（TF ± F）]]，令

$$
P(x):=\frac{T_F(x)+F(x)}{2},\qquad N(x):=\frac{T_F(x)-F(x)}{2},
$$

则 $P,N$ 均为有界不减函数，且 $F=P-N$。反之，若 $F=P-N$，其中 $P,N$ 均为有界不减函数，则对任意有限分割 $x_0<x_1<\dots<x_n$ 有

$$
\begin{aligned}
\sum_{j=1}^n |F(x_j)-F(x_{j-1})|
&\le \sum_{j=1}^n \big(P(x_j)-P(x_{j-1})\big) + \sum_{j=1}^n \big(N(x_j)-N(x_{j-1})\big)\\
&= \big(P(x_n)-P(x_0)\big) + \big(N(x_n)-N(x_0)\big)\\
&\le \big(P(+\infty)-P(-\infty)\big) + \big(N(+\infty)-N(-\infty)\big) < \infty,
\end{aligned}
$$

取上确界即得 $T_F(\infty)<\infty$，即 $F\in BV$。

**Step 2**　由第 5 条推出第 2–4 条（复值情形对实虚部分别处理）。因有界不减函数 $P,N$ 在每一点存在左右极限、在 $\pm\infty$ 存在有限极限，且各自间断点集至多可数，故

$$
\begin{aligned}
F(x\pm) &= P(x\pm)-N(x\pm),\qquad F(\pm\infty)=P(\pm\infty)-N(\pm\infty),\\
D(F) &\subseteq D(P)\cup D(N)\quad(\text{至多可数}).
\end{aligned}
$$

再记 $P_+(x):=P(x+)$、$N_+(x):=N(x+)$，则 $G(x)=F(x+)=P_+(x)-N_+(x)$。由[[21 测度微分与单调函数可导性|测度微分与单调函数可导性]]，$P,P_+,N,N_+$ 均几乎处处可导，且几乎处处有 $P'=P'_+$、$N'=N'_+$，作差立得

$$
F'(x)=P'(x)-N'(x)=P'_+(x)-N'_+(x)=G'(x)\qquad (\text{a.e.}).
$$

## 证明的直观思路

先证明第 5 条。由于总变差函数 $T_F$ 能够控制任意区间上的带符号增量，$T_F+F$ 与 $T_F-F$ 都是不减函数。将 $F$ 写成二者之差的一半后，第 2 至 4 条便可直接从单调函数的对应性质推出。

## 复盘

### 为什么常数项也值得注意

若 $F$ 是常数 $c$，$T_F=0$，上式的两项为 $c/2,-c/2$。所以说正、负变差时，要区分增量的正负与函数值的正负。见[[31 正负变差与增量的正负部|正负变差与增量的正负部]]。

---
[[29 总变差函数的单调分解引理（TF ± F）|上一页]]　·　[[实分析导读|实分析目录]]　·　[[31 正负变差与增量的正负部|下一页]]
