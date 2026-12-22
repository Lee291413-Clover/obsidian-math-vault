---
tags:
- math
- 线性代数
- 类型/定理
顺序: 105
出处: 线性代数.docx
原稿段: '222–227'
原稿链接: "[线性代数.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0.docx)"
原稿定位: ["H227"]
---

## definition

**正规算子的基本性质与 Schur 三角化定理**

**定义（正规算子）**：称内积空间 $V$ 上的线性算子 $\varphi$ 为**正规算子**，若它与自身的伴随算子可交换：

$$
\varphi\varphi^{*} = \varphi^{*}\varphi.
$$

## proposition

若 $\varphi$ 是实（或复）正规算子，则其任意实（或复）系数多项式 $f(\varphi)$ 也是正规算子。

## lemma

**引理 1**：线性算子 $\varphi$ 是正规算子 $\iff$ 对一切 $\alpha\in V$ 成立 $\|\varphi(\alpha)\|=\|\varphi^{*}(\alpha)\|$。由此立得：

$$
\ker(\varphi)=\ker(\varphi^{*}) \perp \operatorname{Im}(\varphi^{*})=\operatorname{Im}(\varphi).
$$

**引理 2**：若正规算子（矩阵）酉相似于一个上三角矩阵，则该上三角矩阵必为对角矩阵（将上三角阵直接代入正规矩阵的定义式 $T^*T=TT^*$ 比较对角元即可推出所有非对角元均为零）。

## theorem

**定理（正规算子的特征子空间）**：若 $\varphi$ 为正规算子，则对任意 $\lambda\in\mathbb{C}$ 及互异特征值 $\lambda_i\ne\lambda_j$，成立

$$
\ker(\varphi-\lambda I)=\ker(\varphi^{*}-\overline{\lambda}I),\qquad \ker(\varphi-\lambda_{i}I)\perp\ker(\varphi-\lambda_{j}I).
$$

**Schur 三角化定理**：
- 任意 $n$ 阶**复矩阵** $A$ 均酉相似于一个上三角矩阵（主对角元为 $A$ 的全部特征值）：

$$
U^{*} A U = \begin{pmatrix}\lambda_{1}&&*\\&\ddots&\\&&\lambda_{n}\end{pmatrix};
$$

- 任意 $n$ 阶**实矩阵** $A$ 均正交相似于一个准上三角矩阵（实 Schur 型）：

$$
Q^{T} A Q = \begin{pmatrix}A_{1}&&*\\&\ddots&\\&&\lambda_{k}\end{pmatrix},
$$

其中 $\lambda_k\in\mathbb{R}$ 为实特征值，每个 $2\times 2$ 对角块形如 $A_{i}=\begin{pmatrix}a_{i}&b_{i}\\-b_{i}&a_{i}\end{pmatrix}$（对应一对共轭复特征值 $a_i\pm b_i i$，$b_i\ne 0$）。

> [!note]- Remark
> 1. **符号勘误**：原稿中 $2\times 2$ 对角块写为 $A_i=\begin{pmatrix}a_i & b_i \\ -b_i & a\end{pmatrix}$，右下角元素漏了下标 $i$，应为 $a_i$。此外，严格来说一般**非正规**实矩阵在实 Schur 型中的 $2\times 2$ 对角块只需是特征值为 $a_i\pm b_i i$ 的任意 $2\times 2$ 实矩阵块（迹为 $2a_i$、行列式为 $a_i^2+b_i^2$，未必具有斜对称非对角元 $\pm b_i$）；当矩阵进一步是**实正规矩阵**时（见[[05 实正规矩阵的正交标准型与特例|实正规矩阵的正交标准型]]），$2\times 2$ 块才强制取 $\begin{pmatrix}a_i & b_i \\ -b_i & a_i\end{pmatrix}$ 的纯旋转伸缩形式，且上三角星号块全部归零。
> 2. **多项式保持正规性**：因 $\varphi$ 与 $\varphi^*$ 可交换，对任意复系数多项式 $f(x)=\sum_{k=0}^m c_k x^k$，其伴随为 $f(\varphi)^*=\sum_{k=0}^m \overline{c_k}(\varphi^*)^k = \overline{f}(\varphi^*)$，展开乘积时每一项 $\varphi^j$ 都与 $(\varphi^*)^l$ 可交换，故 $f(\varphi)f(\varphi)^*=f(\varphi)^*f(\varphi)$。特别地，取 $f(x)=x-\lambda$ 即知 $\varphi-\lambda I$ 仍为正规算子。

