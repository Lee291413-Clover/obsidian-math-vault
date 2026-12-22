---
tags:
  - math
  - 线性代数
  - 类型/定理
顺序: 132
---

## definition

设 $A\in\mathbb C^{m\times n}$ 的秩为 $r$，定义 $\|A\|_F^2=\sum_{i,j}|a_{ij}|^2$。

## proposition

若 $U,V$ 是阶数相合的酉矩阵，则谱范数与 Frobenius 范数都在 $A\mapsto UAV$ 下不变，并且

$$
\|A\|_2\le\|A\|_F=\Big(\sum_{j=1}^r\sigma_j^2\Big)^{1/2}
\le\sqrt r\,\|A\|_2.
$$

对复方阵，还有 $\sum_j|\lambda_j|^2\le\|A\|_F^2$，等号成立当且仅当 $A$ 正规。这里按代数重数计特征值。

## 证明

**Step 1**　由迹的循环性和酉变换保长，

$$
\begin{aligned}
\|UAV\|_F^2&=\operatorname{tr}(V^*A^*AV)=\operatorname{tr}(A^*A)=\|A\|_F^2,\\
\|UAV\|_2&=\max_{\|x\|_2=1}\|AVx\|_2
=\max_{\|y\|_2=1}\|Ay\|_2=\|A\|_2 .
\end{aligned}
$$

代入奇异值分解，由[[02 诱导矩阵范数与相容性|谱范数的最大伸缩解释]]，

$$
\|A\|_2^2=\sigma_1^2\le \|A\|_F^2
=\sum_{j=1}^r\sigma_j^2\le r\sigma_1^2
\quad(r>0).
$$

$r=0$ 时各项皆为零。

**Step 2**　将方阵的 Frobenius 范数与特征值比较

由[[03 Schur 不等式与正规矩阵的判别|Schur 不等式及其取等条件]]，方阵的酉相似的上三角矩阵 $T$ 满足

$$
\|A\|_F^2-\sum_j|\lambda_j|^2=\sum_{i<j}|t_{ij}|^2\ge0.
$$

右端等于零恰好对应正规矩阵。例如 $A=\begin{pmatrix}1&c\\0&1\end{pmatrix}$ 的特征值与 $c$ 无关，漏掉的平方和却是 $|c|^2$。

> [!note]- Remark
> 改选酉三角化所用的基，严格上三角部分的各个元素可能改变，但它们的模方和由左端唯一确定。

## 证明的直观思路

一般相似变换能把矩阵化为 Jordan 形，却会改变元素模方之和。若想保留这个量，就应当限制换基方式。酉变换还允许三角化，已经足够将特征值与剩余部分分离。

## 复盘

谱范数只记录最强的一个方向。Frobenius 范数则将全部正交方向上的伸缩平方相加。若 $A\ne0$，前一个不等式取等恰在秩为一时，后一个取等恰在非零奇异值全相等时。

## 补充

由奇异值分解，$A,A^*,A^\mathsf T,\overline A$ 的非零奇异值相同，且

$$
\|A^*A\|_2=\|AA^*\|_2=\|A\|_2^2,\qquad
\|A\|_2=\max_{\|x\|_2=\|y\|_2=1}|y^*Ax|.
$$

第二式先固定 $x$。若 $Ax\ne0$，取 $y=Ax/\|Ax\|_2$ 即达 Cauchy–Schwarz 上界。

## 推广

### 只检验秩一矩阵就够了

设 $P$ 可逆。若对每个 $X$ 都有 $\|PXP^{-1}\|_F=\|X\|_F$，取 $X=uv^*$，由 $\|uv^*\|_F=\|u\|\|v\|$ 得
$$
\|Pu\|\cdot\|(P^{-1})^*v\|=\|u\|\cdot\|v\|.
$$
固定任意一个非零 $v$，得 $\|Pu\|=c\|u\|$ 对所有 $u$ 成立，$c>0$ 与 $u$ 无关。由极化，$P^*P=c^2I$，即 $P$ 是酉矩阵的正数倍。反过来，数乘因子在相似变换中抵消，故范数保持。实数域将酉改为正交即可。

## 高阶/现代视角

对 $A\ne0$，称 $\operatorname{sr}(A)=\|A\|_F^2/\|A\|_2^2$ 为**稳定秩**。每个方向的权重是其奇异值与最大奇异值之比的平方，故 $1\le\operatorname{sr}(A)\le r$。例如 $A=\operatorname{diag}(1,\varepsilon,\ldots,\varepsilon)$ 在 $0<\varepsilon<1$ 时始终满秩，而稳定秩为 $1+(n-1)\varepsilon^2$。当维数固定、$\varepsilon\downarrow0$ 时，它连续地趋向一。

若 $A_1$ 是由非零矩阵 $A$ 截断所得的首个奇异分量，利用[[09 奇异值、线性映射伴随与 SVD 分解|最佳低秩逼近的误差公式]]，便有

$$
\frac{\|A-A_1\|_F^2}{\|A\|_F^2}
=1-\frac{1}{\operatorname{sr}(A)}.
$$

所以稳定秩接近一，恰好说明只保留一个方向就能解释几乎全部平方和。若在上例中改取 $\varepsilon=1/\sqrt{n-1}$ 且 $n>2$，每个小奇异值都随维数增大而趋于零，总损失却始终占一半。

## 可提炼出的技术和思想

两个范数界的等号条件都能通过[[保留非负余项与取等条件|保留非负余项]]看清。对 $r\ge1$，

$$
\|A\|_F^2-\|A\|_2^2=\sum_{j=2}^r\sigma_j^2,\qquad
r\|A\|_2^2-\|A\|_F^2=\sum_{j=1}^r(\sigma_1^2-\sigma_j^2).
$$

