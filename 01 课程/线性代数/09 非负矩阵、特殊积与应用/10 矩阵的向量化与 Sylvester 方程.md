---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
顺序: 157
---

## definition

按行依次排列 $X=(x_{ij})\in\mathbb C^{m\times n}$ 的元素，组成列向量
$\operatorname{vec}_r(X)=(x_{11},\ldots,x_{1n},x_{21},\ldots,x_{mn})'$。撇号仅表示转置。

## lemma

$$
\operatorname{vec}_r(AXB)=(A\otimes B')\operatorname{vec}_r(X).
$$

## theorem

若 $A,B$ 分别是 $m,n$ 阶方阵，方程 $AX+XB=C$ 对任意 $C$ 唯一可解，当且仅当 $\sigma(A)\cap\sigma(-B)=\varnothing$。

## 证明

**Step 1**　先对矩阵单位计算

记 $E_{ij}=e_i e_j'$，则 $\operatorname{vec}_r(E_{ij})=e_i\otimes e_j$。因此

$$
\operatorname{vec}_r(AE_{ij}B)
=\operatorname{vec}_r\big((Ae_i)(B'e_j)'\big)
=(Ae_i)\otimes(B'e_j).
$$

按 $X=\sum_{ij}x_{ij}E_{ij}$ 线性展开即得第一式。

> [!note]- Remark
> 按行展开时，$E_{ij}$ 的非零项在第 $(i-1)n+j$ 个位置。先检查这个位置，就能判断 Kronecker 积中谁在前、谁在后。

**Step 2**　由第一步，方程等价于 $K\operatorname{vec}_r(X)=\operatorname{vec}_r(C)$，其中 $K=A\otimes I_n+I_m\otimes B'$。取 $S^{-1}AS=T$，$U^{-1}B'U=R$ 均上三角，由[[08 Kronecker 积的混合乘法与谱|混合乘法]]，

$$
\begin{aligned}
(S\otimes U)^{-1}K(S\otimes U)&=T\otimes I_n+I_m\otimes R,\\
\det K&=\prod_{i,j}\big(\lambda_i(A)+\lambda_j(B)\big).
\end{aligned}
$$

故 $K$ 可逆当且仅当 $\sigma(A)\cap\sigma(-B)=\varnothing$。

## 证明的直观思路

若 $A,B$ 本来就是对角阵，第 $(i,j)$ 个未知量的系数就是 $\lambda_i+\mu_j$。一般情形无须强求两者可对角化。左右乘法分别作用在行列两个下标上，各自三角化，仍然能读出同一组系数。

## 复盘

采用列优先时公式会改成 $B'\otimes A$。两种排列只相差一个置换。转置来自右乘改变行向量的坐标，因此复矩阵也不能换为共轭转置。

## 补充

考察 $AX-XB=0$ 时，公共特征值只能判断是否有非零解。要数出自由参数，可以[[23 矩阵交织方程的解空间与 Jordan 链|逐对比较 Jordan 链的长度]]。

两谱相交时，向量化可以判定奇异性，[[11 Sylvester 算子的 Jordan 块与对易映射|逐对计算 Jordan 链]]则给出全部广义特征空间的维数。

若两谱重叠，[[12 Roth 消去定理与分块矩阵的相似|Roth 消去定理]]用分块相似判定给定右端是否可解，两个系数都无须可对角化。

## 推广

### 把一个因子固定在一条特征直线上

对 $A\in\mathbb C^{m\times n},\ B\in\mathbb C^{k\times p},\ X\in\mathbb C^{n\times k}$，把矩阵元按行排成一列。记 $T(X)=AXB$，则
$$
\operatorname{vec}_r(TX)=(A\otimes B^T)\operatorname{vec}_r(X).
$$
由[[08 Kronecker 积的混合乘法与谱|Kronecker 积的秩公式]]，
$$
\dim\operatorname{im}T=r(A)r(B),\qquad \dim\ker T=nk-r(A)r(B).
$$

现设 $A,B$ 均为非零方阵，阶数可以不同。上述算子可对角化当且仅当 $A,B$ 都可对角化。充分性由两组特征基给出的矩阵 $uv^T$ 可见，其中 $Au=\lambda u,\ B^Tv=\mu v$，像为 $\lambda\mu uv^T$。这些矩阵组成基，因为从矩阵单位到它们的变换是左右各乘一个可逆矩阵。

反过来，若某一因子幂零，则算子的某次幂为零，但可取 $u,v$ 使 $Au,B^Tv$ 均非零，故算子非零，不能对角化。排除这一情形后，两个因子都有非零特征值。取 $B^Tv=\mu v$，$\mu\ne0,\ v\ne0$，令 $J_v(u)=uv^T$。则
$$
TJ_v(u)=\mu J_v(Au),\qquad
T|_{\operatorname{im}J_v}=J_v(\mu A)J_v^{-1},
$$
其中 $J_v^{-1}$ 定义在像上。限制映射的极小多项式整除 $T$ 的极小多项式，故也无重根。于是 $\mu A$ 可对角化，$A$ 也可对角化。固定 $A$ 的非零特征值对应的特征向量，同理得 $B^T$ 可对角化，故 $B$ 可对角化。若允许某一因子为零，则算子恒为零，无从判断另一因子。

## 其它视角

### 用相合坐标对角化矩阵空间的算子

设 $A=P\Lambda P^{-1}$ 可对角化，$\Lambda=\operatorname{diag}(\lambda_i)$。对 $\mathcal D(X)=AX-XA^T$，令 $Y=P^{-1}XP^{-T}$，则
$$
P^{-1}\mathcal D(X)P^{-T}=\Lambda Y-Y\Lambda .
$$
这个坐标系中 $E_{ij}$ 对应特征值 $\lambda_i-\lambda_j$，故核由 $\lambda_i=\lambda_j$ 的位置张成，像由其余位置张成，两者直和为全空间。这里不需要特征值互异，但右侧是转置，坐标就应当用 $P^{-T}$。

## 高阶/现代视角

若 $A,B$ 的特征值实部均为正，可把逆算子写成积分

$$
X=\int_0^\infty e^{-tA}C e^{-tB}\,dt.
$$

Jordan 块的指数是衰减指数乘多项式，故积分绝对收敛。把被积函数记为 $F(t)$，则 $F'=-AF-FB$，从而 $AX+XB=F(0)-F(\infty)=C$。这里同时出现左右两个指数，因为两个乘法作用在不同一侧。

### Lyapunov 方程与二次型的衰减

设 $\dot x=-Ax$。希望找到一种长度，使每个非零解的长度都严格下降。若取 $V(x)=x^*Px$，其中 $P=P^*\succ0$，沿解求导便得到

$$
\frac{d}{dt}V(x(t))=-x(t)^*(A^*P+PA)x(t).
$$

对任意指定的 $Q=Q^*\succ0$，Lyapunov 方程 $A^*P+PA=Q$ 有正定解，当且仅当 $A$ 的全部特征值实部为正。这时解唯一。

**Step 1**　若对每个 $\lambda\in\sigma(A)$ 都有 $\operatorname{Re}\lambda>0$，则 $\sigma(A^*)$ 与 $\sigma(-A)$ 分离。将前面的积分公式用于 $A^*,A$，得到唯一解

$$
P=\int_0^\infty e^{-tA^*}Qe^{-tA}\,dt=P^*,\qquad
x^*Px=\int_0^\infty\|Q^{1/2}e^{-tA}x\|^2\,dt>0\quad(x\ne0).
$$

被积函数连续，在 $t=0$ 处严格为正。特别地，取 $Q=I$，$x^*Px$ 恰是从初态 $x$ 出发，整个未来的欧氏长度平方的积分。

**Step 2**　反过来，若存在正定解，取 $Av=\lambda v$，$v\ne0$，则

$$
2\operatorname{Re}\lambda\;v^*Pv=v^*Qv>0
\quad\Longrightarrow\quad\operatorname{Re}\lambda>0 .
$$

> [!note]- Remark
> 若把系统写成 $\dot x=Kx$，就要取 $A=-K$，方程变成 $K^*P+PK=-Q$。此时稳定的特征值在左半平面。[[21 状态反馈下的可稳定性与可检测性|反馈稳定化]]中出现的 $KW+WK^*$ 可通过 $P=W^{-1}$ 转为同一判据。

[[24 严格增生矩阵与 Hermite 部分|严格增生矩阵的反例]]展示了欧氏长度短时增加而 $P$ 所确定的长度始终下降的具体情形。

## 可提炼出的技术和思想

[[矩阵单位与秩一算子|只对矩阵单位验证线性恒等式]]，把左右乘法拆成两个向量的变化。若 $Au=\lambda u$，$w'B=-\lambda w'$ 且二者非零，秩一矩阵 $uw'$ 还显式给出了齐次方程的非零解。

若只问唯一性，可在向量化后的方阵上检查谱。若还想读出正性，可用[[矩阵方程的积分表示与 Lyapunov 判据|衰减矩阵的积分表示]]。例如取 $B=A^*, C=DD^*$，就能把被积函数写成 $(e^{-tA}D)(e^{-tA}D)^*$。当 $D$ 不满行秩时，每一项都奇异，积分却可能正定，关键在于所有时刻是否共享非零的核向量。

若 $AX-XB=-C$，则 $\{(Xy,y)\}$ 在 $\begin{pmatrix}A&C\\0&B\end{pmatrix}$ 下不变。把 $Xy$ 看成[[线性方程组的相容性与核内修正|给每个商空间向量同时选取的修正量]]，就能从寻找不变补空间直接写出方程，连 $C$ 前的负号也随之确定。

## 应用和例子

**对易子中零根的两种重数。** 设 $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ 是实矩阵，在全体二阶方阵上定义 $T(X)=AX-XA$。记 $\lambda_1,\lambda_2$ 为 $A$ 的两个复特征值，允许相等。取 $B=-A$，由上面的三角化可知

$$
\chi_T(t)=\prod_{i,j=1}^2(t-\lambda_i+\lambda_j)
=t^2(t^2-\Delta),\qquad
\Delta=(a-d)^2+4bc.
$$

这里用了 $(\lambda_1-\lambda_2)^2=(\operatorname{tr}A)^2-4\det A$。零根的代数重数在 $\Delta\ne0$ 时为二，在 $\Delta=0$ 时为四。

几何重数却由 $A$ 是否为纯量矩阵决定。若 $A$ 是纯量矩阵，$T=0$，核的维数为四。否则能取到 $u$ 使 $u,Au$ 无关。事实上，若每条直线都不变，对 $e_1,e_2,e_1+e_2$ 分别考察便知两个基向量的特征值相同，迫使 $A$ 为纯量矩阵。现在若 $XA=AX$，写 $Xu=su+tAu$，则

$$
XAu=AXu=(sI+tA)Au.
$$

所以 $X$ 与 $sI+tA$ 在一组基上相同。反过来这类矩阵都与 $A$ 交换，故 $\ker T=\operatorname{span}\{I,A\}$，几何重数是二。

在矩阵空间上记 $L(X)=AX$，$R(X)=XB$，则 $LR=RL$。两者在第二步的基中同时三角化，所以 $p(L,R)$ 的对角元为 $p(\lambda_i,\mu_j)$。于是
$$
\begin{aligned}
X+AXB=C\text{ 对所有 }C\text{ 唯一可解}
&\iff 1+\lambda_i\mu_j\ne0\quad(\forall i,j),\\
A^2X-2AXB+XB^2=0\text{ 有非零解}
&\iff \sigma(A)\cap\sigma(B)\ne\varnothing .
\end{aligned}
$$
第二行用的是 $p(s,t)=(s-t)^2$。

取行优先的矩阵单位基 $E_{11},E_{12},E_{21},E_{22}$，把上面的对易算子逐列写出，
$$
[T]=A\otimes I-I\otimes A^T
=\begin{pmatrix}
0&-c&b&0\\
-b&a-d&0&b\\
c&0&d-a&-c\\
0&c&-b&0
\end{pmatrix},\qquad [T](1,0,0,1)^T=0.
$$
最后一式就是 $AI-IA=0$，能同时检验两个对角位置的符号。

### 哪个非对角块可以通过相似变换消去

设 $A,B$ 均可对角化，令 $M=\begin{pmatrix}A&C\\0&B\end{pmatrix}$。取 $S=\begin{pmatrix}I&X\\0&I\end{pmatrix}$，则
$$
SMS^{-1}=\begin{pmatrix}A&C-AX+XB\\0&B\end{pmatrix}.
$$
分别选 $A,B$ 的特征基以后，方程 $AX-XB=C$ 逐项变为 $(\lambda_i-\mu_j)x_{ij}=c_{ij}$。若两谱不交，任意 $C$ 都能消掉。若有交点，可以消掉所有跨不同特征值的分量，只留下连接相同特征值的块 $C_\lambda$。把同一特征值的坐标排在一起，所余各块形如
$$
\lambda I+\begin{pmatrix}0&C_\lambda\\0&0\end{pmatrix}.
$$
括号内的矩阵平方为零，因此 $M$ 可对角化恰当所有 $C_\lambda=0$，即上述方程可解。若起初没有假设 $A,B$ 可对角化，由 $M$ 可对角化也能先推出它们分别可对角化，因为 $M$ 的无重根零化多项式同时零化两个对角块。

### 解方程与选择系数的区别

当 $A,B$ 正定时，$AX+XA=B$ 的唯一解还可直接用特征向量检验。取伴随再利用唯一性，得 $X=X^*$。若 $Xv=\lambda v$ 且 $v\ne0$，则
$$
2\lambda v^*Av=v^*Bv>0,
$$
所以 $X$ 正定。

若给定的是 Hermite 矩阵 $S$，要求选择 $A$ 使 $SA+A^*S\succ0$，唯一障碍是 $S$ 奇异。有非零核向量就能使左边二次型为零。反之取 $A=S^{-1}$ 即得 $2I$，此时 $S$ 本身不必正定。

### 有序乘积的几何和

若 $A^m=I$ 且 $S=\sum_{j=0}^{m-1}A^jB^j=0$，则
$$
0=S-ASB=I-A^mB^m=I-B^m .
$$
这说明 $B^m=I$，比只断言 $B$ 的特征值为单位根更强。消项时 $A$ 从左边乘，$B$ 从右边乘，故没有用到 $AB=BA$。

---
[[09 Schur 乘积定理与半正定矩阵的逐项乘积|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[11 Sylvester 算子的 Jordan 块与对易映射|下一页]]
