---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
aliases:
  - Laplace 展开定理
  - Schur 补公式
顺序: 21
出处: 线性代数.docx
原稿段: 1–10
原稿链接: "[线性代数.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0.docx)"
---

## theorem

**Laplace 定理：** 设 $A=(a_{ij})$ 为 $n\times n$ 矩阵。取定 $k$ 个行指标 $1\le i_{1}<i_{2}<\cdots<i_{k}\le n$ 与 $k$ 个列指标 $1\le j_{1}<j_{2}<\cdots<j_{k}\le n$，其 $k$ 阶子式记为

$$
A\begin{pmatrix}i_{1}&i_{2}&\cdots&i_{k}\\j_{1}&j_{2}&\cdots&j_{k}\end{pmatrix}=\begin{vmatrix}a_{i_{1}j_{1}}&a_{i_{1}j_{2}}&\cdots&a_{i_{1}j_{k}}\\a_{i_{2}j_{1}}&a_{i_{2}j_{2}}&\cdots&a_{i_{2}j_{k}}\\\vdots&\vdots&&\vdots\\a_{i_{k}j_{1}}&a_{i_{k}j_{2}}&\cdots&a_{i_{k}j_{k}}\end{vmatrix},
$$

对应的代数余子式记为 $\hat{A}\begin{pmatrix}i_{1}&i_{2}&\cdots&i_{k}\\j_{1}&j_{2}&\cdots&j_{k}\end{pmatrix}$，即 $(-1)^{\sum_{s=1}^{k}(i_{s}+j_{s})}$ 乘以划去这 $k$ 行与 $k$ 列后剩余的 $(n-k)$ 阶余子式。

1. 取定 $k$ 个行 $1\le i_{1}<i_{2}<\cdots<i_{k}\le n$，则

$$
|A|=\sum_{1\le j_{1}<j_{2}<\cdots<j_{k}\le n} A\begin{pmatrix}i_{1}&i_{2}&\cdots&i_{k}\\j_{1}&j_{2}&\cdots&j_{k}\end{pmatrix}\hat{A}\begin{pmatrix}i_{1}&i_{2}&\cdots&i_{k}\\j_{1}&j_{2}&\cdots&j_{k}\end{pmatrix}.
$$

2. 取定 $k$ 个列 $1\le j_{1}<j_{2}<\cdots<j_{k}\le n$，则

$$
|A|=\sum_{1\le i_{1}<i_{2}<\cdots<i_{k}\le n} A\begin{pmatrix}i_{1}&i_{2}&\cdots&i_{k}\\j_{1}&j_{2}&\cdots&j_{k}\end{pmatrix}\hat{A}\begin{pmatrix}i_{1}&i_{2}&\cdots&i_{k}\\j_{1}&j_{2}&\cdots&j_{k}\end{pmatrix}.
$$

**推论（分块矩阵的 Schur 补公式）：** 设 $A_{m\times m},D_{n\times n},B_{m\times n},C_{n\times m}$ 为分块矩阵。当 $A$ 可逆或 $D$ 可逆时，分别有

$$
\begin{vmatrix}A&B\\C&D\end{vmatrix}=|A|\left|D-CA^{-1}B\right|=|D|\left|A-BD^{-1}C\right|.
$$

> [!note]- Remark
> 推论中第一个等式要求 $A$ 可逆，第二个等式要求 $D$ 可逆。矩阵 $D-CA^{-1}B$ 称为 $A$ 在分块矩阵 $\begin{pmatrix}A&B\\C&D\end{pmatrix}$ 中的 **Schur 补**（$A-BD^{-1}C$ 为 $D$ 的 Schur 补）。当 $C=0$ 或 $B=0$ 时，公式退化为分块三角阵的行列式乘积公式 $\begin{vmatrix}A&B\\0&D\end{vmatrix}=|A||D|$，此时并不需要 $A$ 或 $D$ 可逆。

## 直观理解

