---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
aliases:
  - Cauchy–Binet 公式
顺序: 22
出处: 线性代数.docx
原稿段: 13–22
原稿链接: "[线性代数.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0.docx)"
---

## theorem

**Cauchy–Binet 公式：** 设 $A$ 为 $m\times n$ 矩阵，$B$ 为 $n\times m$ 矩阵，则乘积方阵 $AB$ 的行列式满足：

1. 若 $m>n$，则 $|AB|=0$。
2. 若 $m\le n$，则

$$
|AB|=\sum_{1\le j_{1}<j_{2}<\cdots<j_{m}\le n} A\begin{pmatrix}1&2&\cdots&m\\j_{1}&j_{2}&\cdots&j_{m}\end{pmatrix}B\begin{pmatrix}j_{1}&j_{2}&\cdots&j_{m}\\1&2&\cdots&m\end{pmatrix}.
$$

更一般地，对 $AB$ 的任意 $r$ 阶子式（其中 $1\le i_1<\cdots<i_r\le m$，$1\le j_1<\cdots<j_r\le m$）：

3. 若 $n<r\le m$，则

$$
(AB)\begin{pmatrix}i_{1}&i_{2}&\cdots&i_{r}\\j_{1}&j_{2}&\cdots&j_{r}\end{pmatrix}=0.
$$

4. 若 $r\le n$，则

$$
(AB)\begin{pmatrix}i_{1}&i_{2}&\cdots&i_{r}\\j_{1}&j_{2}&\cdots&j_{r}\end{pmatrix}=\sum_{1\le k_{1}<k_{2}<\cdots<k_{r}\le n} A\begin{pmatrix}i_{1}&i_{2}&\cdots&i_{r}\\k_{1}&k_{2}&\cdots&k_{r}\end{pmatrix}B\begin{pmatrix}k_{1}&k_{2}&\cdots&k_{r}\\j_{1}&j_{2}&\cdots&j_{r}\end{pmatrix}.
$$

> [!note]- Remark
> 结论 3 与 4 对任意可相乘的矩阵 $A_{p\times n}$、$B_{n\times q}$ 都成立（只需 $r\le\min(p,q)$），不必限制 $p=q=m$。结论 1 与 2 恰是取 $r=m$ 时的特例。

## 直观理解

当 $m=n$ 时，Cauchy–Binet 公式退化为熟知的方阵乘积公式 $|AB|=|A||B|$。若 $A$ 是「扁矩阵」（$m<n$），其行向量落在高维空间 $\mathbb{R}^n$ 中；此时取 $B=A^T$，公式变为

$$
|AA^T|=\sum_{1\le j_1<\cdots<j_m\le n}\left[A\begin{pmatrix}1&\cdots&m\\j_1&\cdots&j_m\end{pmatrix}\right]^2.
$$

这正是高维空间的 **Pythagoras 定理**：$m$ 个向量在 $\mathbb{R}^n$ 中张成的 $m$ 维平行多面体的体积平方（Gram 行列式 $|AA^T|$），等于它在所有 $\binom{n}{m}$ 个 $m$ 维坐标超平面上的正交投影体积平方之和。当 $m=1$ 时，它化为向量模长公式 $\|\mathbf{a}\|^2=\sum_{j=1}^n a_j^2$；当 $m=2,n=3$ 时，化为 Lagrange 恒等式 $\|\mathbf{u}\times\mathbf{v}\|^2=\|\mathbf{u}\|^2\|\mathbf{v}\|^2-(\mathbf{u}\cdot\mathbf{v})^2$。

若把 $A$ 的所有 $r$ 阶子式按字典序排成 $\binom{m}{r}\times\binom{n}{r}$ 矩阵 $C_r(A)$（称为 $A$ 的 $r$ 阶**复合矩阵**），则结论 4 简洁地写作

$$
C_r(AB)=C_r(A)C_r(B).
$$

在多重线性代数中，$C_r(A)$ 正是线性映射 $A$ 在 $r$ 阶外幂 $\bigwedge^r$ 上诱导的映射 $\bigwedge^r A$，而 Cauchy–Binet 公式无非是函子性 $\bigwedge^r(AB)=(\bigwedge^r A)(\bigwedge^r B)$ 的坐标展开。

