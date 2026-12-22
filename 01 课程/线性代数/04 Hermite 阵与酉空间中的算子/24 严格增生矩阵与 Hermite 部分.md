---
tags:
  - math
  - 线性代数
  - 类型/定理
顺序: 104
---

## definition

设 $A\in\mathbb C^{n\times n}$。若对每个 $x\ne0$ 都有 $\operatorname{Re}(x^*Ax)>0$，称 $A$ 为**严格增生矩阵**。

## proposition

以下条件等价。

1. $A$ 严格增生。
2. $A$ 的 Hermite 部分 $H=(A+A^*)/2$ 正定。
3. 存在非奇异矩阵 $P$ 和实数 $a_1,\ldots,a_n$，使
$$
P^*AP=\operatorname{diag}(1+ia_1,\ldots,1+ia_n).
$$
此时 $A$ 可逆，且每个特征值的实部都严格为正。

## 直观理解

复二次型可以同时有实部与虚部。正定 Hermite 矩阵要求非零向量上的取值都是正实数，严格增生只限制实部。例如一阶矩阵 $(1+i)$ 严格增生，却并非 Hermite 矩阵。

## 证明

**Step 1**　将 $A$ 唯一分解为两个 Hermite 矩阵的组合，
$$
A=H+iK,\qquad H=\frac{A+A^*}{2},\qquad K=\frac{A-A^*}{2i}.
$$
唯一性可由 $A^*=H-iK$ 直接解出。于是
$$
x^*Hx=\frac{x^*Ax+\overline{x^*Ax}}{2}=\operatorname{Re}(x^*Ax).
$$
这就证明了前两项等价。

**Step 2**　若 $H\succ0$，由[[19 正定矩阵对的同时相合与广义特征值|同时相合]]，存在可逆矩阵 $P$ 使
$$
P^*HP=I,\qquad P^*KP=\operatorname{diag}(a_1,\ldots,a_n).
$$
两式组合即得第三项。反之，若第三项成立，对任意非零 $x$ 写 $x=Py$，则
$$
\operatorname{Re}(x^*Ax)=\operatorname{Re}(y^*P^*APy)=\|y\|^2>0.
$$

> [!note]- Remark
> 相合以后对角元的实部都等于 $1$，这并不意味着原矩阵的特征值实部都等于 $1$。例如 $A=2I$，$P=I/\sqrt2$，则 $P^*AP=I$。因此下一步还须对 $A$ 的特征向量计算二次型。

**Step 3**　若 $Ax=\lambda x$ 且 $x\ne0$，则
$$
\operatorname{Re}\lambda=\frac{x^*Hx}{x^*x}>0.
$$
特别地，零不是特征值，故 $A$ 可逆。

## 证明的直观思路

直接研究 $A$ 的特征值，只能检验特征向量上的二次型。要比较所有方向的实部，先对二次型取共轭并求平均，这一步恰好消去反自伴部分。之后把正定的实部作为新内积，剩余的 Hermite 矩阵就能在这个内积下化简。

## 复盘

相合保留二次型的正性，相似保留谱。第三项中的 $1+ia_j$ 是相合所得矩阵的对角元，无须是 $A$ 的特征值。

## 推广

### 反自伴部分使行列式的模增大

写 $A=H+K$，其中 $H=(A+A^*)/2\succ0,\ K^*=-K$。则
$$
|\det A|\ge\det H,
$$
且取等当且仅当 $K=0$。事实上 $L=H^{-1/2}KH^{-1/2}$ 反自伴，特征值形如 $it_j$，$t_j$ 实。于是
$$
\frac{|\det A|}{\det H}=|\det(I+L)|=\prod_j\sqrt{1+t_j^2}.
$$
若等于一，则所有 $t_j=0$，由反自伴矩阵的酉对角化知 $L=0$。实矩阵情形，非零的 $it_j$ 成共轭对，故 $\det(I+L)>0$，可以去掉绝对值。

## 高阶/现代视角

