---
tags:
  - math
  - 线性代数
  - 类型/定理
顺序: 148
---

## definition

本节 $A\ge0$ 表示每个元素都非负，$A>0$ 表示每个元素都严格为正。它们与二次型意义的半正定、正定不同。例如 $\begin{pmatrix}1&2\\2&1\end{pmatrix}$ 逐项为正，却有特征值 $-1$。

## theorem

若 $A\ge0$ 是实方阵，则 $\rho(A)$ 是特征值，且有非零非负特征向量。若 $A>0$，则 $\rho(A)>0$，对应的左、右特征向量可取为严格正向量，$\rho(A)$ 是单根，其他特征值的模都严格小于它。

## 证明

**Step 1**　若 $|C|\le B$（逐项取模），由[[04 Gelfand 公式与矩阵幂的增长率|谱半径公式]]，

$$
|C^k|\le|C|^k\le B^k
\Longrightarrow \|C^k\|_\infty\le\||C|^k\|_\infty\le\|B^k\|_\infty
\Longrightarrow \rho(C)\le\rho(|C|)\le\rho(B).
$$

以下先设 $A>0$。由 $0\le a_{11}E_{11}\le A$，得 $r=\rho(A)\ge a_{11}>0$。

**Step 2**　取 $Az=\lambda z$，$z\ne0$，$|\lambda|=r$。记 $u=|z|$，则 $w=Au-ru\ge0$。若 $w\ne0$，则 $Aw>0$，$y=Au>0$。令 $\varepsilon=\min_i(Aw)_i/y_i>0$，有

$$
Ay=ry+Aw\ge(r+\varepsilon)y
\Longrightarrow A^ky\ge(r+\varepsilon)^ky
\Longrightarrow \|A^k\|_\infty^{1/k}\ge r+\varepsilon,
$$

与第一步的极限矛盾。故 $Au=ru$，$u>0$。每行均有

$$
\left|\sum_j a_{ij}z_j\right|=\sum_j a_{ij}|z_j|
\Longrightarrow z=e^{i\theta}u
\Longrightarrow\lambda=r .
$$

> [!note]- Remark
> 每个系数都正，每个 $z_j$ 都非零，所以一行取等就迫使所有 $z_j$ 同相。若允许零元，同一行可能只看见部分分量，便不能这样排除周期振荡。

**Step 3**　若 $Av=rv$ 且 $v$ 实，令 $c=\max_i v_i/u_i$，$h=cu-v$。则

$$
h\ge0,\quad h_{i_0}=0,\quad Ah=rh
\quad\Longrightarrow\quad h=0
$$

（否则 $Ah>0$）。对实部、虚部分别应用此式，得 $\ker(A-rI)=\mathbb C u$。对 $A'$ 同理取 $l>0$，$l'A=rl'$。若存在长度至少为二的 Jordan 链，适当缩放得

$$
(A-rI)b=u\quad\Longrightarrow\quad
0=l'(A-rI)b=l'u>0,
$$

矛盾，故 $r$ 是单根。

> [!note]- Remark
> 证明特征空间只有一维，还不能排除一个长 Jordan 块。例如 $J=\begin{pmatrix}1&1\\0&1\end{pmatrix}$ 的右、左特征向量为 $e_1,e_2$，两者正交，且 $(J-I)e_2=e_1$。正矩阵的关键区别在于 $l'u>0$，所以 $u$ 不可能再是 $(A-rI)b$。

**Step 4**　一般 $A\ge0$ 时，令 $A_k=A+k^{-1}\mathbf1\mathbf1'$，取 $A_ku_k=\rho(A_k)u_k$，$u_k>0$，$\|u_k\|_2=1$。由单调性及紧性，

$$
\rho(A_k)\downarrow s\ge\rho(A),\qquad
u_{k_j}\to u\ge0,\quad\|u\|_2=1 .
$$

取极限得 $Au=su$，故 $s\le\rho(A)$，从而 $s=\rho(A)$。

