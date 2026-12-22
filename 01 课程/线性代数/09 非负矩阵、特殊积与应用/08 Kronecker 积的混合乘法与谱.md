---
tags:
  - math
  - 线性代数
  - 类型/定理
顺序: 155
---

## definition

设 $A=(a_{ij})$ 为 $m\times n$ 矩阵，$B$ 为 $p\times q$ 矩阵。定义 $A\otimes B=(a_{ij}B)_{i,j}$，所得分块矩阵为 $mp\times nq$。

## proposition

乘法有意义时，

$$
(A\otimes B)(C\otimes D)=AC\otimes BD,\qquad
\operatorname{rank}(A\otimes B)=\operatorname{rank}A\,\operatorname{rank}B.
$$

若 $A,B$ 分别为 $m,p$ 阶复方阵，特征值按重数记为 $\lambda_i,\mu_j$，则 $A\otimes B$ 的特征值是全部 $\lambda_i\mu_j$。

## 证明

**Step 1**　把每个坐标改成一对下标

以 $(i,\alpha)$ 表示行号 $(i-1)p+\alpha$。乘积的一个元素为

$$
\sum_{j,\beta}a_{ij}b_{\alpha\beta}c_{jk}d_{\beta\gamma}
=\left(\sum_j a_{ij}c_{jk}\right)
 \left(\sum_\beta b_{\alpha\beta}d_{\beta\gamma}\right).
$$

于是混合乘法成立。逐项还可见 $(A\otimes B)^*=A^*\otimes B^*$，可逆方阵的积则满足 $(A\otimes B)^{-1}=A^{-1}\otimes B^{-1}$。

**Step 2**　由[[04 秩–零度定理与矩阵相抵|矩阵相抵]]取 $PAQ=J_r$，$UBV=J_s$，其中 $J_r,J_s$ 为相应尺寸的矩形秩标准形。则

$$
(P\otimes U)(A\otimes B)(Q\otimes V)=J_r\otimes J_s .
$$

两侧变换可逆，右端有 $rs$ 个一且行列互异，故秩为 $rs$。对复方阵，改取 $A=STS^{-1}$，$B=WRW^{-1}$，$T,R$ 上三角，则

$$
(S\otimes W)^{-1}(A\otimes B)(S\otimes W)=T\otimes R,\qquad
(T\otimes R)_{(i,j),(i,j)}=\lambda_i\mu_j.
$$

右端上三角，故谱如所述，且 $\det(A\otimes B)=(\det A)^p(\det B)^m$。

> [!note]- Remark
> 相抵允许输入基和输出基分别改变，可以保秩却不能保谱。读特征值时左右变换必须互逆。

## 证明的直观思路

从特征向量能立即算出 $(A\otimes B)(x\otimes y)=Ax\otimes By$。但若原矩阵没有完整的特征向量基，这个计算不足以确定每个根的重数。换成三角基便只需看对角元。

## 复盘

两组下标分别参与运算，所以转置与求逆都不交换因子的顺序。记 $e_i^{(a)}$ 为 $a$ 维空间的第 $i$ 个标准基向量，定义置换 $K_{a,b}(e_i^{(a)}\otimes e_j^{(b)})=e_j^{(b)}\otimes e_i^{(a)}$。分别交换输出和输入的两组下标，得到
$$
K_{m,p}(A\otimes B)=(B\otimes A)K_{n,q}.
$$
若两因子都是方阵，等式左右的置换相同，故 $A\otimes B$ 与 $B\otimes A$ 置换相似，一般并不相等。

## 其它视角

### 张量积的泛性质

若 $b(x,y)$ 分别对 $x\in V$、$y\in W$ 线性，如何用一个线性映射同时记录它对两个变量的作用？直接取直积并不合适。若 $b$ 对 $(x,y)\in V\times W$ 整体也线性，就会有 $b(x,y)=b(x,0)+b(0,y)=0$。