**数值域。** 令 $W(A)=\{x^*Ax:\|x\|_2=1\}$。由 [[16 Rayleigh 商与 Courant–Fischer 极值原理|Rayleigh 商的极值]]，

$$
\min_{z\in W(A)}\operatorname{Re}z=\lambda_{\min}(H).
$$

严格增生等价于整个数值域位于开右半平面。谱只由特征向量提供其中的一些点。若 $\alpha=\lambda_{\min}(H)>0$，则 $\|Ax\|_2\|x\|_2\ge\operatorname{Re}(x^*Ax)\ge\alpha\|x\|_2^2$，故 $\|A^{-1}\|_2\le1/\alpha$。

### 何时可以通过改变内积取得严格增生性

设 $(x,y)_P=y^*Px$，$P=P^*\succ0$。由
$$
2\operatorname{Re}(Ax,x)_P=x^*(A^*P+PA)x
$$
和[[10 矩阵的向量化与 Sylvester 方程|Lyapunov 方程的正定解判据]]，$A$ 的特征值实部全部为正，恰好等价于存在一种内积使 $A$ 严格增生。

取
$$
A=\begin{pmatrix}1&4\\0&1\end{pmatrix},\qquad
P=\begin{pmatrix}1/2&-1\\-1&9/2\end{pmatrix}.
$$
$P$ 的顺序主子式为 $1/2,5/4$，且 $A^*P+PA=I$。令 $x'=-Ax$，$x(0)=(1,-1)^T$，则

$$
\left.\frac{d}{dt}\|x(t)\|_2^2\right|_{t=0}=4,\qquad
\frac{d}{dt}\|x(t)\|_P^2=-\|x(t)\|_2^2 .
$$

同一条轨道起初向欧氏圆的外侧运动，却始终向椭圆 $x^*Px=\text{常数}$ 的内侧运动。改变的只有测量长度的方式，轨道和特征值都没变。

## 可提炼出的技术和思想

先用 $H=(A+A^*)/2$ 取出实部，再用[[相合变换与正定二次型的标准化|正定型标准化]]把它变为单位阵。余下的虚部由一个 Hermite 矩阵表示，可以直接酉对角化。

## 注意

若预先指定欧氏内积，谱在右半平面便不够了。上例中
$$
H=\tfrac12(A+A^*)=\begin{pmatrix}1&2\\2&1\end{pmatrix},\qquad
(1,-1)H(1,-1)^T=-2 .
$$
所以只看谱无法判定指定内积下的严格增生性。

## 应用和例子

若 $H$ 正定而 $S^*=-S$，则 $H+S$ 严格增生，所以它可逆。对满足 $u'(t)=-(H+S)u(t)$ 的解，
$$
\frac{d}{dt}\|u(t)\|^2=-2u(t)^*Hu(t)\le-2\lambda_{\min}(H)\|u(t)\|^2.
$$
对 $e^{2\lambda_{\min}(H)t}\|u(t)\|^2$ 求导即知它单调不增。故 $t\ge0$ 时有 $\|u(t)\|\le e^{-\lambda_{\min}(H)t}\|u(0)\|$。

### 上半平面内的半正定矩阵束

若 $A_1,\ldots,A_m\succeq0$ 且 $\operatorname{Im}z_j>0$，则
$$
\ker\Big(\sum_j z_jA_j\Big)=\bigcap_j\ker A_j .
$$
对左侧核中的 $x$，将 $\sum_j z_j x^*A_jx=0$ 取虚部，得到 $\sum_j(\operatorname{Im}z_j)\|A_j^{1/2}x\|^2=0$。各项非负且权重严格为正，故每个 $A_jx=0$。逆向直接成立。因此只要有一组上半平面系数令行列式为零，就存在公共非零核向量，行列式对任意一组复系数都为零。

---
[[23 Löwner–Heinz 不等式与矩阵分数次幂的保序性|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[01 正规算子的基本性质与 Schur 三角化定理|下一页]]