## 直观理解

自伴随算子（$\varphi^*=\varphi$）、反自伴随算子（$\varphi^*=-\varphi$）与酉算子（$\varphi^*=\varphi^{-1}$）都满足 $\varphi\varphi^*=\varphi^*\varphi$，它们全部是正规算子的特例。本节将两条关键线索汇合：
- **Schur 定理**对**任意**复矩阵无条件成立——只要允许上三角星号存在，总能找到一组标准正交基把算子化为上三角阵（不需要可对角化，也没有 Jordan 块那么脆弱）；
- **引理 2**说明正规性恰好是一把「清零筛」——一旦正规矩阵被酉相似化成上三角阵，星号区域会立刻全部塌缩为零。

两相结合，立刻在下一节引爆[[02 复正规矩阵的酉谱分解|复正规矩阵的谱分解定理]]。

## proof

### 引理 1：正规性的范数刻画与核像正交

**Step 1**　对任意 $\alpha\in V$，将范数平方差写成自伴随算子 $H = \varphi^*\varphi - \varphi\varphi^*$ 的二次型：

$$
\|\varphi(\alpha)\|^2 - \|\varphi^*(\alpha)\|^2 = (\varphi(\alpha),\varphi(\alpha)) - (\varphi^*(\alpha),\varphi^*(\alpha)) = (\alpha, \varphi^*\varphi(\alpha)) - (\alpha, \varphi\varphi^*(\alpha)) = (\alpha, H\alpha).
$$

若 $\varphi$ 正规，则 $H=0$，立得 $\|\varphi(\alpha)\|=\|\varphi^*(\alpha)\|$。反之，若对一切 $\alpha\in V$ 有 $(\alpha, H\alpha)=0$，在酉空间中由极化展开（将 $x\pm y$ 与 $x\pm iy$ 代入 $(z, Hz)=0$）：

$$
(x, Hy) = \frac{1}{4}\Big[(x+y, H(x+y)) - (x-y, H(x-y)) + i(x+iy, H(x+iy)) - i(x-iy, H(x-iy))\Big] = 0.
$$

（若在实欧氏空间中，因 $H^*=H$ 对称，直接由 $(x+y,H(x+y))-(x-y,H(x-y))=4(x,Hy)=0$ 同样可得。）由内积非退化性知 $H=0$，即 $\varphi^*\varphi=\varphi\varphi^*$。

**Step 2**　推导核与像的重合及正交性。由 $\|\varphi(\alpha)\|=\|\varphi^*(\alpha)\|$ 立刻得到

$$
\alpha\in\ker(\varphi) \iff \|\varphi(\alpha)\|=0 \iff \|\varphi^*(\alpha)\|=0 \iff \alpha\in\ker(\varphi^*).
$$

结合第 4 章[[05 伴随算子与不变子空间的正交对偶|核像正交对偶]] $\operatorname{Im}(\varphi) = (\ker\varphi^*)^\perp$ 与 $\operatorname{Im}(\varphi^*) = (\ker\varphi)^\perp$，立得

$$
\operatorname{Im}(\varphi) = (\ker\varphi^*)^\perp = (\ker\varphi)^\perp = \operatorname{Im}(\varphi^*),
$$

且 $\ker(\varphi)=\ker(\varphi^*) \perp \operatorname{Im}(\varphi^*)=\operatorname{Im}(\varphi)$。

### 引理 2：上三角正规矩阵必为对角阵

**Step 1**　设上三角矩阵 $T=(t_{ij})_{n\times n}$（$i>j$ 时 $t_{ij}=0$）满足正规条件 $T^*T = TT^*$。对第 $1$ 行与第 $1$ 列，分别计算乘积的 $(1,1)$ 元：

$$
(T^*T)_{11} = \sum_{k=1}^{n} |t_{k1}|^2 = |t_{11}|^2, \qquad (TT^*)_{11} = \sum_{j=1}^{n} |t_{1j}|^2 = |t_{11}|^2 + \sum_{j=2}^{n} |t_{1j}|^2.
$$

两式相等即得 $\sum_{j=2}^n |t_{1j}|^2 = 0$，从而第 $1$ 行非对角元 $t_{12}=\dots=t_{1n}=0$。

**Step 2**　归纳设前 $m-1$ 行的非对角元已全为零（即当 $k < m$ 且 $j\ne k$ 时 $t_{kj}=0$）。考察第 $m$ 个对角元：