## 证明的直观思路

最大模的特征值可能原本带有复相位。逐项取模以后只能得到不等式，关键是严格的不等式会造成什么后果。正矩阵再作用一次，就能将一个坐标上的严格增量传到每个坐标。这将使幂的增长率超过谱半径，所以一开始就不能有任何损失。

## 复盘

右特征向量决定长期保留的方向，左特征向量决定初值沿该方向的系数。对 $A>0$，由[[01 矩阵幂的极限与不变子空间上的投影|幂极限判据]]，极限 $P=\lim_k(A/r)^k$ 存在且像为 $\operatorname{span}(u)$。再由 $l'P=l'$ 得

$$
P=\frac{ul'}{l'u}.
$$

## 补充

### 非负矩阵行列和的界

设 $A\ge0$，取 $0\ne l\ge0$ 满足 $l^TA=\rho(A)l^T$，记行和为 $r_i$。用全一向量右乘就有
$$
\rho(A)=\frac{\sum_i l_ir_i}{\sum_i l_i}.
$$
故最小、最大行和分别给出下界与上界。对转置同理得到列和界。若 $A$ 不可约，所有权都严格为正，任一端取等迫使相应的和全部相等。可约时如 $\operatorname{diag}(1,2)$，最大行和等于谱半径，两个行和却不同。

## 高阶/现代视角

### 正锥上的方向与归一化迭代

在 $\mathbb R^n$ 的非负锥 $\{x:x_i\ge0\}$ 内，若只问各分量的比例，可以把 $x$ 与 $cx$（$c>0$）看成同一条射线。每条非零射线与单形 $\Delta=\{x\ge0:\mathbf1^Tx=1\}$ 恰好交于一点。这就是用单形表示方向的射影视角。

设 $A>0$。映射 $F(x)=Ax/(\mathbf1^TAx)$ 把 $\Delta$ 映入它的相对内部 $\{x\in\Delta:x_i>0\ (\forall i)\}$，且

$$
F(x)=x\iff Ax=(\mathbf1^TAx)x .
$$

用正左特征向量 $l$ 左乘便知 $\mathbf1^TAx=\rho(A)$。因此正特征方向的唯一性等价于归一化映射只有一个不动点。进一步，由前面的幂极限，

$$
F^k(x)=\frac{A^k x}{\mathbf1^TA^k x}
\longrightarrow\frac{u}{\mathbf1^Tu}\qquad(x\in\Delta),
$$

因为 $l^Tx>0$。即使总量指数增长，每一步归一化后仍能看见比例收敛。

例如 $A=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ 时，$x=(p,1-p)^T$ 的第一分量按 $p\mapsto(1+p)/3$ 迭代，每步与 $1/2$ 的偏差缩小为原来的三分之一。换成交换矩阵，迭代变为 $p\mapsto1-p$，唯一不动点仍为 $1/2$，其余初态却来回振荡。[[04 本原矩阵、随机矩阵与平稳分布|本原性与平稳分布]]区分了不动点唯一和迭代收敛这两个问题。

## 可提炼出的技术和思想

[[非负矩阵的逐项比较与谱半径界|正向量比较]]把局部的严格增量传播到全部分量，再用幂增长排除它。证明代数单重时改用[[左右特征向量的配对|左特征向量]]，将可能的 Jordan 链与非零配对直接对照。

## 应用和例子

### 实矩阵的平方不可能逐项严格为负

若实矩阵 $A$ 的平方每个元素都负，则 $B=-A^2>0$。取其正特征向量 $u$，$Bu=ru$，$r>0$。因 $A$ 与 $B$ 交换，$Au$ 仍属于对应的一维实特征空间，故 $Au=cu$，$c\in\mathbb R$。于是 $ru=-A^2u=-c^2u$，矛盾。

---
[[09 矩阵余弦与含零频率的二阶线性系统|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[02 不可约非负矩阵与 Perron–Frobenius 定理|下一页]]