普通的按一行展开（$k=1$）把行列式按第 $i_1$ 行的 $n$ 个元素逐一拆解；Laplace 展开则是「按一整条 $k$ 行横带」同时拆解。在这 $k$ 行中任选 $k$ 列组成一个小行列式，其搭档恰好是补行补列组成的 $(n-k)$ 阶行列式，二者拼合的奇偶性由符号因子 $(-1)^{\sum(i_s+j_s)}$ 精确补偿。

当矩阵呈分块上三角形式 $\begin{pmatrix}A&B\\0&D\end{pmatrix}$ 时，按前 $m$ 行作 Laplace 展开，只有选定前 $m$ 列的唯一一项非零，立即得到 $|A||D|$。Schur 补公式则是用块初等行变换把左下角 $C$ 消为零，从而回到分块上三角情形。

Laplace 展开的深层本质在于置换群 $S_n$ 的陪集分解：固定前 $k$ 个行号后，每个 $n$ 元置换 $\sigma\in S_n$ 都唯一拆分为「从 $\{1,\dots,n\}$ 中选出 $k$ 个列号的子集选择」以及「这两个互补子集内部的独立置换」。外代数的观点下，这对应于把 $\bigwedge^n V$ 视为 $\bigwedge^k V\wedge \bigwedge^{n-k} V$。

## proof

### Laplace 展开定理

**Step 1**　（按列指标子集拆分置换和）

记 $I=\{i_1<\dots<i_k\}$，其补集按升序排为 $I'=\{i'_1<\dots<i'_{n-k}\}$。由行列式定义，

$$
|A|=\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)\,a_{1,\sigma(1)}\cdots a_{n,\sigma(n)}.
$$

将行乘积按 $I$ 与 $I'$ 分组。对每个 $k$ 元子集 $J=\{j_1<\dots<j_k\}\subseteq\{1,\dots,n\}$，记其补集升序为 $J'=\{j'_1<\dots<j'_{n-k}\}$，令 $\mathcal{S}(J)=\{\sigma\in S_n:\sigma(I)=J\}$，则 $S_n=\bigsqcup_{|J|=k}\mathcal{S}(J)$ 是不交并，于是

$$
|A|=\sum_{1\le j_1<\cdots<j_k\le n}\sum_{\sigma\in\mathcal{S}(J)}\operatorname{sgn}(\sigma)\left(\prod_{s=1}^{k}a_{i_s,\sigma(i_s)}\right)\left(\prod_{t=1}^{n-k}a_{i'_t,\sigma(i'_t)}\right).
$$

**Step 2**　（计算固定子集 $J$ 的置换符号）

