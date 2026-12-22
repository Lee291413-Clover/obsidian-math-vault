---
tags:
  - math
  - 线性代数
  - 类型/定理
顺序: 160
---

## definition

设 $F$ 为代数闭域，即每个非常数的一元多项式在 $F$ 中都有根。

## theorem

若 $I$ 是 $F[x_1,\ldots,x_n]$ 的真理想，则有 $a\in F^n$ 使

$$
f(a)=0\qquad(\forall f\in I).
$$

## definition · 理想与真理想

这里理想是对加减封闭、乘任意多项式后仍留在其中的非空集合。真理想恰好是不含 $1$ 的理想。

## proposition

因此一组多项式没有公共零点，当且仅当能从中取出有限个 $f_1,\ldots,f_s$，并找到多项式 $g_1,\ldots,g_s\in F[x_1,\ldots,x_n]$ 使 $\sum_{j=1}^s g_jf_j=1$。这是因为所有这样的有限和恰好构成原多项式组生成的理想。

## 证明

**Step 1**　零理想任取一点即可。一元非零情形，取 $0\ne f\in I$ 次数最小。对任意 $g\in I$，

$$
g=qf+r,\quad r=g-qf\in I,\quad r=0\ \text{或}\ \deg r<\deg f
\Longrightarrow r=0.
$$

$I$ 真，故 $\deg f>0$。取 $f$ 的根，即为 $I=(f)$ 的公共零点。

**Step 2**　对变量数归纳。设 $n\ge2$，取 $0\ne f\in I$，记其最高次齐次部分为 $f_d$，$d\ge1$。令 $t=x_n$，$R=F[x_1,\ldots,x_{n-1}]$。则

$$
[t^d]f(x_1+c_1t,\ldots,x_{n-1}+c_{n-1}t,t)
=f_d(c_1,\ldots,c_{n-1},1).
$$

由齐次性，$f_d$ 的不同单项式在前 $n-1$ 个变量上的指数向量互异，故 $f_d(\,\cdot\,,1)$ 不是零多项式。若 $F$ 有限，则 $1+\prod_{a\in F}(t-a)$ 无根，矛盾。故 $F$ 无限，逐变量应用一元根数界，可取 $c$ 使上式非零。

对整个理想作可逆代换 $x_i\mapsto x_i+c_it$（$i<n$），仍记作 $I$。将变换后的 $f$ 除以首项系数，得

$$
f=t^d+a_{d-1}t^{d-1}+\cdots+a_0\in I,\qquad a_i\in R .
$$

> [!note]- Remark
> 以 $f(x,t)=x^2+xt+1$ 为例，代换 $x\mapsto x+ct$ 后，$t^2$ 的系数是 $c(c+1)$。取 $c=0$ 或 $-1$ 都会使 $t^2$ 项消失。只要避开这两个值，就可以除以一个非零常数，使首项系数在所有代入点都等于 $1$。

**Step 3**　由 $1\notin I\cap R$ 和归纳假设，存在 $b\in F^{n-1}$ 使

$$
h(b)=0\quad(h\in I\cap R).
$$

代入映射 $\varepsilon_b:R[t]\to F[t]$ 满射，故 $J=\varepsilon_b(I)$ 是理想。若 $1\notin J$，由 Step 1 取 $J$ 的公共根 $\tau$，则

$$
g(b,\tau)=0\quad(g\in I).
$$

换回原坐标即得公共零点 $(b_1+c_1\tau,\ldots,b_{n-1}+c_{n-1}\tau,\tau)$。下证 $1\notin J$。

**Step 4**　先证[[11 多项式的带余除法与商空间|带余除法]]在 $R[t]$ 中对首一的 $f$ 仍成立。若 $p$ 的首项为 $at^m$ 且 $m\ge d$，则

$$
p_1=p-at^{m-d}f\in R[t],\qquad p_1=0\ \text{或}\ \deg_t p_1<m .
$$

反复降次得 $p=qf+r$，其中 $r=0$ 或 $\deg_t r<d$。若另有这样的分解 $p=q'f+r'$ 且 $q\ne q'$，则

$$
qf+r=q'f+r'
\Longrightarrow d\le\deg_t((q-q')f)=\deg_t(r'-r)<d,
$$

矛盾。故 $R[t]/(f)$ 中每个剩余类都能唯一写成

$$
[p]=\sum_{i=0}^{d-1}r_i[t^i],\quad r_i\in R,\qquad
[t^d]=-\sum_{i=0}^{d-1}a_i[t^i].
$$

**Step 5**　反设 $1\in J$，取 $g\in I$ 使 $g(b,t)=1$。记乘以 $[g]$ 的矩阵为 $M\in R^{d\times d}$，则

$$
gt^{j-1}\equiv\sum_{i=1}^d M_{ij}t^{i-1}\pmod f .
$$

令 $[u]$ 的坐标列为 $\operatorname{adj}(M)e_1$。由[[27 矩阵算子的交换律与伴随矩阵性质|伴随矩阵恒等式]]（余子式展开在交换环 $R$ 中仍成立），

$$
\begin{aligned}
M\operatorname{adj}(M)e_1&=(\det M)e_1\\
&\Longrightarrow gu\equiv\det M\pmod f\\
&\Longrightarrow \det M=gu+fv\in I\cap R.
\end{aligned}
$$

故 $(\det M)(b)=0$。另一方面，$f(b,t)$ 仍为 $d$ 次首一多项式，故

$$
\begin{gathered}
t^{j-1}\equiv\sum_{i=1}^d M_{ij}(b)t^{i-1}\pmod{f(b,t)}
\quad(1\le j\le d)\\
\Longrightarrow M(b)=I_d\Longrightarrow (\det M)(b)=1,
\end{gathered}
$$

矛盾。

> [!note]- Remark
> 归纳假设只对 $I\cap R$ 中的元素有效，所以要同时证明 $\det M$ 不含 $t$ 且属于 $I$。前者来自矩阵条目都在 $R$ 中。后者用到了 $e_1$ 代表常数 $1$，这使矩阵等式右端恰好对应 $\det M$ 本身。

## 证明的直观思路

消去一个变量以后，先解其余变量得到 $b$。困难在于，代回去得到的几个一元方程可能互相冲突。若它们能合成常数 $1$，就把这个组合在取余空间上当成一个乘法算子。它在 $b$ 处是恒等映射，而它的行列式已经消掉末变量，按 $b$ 的选法必须为零。

## 复盘

首一性同时解决了两个问题。取余时每个系数始终留在 $R$ 内，代入 $b$ 后余式空间的维数也保持为 $d$。若直接使用含参首项系数，代入时它可能变成零。比如 $xt-1$ 在 $x=0$ 处突然变成常数，原来的次数就不能再用。

## 补充

对两个一元多项式，[[25 Sylvester 结式与最大公因式的次数|Sylvester 结式]]用带次数限制的组合消去变量，核的维数还保留公因式的次数。

## 可提炼出的技术和思想

把关于 $t$ 的相乘和取余写成有限矩阵，再取行列式，得到只含其余变量的关系。关键是用伴随矩阵把这个行列式写回原理想，才有权在归纳得到的零点处令它为零。

第一处要挑选一个使最高次项不消失的方向，可用[[引入参数避开有限个例外值|有限个多项式条件的同时避让]]。选好方向后，[[用商空间中的乘法算子消元|乘法算子消元]]保证最后的行列式属于原理想。两步分别保证代入后次数不变、消元得到的关系仍然有效。

---
[[12 Roth 消去定理与分块矩阵的相似|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[14 友矩阵的奇异值与多项式根的模|下一页]]
