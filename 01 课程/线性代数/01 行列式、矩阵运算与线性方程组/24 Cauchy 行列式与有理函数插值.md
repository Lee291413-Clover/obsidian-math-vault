---
tags:
  - math
  - 线性代数
  - 类型/公式
  - 细讲
顺序: 24
---

## theorem

设 $x_i,y_j\in\mathbb C$，$1\le i,j\le n$，且每个 $x_i+y_j\ne0$。则
$$
D_n=\det\left(\frac1{x_i+y_j}\right)_{i,j=1}^n
=\frac{\displaystyle\prod_{i<j}(x_j-x_i)(y_j-y_i)}
{\displaystyle\prod_{i,j}(x_i+y_j)}.
$$

## 证明

**Step 1**　若同一组中有重复的数，行列式有两行或两列相同，等式两边都为零。余下设两组各自互异。固定前 $n-1$ 行，把最后一行的 $x_n$ 换成 $t$。沿最后一行展开，得
$$
P(t)=D_n(t)\prod_{j=1}^n(t+y_j)
=\sum_{j=1}^n(-1)^{n+j}M_{nj}\prod_{k\ne j}(t+y_k),
$$
其中 $M_{nj}$ 为删去最后一行和第 $j$ 列所得的子式。每个 $M_{nj}$ 与 $t$ 无关，所以 $\deg P\le n-1$。取 $t=x_i$，$i<n$，两行相同，故 $P(t)=c\prod_{i<n}(t-x_i)$。

**Step 2**　用什么值确定 $c$？多项式 $P$ 可以在 $t=-y_n$ 求值，此时上面求和只余最后一项，
$$
c\prod_{i<n}(-y_n-x_i)=D_{n-1}\prod_{j<n}(y_j-y_n).
$$
两端各有 $n-1$ 个负号。把 $t$ 换回 $x_n$，得
$$
D_n=D_{n-1}\,
\frac{\prod_{i<n}(x_n-x_i)(y_n-y_i)}
{(x_n+y_n)\prod_{i<n}(x_n+y_i)(x_i+y_n)}.
$$
从 $D_1=1/(x_1+y_1)$ 逐次相乘，每个分母因子正好出现一次。

> [!note]- Remark
> 在原行列式里代 $t=-y_n$ 没有意义。能代入的是第一步展开后得到的多项式。这里保留了余子式的符号，因而也能检查两个差的次序。

## 证明的直观思路

[[23 Cramer 法则与 Vandermonde 行列式|Vandermonde 行列式]]中，两个节点相同就会出现重行。此处这个信号还在，只是最后一行依赖于一组分母。先清掉这行的分母，重行给出的零点便足够确定多项式的形状。再去某一个分母的零点取值，就只剩低一阶的行列式。

## 复盘

一个直接应用是解插值方程 $\sum_j c_j/(x_i+y_j)=b_i$。令 $Q(t)=\prod_j(t+y_j)$，则所求有理函数写成 $P(t)/Q(t)$，其中 $\deg P<n$。由 $P(x_i)=b_iQ(x_i)$ 唯一插值得 $P$，再逐个取
$$
c_j=P(-y_j)/Q'(-y_j).
$$
因为 $P(t)-\sum_j c_j\prod_{k\ne j}(t+y_k)$ 的次数小于 $n$，又在 $-y_1,\ldots,-y_n$ 上为零，这些系数确实给出原函数。这里需要两组节点各自互异。

## 推广

### 求逆与求元素和是同一个插值问题

