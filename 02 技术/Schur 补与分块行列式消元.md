---
tags:
- math
- 类型/技术
- tool_idea
- 细讲
aliases:
- Schur 补
- 分块高斯消元
---

## 命题

设 $M = \begin{pmatrix} A & B \\ C & D \end{pmatrix}$，其中 $A\in M_p(\mathbb{F})$ 可逆，$D\in M_q(\mathbb{F})$，$B\in M_{p\times q}(\mathbb{F})$，$C\in M_{q\times p}(\mathbb{F})$。令 $S=D-CA^{-1}B$。则 $\det M=\det A\,\det S$，且 $\operatorname{rank}M=p+\operatorname{rank}S$。

## 直观理解

面对阶数较高或结构自然分块的矩阵 $M = \begin{pmatrix} A & B \\ C & D \end{pmatrix}$，直接按行或列展开行列式、求逆或判定正定性往往陷入繁琐计算。**Schur 补与分块消元**把普通的高斯消元提升到矩阵分块层面：只要左上角子块 $A$ 可逆，便可用单位分块三角阵一举消去左下与右上非对角块，把原矩阵解耦为 $A$ 与其 **Schur 补** $D - CA^{-1}B$ 的分块直和。

## proof

**Step 1**　左乘与右乘单位分块三角阵做块初等变换：

$$
\begin{pmatrix} I_p & 0 \\ -CA^{-1} & I_q \end{pmatrix}
\begin{pmatrix} A & B \\ C & D \end{pmatrix}
\begin{pmatrix} I_p & -A^{-1}B \\ 0 & I_q \end{pmatrix}
= \begin{pmatrix} A & 0 \\ 0 & D - CA^{-1}B \end{pmatrix}.
$$

右下角子块 $S := D - CA^{-1}B$ 称为 $A$ 在 $M$ 中的 **Schur 补**（记作 $M/A$）。将两侧的单位分块三角阵移到右端（其逆只需把非对角块变号），等价地得到分块 LDU 分解：

$$
\begin{pmatrix} A & B \\ C & D \end{pmatrix}
= \begin{pmatrix} I_p & 0 \\ CA^{-1} & I_q \end{pmatrix}
\begin{pmatrix} A & 0 \\ 0 & D - CA^{-1}B \end{pmatrix}
\begin{pmatrix} I_p & A^{-1}B \\ 0 & I_q \end{pmatrix}.
$$

**Step 2**　当 $D$ 可逆时，同理消去 $B$ 与 $C$，得到关于 $D$ 的 Schur 补 $M/D := A - BD^{-1}C$：

$$
\begin{pmatrix} I_p & -BD^{-1} \\ 0 & I_q \end{pmatrix}
\begin{pmatrix} A & B \\ C & D \end{pmatrix}
\begin{pmatrix} I_p & 0 \\ -D^{-1}C & I_q \end{pmatrix}
= \begin{pmatrix} A - BD^{-1}C & 0 \\ 0 & D \end{pmatrix}.
$$

左右所乘的单位分块三角阵有三个有用的性质：**行列式恒为 $1$**、**恒可逆（不改变秩）**、且在 $A=A^*$、$C = B^*$ 时互为**共轭转置（构成相合变换）**。

**Step 3**　两侧的消元矩阵均可逆且行列式为 $1$，故直接比较消元前后的行列式与秩即可。

## 证明的直观思路

分块行列式不能把四个块当成可交换的数直接相乘。先问怎样消掉左下角的 $C$，左乘因子必须是 $-CA^{-1}$，右下角于是自然变成 $D-CA^{-1}B$。再从右侧消去 $B$ 就得到分块对角阵。

## 复盘

行列式只要求消元矩阵的行列式为 $1$，秩只要求消元矩阵可逆。正定性却要求左右变换互为共轭转置。使用同一个分解时，应先辨明所研究的量在哪种变换下保持不变。

## 补充

### 四大直接推论

### 1. 分块行列式降阶与 Sylvester 行列式恒等式

对核心分解两端取行列式，因单位分块三角阵行列式为 $1$（这在几何上对应剪切变换保持体积，见[[30 可逆线性变换下的体积与积分]]），立即得到[[21 Laplace 展开定理与分块矩阵 Schur 补|Schur 降阶公式]]：

$$
\det\begin{pmatrix} A & B \\ C & D \end{pmatrix} = \det(A)\det(D - CA^{-1}B) \qquad (A\text{ 可逆}).
$$

