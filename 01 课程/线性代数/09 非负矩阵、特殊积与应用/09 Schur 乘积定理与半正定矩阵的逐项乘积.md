---
tags:
  - math
  - 线性代数
  - 类型/定理
顺序: 156
---

## definition

对同阶方阵定义 $(A\circ B)_{ij}=a_{ij}b_{ij}$。

## theorem

若 $A,B$ 为半正定 Hermite 矩阵，则 $A\circ B$ 半正定。进一步，若 $A$ 半正定且所有对角元严格为正，$B$ 正定，则 $A\circ B$ 正定。

## 证明

**Step 1**　找出逐项乘积所在的子矩阵

令 $Ue_i=e_i\otimes e_i$，则 $U^*U=I$。由[[08 Kronecker 积的混合乘法与谱|Kronecker 积的谱与双下标表示]]，

$$
(A\otimes B)^*=A\otimes B,\qquad
\lambda_i(A)\lambda_j(B)\ge0
\Longrightarrow A\otimes B\succeq0 .
$$

于是

$$
e_i^*U^*(A\otimes B)Ue_j=a_{ij}b_{ij},\qquad
x^*(A\circ B)x=(Ux)^*(A\otimes B)(Ux)\ge0.
$$

同一表示还说明 $\operatorname{rank}(A\circ B)\le\operatorname{rank}A\,\operatorname{rank}B$。

> [!note]- Remark
> $U$ 只选出编号为 $(1,1),\dots,(n,n)$ 的坐标。左右同时取这组坐标，得到的是主子矩阵，所以原二次型可以直接限制到这个子空间。

**Step 2**　保留严格的下界

若 $b=\lambda_{\min}(B)>0$，则 $B-bI$ 半正定。由第一步，对 $x\ne0$，

$$
x^*(A\circ B)x\ge b\,x^*(A\circ I)x
=b\sum_i a_{ii}|x_i|^2>0.
$$

## 证明的直观思路

矩阵的元素可正可负，逐项相乘后直接检查二次型几乎看不出符号。若暂时允许两个下标独立变化，所有可能的乘积都出现在 $A\otimes B$ 中。最后仅保留行号、列号各自成对相同的位置即可。

## 复盘

上面的限制保留了二次型的非负性，也留下了正定性缺失的准确原因。若 $a_{ii}=0$，则在 $e_i$ 上二次型已为零。反过来，$A$ 自身可以奇异，例如全一矩阵与 $B$ 逐项相乘恰为 $B$。

## 推广

若 $A,B$ 仅逐项非负，压缩到主子矩阵后再补零，由[[01 非负矩阵的谱半径与 Perron 定理|非负矩阵谱半径的单调性]]得
$$
\rho(A\circ B)\le\rho(A\otimes B)=\rho(A)\rho(B).
$$
这里没有要求它们对称，依据也从二次型变成了逐项大小关系。

## 其它视角

若 $A=X^*X$，$B=Y^*Y$，记 $x_i,y_i$ 为两矩阵因子的第 $i$ 列，则

$$
a_{ij}b_{ij}=(x_i^*x_j)(y_i^*y_j)
=(x_i\otimes y_i)^*(x_j\otimes y_j).
$$

令 $z_i=x_i\otimes y_i$。按第一变量线性的约定，$z_i^*z_j=(\bar z_i,\bar z_j)$，所以逐项乘积是向量组 $(\bar z_i)$ 的[[Gram 表示与半正定性|Gram 矩阵]]。这也说明两个半正定核逐点相乘仍是半正定核，只需在任意有限组样本点上应用这个等式。

例如 $K(s,t)=1+st$ 的平方仍是半正定核，因为 $(1,s)\otimes(1,s)=(1,s,s,s^2)$。中间两项完全相同，把它们改用一个坐标 $\sqrt2\,s$ 表示，内积仍保持不变。[[12 Gram 矩阵、向量组的等距判别与对称正交化|再生核的构造]]说明怎样从这些有限样本的 Gram 矩阵恢复整个函数空间。

## 可提炼出的技术和思想

把约束暂时放开，让两个下标独立变化，就能利用较大空间上的正性。再沿 $Ue_i=e_i\otimes e_i$ 压缩回来。若 $G=X^*X$，则 $U^*GU=(XU)^*(XU)$，所以这一做法适用于任意压缩，见[[Gram 表示与半正定性|Gram 表示]]。

## 应用和例子

**正定矩阵与逆矩阵的逐项乘积。** 设 $A\succ0$，令 $T=A\otimes A^{-1}$。对 $T$ 的每个特征值 $\lambda>0$ 有 $\lambda+\lambda^{-1}\ge2$，所以 $T+T^{-1}\succeq2I$。将两项同时限制到 $e_i\otimes e_i$ 张成的子空间，它们都变为 $A\circ A^{-1}$，故 $A\circ A^{-1}\succeq I$。

进一步，若 $B\succeq0$，令 $c=\lambda_{\min}(A^{1/2}BA^{1/2})$。由 $B\succeq cA^{-1}$ 及逐项乘积的保序性，

$$
A\circ B\succeq c(A\circ A^{-1})\succeq cI .
$$

这里 $c$ 也是 $AB$ 的最小特征值，因为两个矩阵相似。若 $A$ 奇异且半正定，$AB$ 必有零特征值，其他非零特征值与 $A^{1/2}BA^{1/2}$ 相同，此时相应的下界就是零。

**Fan 积。** 对两个非奇异 $M$ 矩阵 $A,B$，定义 $C=A\star B$，其中 $c_{ii}=a_{ii}b_{ii}$，$c_{ij}=-a_{ij}b_{ij}$（$i\ne j$）。例如两个 $\begin{pmatrix}2&-1\\-1&2\end{pmatrix}$ 的 Fan 积为 $\begin{pmatrix}4&-1\\-1&4\end{pmatrix}$。由[[05 单调矩阵、非奇异 M 矩阵与比较原理|逆的非负性]]，$u=A^{-1}\mathbf1$、$v=B^{-1}\mathbf1$ 严格为正。令 $w_i=u_i v_i$，则

$$
\sum_{j\ne i}|c_{ij}|w_j
\le\left(\sum_{j\ne i}|a_{ij}|u_j\right)
\left(\sum_{j\ne i}|b_{ij}|v_j\right)
<a_{ii}b_{ii}w_i.
$$

由[[对角缩放与加权范数|加权行和估计]]，将 $C$ 的各行除以相应对角元后，非对角部分取绝对值所得矩阵谱半径小于一。因此 $C$ 仍是非奇异 $M$ 矩阵。

---
[[08 Kronecker 积的混合乘法与谱|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[10 矩阵的向量化与 Sylvester 方程|下一页]]