$$
(T^*T)_{mm} = \sum_{k=1}^{m} |t_{km}|^2 = |t_{mm}|^2, \qquad (TT^*)_{mm} = \sum_{j=m}^{n} |t_{mj}|^2 = |t_{mm}|^2 + \sum_{j=m+1}^{n} |t_{mj}|^2.
$$

两式相等得 $t_{m,m+1}=\dots=t_{mn}=0$。由数学归纳法，所有非对角元均为零，故 $T$ 为对角阵。

### 定理：正规算子的特征子空间

**Step 1**　因 $\varphi$ 正规，对任意 $\lambda\in\mathbb{C}$，$\psi = \varphi - \lambda I$ 仍正规，且 $\psi^* = \varphi^* - \overline{\lambda}I$。直接应用引理 1 得

$$
\ker(\varphi-\lambda I) = \ker(\psi) = \ker(\psi^*) = \ker(\varphi^* - \overline{\lambda}I).
$$

**Step 2**　设 $\lambda_i\ne\lambda_j$，$\alpha\in\ker(\varphi-\lambda_i I)$，$\beta\in\ker(\varphi-\lambda_j I)$。由 Step 1 亦有 $\varphi^*(\beta)=\overline{\lambda_j}\beta$，于是

$$
\lambda_i(\alpha,\beta) = (\varphi(\alpha),\beta) = (\alpha, \varphi^*(\beta)) = (\alpha, \overline{\lambda_j}\beta) = \lambda_j(\alpha,\beta).
$$

整理得 $(\lambda_i-\lambda_j)(\alpha,\beta)=0$。因 $\lambda_i\ne\lambda_j$，必有 $(\alpha,\beta)=0$，故 $\ker(\varphi-\lambda_i I)\perp\ker(\varphi-\lambda_j I)$。

### Schur 三角化定理

**Step 1**　（复 Schur 定理）　对阶数 $n$ 施数学归纳法。$n=1$ 时平凡成立。设对 $n-1$ 阶复矩阵成立，考察 $n$ 阶复矩阵 $A$：
- 特征多项式在 $\mathbb{C}$ 上必有根 $\lambda_1$，取对应单位特征向量 $q_1\in\mathbb{C}^n$（$A q_1 = \lambda_1 q_1$，$\|q_1\|=1$）。
- 将 $\{q_1\}$ 扩充为 $\mathbb{C}^n$ 的标准正交基 $\{q_1, q_2,\dots,q_n\}$，令酉矩阵 $Q_1 = \begin{pmatrix}q_1 & W\end{pmatrix}$。直接分块计算：

$$
Q_1^* A Q_1 = \begin{pmatrix}q_1^* \\ W^*\end{pmatrix} \begin{pmatrix}\lambda_1 q_1 & AW\end{pmatrix} = \begin{pmatrix}\lambda_1 & q_1^* A W \\ 0 & W^* A W\end{pmatrix}.
$$

- 对 $(n-1)\times(n-1)$ 矩阵 $B = W^* A W$ 应用归纳假设，存在 $(n-1)$ 阶酉矩阵 $V$ 使 $V^* B V = T_1$ 为上三角阵。令酉矩阵 $U = Q_1 \begin{pmatrix}1 & 0 \\ 0 & V\end{pmatrix}$，则

$$
U^* A U = \begin{pmatrix}1 & 0 \\ 0 & V^*\end{pmatrix} \begin{pmatrix}\lambda_1 & q_1^* A W \\ 0 & B\end{pmatrix} \begin{pmatrix}1 & 0 \\ 0 & V\end{pmatrix} = \begin{pmatrix}\lambda_1 & q_1^* A W V \\ 0 & T_1\end{pmatrix},
$$

即为上三角矩阵。

**Step 2**　（实 Schur 定理）　对实矩阵 $A\in\mathbb{R}^{n\times n}$ 按阶数 $n$ 作强归纳（$n=1,2$ 显然）。若 $A$ 有实特征值 $\lambda_1\in\mathbb{R}$，取单位实特征向量 $q_1\in\mathbb{R}^n$，完全仿照 Step 1 用实正交阵降 $1$ 阶。

若 $A$ 有非实特征值 $a+bi$（$a,b\in\mathbb{R}, b\ne 0$），取复特征向量 $z=u+iv$（$u,v\in\mathbb{R}^n$）。由 $A(u+iv)=(a+bi)(u+iv)$ 分离实部与虚部：