记 $C_{ij}=1/(x_i+y_j)$，两组节点各自互异，分母非零。沿用 $Q(t)=\prod_i(t+y_i)$。先求 $Cc=e_j$，写 $\sum_i c_i/(t+y_i)=P(t)/Q(t)$，其中 $\deg P<n$。由 $P(x_k)=\delta_{kj}Q(x_j)$，
$$
P(t)=Q(x_j)\prod_{k\ne j}\frac{t-x_k}{x_j-x_k}.
$$
乘以 $t+y_i$ 再令 $t=-y_i$，得
$$
\begin{aligned}
(C^{-1})_{ij}=c_i
&=\frac{P(-y_i)}{Q'(-y_i)}\\
&=\frac{\prod_k(x_j+y_k)\prod_{k\ne j}(x_k+y_i)}
{\prod_{k\ne j}(x_j-x_k)\prod_{k\ne i}(y_i-y_k)} .
\end{aligned}
$$
分子与分母中各有 $n-1$ 个负号相消。

若只要逆矩阵的全部元素和，直接求 $Cc=\mathbf 1$。此时 $P(x_j)=Q(x_j)$，故由 $Q$ 首一、$\deg P<n$ 得 $Q-P=\prod_j(t-x_j)$。比较 $P=\sum_i c_i Q(t)/(t+y_i)$ 中 $t^{n-1}$ 的系数，
$$
\mathbf1^T C^{-1}\mathbf1=\sum_i c_i=\sum_j(x_j+y_j).
$$
例如 $C_{ij}=1/(i+j-1)$ 时，取 $x_i=i,\ y_j=j-1$，总和为 $n^2$。

也可把这个计算写成两次节点求值之间的变换。令 $p(t)=\prod_i(t-x_i)$，$V_x=(x_j^{i-1})$，$V_{-y}=((-y_j)^{i-1})$。由[[23 Cramer 法则与 Vandermonde 行列式|逆 Vandermonde 矩阵的行]]，
$$
(V_x^{-1}V_{-y})_{ij}
=\frac{p(-y_j)}{(-y_j-x_i)p'(x_i)} .
$$
因此 $C=-\operatorname{diag}(p'(x_i))\,V_x^{-1}V_{-y}\operatorname{diag}(p(-y_j)^{-1})$。这解释了为什么同一组插值权既出现在行列式，也出现在逆矩阵中。

## 高阶/现代视角

### Cauchy 核的每个子式为何都为正

设 $0<x_1<\cdots<x_m$，$0<y_1<\cdots<y_n$。任取同样多个行下标和列下标，都按原来的次序排列。所得子式仍是一个 Cauchy 行列式，两个差积和分母都严格为正。这样的矩阵称为**严格全正矩阵**。这一性质强于逐项为正，即使不对称或不是方阵也有意义。

若 $m=n$，由代数余子式公式立即得到
$$
(-1)^{i+j}(C^{-1})_{ij}>0 .
$$
因为去掉第 $j$ 行、第 $i$ 列后留下的子式也严格为正，全部符号只来自余子式前的因子。取 $x_i=i-\tfrac12,\ y_j=j-\tfrac12$，便解释了 Hilbert 矩阵的逆为何呈棋盘式正负交替。

## 可提炼出的技术和思想

求行列式时，[[行列式中的零点与次数估计|控制一行的次数]]能保留由其余各行确定的零点。若改求逆矩阵全部元素之和，行列式中的乘积反而多余。将分母拆成行参数与列参数，[[从矩阵元素的分母构造恒等式再取迹|构造矩阵恒等式再取迹]]便得 $\sum_i x_i+\sum_j y_j$，前提是矩阵可逆。

## 应用和例子

对互异实数 $a_i>-1/2$，取 $x_i=a_i,\ y_j=a_j+1$，则
$$
G_{ij}=\int_0^1t^{a_i+a_j}\,dt=\frac1{a_i+a_j+1},\qquad
\det G=\frac{\prod_{i<j}(a_j-a_i)^2}{\prod_{i,j}(a_i+a_j+1)}>0 .
$$
若再添一个 $a>-1/2$，把新的行列式除以原来的，就得到 $t^a$ 到原向量组张成空间的最小平方误差。事实上，记交叉内积列为 $b$，新增对角元为 $d$，投影系数满足 $Gc=b$，残差平方为 $d-b^TG^{-1}b$，恰是[[Schur 补与分块行列式消元|Schur 补]]。代入积式即得
$$
\frac1{2a+1}\prod_{i=1}^n\left(\frac{a-a_i}{a+a_i+1}\right)^2 .
$$
这也解释了[[Müntz 矩条件与幂函数的最佳平方逼近|稀疏幂矩的唯一性]]中用有理函数得到的乘积。

---
[[23 Cramer 法则与 Vandermonde 行列式|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[25 Sylvester 结式与最大公因式的次数|下一页]]