## proof

**Step 1**　（构造 $(m+n)$ 阶分块矩阵并消元）

构造 $(m+n)\times(m+n)$ 分块矩阵

$$
M=\begin{pmatrix}A_{m\times n}&0_{m\times m}\\-I_n&B_{n\times m}\end{pmatrix}.
$$

在 $M$ 的右上方块中，以中间的 $-I_n$ 消去左下块或左上块：将后 $n$ 行左乘 $A$ 加到前 $m$ 行上，即左乘分块上三角阵 $\begin{pmatrix}I_m&A\\0&I_n\end{pmatrix}$，得

$$
\begin{pmatrix}I_m&A\\0&I_n\end{pmatrix}\begin{pmatrix}A&0\\-I_n&B\end{pmatrix}
=\begin{pmatrix}0_{m\times n}&AB\\-I_n&B\end{pmatrix}.
$$

为将对角块归位，把前 $m$ 行整体移到后 $n$ 行之后（需做 $mn$ 次相邻行对换），得

$$
|M|=(-1)^{mn}\begin{vmatrix}-I_n&B\\0&AB\end{vmatrix}=(-1)^{mn}|-I_n||AB|=(-1)^{mn+n}|AB|.
$$

**Step 2**　（对 $M$ 按前 $m$ 行作 Laplace 展开）

对原分块矩阵 $M=\begin{pmatrix}A&0\\-I_n&B\end{pmatrix}$ 按前 $m$ 行作[[21 Laplace 展开定理与分块矩阵 Schur 补|Laplace 展开]]：

- 若 $m>n$，前 $m$ 行仅有前 $n$ 列可能非零，其余 $m$ 列全为零。因此任选 $m$ 列组成的 $m$ 阶子式至少包含 $m-n\ge 1$ 个全零列，必为零。于是 $|M|=0$，由 Step 1 即得 $|AB|=0$，证毕结论 1。
- 若 $m\le n$，仅当所选 $m$ 个列指标全部落在前 $n$ 列中（即 $1\le j_1<\cdots<j_m\le n$）时，对应的 $m$ 阶子式才可能非零，此时恰为 $A\begin{pmatrix}1&\cdots&m\\j_1&\cdots&j_m\end{pmatrix}$。

**Step 3**　（化简对应的 $n$ 阶代数余子式）

固定 $J=\{j_1<\cdots<j_m\}\subseteq\{1,\dots,n\}$，记其补集升序为 $J'=\{j'_1<\cdots<j'_{n-m}\}$。划去 $M$ 的前 $m$ 行与第 $j_1,\dots,j_m$ 列后，剩余的 $n\times n$ 余子式 $N_J$ 由 $-I_n$ 删去第 $j_1,\dots,j_m$ 列后的 $n\times(n-m)$ 块与完整的 $B_{n\times m}$ 左右拼成。

对 $N_J$ 按前 $n-m$ 列作 Laplace 展开：前 $n-m$ 列中，第 $t$ 列仅在第 $j'_t$ 行处为 $-1$、其余全为 $0$，因此唯一非零的 $(n-m)$ 阶子式取自 $J'$ 对应的行，其值为 $(-1)^{n-m}$，余下的 $m$ 阶子式正是 $B$ 的第 $j_1,\dots,j_m$ 行构成的 $B\begin{pmatrix}j_1&\cdots&j_m\\1&\cdots&m\end{pmatrix}$。计算其代数余子式符号：

