---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
aliases:
  - Jordan 标准型
  - 矩阵多项式函数
顺序: 68
出处: 线性代数.docx
原稿段: 106–112
原稿链接: "[线性代数.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0.docx)"
原稿定位: ["H109–H111"]
---

## theorem

**Jordan 标准型定理：** 设复方阵 $A\in M_n(\mathbb{C})$ 的初等因子组为 $(\lambda-\lambda_1)^{r_1},\dots,(\lambda-\lambda_k)^{r_k}$（其中 $\sum_{i=1}^k r_i=n$，$\lambda_1,\dots,\lambda_k$ 允许重复），则 $A$ 相似于分块对角阵 $J=\operatorname{diag}(J_1,\dots,J_k)$：

$$
A\sim \begin{pmatrix}J_1&&&\\&J_2&&\\&&\ddots&\\&&&J_k\end{pmatrix}, \qquad
J_i=\begin{pmatrix}\lambda_i&1&&\\&\lambda_i&\ddots&\\&&\ddots&1\\&&&\lambda_i\end{pmatrix}_{r_i\times r_i},
$$

且每个 $r_i$ 阶 Jordan 块 $J_i$ 的极小多项式为 $m_{J_i}(\lambda)=(\lambda-\lambda_i)^{r_i}$。在不计 Jordan 块排列次序的意义下，矩阵 $J$ 唯一确定。

## proposition

**Jordan 块的幂、逆与多项式函数：** 记 $r=r_i$ 为 $J_i$ 的阶数。

1. **正整数次幂：** 对任意正整数 $k$（约定 $s>k$ 时二项式系数 $\binom{k}{s}=0$），

$$
J_i^{k}=\begin{pmatrix}
\lambda_i^{k} & \binom{k}{1}\lambda_i^{k-1} & \binom{k}{2}\lambda_i^{k-2} & \cdots & \binom{k}{r-1}\lambda_i^{k-r+1} \\
 & \lambda_i^{k} & \binom{k}{1}\lambda_i^{k-1} & \cdots & \binom{k}{r-2}\lambda_i^{k-r+2} \\
 &  & \ddots & \ddots & \vdots \\
 &  &  & \lambda_i^{k} & \binom{k}{1}\lambda_i^{k-1} \\
 &  &  &  & \lambda_i^{k}
\end{pmatrix}.
$$

2. **逆矩阵（当 $\lambda_i\ne 0$ 时）：**

$$
J_i^{-1}=\begin{pmatrix}
\lambda_i^{-1} & -\lambda_i^{-2} & \lambda_i^{-3} & \cdots & (-1)^{r-1}\lambda_i^{-r} \\
 & \lambda_i^{-1} & -\lambda_i^{-2} & \cdots & (-1)^{r-2}\lambda_i^{-(r-1)} \\
 &  & \ddots & \ddots & \vdots \\
 &  &  & \lambda_i^{-1} & -\lambda_i^{-2} \\
 &  &  &  & \lambda_i^{-1}
\end{pmatrix}.
$$

3. **矩阵多项式函数：** 若 $f(x)=\sum_{m=0}^{p} a_m x^m$，则

$$
f(J_i)=\begin{pmatrix}
f(\lambda_i) & \dfrac{1}{1!}f'(\lambda_i) & \dfrac{1}{2!}f^{(2)}(\lambda_i) & \cdots & \dfrac{1}{(r-1)!}f^{(r-1)}(\lambda_i) \\
 & f(\lambda_i) & \dfrac{1}{1!}f'(\lambda_i) & \ddots & \vdots \\
 &  & f(\lambda_i) & \ddots & \dfrac{1}{2!}f^{(2)}(\lambda_i) \\
 &  &  & \ddots & \dfrac{1}{1!}f'(\lambda_i) \\
 &  &  &  & f(\lambda_i)
\end{pmatrix},
$$

进而对 $A=PJP^{-1}$ 有

$$
f(A)=Pf(J)P^{-1}=P\operatorname{diag}\big\{f(J_1),\dots,f(J_k)\big\}P^{-1}.
$$

