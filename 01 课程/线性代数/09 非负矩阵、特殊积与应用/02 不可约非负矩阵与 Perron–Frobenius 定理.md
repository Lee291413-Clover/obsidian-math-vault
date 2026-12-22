---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
顺序: 149
---

## definition

设 $A\ge0$ 是 $n$ 阶实方阵，$n\ge2$。对 $a_{ij}>0$ 画有向边 $j\to i$。若任意两点之间都有有向路径，则称 $A$ **不可约**。

## lemma

这等价于不能通过行列同时重排使 $A$ 成为含两个非空对角块的分块上三角阵，也等价于

$$
(I+A)^{n-1}>0.
$$

## theorem

此时 $r=\rho(A)>0$ 是单特征值，左右特征向量均可取为正。对任意 $x>0$，

$$
\min_i\frac{(Ax)_i}{x_i}\le r\le\max_i\frac{(Ax)_i}{x_i}.
$$

除非 $x$ 是特征向量，两端均为严格不等式。

## 证明

**Step 1**　按 $j\to i$ 的方向记边权为 $a_{ij}$。矩阵乘法给出

$$
(A^k)_{ij}=\sum_{i_0=j,\,i_k=i}\prod_{\nu=1}^k a_{i_\nu i_{\nu-1}}\ge0 .
$$

删去回路后路径长度不超过 $n-1$，故

$$
j\text{ 可达 }i
\iff \exists\,0\le k<n,\ (A^k)_{ij}>0
\iff \left[\sum_{k=0}^{n-1}\binom{n-1}{k}A^k\right]_{ij}>0.
$$

若可达集 $S$ 非空且非全体，则 $A_{S^c,S}=0$，先排 $S$ 即得分块上三角形。反之该零块阻断了 $S$ 到 $S^c$ 的路径。

> [!note]- Remark
> 为什么在 $A$ 上加 $I$？对于 $A=\begin{pmatrix}0&1\\1&0\end{pmatrix}$，两个点互相可达，但奇数步只能换点，偶数步只能回到原点，没有任何次幂逐项为正。$I$ 允许原地停一步，于是任意短路径都可补到同一长度 $n-1$。

**Step 2**　令 $B=(I+A)^{n-1}>0$。由[[01 非负矩阵的谱半径与 Perron 定理|Perron 定理]]，取 $Au=ru$，$0\ne u\ge0$。则

$$
(1+r)^{n-1}u=Bu>0\quad\Longrightarrow\quad u>0.
$$

因任意两点之间都有有向路径，且 $n\ge2$，每个顶点都有入边。对任一 $i$，取 $j$ 使 $a_{ij}>0$，则

$$
(Au)_i\ge a_{ij}u_j>0
\Longrightarrow r=\frac{(Au)_i}{u_i}>0.
$$

同理取 $l>0$，$l'A=rl'$。将 $A$ 三角化，由 $|1+\lambda|\le1+r$ 得

$$
\rho(B)=(1+r)^{n-1},\qquad
1\le m_A(r)\le m_B\big((1+r)^{n-1}\big)=1 ,
$$

这里 $m_A(r)$ 表示代数重数，末式用到 $B>0$。

> [!note]- Remark
> 多项式代入三角矩阵不会删去任何对角位置。不同的特征值可能被映到同一点，因此这里先写重数不等式。