设两空间有限维，分别取基 $(e_i),(f_j)$，引入一组形式基 $e_i\otimes f_j$，以它们张成 $V\otimes W$，定义
$$
x\otimes y=\sum_{i,j}x_i y_j\,e_i\otimes f_j .
$$
对任意双线性映射 $b:V\times W\to Z$，按基定义线性映射 $\widetilde b(e_i\otimes f_j)=b(e_i,f_j)$，就有

$$
\widetilde b(x\otimes y)=\sum_{i,j}x_i y_j b(e_i,f_j)=b(x,y).
$$

所有基向量的像都已确定，所以这样的线性映射唯一。这称为**张量积的泛性质**。若换基重新构造，两边都能唯一地把 $x\otimes y$ 映到另一边相应的张量。来回复合固定全部基向量，因此两种构造自然同构。

取 $b(x,y)=Ax\otimes By$，对应线性映射在字典序基下的矩阵恰为本页的 Kronecker 积。若取 $b(x,y)=xy^T$，则 $e_i\otimes f_j$ 对应矩阵单位 $E_{ij}$。当两空间维数都至少为二时，$e_1\otimes f_1+e_2\otimes f_2$ 无法写成单个 $x\otimes y$，因为对应矩阵秩为二。这也解释了[[10 矩阵的向量化与 Sylvester 方程|按行向量化]]中两个指标的排列次序。

## 高阶/现代视角

两部分彼此独立演化时，总生成元常是 Kronecker 和 $H=A\otimes I+I\otimes B$。因两项交换，

$$
e^{tH}=e^{t(A\otimes I)}e^{t(I\otimes B)}=e^{tA}\otimes e^{tB}.
$$

所以生成元的特征值相加，演化算子的相应特征值相乘。若增加相互作用项，一般就不能这样分开。

## 可提炼出的技术和思想

若两个下标分别受不同的算子作用，可先把它们拆开。由[[矩阵单位与秩一算子|矩阵单位的逐个测试]]，$E_{ij}\otimes E_{\alpha\beta}$ 只把第 $(j,\beta)$ 个坐标送往第 $(i,\alpha)$ 个坐标。反过来，[[09 Schur 乘积定理与半正定矩阵的逐项乘积|Schur 乘积]]先让两组下标独立，再只保留形如 $(i,i)$ 的方向。

## 应用和例子

在张量积的双下标中只选取 $(i,i)$ 对应的行列，得到的主子矩阵就是[[09 Schur 乘积定理与半正定矩阵的逐项乘积|逐项乘积]]。由此能将半正定性传给逐项乘积。

将矩阵按行排成列向量后，左乘与右乘分别作用在两个下标上。[[10 矩阵的向量化与 Sylvester 方程|Sylvester 方程]]中，$AX+XB=C$ 对每个 $C$ 唯一可解的条件是 $\sigma(A)\cap\sigma(-B)=\varnothing$。因此即使 $A=B=I$，两个原谱完全重合，方程 $2X=C$ 仍有唯一解。

**长方矩阵的广义逆。** 对任意长方矩阵 $A,B$，记 $M=A\otimes B$、$G=A^+\otimes B^+$。由混合乘法，

$$
\begin{aligned}
MGM&=(AA^+A)\otimes(BB^+B)=M,\\
GMG&=(A^+AA^+)\otimes(B^+BB^+)=G,\\
MG&=(AA^+)\otimes(BB^+),\qquad GM=(A^+A)\otimes(B^+B).
\end{aligned}
$$

最后两式均为自伴矩阵，因为共轭转置逐因子作用。由[[15 Moore–Penrose 逆与最小范数最小二乘解|四个条件的唯一性]]，$M^+=G$。这里完全不要求 $A,B$ 有相同的阶数或秩。