> [!note]- Remark
> 1. **阶数记号说明：** 原稿在 $J_i^k$ 与 $J_i^{-1}$ 中以 $n$ 标记单个 Jordan 块的阶数、在 $f(J_i)$ 中改用 $r$ 标记同一阶数；为与矩阵总阶数 $n$ 区分，此处统一记单个块的阶数为 $r=r_i$。
> 2. **零次幂与低次幂约定：** 在 $J_i^k$ 中，若 $k<r-1$，则当上斜线偏移量 $s>k$ 时 $\binom{k}{s}=0$，对应位置均为 $0$（无需考虑 $\lambda_i$ 的负幂）。
> 3. **数域前提：** Jordan 标准型要求特征多项式在基域上完全分解为一次因式之积，故在复数域 $\mathbb{C}$ 上恒存在；在实数域 $\mathbb{R}$ 上仅当全部特征值为实数时成立，一般域上则需采用[[28 Frobenius 有理标准型|Frobenius 有理标准型]]。

## 直观理解

对角矩阵只能沿坐标轴做伸缩，而一个 $r$ 阶 Jordan 块 $J_i=\lambda_i I_r + N$ 是在伸缩 $\lambda_i I_r$ 之外叠加上了一个严格的「移位耦合」$N$：基向量 $e_s$ 不仅被拉伸 $\lambda_i$ 倍，还会顺着链条往 $e_{s-1}$ 推一步。由于 $N$ 是幂零的（$N^r=0$），任何高次作用经过至多 $r-1$ 步推动就会触底归零。

把多项式 $f(x)$ 作用到 $J_i=\lambda_i I_r+N$ 上，恰似在 $\lambda_i$ 附近做 Taylor 展开——因为 $N^r=0$，展开在第 $r-1$ 阶导数处自动截断，于是 $f(J_i)$ 的第 $s$ 条上斜线上整齐地排列着第 $s$ 项 Taylor 系数 $\frac{1}{s!}f^{(s)}(\lambda_i)$。

矩阵多项式函数 $f(J_i)$ 的显式公式直接说明：两个多项式 $f(x),g(x)$ 满足 $f(A)=g(A)$，当且仅当在每个互异特征值 $\mu_j$ 处，$f$ 与 $g$ 连同其前 $m_j-1$ 阶导数完全一致，其中 $m_j$ 是属于 $\mu_j$ 的最大 Jordan 块阶数（即极小多项式 $m_A(x)=\prod_j (x-\mu_j)^{m_j}$ 中 $(x-\mu_j)$ 的重数）。这正是矩阵函数 $f(A)$ 仅取决于 $f$ 在谱点上的 Hermite 插值值的根源。

## proof

**Step 1**　（单个 Jordan 块的初等因子与 Jordan 标准型存在唯一性）

考察 $r_i$ 阶 Jordan 块 $J_i$ 的特征矩阵：

$$
\lambda I_{r_i}-J_i=\begin{pmatrix}
\lambda-\lambda_i & -1 &  &  \\
 & \lambda-\lambda_i & \ddots &  \\
 &  & \ddots & -1 \\
 &  &  & \lambda-\lambda_i
\end{pmatrix}.
$$

划去第 $r_i$ 行与第 $1$ 列，所得 $(r_i-1)$ 阶子阵为下三角矩阵且主对角元全为 $-1$，其行列式等于 $(-1)^{r_i-1}\ne 0$。故 $(r_i-1)$ 阶行列式因子 $D_{r_i-1}(\lambda)=1$，而 $D_{r_i}(\lambda)=|\lambda I_{r_i}-J_i|=(\lambda-\lambda_i)^{r_i}$，由此

$$
\lambda I_{r_i}-J_i \cong \operatorname{diag}\big\{1,\dots,1,(\lambda-\lambda_i)^{r_i}\big\}.
$$

因而 $J_i$ 恰有唯一初等因子 $(\lambda-\lambda_i)^{r_i}$，且其极小多项式（末不变因子）为 $m_{J_i}(\lambda)=(\lambda-\lambda_i)^{r_i}$。

对 $A$ 的全部初等因子 $(\lambda-\lambda_1)^{r_1},\dots,(\lambda-\lambda_k)^{r_k}$，拼成分块对角阵 $J=\operatorname{diag}(J_1,\dots,J_k)$，则

$$
\lambda I_n - J = \operatorname{diag}(\lambda I_{r_1}-J_1,\dots,\lambda I_{r_k}-J_k)
\cong \operatorname{diag}\big\{1,\dots,1,(\lambda-\lambda_1)^{r_1},\dots,(\lambda-\lambda_k)^{r_k}\big\}.
$$

由[[19 λ-矩阵的行列式因子、不变因子与初等因子|初等因子引理]]，$J$ 与 $A$ 拥有完全相同的初等因子组，故 $(\lambda I_n-A)\cong(\lambda I_n-J)$，从而 $A\sim J$。唯一性（不计块顺序）直接源于初等因子组的唯一性。