对 $\sigma\in\mathcal{S}(J)$，存在唯一的 $\alpha\in S_k$ 与 $\beta\in S_{n-k}$ 满足 $\sigma(i_s)=j_{\alpha(s)}$（$1\le s\le k$）且 $\sigma(i'_t)=j'_{\beta(t)}$（$1\le t\le n-k$）。定义置换 $\pi_I,\pi_J\in S_n$ 将 $(1,\dots,n)$ 分别映至 $(i_1,\dots,i_k,i'_1,\dots,i'_{n-k})$ 与 $(j_1,\dots,j_k,j'_1,\dots,j'_{n-k})$，再令 $\alpha\oplus\beta\in S_n$ 在前 $k$ 个位置按 $\alpha$ 作用、在后 $n-k$ 个位置按 $\beta$ 作用，则

$$
\sigma = \pi_J \circ (\alpha\oplus\beta) \circ \pi_I^{-1}.
$$

计算 $\pi_I$ 的逆序数：因为 $i_1<\dots<i_k$ 且 $i'_1<\dots<i'_{n-k}$，逆序仅出现在前 $k$ 项与后 $n-k$ 项之间。对每个 $i_s$，落在它之后且比它小的数恰好有 $i_s-s$ 个，故

$$
N(\pi_I)=\sum_{s=1}^{k}(i_s-s),\qquad N(\pi_J)=\sum_{s=1}^{k}(j_s-s).
$$

又 $\operatorname{sgn}(\alpha\oplus\beta)=\operatorname{sgn}(\alpha)\operatorname{sgn}(\beta)$，从而

$$
\begin{aligned}
\operatorname{sgn}(\sigma)
&=\operatorname{sgn}(\pi_J)\operatorname{sgn}(\alpha)\operatorname{sgn}(\beta)\operatorname{sgn}(\pi_I) \\
&=(-1)^{\sum_{s=1}^{k}(i_s-s)+\sum_{s=1}^{k}(j_s-s)}\operatorname{sgn}(\alpha)\operatorname{sgn}(\beta) \\
&=(-1)^{\sum_{s=1}^{k}(i_s+j_s)}\operatorname{sgn}(\alpha)\operatorname{sgn}(\beta).
\end{aligned}
$$

**Step 3**　（分离求和得到按行与按列展开）

将 Step 2 的符号关系代回 Step 1，内层求和关于 $\alpha\in S_k$ 和 $\beta\in S_{n-k}$ 完全分离：

$$
\begin{aligned}
|A|
&=\sum_{|J|=k}(-1)^{\sum_{s=1}^{k}(i_s+j_s)}
\left(\sum_{\alpha\in S_k}\operatorname{sgn}(\alpha)\prod_{s=1}^{k}a_{i_s,j_{\alpha(s)}}\right)
\left(\sum_{\beta\in S_{n-k}}\operatorname{sgn}(\beta)\prod_{t=1}^{n-k}a_{i'_t,j'_{\beta(t)}}\right) \\
&=\sum_{1\le j_1<\cdots<j_k\le n} A\begin{pmatrix}i_1&\cdots&i_k\\j_1&\cdots&j_k\end{pmatrix}\hat{A}\begin{pmatrix}i_1&\cdots&i_k\\j_1&\cdots&j_k\end{pmatrix}.
\end{aligned}
$$

对转置矩阵 $A^T$ 应用按行展开公式，由 $|A^T|=|A|$ 以及转置互换子式的行、列指标，立即得到按 $k$ 列展开的公式。

### 分块矩阵的 Schur 补公式

**Step 1**　（分块上三角阵的行列式）

先考虑分块上三角阵 $M=\begin{pmatrix}A&B\\0&D\end{pmatrix}$。对 $M$ 按前 $m$ 行作 Laplace 展开，若所选 $m$ 个列指标中只要有一个大于 $m$，则余子式所在的后 $n$ 行中必然包含至少一列来自前 $m$ 列的全零列，导致对应 $(n\times n)$ 余子式为零。故唯有 $J=\{1,\dots,m\}$ 一项可能非零，其符号为 $(-1)^{2(1+\cdots+m)}=1$，于是

$$
\begin{vmatrix}A&B\\0&D\end{vmatrix}=|A||D|.
$$

同理，对分块下三角阵亦有 $\begin{vmatrix}A&0\\C&D\end{vmatrix}=|A||D|$。

**Step 2**　（块初等消元与矩阵乘积行列式）

当 $A$ 可逆时，用分块下三角阵左乘消去左下块 $C$：

$$
\begin{pmatrix}I_m&0\\-CA^{-1}&I_n\end{pmatrix}\begin{pmatrix}A&B\\C&D\end{pmatrix}
=\begin{pmatrix}A&B\\0&D-CA^{-1}B\end{pmatrix}.
$$

两边取行列式，左端第一因子为分块下三角阵且行列式等于 $|I_m||I_n|=1$，右端为分块上三角阵，由 Step 1 得

$$
\begin{vmatrix}A&B\\C&D\end{vmatrix}=|A|\left|D-CA^{-1}B\right|.
$$

同理，当 $D$ 可逆时，左乘 $\begin{pmatrix}I_m&-BD^{-1}\\0&I_n\end{pmatrix}$ 消去右上块 $B$：

$$
\begin{pmatrix}I_m&-BD^{-1}\\0&I_n\end{pmatrix}\begin{pmatrix}A&B\\C&D\end{pmatrix}
=\begin{pmatrix}A-BD^{-1}C&0\\C&D\end{pmatrix},
$$

两边取行列式即得 $\begin{vmatrix}A&B\\C&D\end{vmatrix}=|D|\left|A-BD^{-1}C\right|$。

## 证明的直观思路

先证明 Laplace 展开定理：通过行列置换把指定的 $k$ 行和 $k$ 列分别移至左上角，将 $S_n$ 中的全部 $n!$ 个置换按前 $k$ 行所取的列指标集合 $J=\{j_1<\dots<j_k\}$ 分组，核对每组内部的符号恰好等于子式与代数余子式乘积的符号。再证明 Schur 补推论：先由 Laplace 展开验证分块三角阵行列式等于对角块行列式之积，再用单位分块三角阵左乘消去非对角块，参见[[Schur 补与分块行列式消元]]。

## 复盘

Laplace 展开的证明依赖两条基本事实：置换群按子集像的不交分解，以及置换复合的符号同态性（参见[[10 群同态的核与像]]）。而在推论的证明中，真正省力的做法是用块初等矩阵做一次线性消元，把一般分块阵化归为分块三角阵，这一思想在后续证明[[22 Cauchy–Binet 公式与子式乘积|Cauchy–Binet 公式]]以及建立[[Schur 补与分块行列式消元]]中都会反复出现。

## 补充

[[Piola 恒等式与散度的变量变换|Jacobi 矩阵的余子式恒等式]]将按行展开和重复行消去用到散度换元，奇异点也无需取逆。

距离平方使普通秩降到至多三，若每个秩一项必须非负，[[33 非负秩与平方距离矩阵的零点模式|对角线上不能抵消的零]]又会迫使所需项数增长。

### 主块奇异时仍可展开

按末行末列展开有
$$
\det\begin{pmatrix}A&u\\v^T&b\end{pmatrix}
=b\det A-v^T\operatorname{adj}(A)u .
$$
末行取 $v_j$ 后再从末列取 $u_i$，剩下的正是删去 $A$ 第 $i$ 行与第 $j$ 列的子式，符号比该代数余子式多一个负号。这给出上式，不需要 $A$ 可逆。

类似地，按列选取 $A+tuv^T$ 的各项，选到两个 $u$ 的项全为零，只换第 $j$ 列的项是 $tv_j$ 乘以将该列换成 $u$ 的行列式。故
$$
\det(A+tuv^T)=\det A+t\,v^T\operatorname{adj}(A)u .
$$
当 $u=v=\mathbf1$ 时一次项系数就是全部代数余子式之和。

记 $A=[\alpha_1\ \cdots\ \alpha_n]$。将 $A+t\mathbf1\mathbf1^T$ 的前 $n-1$ 列从左往右各减去后一列，只有最后一列还含 $t$。比较一次项系数，全部代数余子式之和即
$$
\det[\alpha_1-\alpha_2\ \cdots\ \alpha_{n-1}-\alpha_n\ \ \mathbf1].
$$
若第 $j$ 列除对角元 $x_j$ 外恒为 $a_j$，则矩阵为 $\operatorname{diag}(x_i-a_i)+\mathbf1a^T$，其行列式为 $\prod_i(x_i-a_i)+\sum_j a_j\prod_{i\ne j}(x_i-a_i)$。这里没有除以 $a_j$ 或 $x_j-a_j$。

## 推广

### 矩阵相加时按列选取

记 $A_{I,J}$ 为按递增次序选出的子矩阵，$\sigma(I)=\sum_{i\in I}i$。先在 $A+B$ 中令列集 $J$ 取自 $A$，其余取自 $B$。再按这些列作 Laplace 展开，就有
$$
\det(A+B)=\sum_{|I|=|J|}(-1)^{\sigma(I)+\sigma(J)}
\det A_{I,J}\,\det B_{I^c,J^c}.
$$
空行列式取一。$J$ 为空集或全集时，得到的正是 $\det B$ 与 $\det A$。

### 为什么要再看两阶

若对称矩阵有可逆的 $r$ 阶主块 $M$，将它排在左上角写成 $\begin{pmatrix}M&B\\B^T&C\end{pmatrix}$，记 $S=C-B^TM^{-1}B$。分块消元给出总秩为 $r+r(S)$。对剩余指标集 $J$，包含整个 $M$ 并另加 $J$ 的主子式为 $\det M\det S_{J,J}$。

若所有这样的一阶加边和二阶加边都为零，则先得 $s_{ii}=0$，再得 $-s_{ij}^2=0$，故 $S=0$，总秩就是 $r$。只看一阶加边不够，余块 $\begin{pmatrix}0&1\\1&0\end{pmatrix}$ 的对角线全为零，却有秩二。

## 应用和例子

将 $\det(I+AB)=\det(I+BA)$ 中的一个因子乘以参数，再清去分母，便能比较[[07 矩形矩阵乘积的非零谱与特征多项式|矩形乘积的特征多项式]]。两种乘法顺序只可能改变零根的重数。

**练习**

设 $A\in M_{m\times n},B\in M_{n\times m}$。利用 Schur 补公式比较 $\begin{vmatrix}I_m&-A\\B&I_n\end{vmatrix}$ 的两种展开，你能得到什么关于 $|I_m+AB|$ 与 $|I_n+BA|$ 的恒等式？

> [!question]- 提示
> 分块矩阵的左上块 $I_m$ 与右下块 $I_n$ 均可逆，分别对它们取 Schur 补。

> [!tip]- 答案
> 对 $I_m$ 取 Schur 补得 $|I_m||I_n-BI_m^{-1}(-A)|=|I_n+BA|$；对 $I_n$ 取 Schur 补得 $|I_n||I_m-(-A)I_n^{-1}B|=|I_m+AB|$。因此恒有 Sylvester 行列式恒等式
> $$
> |I_m+AB|=|I_n+BA|.
> $$

### 距离矩阵的相邻差

设 $x_1<\cdots<x_n$，$n\ge2$，$D_{ij}=|x_i-x_j|$，$d_i=x_{i+1}-x_i$。令 $P=[e_1\ \ e_2-e_1\ \cdots\ e_n-e_{n-1}]$，则 $\det P=1$。先对列取差。第 $j+1$ 个新列在前 $j$ 行等于 $d_j$，其后等于 $-d_j$。再对行取差，只有跳变处留下 $-2d_j$。所以
$$
P^TDP=\begin{pmatrix}0&d^T\\d&-2\operatorname{diag}(d)\end{pmatrix},\qquad
\det D=(-2)^{n-1}\prod_i d_i\cdot\frac12\sum_i d_i.
$$
最后一步对右下块取 Schur 补。普通距离矩阵满秩，平方距离矩阵却因 $(x_i-x_j)^2=x_i^2-2x_ix_j+x_j^2$ 至多秩三。

同样，若 $M_{ij}=\max(i,j)$，将第 $j$ 列减去第 $j+1$ 列（从左向右），所得矩阵上三角，前 $n-1$ 个对角元为 $-1$，最后一个为 $n$，故 $\det M=(-1)^{n-1}n$。

### 约束下的非退化性

取实对称矩阵 $B$ 和列满秩的 $C$。令 $V=\ker C^T$，则
$$
K=\begin{pmatrix}B&C\\C^T&0\end{pmatrix}
$$
可逆，当且仅当双线性型 $y^TBx$ 在 $V$ 上非退化。事实上，$K$ 的核由 $x\in V,\ Bx=-Cu$ 描述。给定 $x$，第二个条件有解等价于 $Bx\in\operatorname{im}C=V^\perp$，即对每个 $y\in V$ 都有 $y^TBx=0$。且 $u$ 唯一，故核中非零向量恰对应限制型的非零退化方向。

特别地，若 $C^Tx=0,\ x^TBx=0$ 只有零解，则 $K$ 可逆。反之未必。取 $B=\operatorname{diag}(1,-1,0),\ C=e_3$，限制型非退化，但 $e_1+e_2$ 是非零的迷向向量。

---
[[20 矩阵的迹、循环不变性与迹配对|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[22 Cauchy–Binet 公式与子式乘积|下一页]]
