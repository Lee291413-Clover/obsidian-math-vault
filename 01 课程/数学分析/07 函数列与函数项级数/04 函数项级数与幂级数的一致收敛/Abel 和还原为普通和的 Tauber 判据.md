---
tags:
  - math
  - 数学分析
  - 类型/判别
  - 细讲
知识大类: "函数列与函数项级数"
大类序号: 7
专题: "函数项级数与幂级数的一致收敛"
专题序号: 4
专题内顺序: 6
专题内总数: 9
顺序: 283
---

## theorem

设 $\sum_{n\ge0}a_nr^n$ 对 $0<r<1$ 收敛，且当 $r\uparrow1$ 时趋于 $A$，这时称原级数的 Abel 和为 $A$。则
$$
\sum_{n\ge0}a_n=A\quad\Longleftrightarrow\quad
\frac1N\sum_{n=1}^N n a_n\longrightarrow0.
$$
特别地，$na_n\to0$ 是充分条件。

连续形式也成立。设 $f$ 在 $[0,\infty)$ 局部可积，$F(s)=\int_0^\infty f(t)e^{-st}\,dt$ 对 $s>0$ 收敛且 $F(0+)=A$。则
$$
\int_0^\infty f(t)\,dt=A\quad\Longleftrightarrow\quad
\frac1X\int_0^X t f(t)\,dt\longrightarrow0.
$$
特别地，$tf(t)\to0$ 是充分条件。

## 证明

**Step 1**　先找出判据所量出的差。分别取
$$
S(x)=\sum_{0\le n\le x}a_n\quad\text{或}\quad
S(x)=\int_0^x f(t)\,dt,\qquad
M(x)=\frac1x\int_0^xS(t)\,dt .
$$
前一种将各项出现的区间长度相加，后一种分部积分，得到
$$
S(x)-M(x)=
\begin{cases}
x^{-1}\displaystyle\sum_{1\le n\le x}na_n,\\[2mm]
x^{-1}\displaystyle\int_0^x t f(t)\,dt.
\end{cases}
$$
第一式中 $n$ 取整数，$x$ 取实数与只取整数给出同一趋零条件。若 $S(x)\to A$，则 $M(x)\to A$，必要性得证。这也给出[[加权级数收敛与未加权部分和的增长|Kronecker 引理]]在权为 $1/n$ 时的解释。

**Step 2**　现在证明充分性。记 $D(x)=S(x)-M(x)\to0$。在 $0<x\le R$ 上，$|M(x)|\le\sup_{[0,R]}|S|<\infty$。结合 $D(x)\to0$，可取 $C$ 使 $|D|\le C$ 在整个正半轴成立。在远离零点的每个紧区间上 $M$ 绝对连续，几乎处处有 $M'(x)=D(x)/x$。于是对每个 $u>0$，
$$
M(Xu)-M(X)=\int_1^u D(Xv)\frac{dv}v\longrightarrow0,\qquad
|M(Xu)-M(X)|\le C|\ln u|.
$$
这里 $u$ 固定时，积分中所有 $Xv$ 同时趋于无穷。取 $X=1$ 也看出 $S(x)=O(1+\ln x)$（$x\to\infty$）。

**Step 3**　取 $s=1/X$。离散情形按单位区间积分，连续情形分部积分，均得
$$
\int_0^\infty e^{-u} S(Xu)\,du
=\begin{cases}
\displaystyle\sum_{n\ge0}a_ne^{-n/X},\\[2mm]
F(1/X).
\end{cases}
$$
离散时右边来自 $(1-e^{-s})\sum_{n\ge0}S(n)e^{-ns}$。连续时边界项 $e^{-st}S(t)$ 在无穷远消失。两式的右边都趋于 $A$。

**Step 4**　比较这个积分与 $S(X)$。由第二步及 $D(Xu),D(X)\to0$，对每个 $u>0$，$S(Xu)-S(X)\to0$，且
$$
e^{-u}|S(Xu)-S(X)|\le C e^{-u}(2+|\ln u|).
$$
右边在零点和无穷远都可积。由控制收敛及 $\int_0^\infty e^{-u}\,du=1$，
$$
\int_0^\infty e^{-u}S(Xu)\,du-S(X)
=\int_0^\infty e^{-u}\big(S(Xu)-S(X)\big)\,du\longrightarrow0 .
$$
结合第三步得 $S(X)\to A$。末尾两个充分条件分别用算术平均和积分平均立即得到。

## 证明的直观思路

[[幂级数的内闭一致收敛|Abel 端点定理]]允许从普通收敛走向加权收敛。反向时，指数权把相距很远的部分和混在一起，可能把振荡抵消。判据要求部分和与它的平均数逐渐靠近。平均数的导数因此比 $1/x$ 还小，把自变量乘上任何固定倍数，平均数也几乎不动。这正好适应指数权所取的尺度。