**Step 2**　（幂零移位分解与 $J_i^k$ 的二项式展开）

记 $r=r_i$，将 $J_i$ 拆分为

$$
J_i = \lambda_i I_r + N, \qquad N=\begin{pmatrix}0&1&&\\&0&\ddots&\\&&\ddots&1\\&&&0\end{pmatrix}_{r\times r}.
$$

直接计算矩阵乘法可见：对 $0\le s\le r-1$，$N^s$ 恰是第 $s$ 条上斜线（满足 $q-p=s$）全为 $1$、其余元素全为 $0$ 的矩阵；对 $s\ge r$，有 $N^s=0$。由于标量阵 $\lambda_i I_r$ 与 $N$ 可交换，应用二项式定理并在 $s=r-1$ 处截断：

$$
J_i^k = (\lambda_i I_r + N)^k = \sum_{s=0}^{\min(k,r-1)}\binom{k}{s}\lambda_i^{k-s}N^s.
$$

将 $N^s$ 的非零位置逐项叠加，即得正文中的 $J_i^k$ 矩阵。

**Step 3**　（$\lambda_i\ne 0$ 时的逆矩阵 $J_i^{-1}$）

当 $\lambda_i\ne 0$ 时，$|J_i|=\lambda_i^r\ne 0$，将 $J_i$ 写作 $J_i=\lambda_i(I_r + \lambda_i^{-1}N)$。因 $N^r=0$，直接展开乘积发生[[望远镜求和]]抵消：

$$
\big(I_r + \lambda_i^{-1}N\big)\left(\sum_{s=0}^{r-1}(-1)^s \lambda_i^{-s} N^s\right) = I_r - (-\lambda_i^{-1}N)^r = I_r.
$$

两端同乘 $\lambda_i^{-1}$ 即得

$$
J_i^{-1} = \sum_{s=0}^{r-1}(-1)^s \lambda_i^{-(s+1)} N^s,
$$

展开成矩阵即为正文中 $J_i^{-1}$ 的显式形式。

**Step 4**　（矩阵多项式 $f(J_i)$ 与 $f(A)$）

对任意 $p$ 次多项式 $f(x)$，将其在点 $x=\lambda_i$ 处作有限 Taylor 展开：

$$
f(x) = \sum_{s=0}^{p}\frac{f^{(s)}(\lambda_i)}{s!}(x-\lambda_i)^s.
$$

将 $x=J_i$ 代入（等价地，把 $J_i-\lambda_i I_r=N$ 代入），利用 $N^s=0$（$s\ge r$）在 $s=r-1$ 处截断：

$$
f(J_i) = \sum_{s=0}^{r-1}\frac{f^{(s)}(\lambda_i)}{s!}N^s,
$$

这正对应正文中第 $s$ 条上斜线为 $\frac{1}{s!}f^{(s)}(\lambda_i)$ 的上三角 Toeplitz 矩阵。最后，若 $A=PJP^{-1}$，则对任意 $m\ge 0$ 有 $A^m=PJ^m P^{-1}$，线性组合即得

$$
f(A) = P f(J) P^{-1} = P\operatorname{diag}\big\{f(J_1),\dots,f(J_k)\big\}P^{-1}.
$$

## 证明的直观思路

先验证单个 $r$ 阶 Jordan 块的特征矩阵 $\lambda I_r - J_i$ 的初等因子恰为 $(\lambda-\lambda_i)^r$，再利用[[19 λ-矩阵的行列式因子、不变因子与初等因子|λ-矩阵相似等价定理与分块初等因子引理]]一步确立 Jordan 标准型的存在唯一性；随后将 $J_i$ 拆成可交换的两部分 $\lambda_i I_r + N$，借助二项式展开、有限几何级数求和与多项式 Taylor 公式分别推得 $J_i^k$、$J_i^{-1}$ 与 $f(J_i)$。

## 复盘

把 $J_i$ 拆成可交换之和 $\lambda_i I_r + N$，是后续[[31 Jordan–Chevalley 分解|Jordan–Chevalley 分解]]在单个块上的原型。所有看似繁琐的矩阵元素计算，都在 $N^r=0$ 的截断机制下退化为标量多项式的初等运算，也为下一节将多项式推广到无穷[[21 矩阵幂级数收敛与谱半径判据|矩阵幂级数]]铺平了道路。