**Step 3**　任取 $x>0$。令 $w_i=l_ix_i/(l'x)>0$，则

$$
\sum_i w_i=1,\qquad
\min_i\frac{(Ax)_i}{x_i}\le
r=\frac{l'Ax}{l'x}=\sum_iw_i\frac{(Ax)_i}{x_i}
\le\max_i\frac{(Ax)_i}{x_i}.
$$

任一端取等当且仅当所有比值相同，即 $Ax=rx$。

## 证明的直观思路

不可约只能保证路径存在，不能保证所有路径长度相同。给每个点添一条可停留一步的自环，才可以把不同长度的路径都补到 $n-1$ 步。这正是将 $A$ 换为 $I+A$ 的原因。

## 复盘

取 $x=\mathbf1$ 即得行和上下界。若 $B\ge A$ 且至少有一个元素严格增大，$B$ 仍不可约。用 $B$ 的正左特征向量 $w$ 和 $A$ 的正右特征向量 $u$，有
$$
(\rho(B)-\rho(A))w'u=w'(B-A)u>0.
$$

## 补充

左右正特征向量还能判定[[03 谱半径比较的取等条件与非负矩阵的外周谱|谱半径比较何时取等]]，并给出全部外周特征值的角度。

### 从几何重数一到代数重数一

若已知 $r$ 的几何重数为一且有左右正特征向量 $l,u$，令 $M=rI-A$。因秩为 $n-1$，$\operatorname{adj}M\ne0$。由 $M\operatorname{adj}M=\operatorname{adj}M\,M=0$，每列在 $\mathbb R u$ 内，每行在 $\mathbb R l^T$ 内，所以 $\operatorname{adj}M=c u l^T$，$c\ne0$。由[[07 矩阵微分、迹与行列式的导数|行列式在奇异点的导数]]，
$$
\left.\frac{d}{dt}\det(tI-A)\right|_{t=r}
=\operatorname{tr}(\operatorname{adj}M)=c\,l^Tu\ne0 .
$$
这一步需要左右特征向量的配对非零。只有一维特征空间时，高阶 Jordan 块仍有可能。

## 其它视角

取 $x=u$ 能使两端同时取等，由此得到 Collatz–Wielandt 公式

$$
\rho(A)=\max_{x>0}\min_i\frac{(Ax)_i}{x_i}
=\min_{x>0}\max_i\frac{(Ax)_i}{x_i}.
$$

因此即使还没求出 Perron 根，也能用一组严格正的近似向量给出同时可核对的上下界。

### 当试探向量有零分量

设 $A$ 是 $n$ 阶不可约非负矩阵。对 $0\ne x\ge0$ 定义
$$
f(x)=\min_{x_i>0}\frac{(Ax)_i}{x_i}
=\max\{t\in\mathbb R:Ax\ge tx\}.
$$
$x_i=0$ 时 $(Ax)_i\ge0$ 自动满足相应不等式。若正分量集合 $J$ 不是全集，强连通性给出 $j\in J,\ i\notin J$ 使 $a_{ij}>0$。于是
$$
((I+A)x)_i\ge a_{ij}x_j>0,\qquad (I+A)x\ge x .
$$
每乘一次 $I+A$ 至少多一个正分量，直到全部为正。若 $Ax=\lambda x$，则 $(I+A)x=(1+\lambda)x$ 不可能多出正分量，故非负非零特征向量必严格为正。对每个 $e_j$ 连用 $n-1$ 次还得 $P=(I+A)^{n-1}>0$。

比值在边界上未必连续，仍能直接找到最大值。因 $P$ 与 $A$ 交换，
$$
A(Px)-f(x)Px=P(Ax-f(x)x)\ge0.
$$
若右侧括号非零，乘 $P$ 后每个分量严格为正，故 $f(Px)>f(x)$。将 $x$ 先按分量和归一化，令 $\Delta=\{x\ge0:\sum x_i=1\}$。$P\Delta$ 是正锥内的紧集，$f$ 在其上连续，且 $f(Px)\ge f(x)$。由零次齐性，在 $P\Delta$ 上取到的最大值 $r$ 也是全域最大值。等号条件迫使每个最大点满足 $Ax=rx$。

最后，若 $Az=\lambda z$，$z\ne0$，则 $A|z|\ge|\lambda||z|$，故 $r\ge f(|z|)\ge|\lambda|$。因此 $r=\rho(A)$。这一论证先构造正特征向量，再识别谱半径。

## 可提炼出的技术和思想

[[非负矩阵的逐项比较与谱半径界|逐分量比较]]给出上下界。取 $D=\operatorname{diag}(x_i)$ 时，这些比值又是 $D^{-1}AD$ 的行和，所以上界也能通过[[对角缩放与加权范数|加权无穷范数]]读出。

## 注意

不可约不保证其余根的模严格较小。交换矩阵 $\begin{pmatrix}0&1\\1&0\end{pmatrix}$ 的两根为 $1,-1$，幂在两个状态间交替。能否在同一时刻从任一点到达所有点，是进一步的限制。

## 应用和例子

**从图的周期读出外周谱。** 设
$$
A=\begin{pmatrix}0&0&1&0\\0&0&1&1\\0&1&0&0\\1&1&0&0\end{pmatrix}
=\begin{pmatrix}0&B\\C&0\end{pmatrix},\qquad
BC=\begin{pmatrix}0&1\\1&2\end{pmatrix}.
$$
有向圈 $1\to4\to2\to3\to1$ 经过全部顶点，故 $A$ 不可约。由分块消元，先令 $z\ne0$，再用多项式恒等式延至 $z=0$，
$$
\det(zI-A)=\det(z^2I-BC)=z^4-2z^2-1.
$$
令 $r=\sqrt{1+\sqrt2}$，$s=\sqrt{\sqrt2-1}$。四根为 $\pm r,\pm is$。

![[外周特征值与周期二的有向图.svg]]

**读图**　箭头按 $a_{ij}>0$ 画为 $j\to i$。每一步都改变顶点所在的组，所有回路长度为偶数，又有 $2\to3\to2$。取 $J=\operatorname{diag}(I_2,-I_2)$，则 $JAJ=-A$，所以正根 $r$ 必伴随同模的负根。这也解释了归一化以后仍然交替的方向。

---
[[01 非负矩阵的谱半径与 Perron 定理|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[03 谱半径比较的取等条件与非负矩阵的外周谱|下一页]]