前一项测量第一方向以外的总能量，后一项测量各非零奇异值与最大值的差异。

## 应用和例子

逐列估计 $\|ABe_j\|_2$，再对伴随矩阵重复一次，得到

$$
\|AB\|_F^2\le\|A\|_2^2\sum_j\|Be_j\|_2^2,\qquad
\|AB\|_F\le\min(\|A\|_2\|B\|_F,\|A\|_F\|B\|_2).
$$

由此也可知 Frobenius 范数具有次乘性。逐项最大值 $M(A)=\max|a_{ij}|$ 没有这种性质，取二阶全一矩阵便有 $M(A^2)=2$。若改取 $N(A)=\sqrt{mn}\,M(A)$，对 $m\times n$ 与 $n\times k$ 的矩阵，$M(AB)\le nM(A)M(B)$，故 $N(AB)\le N(A)N(B)$。

最后，由 $A^*A$ 的最大特征值为 $\|A\|_2^2$，而每个特征值的模不超过最大行和，

$$
\|A\|_2^2\le\|A^*A\|_\infty
\le\|A\|_1\|A\|_\infty.
$$

把前面的缩放因子换成 $\max(m,n)$ 仍然次乘。事实上 $\max(m,n)\max(n,k)\ge n\max(m,k)$，分别考虑 $m\ge k$ 和 $k\ge m$ 即可。

### 用一个迹等式检验自伴性

将要证明为零的 $A-A^*$ 代入 Frobenius 范数，展开得
$$
\|A-A^*\|_F^2=2\|A\|_F^2-2\operatorname{Re}\operatorname{tr}(A^2).
$$
因此只要 $\operatorname{Re}\operatorname{tr}(A^2)=\operatorname{tr}(A^*A)$，就有 $A=A^*$。条件 $A^2=A^*A$ 与 $A^2=AA^*$ 都能推出这个迹等式。单从 $A(A-A^*)=0$ 一类乘积等式消因子需要可逆性，平方范数没有这个限制。

### 奇异值给出的谱环带

若 $Ax=\lambda x$，$\|x\|=1$，则由奇异值分解 $\sigma_{\min}(A)\le\|Ax\|=|\lambda|\le\sigma_{\max}(A)$。特别地，给对角阵 $\operatorname{diag}(a_i)$ 的左边或右边乘任意酉矩阵，所有特征值仍在 $\min_i|a_i|\le |z|\le\max_i|a_i|$ 的环带内。这里保留的是最小、最大伸缩率，各个特征值的模却可能变化。

### 将迹配给像空间的投影

令 $P$ 为到 $\operatorname{im}A$ 的正交投影，则 $PA=A$。用 Frobenius 内积的 Cauchy 不等式，
$$
|\operatorname{tr}A|^2=|\operatorname{tr}(P^*A)|^2
\le\|P\|_F^2\|A\|_F^2=r(A)\|A\|_F^2 .
$$
当 $A\ne0$ 时，取等当且仅当 $A$ 为这个正交投影的标量倍。零矩阵也取等。

例如 $k$ 阶实矩阵 $M$ 对角元全正，且 $(\operatorname{tr}M)^2>(k-1)\|M\|_F^2$，则 $\det M>0$。把所有非对角元同时乘以 $t\in[0,1]$，迹不变，Frobenius 范数不增。于是全程秩都大于 $k-1$，行列式不经过零。$t=0$ 时符号为正，故 $t=1$ 也为正。

另取任意 $j$ 阶主块 $H$，将其余 $k-j$ 个对角元排成向量 $d$。若 $(\operatorname{tr}H)^2\le(j-1)\|H\|_F^2$，则
$$
\begin{aligned}
\operatorname{tr}M
&\le\sqrt{j-1}\,\|H\|_F+\sqrt{k-j}\,\|d\|_2\\
&\le\sqrt{k-1}\,(\|H\|_F^2+\|d\|_2^2)^{1/2}
\le\sqrt{k-1}\,\|M\|_F,
\end{aligned}
$$
与假设矛盾。故每个主块都满足相应阶数的严格迹界，其行列式均为正。

### 固定一个特征值后分配其余的和

若 $A$ 为 $n\ge2$ 阶实对称矩阵，取绝对值最大的特征值 $\lambda$，记其余特征值之和为 $s$。则
$$
\begin{aligned}
\|A\|_F^2+\frac{(\operatorname{tr}A)^2}{n-1}
&\ge\lambda^2+\frac{s^2+(\lambda+s)^2}{n-1}\\
&=\frac{2n-1}{2n-2}\lambda^2+\frac{2(s+\lambda/2)^2}{n-1}.
\end{aligned}
$$
第一步是对其余 $n-1$ 个特征值用 Cauchy 不等式。因 $\lambda^2=\|A\|_2^2$，可将右端下界写成 $\frac{2n-1}{2n-2}\|Av\|^2/\|v\|^2$，其中 $v\ne0$。当其余特征值全为 $-\lambda/(2n-2)$ 且 $v$ 取在 $\lambda$ 的特征方向时取等，故常数不能提高。

对任意非零实矩阵 $V\in\mathbb R^{n\times m}$，逐列使用 $\|Av_j\|^2\le\lambda^2\|v_j\|^2$ 再求和，得到同一下界 $\frac{2n-1}{2n-2}\|AV\|_F^2/\|V\|_F^2$。只取一列非零便能达到原来的等号。

---
[[02 诱导矩阵范数与相容性|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[04 Gelfand 公式与矩阵幂的增长率|下一页]]