## 复盘

取 $a_n=(-1)^n$，Abel 和为 $1/2$，但部分和交替取零和一。此时 $M(x)\to1/2$，$S(x)-M(x)$ 并不趋零。另一方面，取 $a_n=(-1)^n/n$（$n\ge1$），普通收敛，$na_n$ 却不趋零。判据控制的是这些带权项的平均。

## 补充

若实系数最终同号，无须再检验上述条件。去掉有限项并调整符号，设 $a_n\ge0$，则每个 $\sum_{n=0}^N a_n$ 都不超过 $A$，因为可先对 $r<1$ 比较再令 $r\uparrow1$。故部分和有有限极限，端点定理保证这个极限就是 $A$。

若只知道 $na_n$ 有下界，[[单侧下界下的 Tauber 定理|单侧 Tauber 定理]]先给加权项加上常数，再用非负函数的截断平均把这里的条件证出来。

## 推广

### 只知系数趋零时，怎样利用圆周上的一小段

若 $a_n\to0$，$f(z)=\sum_{k\ge0}a_kz^k$ 在 $1$ 的邻域有全纯延拓，则 $\sum_{k\ge0}a_k=f(1)$。这里只要求 $a_n=o(1)$，但除了径向极限，还知道 $1$ 两侧一小段圆弧外的函数值。

**Step 1**　取 $R>1,\ 0<\alpha<\pi/2$，使 $f$ 在闭扇形 $0\le r\le R,\ |\theta|\le\alpha$ 的邻域全纯。写 $S_n(z)=\sum_{k=0}^n a_kz^k$，令
$$
Q(z)=(z-e^{i\alpha})(z-e^{-i\alpha}),\qquad
G_n(z)=Q(z)\frac{f(z)-S_n(z)}{z^{n+1}} .
$$
原点处按 Taylor 展开补值。两条直边上有 $|Q(z)|\le|1-r|(1+r)$。直边上若 $0\le r<1$，写成尾和，
$$
|G_n(z)|\le(1-r^2)\sum_{j=0}^\infty|a_{n+1+j}|r^j
\le 2\sup_{k>n}|a_k|\longrightarrow0 .
$$
在 $r=1$ 的两个交点，$Q$ 恰为零。

**Step 2**　当 $1<r\le R$ 时，固定 $\varepsilon>0$，取 $m$ 使 $k>m$ 时 $|a_k|\le\varepsilon$，记 $C_m=\sup|f-S_m|$，上确界取遍闭扇形。对 $n>m$，
$$
\frac{|f(z)-S_n(z)|}{r^{n+1}}
\le C_m r^{-n-1}+\frac{\varepsilon}{r-1}.
$$
在直边外段用 $r^{n+1}\ge(n+1)(r-1)$，得
$$
|G_n|\le(1+R)\left(C_m\frac{r-1}{r^{n+1}}+\varepsilon\right)
\le (1+R)\left(\frac{C_m}{n+1}+\varepsilon\right).
$$
外圆弧上则有
$$
|G_n|\le(1+R)^2\big(C_mR^{-n-1}+\varepsilon/(R-1)\big).
$$

**Step 3**　由[[10 最大模原理|最大模原理]]，先令 $n\to\infty$ 取上极限，再令 $\varepsilon\downarrow0$，得 $G_n(1)\to0$。因 $Q(1)\ne0$，即得结论。

> [!note]- Remark　能否把两个零点合成一个？
> 两条直边各在一处跨过单位圆，因子 $z-e^{i\alpha}$ 只在上侧交点消去 $|1-r|^{-1}$，下侧交点仍需 $z-e^{-i\alpha}$。若把零点移到 $1$，即使证明了 $G_n(1)\to0$，也无法由它还原 $f(1)-S_n(1)$。

## 可提炼出的技术和思想

先记普通部分和为 $s_n$，则 $\sum_{n=1}^Nna_n=Ns_N-\sum_{j=0}^{N-1}s_j$。[[分部求和法（Abel 变换）|分部求和]]把看似关于单项的条件翻译成“当前部分和与过去平均值之差趋零”，从而能和[[从平均恢复单项的单侧估计|平均恢复单项]]的其他条件对照。

> [[00 函数列与函数项级数总览|07 · 函数列与函数项级数]]　›　[[00 函数列与函数项级数总览#04 · 函数项级数与幂级数的一致收敛|函数项级数与幂级数的一致收敛]]　·　专题内顺序 **06 / 09**

---
[[正系数幂级数的渐近比较定理|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[非负系数的 Hardy–Littlewood Tauber 定理|下一页]]
