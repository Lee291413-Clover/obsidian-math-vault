---
tags:
  - math
  - 线性代数
  - 类型/定理
顺序: 67
---

## 命题

对同阶 Hermite 矩阵，定义
$$
A\succeq B\quad\Longleftrightarrow\quad x^*(A-B)x\ge0\quad(\forall x).
$$
若 $A\succeq B\succ0$，则
$$
B^{-1}\succeq A^{-1}\succ0,\qquad \det A\ge\det B.
$$
行列式取等当且仅当 $A=B$。若另有 $AB=BA$，则 $A^2\succeq B^2$。

## 直观理解

$A\succeq B$ 表示每个方向上的二次型都不减。若一个方向增大，另一个方向减小，就无法比较，如 $\operatorname{diag}(2,1)$ 和 $\operatorname{diag}(1,2)$。因此这里的大小关系是偏序。

## 证明

**Step 1**　任意矩阵 $C$ 都满足
$$
x^*C^*(A-B)Cx=(Cx)^*(A-B)(Cx)\ge0.
$$
所以相合保持偏序。若 $C$ 可逆，代入其逆可得反向推论。

**Step 2**　由[[13 正定矩阵对的同时相合与广义特征值|同时相合]]，可取 $Q$ 满足 $Q^*BQ=I$，$Q^*AQ=\Lambda$ 对角。由第一步，$\Lambda\succeq I$，即各 $\lambda_i\ge1$。于是
$$
A^{-1}=Q\Lambda^{-1}Q^*\succ0,\quad
B^{-1}-A^{-1}=Q(I-\Lambda^{-1})Q^*\succeq0.
$$

$$
\frac{\det A}{\det B}=\prod_i\lambda_i\ge1.
$$
乘积为一当且仅当所有 $\lambda_i=1$，由相合可逆即得 $A=B$。

> [!note]- Remark
> 从 $Q^*AQ=\Lambda$ 解出逆矩阵得 $A^{-1}=Q\Lambda^{-1}Q^*$。一般不能写成 $Q^*A^{-1}Q=\Lambda^{-1}$，因为 $Q$ 未必酉。

**Step 3**　若 $AB=BA$，则 $B(E_\lambda(A))\subseteq E_\lambda(A)$。在每个 $E_\lambda(A)$ 上将 $B$ 的自伴限制酉对角化。取所得共同标准正交基，得

$$
a_i\ge b_i>0\Longrightarrow
A^2-B^2=U\,\operatorname{diag}\big((a_i-b_i)(a_i+b_i)\big)U^*\succeq0.
$$

## 证明的直观思路

标量的逆序律可以直接通分。矩阵也有 $B^{-1}-A^{-1}=B^{-1}(A-B)A^{-1}$，但左右的因子不同，无法从中间一项半正定判断乘积。先将 $B$ 相合化为单位矩阵，左右就能以互为伴随的方式出现。

## 复盘

相合后的逆矩阵仍由同一个可逆变换的逆来比较。平方却不同，$(Q^*AQ)^2$ 中间多了 $QQ^*$。这一步解释了为何逆序律不要求交换，而平方一般不保序。

## 其它视角

逆序律还可以直接用配方证明。对 $H\succ0$，

$$
2\operatorname{Re}(y^*x)-x^*Hx
=y^*H^{-1}y-(x-H^{-1}y)^*H(x-H^{-1}y).
$$

固定 $y$，左端关于 $x$ 的最大值为 $y^*H^{-1}y$。把 $H=B$ 换为更大的 $A$，每个 $x$ 对应的值都不增，故其最大值也不增。

## 可提炼出的技术和思想

[[相合变换与正定二次型的标准化|先将较小的正定型化为单位阵]]，再比较另一个型在各主方向上的系数。若要将结论移回原坐标，须检查所作运算怎样随相合变换而变。

## 注意

取
$$
A=\begin{pmatrix}2&1\\1&3\end{pmatrix},\qquad B=\begin{pmatrix}1&0\\0&2\end{pmatrix}.
$$
$A-B=(1,1)^T(1,1)\succeq0$，但
$$
A^2-B^2=\begin{pmatrix}4&5\\5&6\end{pmatrix},\qquad
\det(A^2-B^2)=-1<0.
$$

## 应用和例子

若 $X,Y\succ0$，取 $Q$ 使 $Q^*YQ=I$，$Q^*XQ=\operatorname{diag}(t_1,\ldots,t_n)$。展开乘积有
$$
\frac{\det(X+Y)}{\det Y}=\prod_i(1+t_i)\ge1+\prod_i t_i
=1+\frac{\det X}{\det Y}.
$$
$n\ge2$ 时，展开式中还有严格为正的中间项，因此不等式严格。

**矩阵形式的 Cauchy–Schwarz 不等式。** 设 $X\in\mathbb C^{r\times m}$ 满行秩，$Y\in\mathbb C^{m\times l}$。由 $X^*$ 单射，$XX^*$ 正定。取 $P=X^*(XX^*)^{-1}X$，则 $P=P^*=P^2$，故
$$
Y^*Y-(XY)^*(XX^*)^{-1}(XY)
=\big((I-P)Y\big)^*(I-P)Y\succeq0.
$$
等号成立当且仅当 $(I-P)Y=0$，即 $Y=X^*C$ 对某个 $C$ 成立。必要性取 $C=(XX^*)^{-1}XY$，充分性用 $PX^*=X^*$。当 $X$ 只有一行，$Y$ 只有一列时，乘回 $XX^*$ 就是通常的 Cauchy–Schwarz 不等式。

**半正定矩阵的迹界。** 若 $H\succeq0$、$K=K^*$，取 $K$ 的一组标准正交特征向量 $q_i$，特征值为 $\mu_i$。由 $q_i^*Hq_i\ge0$ 且 $\sum_i q_i^*Hq_i=\operatorname{tr}H$，有
$$
\lambda_{\min}(K)\operatorname{tr}H\le
\operatorname{tr}(HK)=\sum_i\mu_i q_i^*Hq_i
\le\lambda_{\max}(K)\operatorname{tr}H.
$$
这里不要求 $H,K$ 可交换，尽管 $HK$ 未必自伴，它的迹仍为实数。

---
[[13 正定矩阵对的同时相合与广义特征值|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[15 严格增生矩阵与 Hermite 部分|下一页]]