- 若 $A,B$ 均半正定，分别酉对角化后所有乘积非负，故 $A\otimes B$ 半正定。
- 若 $n$ 阶方阵 $H$ 的元素均为 $\pm1$ 且满足 $HH'=nI_n$，则称其为 Hadamard 矩阵。取 $F=\begin{pmatrix}1&1\\1&-1\end{pmatrix}$，有 $(F\otimes H)(F\otimes H)'=2nI_{2n}$，从而可反复构造阶数翻倍的正交行组。

### 同一个映射在两类矩阵上的谱

设 $A$ 为 $n$ 阶复矩阵，$n\ge2$。$F(X)=AXA^T$ 同时保持对称矩阵空间和反对称矩阵空间，记两个限制为 $F_+,F_-$。取 $A=PTP^{-1}$，$T$ 上三角。换元 $X=PYP^T$ 在两个空间上均可逆，将 $F$ 化为 $Y\mapsto TYT^T$。

在对称空间用 $E_{ii}$ 与 $E_{ij}+E_{ji}$，在反对称空间用 $E_{ij}-E_{ji}$，其中 $i<j$。按指标和递增排列。因为 $Te_i$ 只含下标不大于 $i$ 的分量，变换后的每个基向量除原方向外只含指标和更小的项，原方向的系数为 $\lambda_i\lambda_j$，其中 $\lambda_i=t_{ii}$。故
$$
\begin{aligned}
\operatorname{tr}F_\pm&=\tfrac12\left((\operatorname{tr}A)^2\pm\operatorname{tr}(A^2)\right),\\
\det F_+&=(\det A)^{n+1},\qquad
\det F_-=(\det A)^{n-1}.
\end{aligned}
$$
因为每个指标在 $i<j$ 的乘积中出现 $n-1$ 次，对称空间还要多乘一次 $\lambda_i^2$。全程只用了三角化，不需要 $A$ 有完整的特征向量基。

### 加入转置后还能否对角化

在复矩阵空间上，$\Phi(X)=AX^TA^T$ 可对角化当且仅当 $A$ 可对角化。若 $A$ 有特征基 $u_j$，特征值为 $\lambda_j$，则 $\Phi(u_iu_j^T)=\lambda_i\lambda_j u_ju_i^T$。因而除 $u_iu_i^T$ 外，取 $i<j$ 时的 $u_iu_j^T\pm u_ju_i^T$ 即得特征基。它们确为基，因为 $X\mapsto UXU^T$ 可逆，其中 $U$ 以各 $u_j$ 为列。

反过来，若有一对 Jordan 链向量 $Au=\lambda u,\ Av=\lambda v+u$，在对称矩阵
$$
uu^T,\quad uv^T+vu^T,\quad vv^T
$$
张成的三维空间上，$\Phi$ 的矩阵为
$$
\begin{pmatrix}\lambda^2&2\lambda&1\\0&\lambda^2&\lambda\\0&0&\lambda^2\end{pmatrix}.
$$
它只有一个特征值却不是标量阵，故不可对角化。可对角化算子在不变子空间上的限制仍可对角化，因为极小多项式整除原来的无重根多项式。矛盾。

### 二元二次型上的线性代换

在二元复二次型空间上，代入 $x\mapsto Mx$ 对应于对称矩阵 $H\mapsto M^THM$。由对称空间的谱公式，若 $M$ 的特征值是 $\lambda,\mu$，则代换的特征值为 $\lambda^2,\lambda\mu,\mu^2$，其中一项即 $\det M$。上面的三维限制也表明代换可对角化恰当 $M$ 可对角化。

若 $M=J_2(\mu)$，则 $x^2,xy,y^2$ 依次变为 $(\mu x+y)^2,\ (\mu x+y)\mu y,\ \mu^2y^2$。比较系数，当 $\mu\ne0$ 时，特征空间为 $\operatorname{span}(y^2)$。当 $\mu=0$ 时，特征空间扩大为 $\operatorname{span}(xy,y^2)$。

---
[[07 三对角行列式的递推与离散正弦特征向量|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[09 Schur 乘积定理与半正定矩阵的逐项乘积|下一页]]