一个经典应用是证明 **Sylvester 行列式恒等式**：对任意 $X\in M_{m\times n}(\mathbb{F})$ 与 $Y\in M_{n\times m}(\mathbb{F})$，考虑分块矩阵 $M = \begin{pmatrix} I_m & -X \\ Y & I_n \end{pmatrix}$。分别对左上块 $I_m$ 与右下块 $I_n$ 取 Schur 补，立即得出

$$
\det(I_n + YX) = \det\begin{pmatrix} I_m & -X \\ Y & I_n \end{pmatrix} = \det(I_m + XY).
$$

将 $X$ 替换为 $\lambda^{-1}X$ 并同乘 $\lambda^n$，便立得 $XY$ 与 $YX$ 的特征多项式关系 $\det(\lambda I_n - YX) = \lambda^{n-m}\det(\lambda I_m - XY)$，由此可知 $XY$ 与 $YX$ 具有完全相同的非零特征值及代数重数（参见[[17 特征多项式、对角化与 Cayley–Hamilton 定理]]）。

### 2. 秩可加公式（Guttman 公式）

左右乘可逆矩阵不改变矩阵的秩，因此当 $A$ 可逆时立即有

$$
\operatorname{rank}\begin{pmatrix} A & B \\ C & D \end{pmatrix} = \operatorname{rank}(A) + \operatorname{rank}(D - CA^{-1}B).
$$

这一恒等式常用于线性方程组相容性、块矩阵满秩判定以及低秩更新后的秩估计。

### 3. Hermite 矩阵的正定性与惯性指数（相合对角化）

若 $M = M^*$ 为 Hermite 矩阵（即 $A=A^*$，$D=D^*$，$C=B^*$）且 $A$ 可逆，令 $L = \begin{pmatrix} I_p & 0 \\ -B^* A^{-1} & I_q \end{pmatrix}$，则右端因子恰为 $L^*$，于是核心分解化为**复相合变换**：

$$
L M L^* = \begin{pmatrix} A & 0 \\ 0 & D - B^* A^{-1} B \end{pmatrix}.
$$

由[[01 Hermite 矩阵的复相合对角化与正定判据|Hermite 阵复相合不改变正负惯性指数]]，立得两条极有用的结论：

- **惯性可加性**：$M$ 的正、负惯性指数分别等于 $A$ 与 Schur 补 $D - B^*A^{-1}B$ 的正、负惯性指数之和。
- **Schur 正定判据**：$M > 0 \iff A > 0\text{ 且 } D - B^*A^{-1}B > 0$。

这一判据把二次型配方法、[[36 矩阵的 LU 三角分解|LU / Cholesky 分解]]以及正定矩阵的 Sylvester 顺序主子式判据完全贯通。

### 4. 分块求逆公式

当 $A$ 与 $S = D - CA^{-1}B$ 皆可逆时，对分块 LDU 分解两端直接取逆：

$$
\begin{aligned}
\begin{pmatrix} A & B \\ C & D \end{pmatrix}^{-1}
&= \begin{pmatrix} I_p & -A^{-1}B \\ 0 & I_q \end{pmatrix}
\begin{pmatrix} A^{-1} & 0 \\ 0 & S^{-1} \end{pmatrix}
\begin{pmatrix} I_p & 0 \\ -CA^{-1} & I_q \end{pmatrix} \\
&= \begin{pmatrix} A^{-1} + A^{-1}BS^{-1}CA^{-1} & -A^{-1}BS^{-1} \\ -S^{-1}CA^{-1} & S^{-1} \end{pmatrix}.
\end{aligned}
$$

顺带地，若 $A, D, S, M/D$ 都可逆，比较该式与按 $D$ 取 Schur 补的左上角分块，即得数值线性代数中著名的 **Sherman–Morrison–Woodbury 求逆公式**：

$$
(A - BD^{-1}C)^{-1} = A^{-1} + A^{-1}B(D - CA^{-1}B)^{-1}CA^{-1}.
$$

## 应用和例子

对同一个分块线性方程，先消去大块变量再回代，就得到[[34 矩阵的低秩更新与 Sherman–Morrison–Woodbury 公式|低秩更新的逆矩阵公式]]。小块的阶数由更新项的分解决定。

### 具体算例：秩 1 扰动与二阶正定检验

1. **秩 1 行列式**：设 $u,v\in\mathbb{C}^n$ 为列向量，在 Sylvester 恒等式中取 $m=1$、$X = v^T$、$Y = u$，直接得出

