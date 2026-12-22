---
tags:
- math
- 线性代数
- 类型/定理
顺序: 95
出处: 线性代数.docx
原稿段: '215–221'
原稿链接: "[线性代数.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0.docx)"
---

## proposition

**自伴随算子与 Hermite 矩阵的酉对角化**

酉空间中两组标准正交基之间的过渡矩阵是酉矩阵。

## definition

**定义（酉相似）**：称 $n$ 阶矩阵 $B$ 与 $A$ **酉相似**（记作 $B \sim_U A$，原稿记 $B\sim A$），若存在酉矩阵 $P$ 使得

$$
B = \overline{P'} A P.
$$

**定义（自伴随算子）**：称酉空间 $V$ 上的线性算子 $\varphi$ 为**自伴随算子**（亦称 Hermite 变换），若 $\varphi = \varphi^{*}$。在任意标准正交基下，其矩阵 $C$ 满足 $C = \overline{C'}$（即 Hermite 矩阵）。

## theorem

自伴随算子 $\varphi$ 的全部特征值均为实数（$\lambda\in\mathbb{R}$），且整个空间分解为各不同特征值对应的特征子空间的正交直和：

$$
V = \ker(\varphi - \lambda_{1}I) \perp \dots \perp \ker(\varphi - \lambda_{k}I).
$$

等价的矩阵形式：对任意 $n$ 阶 Hermite 矩阵 $A$，存在酉矩阵 $P$ 使得 $\overline{P'} A P$ 为实对角阵，且 $P$ 的各列向量构成 $A$ 的一组标准正交特征向量。

## 直观理解

实对称矩阵（如三维刚体的惯量张量、弹性力学中的应力张量、二次曲面方程的系数阵）都有一个共同的几何特征：总能找到一组**互相垂直的主轴**（标准正交基），沿着每根主轴，算子仅仅做纯实数倍的拉伸或压缩，既没有剪切，也没有复相位旋转。Hermite 阵与自伴随算子正是把这一「实主轴拉伸」图景从 $\mathbb{R}^n$ 推广到了 $\mathbb{C}^n$。

举一个二阶复 Hermite 阵的例子：$A = \begin{pmatrix}1 & i \\ -i & 1\end{pmatrix}$。其特征多项式为 $(\lambda-1)^2 - 1 = \lambda(\lambda-2)$，特征值为实数 $\lambda_1=2, \lambda_2=0$。求得单位特征向量 $p_1 = \frac{1}{\sqrt{2}}\begin{pmatrix}1 \\ -i\end{pmatrix}$ 与 $p_2 = \frac{1}{\sqrt{2}}\begin{pmatrix}1 \\ i\end{pmatrix}$，核验内积 $(p_1, p_2) = \frac{1}{2}(1\cdot 1 + (-i)\overline{i}) = \frac{1}{2}(1-1)=0$，正交！令 $P=(p_1,p_2)$，便有 $P^* A P = \operatorname{diag}(2, 0)$。

- **自伴随算子与实数的深层类比**：若把线性算子的伴随 $\varphi\mapsto\varphi^*$ 比作复数的共轭 $z\mapsto\overline{z}$，那么自伴随条件 $\varphi^*=\varphi$ 对应实数条件 $\overline{z}=z$。本定理证明了这一类比不止停留在形式上：自伴随算子的谱完全落在实轴 $\mathbb{R}$ 上，并且它绝不会出现任何非平凡的 Jordan 块（几何重数恒等于代数重数）。
- **物理含义**：在量子力学中，所有可观测量（位置、动量、能量、角动量）均由自伴随算子表示，正是本定理保证了测量结果（特征值）必然为实数，且不同测量结果的本征态彼此正交并张成完备态空间。

## proof

### Proposition：标准正交基的过渡矩阵为酉矩阵

**Step 1**　设 $\{e_1,\dots,e_n\}$ 与 $\{f_1,\dots,f_n\}$ 均为 $V$ 的标准正交基，过渡关系为 $f_j = \sum_{i=1}^n p_{ij} e_i$，即 $(f_1,\dots,f_n)=(e_1,\dots,e_n)P$。计算任意两向量的内积：

$$
\delta_{jk} = (f_j, f_k) = \left(\sum_{i=1}^{n} p_{ij} e_i,\ \sum_{l=1}^{n} p_{lk} e_l\right) = \sum_{i=1}^{n} p_{ij}\overline{p_{ik}} = \sum_{i=1}^{n} (\overline{P'})_{ki} P_{ij} = (\overline{P'}P)_{kj}.
$$

从而 $\overline{P'} P = I_n$，即 $P$ 为酉矩阵。

### 定理：自伴随算子的实特征值、正交性与酉对角化

**Step 1**　证明特征值全为实数。设 $\varphi(\alpha)=\lambda\alpha$（$\alpha\ne 0$），利用 $\varphi^*=\varphi$ 与内积的半双线性：

$$
\lambda(\alpha,\alpha) = (\lambda\alpha,\alpha) = (\varphi(\alpha),\alpha) = (\alpha,\varphi^*(\alpha)) = (\alpha,\varphi(\alpha)) = (\alpha,\lambda\alpha) = \overline{\lambda}(\alpha,\alpha).
$$

因 $\alpha\ne 0$ 故 $(\alpha,\alpha)>0$，消去即得 $\lambda = \overline{\lambda}$，从而 $\lambda\in\mathbb{R}$。

**Step 2**　证明不同特征值的特征向量正交。设 $\varphi(\alpha)=\lambda_1\alpha$、$\varphi(\beta)=\lambda_2\beta$，且 $\lambda_1\ne\lambda_2$。由 Step 1 已知 $\lambda_1,\lambda_2\in\mathbb{R}$，于是

$$
\lambda_1(\alpha,\beta) = (\varphi(\alpha),\beta) = (\alpha,\varphi(\beta)) = (\alpha,\lambda_2\beta) = \overline{\lambda_2}(\alpha,\beta) = \lambda_2(\alpha,\beta).
$$

移项得 $(\lambda_1-\lambda_2)(\alpha,\beta)=0$；因 $\lambda_1\ne\lambda_2$，必有 $(\alpha,\beta)=0$。故 $\ker(\varphi-\lambda_i I)\perp\ker(\varphi-\lambda_j I)$（$i\ne j$）。

**Step 3**　对维数 $n=\dim V$ 归纳证明存在由 $\varphi$ 的特征向量构成的标准正交基。当 $n=1$ 时结论显然。假设对 $n-1$ 维酉空间成立，现考察 $n$ 维酉空间 $V$ 上的自伴随算子 $\varphi$：
- 代数基本定理保证特征多项式在 $\mathbb{C}$ 上必有根，故 $\varphi$ 存在至少一个特征值 $\mu_1$（由 Step 1 知 $\mu_1\in\mathbb{R}$）及对应的单位特征向量 $e_1$。
- 令 $W = \operatorname{span}\{e_1\}$，则 $W$ 是 $\varphi$-不变子空间。由[[05 伴随算子与不变子空间的正交对偶|Proposition 1]]，$W^\perp$ 是 $\varphi^*$-不变子空间；又因 $\varphi^*=\varphi$，$W^\perp$ 即为 $\varphi$-不变子空间。
- 限制算子 $\psi = \varphi|_{W^\perp}\in\mathcal{L}(W^\perp)$ 仍满足对一切 $x,y\in W^\perp$ 有 $(\psi(x),y)=(\varphi(x),y)=(x,\varphi(y))=(x,\psi(y))$，故 $\psi$ 是 $(n-1)$ 维酉空间 $W^\perp$ 上的自伴随算子。
- 由归纳假设，$W^\perp$ 存在一组由 $\psi$（亦即 $\varphi$）的特征向量构成的标准正交基 $\{e_2,\dots,e_n\}$。

合并得到 $V$ 的标准正交基 $\{e_1,e_2,\dots,e_n\}$，每个 $e_j$ 均为 $\varphi$ 的特征向量。按互异特征值 $\lambda_1,\dots,\lambda_k$ 将基向量分组，结合 Step 2 即得正交直和分解

$$
V = \ker(\varphi-\lambda_1 I) \perp \dots \perp \ker(\varphi-\lambda_k I).
$$

**Step 4**　翻译为矩阵形式。设 $A$ 为 $n$ 阶 Hermite 矩阵，它定义 $\mathbb{C}^n$（配标准内积）上的自伴随算子 $\varphi(x)=Ax$。令 $P=(e_1,\dots,e_n)$ 为 Step 3 得到的标准正交特征基拼成的矩阵，则由 Proposition 知 $P$ 为酉矩阵，且 $AP = P\Lambda$（$\Lambda=\operatorname{diag}(\mu_1,\dots,\mu_n)$ 为实对角阵），左乘 $\overline{P'}=P^{-1}$ 即得 $\overline{P'}AP = \Lambda$。

> [!note]- Remark
> **实对称矩阵的实正交对角化**：若 $A$ 为实对称矩阵，Step 1 已经保证它在 $\mathbb{C}$ 上的特征值全为**实数** $\mu_1\in\mathbb{R}$。因此齐次实线性方程组 $(A-\mu_1 I)x=0$ 必有**实非零解** $e_1\in\mathbb{R}^n$！于是整个归纳过程可以完全停留在实欧氏空间 $\mathbb{R}^n$ 中进行，最终得到**实正交矩阵** $Q$ 使得 $Q^T A Q = \Lambda$。

## 证明的直观思路

1. **过渡矩阵为酉矩阵**：将新标准正交基按旧基展开，直接计算内积矩阵即得 $P^* P = I_n$。
2. **特征值为实数**：对 $\varphi(\alpha)=\lambda\alpha$（$\alpha\ne 0$），在 $(\varphi(\alpha),\alpha)$ 中把 $\varphi$ 移到右边，两相比较立得 $\lambda=\overline{\lambda}$。
3. **不同特征值对应的特征子空间正交**：对 $\varphi(\alpha)=\lambda_1\alpha$ 与 $\varphi(\beta)=\lambda_2\beta$，同样把 $\varphi$ 从左移到右，得 $(\lambda_1-\lambda_2)(\alpha,\beta)=0$。
4. **完全正交直和分解（酉对角化）**：对空间维数 $n$ 施数学归纳法。在复数域上 $\varphi$ 必有特征值 $\lambda$（实数）及单位特征向量 $e_1$；令 $U=\operatorname{span}\{e_1\}$，由[[05 伴随算子与不变子空间的正交对偶|不变子空间的正交对偶]]与 $\varphi^*=\varphi$，正交补 $U^\perp$ 仍是 $\varphi$-不变子空间且 $\varphi|_{U^\perp}$ 仍自伴随，归纳即得整组标准正交特征基。

## 复盘

- **归纳降阶的关键闭环**：本节证明的真正核心只有一句话——「自伴随性让一维不变子空间的正交补自动仍是不变子空间」。下一章的[[01 正规算子的基本性质与 Schur 三角化定理|正规算子与 Schur 定理]]正是将这一机制推向极致的产物：对一般矩阵只需保留单侧不变子空间即可做到上三角化，而对正规算子则能像自伴随算子一样完整对角化。
- **对比一般矩阵**：一般矩阵即便在 $\mathbb{C}$ 上也可能无法对角化（参见第 3 章[[20 Jordan 标准型与矩阵多项式函数|Jordan 标准型]]），而 Hermite 条件彻底消灭了所有高阶 Jordan 块。

## 可提炼出的技术和思想

若只要求实谱，严格上三角矩阵也符合条件。要沿用[[子空间维数与非零交向量|两子空间交为零时的维数估计]]，就得改选一个与实谱条件不相容的子空间。实谱矩阵总有 $\operatorname{tr}(A^2)=\sum_i\lambda_i^2\ge0$，而实斜对称矩阵满足 $\operatorname{tr}(A^2)=-\sum_{ij}a_{ij}^2$。因此只需知道一个实谱矩阵的对称部分，就能在给定的实谱矩阵子空间里唯一确定它。

## 应用和例子

**实数域上如何直接找到特征值。** 设 $T=T^*$ 作用在非零的 $n$ 维实内积空间上。选 $v\ne0$，由于 $v,Tv,\ldots,T^nv$ 线性相关，存在非零实多项式 $p$ 使 $p(T)v=0$。

困难在于实多项式未必有实根。但若不可约二次因子为 $t^2+bt+c$，则 $4c>b^2$，自伴性使配方后的第一项是范数平方，

$$
\big((T^2+bT+cI)x,x\big)
=\|(T+\tfrac b2I)x\|^2+(c-\tfrac{b^2}4)\|x\|^2>0
\quad(x\ne0).
$$

所以每个这样的二次因子作用后都可逆。将 $p$ 在实数域上分解成一次与不可约二次因子。若所有一次因子也可逆，则 $p(T)$ 可逆，与 $p(T)v=0$ 矛盾。故有某个实数 $\lambda$ 使 $T-\lambda I$ 不可逆。取单位特征向量后，其正交补仍保持不变，限制算子仍自伴。归纳即得实正交特征基。若去掉自伴性，平面直角旋转 $J$ 满足 $J^2+I=0$，上述配方的正性就会失效。

**允许改变内积时。** 实算子在某种内积下自伴，当且仅当它可在实数域对角化。必要性由实谱定理得到。反过来，若已有一组实特征基，规定它为标准正交基即可。若 $A=S\Lambda S^{-1}$，则相应的内积矩阵为 $G=(S^{-1})^TS^{-1}$，直接相乘知 $A^TG=GA$。这也解释了为什么在固定内积下，仅有实特征基还不够。

无向图的邻接矩阵实对称，平方后非对角元等于公共邻点数。[[16 邻接矩阵的幂与友谊定理|友谊定理]]把共同邻点的限制化为特征值及其整数重数的限制。

### 实对称矩阵的正交对角化

求正交矩阵 $P$，使 $P'AP$ 为对角阵，其中

$$
A=\begin{pmatrix}
4&2&2\\
2&4&2\\
2&2&4
\end{pmatrix}.
$$

这里的撇号表示转置。

**Step 1**　求特征值和特征向量。

$$
\begin{aligned}
|\lambda I-A|
&=\begin{vmatrix}
\lambda-4&-2&-2\\
-2&\lambda-4&-2\\
-2&-2&\lambda-4
\end{vmatrix}\\
&=(\lambda-8)(\lambda-2)^2.
\end{aligned}
$$

因此 $\lambda_1=8$，$\lambda_2=\lambda_3=2$。分别解齐次线性方程组 $(\lambda I-A)x=0$。

当 $\lambda=8$ 时，三个分量相等，取基础解系

$$
\eta_1=(1,1,1)'.
$$

当 $\lambda=2$ 时，方程组化为 $x_1+x_2+x_3=0$，取基础解系

$$
\eta_2=(-1,1,0)',\qquad \eta_3=(-1,0,1)'.
$$

**Step 2**　只对同一特征值下的两个向量做正交化。

实对称矩阵属于不同特征值的特征向量必正交，所以 $\eta_1$ 已经垂直于 $\eta_2,\eta_3$。但 $\eta_2'\eta_3=1$，后两个向量还不垂直。用 Gram–Schmidt 方法，从 $\eta_3$ 中减去它在 $\eta_2$ 上的投影，得

$$
\begin{aligned}
\xi_2&=\eta_2=(-1,1,0)',\\
\xi_3&=\eta_3-\frac{\eta_2'\eta_3}{\eta_2'\eta_2}\eta_2\\
&=\eta_3-\frac12\eta_2
=\left(-\frac12,-\frac12,1\right)'.
\end{aligned}
$$

**Step 3**　把三个向量单位化，按列排成 $P$。

将 $\eta_1,\xi_2,\xi_3$ 化为单位向量，得到

$$
\begin{aligned}
v_1&=\left(\frac1{\sqrt3},\frac1{\sqrt3},\frac1{\sqrt3}\right)',\\
v_2&=\left(-\frac1{\sqrt2},\frac1{\sqrt2},0\right)',\\
v_3&=\left(-\frac1{\sqrt6},-\frac1{\sqrt6},\frac2{\sqrt6}\right)'.
\end{aligned}
$$

令

$$
P=(v_1,v_2,v_3)=
\begin{pmatrix}
\frac1{\sqrt3}&-\frac1{\sqrt2}&-\frac1{\sqrt6}\\[5pt]
\frac1{\sqrt3}&\frac1{\sqrt2}&-\frac1{\sqrt6}\\[5pt]
\frac1{\sqrt3}&0&\frac2{\sqrt6}
\end{pmatrix}.
$$

由 $Av_1=8v_1$、$Av_2=2v_2$、$Av_3=2v_3$ 以及 $P'P=I$，得

$$
P'AP=\begin{pmatrix}
8&0&0\\
0&2&0\\
0&0&2
\end{pmatrix}.
$$

**注**　上述方法也适用于 Hermite 矩阵。此时取标准正交特征向量组成酉矩阵 $P$，相应的对角阵为 $\overline{P'}AP=P^*AP$。

> [!note]- Remark
> 1. 原稿中把「标准正交基」简写为「正交基」，严格来说须是**标准**正交基（单位正交基），其过渡矩阵才满足 $P^* P = I_n$；若仅仅两两正交而长度不一，过渡矩阵只是酉阵乘以对角缩放阵。
> 2. 注意对比本章第 1 节与本节的两种对角化：[[01 Hermite 矩阵的复相合对角化与正定判据|复相合对角化]]只要求可逆阵 $C$ 满足 $C^* A C = \Lambda$，对角元不是特征值（只有正负个数与原阵相同）；本节的**酉对角化**要求变换矩阵 $P$ 为**酉矩阵**（$P^* = P^{-1}$），因此 $P^* A P = P^{-1} A P$ 同时是复相合又是相似变换，对角元恰好就是 $A$ 的全部特征值。

**练习**

1. 既然 Hermite 矩阵 $A$ 总能酉相似于实对角阵 $\Lambda = P^* A P$，是否任何特征值全为实数的矩阵都是 Hermite 矩阵？

> [!question]- 提示
> 构造一个 $2\times 2$ 非对称上三角实矩阵。

> [!tip]- 答案
> 不是。例如 $A = \begin{pmatrix}1 & 1 \\ 0 & 2\end{pmatrix}$ 或 $B = \begin{pmatrix}1 & 1 \\ 0 & 1\end{pmatrix}$，特征值全为实数，但显然不是 Hermite 矩阵。准确刻画是：**正规矩阵**（满足 $A^* A = A A^*$）且特征值全为实数，才等价于 Hermite 矩阵（见下一章[[07 正定算子与半正定平方根的唯一性|半正定平方根的唯一性]]）。

### 可实对角化的矩阵子空间

若实矩阵子空间的每个元素都可实对角化，它与严格上三角矩阵空间的交只能为零，因为可对角化的幂零矩阵为零。因此维数至多为 $n^2-n(n-1)/2=n(n+1)/2$。全体实对称矩阵由谱定理达到此界。这里允许不同矩阵各自选基。

### 自伴算子的奇次幂确定原算子

若 $A,B$ 自伴，$f$ 是在两者谱的并集上单射的实多项式，则 $f(A)=f(B)$ 推出 $A=B$。事实上在有限集 $f(\sigma(A)\cup\sigma(B))$ 上插值出多项式 $p$，使得 $p(f(t))=t$ 对两组特征值都成立。分别酉对角化即有 $A=p(f(A))=p(f(B))=B$，无需先假设两者交换。特别地，相同的正奇次幂确定同一个自伴算子，偶次幂却不能区分 $I$ 与 $-I$。

---
[[14 Givens 旋转、Householder 反射与 QR 分解|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[16 Rayleigh 商与 Courant–Fischer 极值原理|下一页]]