$$
Au = a u - b v, \qquad Av = b u + a v.
$$

下面验证 $u,v$ 在 $\mathbb{R}$ 上线性无关：若存在不全为零的实数使 $c_1 u + c_2 v = 0$，不妨设 $v=ku$（$k\in\mathbb{R}$），则 $z=(1+ik)u$ 与实向量 $u$ 共线，从而 $Au=(a+bi)u$ 与 $Au\in\mathbb{R}^n$ 矛盾（因 $b\ne 0$）。故 $U_2 = \operatorname{span}_{\mathbb{R}}\{u,v\}$ 是 $A$ 的 $2$ 维实不变子空间。

在 $U_2$ 中取标准正交基 $\{q_1, q_2\}$，并扩充为 $\mathbb{R}^n$ 的标准正交基 $Q_1 = \begin{pmatrix}q_1 & q_2 & W\end{pmatrix}$。因 $U_2$ 为 $A$-不变子空间，必有

$$
Q_1^T A Q_1 = \begin{pmatrix}A_1 & Q_0^T A W \\ 0 & W^T A W\end{pmatrix},
$$

其中 $2\times 2$ 实矩阵块 $A_1$ 与 $\begin{pmatrix}a & b \\ -b & a\end{pmatrix}$ 在 $\mathbb{R}$ 上相似（特征值恰为 $a\pm bi$）。对右下 $(n-2)\times(n-2)$ 实矩阵 $W^T A W$ 应用归纳假设，即得整张实 Schur 准上三角化。

## 证明的直观思路

1. **引理 1**：由 $\|\varphi(\alpha)\|^2 - \|\varphi^*(\alpha)\|^2 = (\alpha, (\varphi^*\varphi-\varphi\varphi^*)\alpha)$，结合复极化恒等式（或半双线性形式恒零判据）即可推出两者的充要等价；核像正交直接借助第 4 章的核像对偶关系 $\ker\psi^*=(\operatorname{Im}\psi)^\perp$。
2. **引理 2**：设上三角矩阵 $T=(t_{ij})$ 满足 $T^*T=TT^*$，依次比较第 $1,2,\dots,n$ 个主对角元：$(TT^*)_{11} = \sum_{j=1}^n |t_{1j}|^2$ 而 $(T^*T)_{11} = |t_{11}|^2$，立得第一行除 $t_{11}$ 外全为零，逐行归纳即得 $T$ 为对角阵。
3. **特征子空间定理**：对正规算子 $\varphi-\lambda I$ 直接套用引理 1 立得 $\ker(\varphi-\lambda I)=\ker(\varphi^*-\overline{\lambda}I)$；再用这个恒等式把左边的 $\varphi$ 搬到右边即得不同特征值特征子空间正交。
4. **Schur 三角化定理**：复矩阵情形对阶数 $n$ 归纳——取特征值 $\lambda_1$ 与单位特征向量 $q_1$，扩充为标准正交基 $Q_1=(q_1, Q_2)$，算出 $Q_1^* A Q_1$ 的第一列只有 $(\lambda_1, 0,\dots,0)^T$，对右下 $(n-1)\times(n-1)$ 块施归纳即得。实矩阵情形同理，但遇到共轭复特征值 $a\pm bi$（$b\ne 0$）时，取复特征向量 $z=u+iv$ 的实部与虚部张成 $2$ 维实不变子空间，正交化后一次降 $2$ 阶。

## 复盘

- **Schur 定理为何比 Jordan 型更受青睐**：Jordan 标准型虽然对非对角元消得更彻底，但变换矩阵一般不是酉矩阵（甚至可能高度病态）；Schur 定理只牺牲了上三角星号，却换来了**酉矩阵**的保距、保范、数值稳定性质。许多关于特征值迹、行列式与 Cayley–Hamilton 定理的简洁证明都可以直接通过 Schur 上三角化一步读出。
- **特征值与迹/行列式**：由 $U^* A U = T$ 立得 $\operatorname{tr}(A)=\sum_{i=1}^n \lambda_i$ 与 $\det(A)=\prod_{i=1}^n \lambda_i$，且对任意多项式 $p$，$p(A)$ 的特征值就是 $p(\lambda_i)$。

## 补充

### 一块不变子空间何时自动带来不变正交补