$$
(-1)^{\sum_{t=1}^{n-m}(j'_t+t)}=(-1)^{\sum_{t=1}^{n-m}j'_t+\frac{(n-m)(n-m+1)}{2}}.
$$

另一方面，外层 Laplace 展开中 $M$ 的代数余子式符号为 $(-1)^{\sum_{s=1}^{m}(s+j_s)}$。将两重符号相乘，利用 $\sum_{s=1}^{m}j_s+\sum_{t=1}^{n-m}j'_t=\frac{n(n+1)}{2}$，合并指数：

$$
\begin{aligned}
E
&=\sum_{s=1}^{m}s+\sum_{s=1}^{m}j_s+\sum_{t=1}^{n-m}j'_t+\sum_{t=1}^{n-m}t+(n-m) \\
&=\frac{m(m+1)}{2}+\frac{n(n+1)}{2}+\frac{(n-m)(n-m+1)}{2}+(n-m) \\
&=n^2-mn+m^2+2n-m \equiv mn+n \pmod{2},
\end{aligned}
$$

其中用到 $m^2-m\equiv 0$、$n^2+n\equiv 0\pmod{2}$。于是

$$
|M|=(-1)^{mn+n}\sum_{1\le j_1<\cdots<j_m\le n} A\begin{pmatrix}1&\cdots&m\\j_1&\cdots&j_m\end{pmatrix}B\begin{pmatrix}j_1&\cdots&j_m\\1&\cdots&m\end{pmatrix}.
$$

与 Step 1 中 $|M|=(-1)^{mn+n}|AB|$ 比较，消去 $(-1)^{mn+n}$ 即得结论 2。

**Step 4**　（推广至任意 $r$ 阶子式）

取 $A$ 的第 $i_1,\dots,i_r$ 行组成 $r\times n$ 子矩阵 $\tilde{A}$，取 $B$ 的第 $j_1,\dots,j_r$ 列组成 $n\times r$ 子矩阵 $\tilde{B}$。按矩阵乘法定义，$\tilde{A}\tilde{B}$ 恰是 $AB$ 截取第 $i_1,\dots,i_r$ 行与第 $j_1,\dots,j_r$ 列所得的 $r\times r$ 子矩阵，即

$$
(AB)\begin{pmatrix}i_1&\cdots&i_r\\j_1&\cdots&j_r\end{pmatrix}=|\tilde{A}\tilde{B}|.
$$

对 $\tilde{A}_{r\times n}$ 与 $\tilde{B}_{n\times r}$ 直接套用已证的结论 1 与 2，即得结论 3 与 4。

## 证明的直观思路

先借助[[21 Laplace 展开定理与分块矩阵 Schur 补|分块矩阵 Schur 补]]构造一个 $(m+n)$ 阶分块辅助矩阵 $M=\begin{pmatrix}A&0\\-I_n&B\end{pmatrix}$：一方面用块消元把 $|M|$ 化为 $|AB|$，另一方面按前 $m$ 行作 Laplace 展开，立即同时得到结论 1 与 2。再截取 $A$ 的对应 $r$ 行与 $B$ 的对应 $r$ 列，即可将结论 3 与 4 归结为前两条。

## 复盘

这一证明最精妙之处在于「增广一倍维度，把乘积搬进同一个分块阵」：对 $M=\begin{pmatrix}A&0\\-I_n&B\end{pmatrix}$ 从两个方向计算行列式，一侧用块消元（[[Schur 补与分块行列式消元]]），另一侧用 Laplace 展开，两种算法的结果被迫相等，便自动拼出了乘积子式的展开恒等式。

## 补充

让两组矩阵的列共用同一张取样网格，有限子式求和就过渡到[[Andréief 积分恒等式与矩行列式|两个行列式乘积的重积分]]。

### 两行矩阵的全部二阶子式

把 $a,b\in\mathbb C^n$ 排为矩阵 $A$ 的两行，对 $AA^*$ 用 Cauchy–Binet 公式，
$$
\|a\|^2\|b\|^2-\left|\sum_i a_i\overline{b_i}\right|^2
=\sum_{i<j}|a_i b_j-a_j b_i|^2 .
$$
这是 Lagrange 恒等式的内积形式。右端为零恰好说明所有二阶子式消失，因而两行线性相关。这直接给出[[01 内积、正交分解与 Cauchy–Schwarz 不等式|Cauchy–Schwarz 不等式]]及其取等条件。

若把 $A^*$ 改成 $A^T$，仍有代数恒等式 $\sum a_i^2\sum b_i^2-(\sum a_ib_i)^2=\sum_{i<j}(a_ib_j-a_jb_i)^2$，但复数的平方没有非负性。例如 $a=(1,i)$、$b=(1,0)$ 时右端等于 $-1$。

## 其它视角

### 从两行矩阵的子式看加权方差

取 $w_i>0$，$W=\sum_iw_i$，$\bar x=\sum_iw_i x_i/W$。把 $a_i=\sqrt{w_i}$、$b_i=\sqrt{w_i}\,x_i$ 排成两行。第 $i,j$ 列的二阶子式为 $\sqrt{w_iw_j}(x_j-x_i)$。由上面的 Lagrange 恒等式，
$$
\begin{aligned}
\sum_{i<j}w_iw_j|x_i-x_j|^2
&=W\sum_iw_i|x_i|^2-\left|\sum_iw_ix_i\right|^2\\
&=W\sum_iw_i|x_i-\bar x|^2 .
\end{aligned}
$$
因此即使只知道两两距离，也能算出到质心的加权平方距离之和。式子对复数仍成立，对实向量逐个坐标求和也成立。例如三个质量均为一、边长为 $a$ 的正三角形顶点，到形心的平方距离之和就是 $a^2$。

## 高阶/现代视角

### 子式矩阵与最大的体积伸缩率

在[[19 行列式的交错多线性与乘法公式|外幂的坐标展开]]中令 $v_j=Ae_{i_j}$。若 $A$ 为 $m\times n$ 矩阵，$1\le k\le\min(m,n)$，则

$$
(\bigwedge^k A)e_I=\sum_{|J|=k}\det A[J,I]\,e_J .
$$

因此 $C_k(A)$ 的每一列都记录一个坐标平行体的像。复合两次映射时，按中间坐标 $K$ 求和恰好得到

$$
\det\big((AB)[J,I]\big)=\sum_{|K|=k}\det A[J,K]\,\det B[K,I].
$$

其中左端指乘积矩阵的相应子式。令各 $e_I$ 标准正交。因为 $C_k(U^*)=C_k(U)^*$，故 $U$ 酉时 $C_k(U)^*C_k(U)=C_k(I)=I$。将[[09 奇异值、线性映射伴随与 SVD 分解|奇异值分解]] $A=U\Sigma V^*$ 代入，$\Sigma$ 的非零 $k$ 阶子式只能是 $k$ 个奇异值之积，所以

$$
\|\bigwedge^k A\|_2=\|C_k(\Sigma)\|_2=\sigma_1\cdots\sigma_k .
$$

秩小于 $k$ 时两端同为零。例如 $A=\operatorname{diag}(3,2,1)$ 对三组坐标平面的面积伸缩率依次为 $6,3,2$。任意正交单位向量 $u,v$ 满足 $\|u\wedge v\|^2=\det([u\ v]^*[u\ v])=1$，故斜放的单位正方形面积最多也只能变为 $6$。[[14 友矩阵的奇异值与多项式根的模|多项式根模的乘积估计]]正是把这个上界用于不变子空间。

## 可提炼出的技术和思想

对两行向量组成的矩阵 $A$ 取 $B=A^*$，每个子式和它的共轭配对。由[[Gram 表示与半正定性|Gram 表示]]可见，取等条件也被保留下来，行向量相关恰好对应全部二阶子式为零。

## 应用和例子

**练习**

由 Cauchy–Binet 公式说明：对任意实矩阵 $A_{m\times n}$，为什么总有 $|AA^T|\ge 0$，且等号严格大于零当且仅当 $\operatorname{rank}(A)=m$？

> [!question]- 提示
> 将 $B=A^T$ 代入公式，注意子式转置不变且满行秩等价于至少有一个 $m$ 阶子式非零。

> [!tip]- 答案
> 若 $m>n$，公式 1 得 $|AA^T|=0$（此时 $\operatorname{rank}(A)\le n<m$）。若 $m\le n$，因 $A^T\binom{j_1,\dots,j_m}{1,\dots,m}=A\binom{1,\dots,m}{j_1,\dots,j_m}$，公式 2 化为 $|AA^T|=\sum_{1\le j_1<\cdots<j_m\le n}\left[A\binom{1,\dots,m}{j_1,\dots,j_m}\right]^2\ge 0$。该平方和严格大于 $0$ 当且仅当至少存在一个非零的 $m$ 阶子式，这正是 $\operatorname{rank}(A)=m$。

---
[[21 Laplace 展开定理与分块矩阵 Schur 补|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[23 Cramer 法则与 Vandermonde 行列式|下一页]]