$$
\det(I_n + uv^T) = \det(1 + v^T u) = 1 + v^T u.
$$

2. **分块正定检验**：考察三阶实对称矩阵

$$
M = \begin{pmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & c \end{pmatrix} = \begin{pmatrix} A & b \\ b^T & c \end{pmatrix}, \qquad A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}, \quad b = \begin{pmatrix} 1 \\ 1 \end{pmatrix}.
$$

先检查 $A$：$\det A = 3 > 0$ 且 $a_{11}=2>0$，故 $A>0$，且 $A^{-1} = \frac{1}{3}\begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$。计算 Schur 补：

$$
S = c - b^T A^{-1} b = c - \frac{1}{3}\begin{pmatrix} 1 & 1 \end{pmatrix}\begin{pmatrix} 1 \\ 1 \end{pmatrix} = c - \frac{2}{3}.
$$

于是 $M$ 正定当且仅当 $c > \frac{2}{3}$，同时直接读出 $\det M = \det(A)\cdot S = 3c - 2$。

**练习**

若左上子块 $A$ 不可逆，但已知 $A$ 与 $C$ 可交换（$AC = CA$），为何仍有 $\det\begin{pmatrix} A & B \\ C & D \end{pmatrix} = \det(AD - CB)$？当 $A, B, C, D$ 均不可逆时该如何论证？

> [!question]- 提示
> 用扰动法把 $A$ 替换成 $A_\varepsilon = A + \varepsilon I$（$\varepsilon$ 足够小且非零），对 $A_\varepsilon$ 套用 Schur 补公式后令 $\varepsilon\to 0$。

> [!tip]- 答案
> 对充分小的非零 $\varepsilon$，$A_\varepsilon = A + \varepsilon I$ 可逆且仍与 $C$ 交换（$A_\varepsilon C = CA_\varepsilon$），从而 $CA_\varepsilon^{-1} = A_\varepsilon^{-1}C$。由 Schur 补公式：
>
> $$
> \det\begin{pmatrix} A_\varepsilon & B \\ C & D \end{pmatrix} = \det(A_\varepsilon)\det(D - CA_\varepsilon^{-1}B) = \det(A_\varepsilon)\det(D - A_\varepsilon^{-1}CB) = \det(A_\varepsilon D - CB).
> $$
>
> 两端都是关于 $\varepsilon$ 的多项式，在 $\varepsilon = 0$ 的去心邻域内恒等，由多项式连续性令 $\varepsilon\to 0$ 即得 $\det\begin{pmatrix} A & B \\ C & D \end{pmatrix} = \det(AD - CB)$。

在[[03 正定矩阵的 Cholesky 分解与 LDL 分解|Cholesky 分解]]中，消去第一列后要检查剩下的 Schur 补仍正定。在[[07 矩形矩阵乘积的非零谱与特征多项式|矩形矩阵乘积的非零谱]]中，对同一个分块矩阵分别先消去左上块和右下块，就能比较两个不同阶数的行列式。

### 正交投影后的剩余长度

在[[19 Gram 行列式与到有限维子空间的距离|Gram 行列式距离公式]]中，给线性无关组添向量 $x$ 后，矩阵形如
$$
\begin{pmatrix}A&b\\ b^*&\|x\|^2\end{pmatrix},\qquad
A=((x_i,x_j)),\quad b=((x_i,x))_{i=1}^n.
$$
先消去左上角块，再除以 $\det A$，就得到 $\|x\|^2-b^*A^{-1}b=d(x,L)^2$。这里 Schur 补恰好是去掉旧方向以后剩余部分的长度平方。

在无限域上，若 $A+tB$ 的秩始终不超过 $\operatorname{rank}A=r$，先将 $A$ 的非零块化为 $I_r$。对这个块作消元，余下的 Schur 补是关于 $t$ 的有理矩阵，必须恒为零。[[有界秩矩阵空间的矩阵束与系数比较|在零点比较它的系数]]便可依次读出 $B$ 的各块之间的约束。

- 在[[24 Cauchy 行列式与有理函数插值|Cauchy 行列式的递推]]中，消去一行一列后剩余的分式可以重新提出行因子和列因子。
- [[21 Fischer 行列式不等式与分组体积|Fischer 不等式]]把第二组向量投到第一组张成空间的正交补。第二组本已相关时，零体积不能推出两组正交。