## 补充

计算 Jordan 块的幂时，[[26 Jordan 链的拆分与实复矩阵开方判据|按下标的余数拆开链]]可以直接读出每个新块的阶数。

## 应用和例子

**一条链的线性无关性。** 若 $T^mv=0$ 而 $T^{m-1}v\ne0$，设 $\sum_{j=0}^{m-1}c_jT^jv=0$。若有非零系数，取最小的下标 $r$ 使 $c_r\ne0$。两边再作用 $T^{m-1-r}$，只余 $c_rT^{m-1}v=0$，矛盾。故 $v,Tv,\ldots,T^{m-1}v$ 线性无关。

**从像空间延长 Jordan 链。** 对幂零算子 $N$，若 $N=0$ 则任一基都符合要求。否则 $W=\operatorname{im}N$ 的维数严格较小，对 $N|_W$ 归纳，设已有链基 $N^{m_j}v_j,\ldots,Nv_j,v_j$，其中 $N^{m_j+1}v_j=0$。因 $v_j\in W$，可取 $Nu_j=v_j$，在每条链尾部加上 $u_j$。

为什么加长后的链仍然线性无关？对任一线性关系施以 $N$，除各链首项被消去外，其余向量恰好逐一成为原来 $W$ 的基向量，所以它们的系数全为零。剩下的链首项本就是 $W$ 中线性无关的向量。再把这些链扩为 $V$ 的基。对每个额外的向量 $w$，由于整组加长链的像张成 $W$，可在它们的张成空间中找 $x$ 使 $Nx=Nw$。将 $w$ 改成 $w-x$ 不影响基，且 $N(w-x)=0$，于是剩余向量恰好成为长度为一的链。

**指定特征多项式和极小多项式。** 若首一多项式 $p\mid q$ 在复数域上有相同零点，设 $\lambda$ 在 $p,q$ 中的次数分别为 $r_\lambda,d_\lambda$。每个 $\lambda$ 取一个 $r_\lambda$ 阶 Jordan 块，再取 $d_\lambda-r_\lambda$ 个一阶块，则总大小为 $d_\lambda$，最大块长为 $r_\lambda$，所以所得矩阵的极小多项式是 $p$，特征多项式是 $q$。

特别地，复数域上可对角化等价于所有块均为一阶，亦即极小多项式无重根。反方向的极端是 $m_T(t)=(t-\lambda)^n$，此时只有一个 $n$ 阶块，不可能分成两个非零不变子空间的直和。否则两部分上 $T-\lambda I$ 的幂零指数分别不超过各自的维数，均小于 $n$，与最大块长矛盾。若有多个块，任取一块与其余各块就能构成这样的直和。

反转一条 Jordan 链的基序，超对角线便移到次对角线。[[24 矩阵与其转置的相似性及对称矩阵乘积分解|矩阵与转置的相似性]]进一步说明，全空间的相似变换还可以选成对称矩阵。

**练习**

利用 $f(J_i)$ 的公式，直接写出 $3$ 阶 Jordan 块 $J=\begin{pmatrix}\lambda&1&0\\0&\lambda&1\\0&0&\lambda\end{pmatrix}$ 对应的矩阵指数 $e^{tJ}=\sum_{k=0}^\infty \frac{t^k}{k!}J^k$。

> [!question]- 提示
> 取 $f(x)=e^{tx}$，依次求 $f(\lambda), f'(\lambda), f''(\lambda)$ 并除以 $0!,1!,2!$。

> [!tip]- 答案
> 由 $f(x)=e^{tx}$ 得 $f'(\lambda)=te^{t\lambda}$、$f''(\lambda)=t^2e^{t\lambda}$，因此
> $$
> e^{tJ}=e^{t\lambda}\begin{pmatrix}1 & t & \dfrac{t^2}{2} \\ 0 & 1 & t \\ 0 & 0 & 1\end{pmatrix}.
> $$
> 这正是常系数线性微分方程组在重特征值处出现 $te^{\lambda t}$、$t^2e^{\lambda t}$ 项的代数根源。

计算某个 Jordan 块上的函数时，[[幂零元与 Taylor 多项式截断|幂零截断]]给出保留导数的阶数。若同一谱点有几个块，只需匹配最长块要求的导数，较短块会自动消去更高次项。

---
[[19 λ-矩阵的行列式因子、不变因子与初等因子|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[21 矩阵幂级数收敛与谱半径判据|下一页]]
