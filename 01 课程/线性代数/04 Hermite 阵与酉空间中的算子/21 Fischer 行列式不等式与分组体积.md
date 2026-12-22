---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
顺序: 101
---

## theorem

设 $M=\begin{pmatrix}A&B\\B^*&D\end{pmatrix}\succeq0$，其中 $A,D$ 为方阵。则
$$
0\le\det M\le\det A\det D.
$$
若两个对角块可逆，右端取等当且仅当 $B=0$。只要有一个对角块奇异，两端均为零。

## 证明

**Step 1**　限制到两组坐标上得 $A,D\succeq0$。若 $0\ne x\in\ker A$，取 $v=\binom{x}{0}$。由[[15 自伴随算子与 Hermite 矩阵的酉对角化|Hermite 谱定理]]，
$$
\|M^{1/2}v\|^2=v^*Mv=x^*Ax=0
\ \Longrightarrow\ Mv=0
\ \Longrightarrow\ \det M=0 .
$$
$D$ 奇异时同理。

**Step 2**　现在 $A,D$ 正定。取分块向量 $(-A^{-1}By,y)^T$ 代入 $M$ 的二次型，得到
$$
0\preceq S=D-B^*A^{-1}B\preceq D .
$$
由[[Schur 补与分块行列式消元|分块消元]]，$\det M=\det A\det S$。若 $S$ 奇异，则 $\det M=0<\det A\det D$。若 $S\succ0$，由[[20 Hermite 矩阵的 Loewner 偏序与逆序律|正定序下行列式的单调性]]得 $\det S\le\det D$，且
$$
\det S=\det D\iff S=D
\iff (A^{-1/2}B)^*(A^{-1/2}B)=0
\iff B=0.
$$

> [!note]- Remark　奇异块为什么要单独讨论？
> 取 $A=\operatorname{diag}(1,0)$、$B=(1,0)^T$、$D=(1)$。全矩阵是 $(1,0,1)^T$ 与自身的外积，故半正定。此时 $\det M=\det A\det D=0$，而 $B\ne0$。

## 证明的直观思路

把两组列向量并排放成 $X=(U\ V)$，取 $M=X^*X$。若 $U$ 列满秩，则 $P=U(U^*U)^{-1}U^*$ 是投到第一组张成空间的[[03 子空间正交投影矩阵与误差分解|正交投影]]，而 $S=V^*(I-P)V$。第一组已经占据的方向，对第二组能增加的体积没有贡献。除去这些方向，只会减小第二组的体积。

## 复盘

逐次分出一列，便有
$$
\det(X^*X)\le\prod_j\|x_j\|^2.
$$
这里 $X$ 可以是矩形矩阵。若没有零列，取等恰当各列两两正交。若有零列，等号自动成立。对方阵取平方根，就回到[[13 矩阵的 QR 分解|QR 分解中的 Hadamard 不等式]]。行向量版本对 $X^*$ 使用同一结论。

## 推广

对正定矩阵 $H$ 和指标集 $I,J$，令 $d(I)=\det H_{I,I}$，$d(\varnothing)=1$。则
$$
d(I\cup J)d(I\cap J)\le d(I)d(J).
$$
若交为空即原命题。否则同时重排行列，把 $K=I\cap J$ 提到最前。对 $H_{I\cup J,I\cup J}$ 消去 $K$ 得正定 Schur 补 $S$。其按 $I\setminus K,J\setminus K$ 划分的两个对角块，正好也是从 $H_{I,I},H_{J,J}$ 消去 $K$ 得到的补。故三者行列式依次为 $d(I\cup J)/d(K),d(I)/d(K),d(J)/d(K)$，用原命题并清去分母即得。对半正定 $H$ 则先用 $H+\varepsilon I$ 再令 $\varepsilon\downarrow0$。

## 其它视角

### 两组向量之间的夹角如何决定体积损失

设 $A,D$ 都正定。将两组向量分别正交归一，即对 $M$ 作分块相合变换，得到
$$
\begin{pmatrix}I&C\\ C^*&I\end{pmatrix},
\qquad C=A^{-1/2}BD^{-1/2}.
$$
取 Schur 补有 $I-C^*C\succeq0$。若 $s_j$ 为 $C$ 的全部奇异值，个数取两个对角块阶数的较小者，就有
$$
\frac{\det M}{\det A\det D}
=\det(I-C^*C)=\prod_j(1-s_j^2).
$$
把 $M$ 写成 $[X\ Y]^*[X\ Y]$，则 $XA^{-1/2}$ 与 $YD^{-1/2}$ 各有标准正交列，它们之间的内积矩阵就是 $C$。由[[10 余弦正弦分解与两个子空间的主角|两个子空间的主角]]，$s_j=\cos\theta_j$。合并后的体积与两组体积之积的比值便是 $\prod_j\sin\theta_j$。一个零角已足以使总体积消失，所有角都是直角才没有损失。

## 应用和例子

### 多个半正定增量

若 $A_j\succeq0$，置 $U=[A_1^{1/2}\ \cdots\ A_m^{1/2}]$，则由[[07 矩形矩阵乘积的非零谱与特征多项式|矩形乘积的行列式恒等式]]与分块 Fischer 不等式，
$$
\det\big(I+\sum_j A_j\big)=\det(I+UU^*)=\det(I+U^*U)\le\prod_j\det(I+A_j).
$$
右边恰为最后一个矩阵的各对角块行列式之积。因 $I+U^*U$ 正定，逐块应用取等条件，等号成立恰当所有非对角块 $A_i^{1/2}A_j^{1/2}$ 均为零，即对 $i\ne j$ 有 $A_iA_j=0$。最后一步利用半正定矩阵与其平方根有相同的核与像。

---
[[20 Hermite 矩阵的 Loewner 偏序与逆序律|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[22 Minkowski 行列式不等式与对数行列式的凹性|下一页]]
