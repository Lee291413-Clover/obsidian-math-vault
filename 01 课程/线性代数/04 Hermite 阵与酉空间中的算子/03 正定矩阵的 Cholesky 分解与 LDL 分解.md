---
tags:
  - math
  - 线性代数
  - 类型/定理
顺序: 56
---

## 命题

设 $A=A^*\in\mathbb C^{n\times n}$。$A$ 正定当且仅当它可以写成
$$
A=GG^*,
$$
其中 $G$ 是对角元为正实数的下三角阵。此时 $G$ 唯一。等价地，有唯一分解
$$
A=LDL^*,
$$
其中 $L$ 是单位下三角阵，$D$ 是对角元全正的对角阵。

## 证明

**Step 1**　若 $A=GG^*$，由于 $G$ 的对角元非零，故 $G^*$ 可逆。对 $x\ne0$ 有
$$
x^*Ax=\|G^*x\|^2>0.
$$

**Step 2**　反过来，设 $A\succ0$。一阶时取 $g_{11}=\sqrt{a_{11}}$。对 $n>1$ 作分块
$$
A=\begin{pmatrix}a&b^*\\ b&C\end{pmatrix}.
$$
因 $a=e_1^*Ae_1>0$，对 $y\ne0$ 取 $x=\binom{-a^{-1}b^*y}{y}$，则
$$
0<x^*Ax=y^*(C-a^{-1}bb^*)y.
$$
于是可归纳地将[[12 Laplace 展开定理与分块矩阵 Schur 补|Schur 补]]写成 $C-a^{-1}bb^*=HH^*$。令
$$
G=\begin{pmatrix}
\sqrt a&0\\ b/\sqrt a&H
\end{pmatrix},
\qquad GG^*=A.
$$

> [!note]- Remark
> 为什么第一坐标要取 $-a^{-1}b^*y$？固定 $y$，把含 $t$ 的项配方就能看清它的作用。
>
> $$
> \binom{t}{y}^{\!*}A\binom{t}{y}
> =a|t+a^{-1}b^*y|^2+y^*(C-a^{-1}bb^*)y.
> $$
>
> 第一项恰在这个 $t$ 处为零。因此 Schur 补的二次型等于原二次型沿第一坐标的最小值。

**Step 3**　由第一列及右下块依次得

$$
g_{11}=\sqrt a,\qquad G_{2:n,1}=b/\sqrt a,\qquad HH^*=C-a^{-1}bb^* .
$$

归纳得 $H$ 唯一。取 $D=\operatorname{diag}(g_{11}^2,\ldots,g_{nn}^2)$，则

$$
L=GD^{-1/2},\qquad GG^*=LDL^*,\qquad G=LD^{1/2}.
$$

两种分解互相唯一确定。

## 证明的直观思路

先在二次型中对第一个变量配方，
$$
x^*Ax=a|x_1+a^{-1}b^*y|^2+y^*(C-a^{-1}bb^*)y.
$$
让第一个平方恰好消失，就知道余下的二次型必须正定。这一步解释了为什么每次消元都能继续，且每次开方都取到正数。

## 复盘

若只想解 $Ax=b$，可用 $LDL^*$ 依次解两个三角方程和一个对角方程。从第 $j$ 列的对角元开始，递推式为
$$
\begin{aligned}
d_j&=a_{jj}-\sum_{k<j}d_k|\ell_{jk}|^2,\\
\ell_{ij}&=\frac{a_{ij}-\sum_{k<j}d_k\ell_{ik}\overline{\ell_{jk}}}{d_j},\qquad i>j.
\end{aligned}
$$
这是[[21 矩阵的 LU 三角分解|三角消元]]中利用自伴性的情形。由左上 $j$ 阶主块立即得到 $\Delta_j=d_1\cdots d_j$，所以 $d_j=\Delta_j/\Delta_{j-1}$，约定 $\Delta_0=1$。

## 可提炼出的技术和思想

[[Schur 补与分块行列式消元|消去一个变量后保留正定性]]，便能对阶数归纳。由 $A=LDL^*$ 还可读出 $d_k=\det A_{1:k,1:k}/\det A_{1:k-1,1:k-1}$，其中空行列式取一。

遇到 $1/(i+j-1)$ 这样的条目，可先想办法把两个下标拆开。文末 Hilbert 矩阵的[[Gram 表示与半正定性|Gram 表示]]把正定性化为一个非零多项式的平方积分严格为正，因此每一步主元都能继续开方。

## 注意

正对角条件不可直接改成非负后仍保留唯一性。对 $A=\operatorname{diag}(0,1)$，取
$$
G_t=\begin{pmatrix}0&0\\ \sin t&\cos t\end{pmatrix},
\qquad 0\le t\le\pi/2.
$$
则 $G_tG_t^*=A$。第一步的主元为零，便不能从第一列恢复其下方的元素。

## 应用和例子

Hilbert 矩阵 $H=(1/(i+j-1))_{i,j=1}^n$ 是 $1,t,\ldots,t^{n-1}$ 在 $[0,1]$ 上的 Gram 矩阵。若 $c\ne0$，则
$$
c^*Hc=\int_0^1\left|\sum_{j=1}^n c_jt^{j-1}\right|^2\,dt>0,
$$
因为非零多项式在某个小区间上模有正下界。故上述分解对任意阶的 $H$ 都成立。以三阶为例，
$$
H=
\begin{pmatrix}1&0&0\\1/2&1&0\\1/3&1&1\end{pmatrix}
\operatorname{diag}(1,1/12,1/180)
\begin{pmatrix}1&1/2&1/3\\0&1&1\\0&0&1\end{pmatrix}.
$$

**由三阶递推到四阶。** 对 $H_4=(1/(i+j-1))_{i,j=1}^4$，记上式前两个因子为 $L_3,D_3$，只需求出新增的一行和最后的主元。由
$$
L_3 D_3 z=(1/4,1/5,1/6)^T,\qquad
z=(1/4,9/10,3/2)^T,\qquad
\frac17-z^TD_3z=\frac1{2800},
$$
得到
$$
L_4=\begin{pmatrix}L_3&0\\z^T&1\end{pmatrix},\qquad
D_4=\operatorname{diag}\left(1,\frac1{12},\frac1{180},\frac1{2800}\right).
$$
于是 $H_4=L_4D_4L_4^T=G_4G_4^T$，其中 $G_4=L_4D_4^{1/2}$。

---
[[02 酉空间、内积矩阵与正交补分解|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[04 伴随算子与不变子空间的正交对偶|下一页]]