设 $T=\begin{pmatrix}A&C\\0&B\end{pmatrix}$ 正规。比较 $TT^*$ 与 $T^*T$ 的左上块，
$$
AA^*+CC^*=A^*A .
$$
取迹得 $\sum_{i,j}|c_{ij}|^2=\operatorname{tr}(CC^*)=0$，故 $C=0$。此时再逐块比较，$A,B$ 均正规。因此在有限维内积空间中，正规算子的任一不变子空间的正交补也不变。做这一步之前，不能直接把限制算子的伴随写成原算子伴随的限制。

## 推广

### 由伸缩分解或高次幂恢复交换

有限维复矩阵 $A$ 正规当且仅当 $A$ 与 $A^*A$ 交换。只证充分性。$A$ 保留自伴矩阵 $A^*A$ 的每个特征空间，在相应的正交直和上分块。各块 $B$ 满足 $B^*B=\lambda I$，当 $\lambda=0$ 时 $B=0$，其余情形 $B/\sqrt\lambda$ 酉，故各块都正规。

另一组充要条件为
$$
r(A)=r(A^2),\qquad [A^2,A^*]=[A^3,A^*]=0 .
$$
必要性由正规矩阵的谱分解即得。反过来，因 $\ker A=\ker A^2$，并且 $A^*$ 与 $A^2$ 交换，$\ker A$ 对 $A^*$ 也不变。故在 $\ker A$ 及其正交补上 $A=0\oplus B$，$B$ 可逆。于是 $B^*$ 与 $B^3(B^2)^{-1}=B$ 交换。若去掉秩条件，二阶非零幂零块的平方、立方都是零，两个交换条件都成立，却不正规。

## 注意

### 若只要求与普通转置交换

设 $M\subset M_n(\mathbb C)$ 为复线性子空间，每个 $X\in M$ 都满足 $X^TX=XX^T$。这里没有取共轭，不能直接使用正规矩阵谱定理。实际上最大复维数为 $n(n+1)/2$，由全部复对称矩阵达到。

为证上界，暂将矩阵空间看成实空间。令 $S$ 由 $X=A+iB$ 组成，其中 $A$ 为实严格上三角阵，$B$ 为实严格下三角阵。若 $X\in M\cap S$，比较等式对角元的实部得
$$
\sum_{j<i}(a_{ji}^2+b_{ij}^2)=\sum_{j>i}(a_{ij}^2+b_{ji}^2).
$$
$i=1$ 时右侧各项均为零，每次取下一个 $i$，左边各项都已在此前证明为零，故右边也全为零。于是 $A=B=0$。因 $\dim_{\mathbb R}S=n(n-1)$，有 $2\dim_{\mathbb C}M+n(n-1)\le2n^2$，即得上界。

## 应用和例子

由非实特征值对应的特征向量的实部和虚部得到[[04 实 Schur 分解与共轭特征值的二维不变子空间|实 Schur 分解]]中的二维不变平面。若矩阵正规，各块之间的耦合消失，二维块还能在标准正交基下写成旋转与等比伸缩的复合。单看块间耦合却不足以判定正规性。例如

$$
A=\begin{pmatrix}0&-2\\1/2&0\end{pmatrix}\oplus[3],\qquad
A^TA=\operatorname{diag}(1/4,4,9),\qquad
AA^T=\operatorname{diag}(4,1/4,9).
$$

这里两个块已互相分离，长度随方向变化的现象仍留在第一个块内。

**练习**

1. 利用引理 1 迅速判断：若矩阵 $A$ 正规且满足 $A^k = O$（幂零矩阵），则 $A$ 必须是什么矩阵？

> [!question]- 提示
> 先证正规矩阵满足 $\ker(A^2)=\ker(A)$，再逐步降幂。

> [!tip]- 答案
> $A$ 必须是零矩阵 $O$。事实上，若 $A^2 x = 0$，令 $y=Ax$，则 $Ay=0$；由引理 1 知 $A^* y = 0$，于是 $\|Ax\|^2 = (Ax, Ax) = (x, A^* A x) = (x, A^* y) = 0$，即 $Ax=0$。由此递推得 $\ker(A^k)=\ker(A)$；当 $A^k=O$ 时 $\ker(A)=\mathbb{C}^n$，故 $A=O$。这也直观解释了为何正规矩阵不可能有非平凡 Jordan 块。

---
[[24 严格增生矩阵与 Hermite 部分|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[02 复正规矩阵的酉谱分解|下一页]]
