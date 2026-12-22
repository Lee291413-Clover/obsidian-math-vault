---
tags:
- math
- 线性代数
- 类型/定理
顺序: 81
出处: 线性代数.docx
原稿段: '164–175'
原稿链接: "[线性代数.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0.docx)"
---

## definition

**对称阵（Hermite 矩阵与复相合）**

Hermite 矩阵 $A=\overline{A'}$，对应的 Hermite 型为 $f(x_{1},\dots,x_{n})=\overline{x'}Ax$。

复相合（合同）：称 $A\simeq B$，若存在非奇异矩阵 $C$ 使得 $B=\overline{C'}AC$。复相合变换是指在复数域上对第 $i$ 行施以初等行变换后，再对第 $i$ 列施以相应的共轭初等列变换。

## theorem

**定理 1**：若 $A$ 是 Hermite 矩阵，则存在非奇异矩阵 $C$ 使得 $\Lambda=\overline{C'}AC$ 为对角阵，且对角元全为实数。

**初等变换法**：对增广矩阵 $\begin{pmatrix}A & I\end{pmatrix}$ 同时作复相合变换：

$$
\begin{pmatrix}A & I\end{pmatrix} \xrightarrow{\text{复相合变换}} \overline{C'}\begin{pmatrix}A & I\end{pmatrix}C \quad \text{（仅对左块行/列成对变换，右块仅同步行变换）} \longrightarrow \begin{pmatrix}\Lambda & L\end{pmatrix} \implies C=\overline{L'}.
$$

> [!note]- Remark
> 原稿将初等变换法的增广阵写为 $\overline{C'}\begin{pmatrix}A & I\end{pmatrix}C=\begin{pmatrix}\Lambda & L\end{pmatrix}$ 并推出 $C=\overline{L'}$。按分块乘法严格核算：对左块 $A$ 既左乘 $\overline{C'}$ 又右乘 $C$ 得 $\overline{C'}AC=\Lambda$，而对右侧单位阵 $I$ 仅同步施加相同的行变换（即仅左乘 $\overline{C'}$），从而得到 $L=\overline{C'}I=\overline{C'}$，故 $C=\overline{L'}$。若对 $I$ 同步做列变换，则对应改为上下拼接的增广阵 $\begin{pmatrix}A \\ I\end{pmatrix}$ 右乘 $C$。此外，复数域上做第 $i$ 行乘非零常数 $c$ 时，对应的第 $i$ 列须乘共轭 $\overline{c}$；做第 $i$ 行加 $c$ 倍第 $j$ 行时，第 $i$ 列须加 $\overline{c}$ 倍第 $j$ 列，才能保持变换形式为 $\overline{E'}AE$。

**定理 2**：设 $A$ 为 $n$ 阶 Hermite 矩阵，对任意非零列向量 $\alpha\in\mathbb{C}^{n}$：

$$
A\text{ 正定} \iff A\simeq I_{n} \iff \overline{\alpha'}A\alpha>0 \iff A\text{ 的各阶顺序主子式均大于 }0;
$$

$$
A\text{ 半正定} \iff A\simeq \begin{pmatrix}I_{r} & O \\ O & O\end{pmatrix} \iff \overline{\alpha'}A\alpha\ge 0.
$$

## 直观理解

在实数域上，实对称矩阵 $A=A^T$ 决定二次型 $x^T A x$；移到复数域后，若仍沿用无共轭的 $x^T A x$，其取值将是复数而非实数，无法谈论正负性与大小比较。引入共轭转置 $A^*=\overline{A'}$ 后，对任意 $x\in\mathbb{C}^n$ 都有

$$
\overline{(\overline{x'}Ax)} = (\overline{x'}Ax)^* = x^* A^* x = \overline{x'}Ax,
$$

于是 Hermite 型 $f(x)=\overline{x'}Ax$ 恒取实值。以二阶阵为例，$A=\begin{pmatrix}2 & i \\ -i & 1\end{pmatrix}$ 满足 $A^*=A$，配方可得

$$
\overline{x'}Ax = 2|x_1|^2 + i\overline{x_1}x_2 - i x_1\overline{x_2} + |x_2|^2 = 2\left|x_1 + \frac{i}{2}x_2\right|^2 + \frac{1}{2}|x_2|^2,
$$

对所有非零 $x\in\mathbb{C}^2$ 严格为正；其顺序主子式 $\Delta_1=2>0$、$\Delta_2=2\cdot 1 - |i|^2 = 1>0$ 也印证了正定性。

- **复相合对应基变换下的度规矩阵变化**：把 $f(x)=\overline{x'}Ax$ 视为复线性空间上的 Hermite 二次型，作可逆坐标替换 $x=Cy$ 后，$f(Cy)=\overline{y'}(\overline{C'}AC)y$。定理 1 说明任何 Hermite 型都可以通过可逆线性替换化为纯粹的实系数平方和 $\sum_{k=1}^n d_k |y_k|^2$，其中正项、负项与零项的个数构成复相合下的完全不变量（惯性指数）。
- **正定性等价于各阶主子块连续保持非退化且正**：顺序主子式判据（Sylvester 判据）将难以遍历全体向量验证的全局条件 $\forall \alpha\ne 0,\ \overline{\alpha'}A\alpha>0$ 压缩为仅需计算的 $n$ 个行列式。

## proof

### 定理 1：Hermite 阵的复相合对角化

**Step 1**　对矩阵阶数 $n$ 作归纳。当 $n=1$ 时，$A=(a_{11})$ 满足 $a_{11}=\overline{a_{11}}\in\mathbb{R}$，本身即为实对角阵。假设对 $n-1$ 阶 Hermite 矩阵结论成立，现考虑 $n$ 阶非零 Hermite 矩阵 $A=(a_{ij})$。

**Step 2**　将某个非零实元素移至左上角 $(1,1)$ 位置。若存在 $a_{kk}\ne 0$，对换第 $1,k$ 行与第 $1,k$ 列即可。若所有对角元 $a_{11}=\cdots=a_{nn}=0$，因 $A\ne O$，必存在 $i\ne j$ 使 $a_{ij}\ne 0$（于是 $a_{ji}=\overline{a_{ij}}$）。选取复数 $c$ 满足 $c a_{ij} + \overline{c a_{ij}} = 2\operatorname{Re}(c a_{ij}) \ne 0$（例如取 $c = \overline{a_{ij}}$，则 $2\operatorname{Re}(c a_{ij}) = 2|a_{ij}|^2 > 0$），作可逆矩阵 $E$ 将第 $j$ 行的 $\overline{c}$ 倍加到第 $i$ 行（对应列加 $c$ 倍），则新矩阵 $A_1 = \overline{E'} A E$ 的第 $(i,i)$ 元为

$$
(A_1)_{ii} = a_{ii} + \overline{c}a_{ji} + c a_{ij} + |c|^2 a_{jj} = 2\operatorname{Re}(c a_{ij}) \ne 0.
$$

再对换第 $1,i$ 行与列，即得复相合矩阵 $A_2 = \begin{pmatrix}d_1 & u^* \\ u & B\end{pmatrix}$，其中 $d_1 \in \mathbb{R}\setminus\{0\}$，$u\in\mathbb{C}^{n-1}$，$B^*=B$。

**Step 3**　利用分块复相合消去第一行与第一列的非对角块。取可逆上三角分块矩阵 $P = \begin{pmatrix}1 & -d_1^{-1}u^* \\ 0 & I_{n-1}\end{pmatrix}$，直接计算分块乘积：

$$
P^* A_2 P = \begin{pmatrix}1 & 0 \\ -d_1^{-1}u & I_{n-1}\end{pmatrix} \begin{pmatrix}d_1 & u^* \\ u & B\end{pmatrix} \begin{pmatrix}1 & -d_1^{-1}u^* \\ 0 & I_{n-1}\end{pmatrix} = \begin{pmatrix}d_1 & 0 \\ 0 & B - d_1^{-1}u u^*\end{pmatrix}.
$$

右下角 Schur 补 $S = B - d_1^{-1}uu^*$ 仍满足 $S^* = B^* - d_1^{-1}uu^* = S$，是 $n-1$ 阶 Hermite 矩阵。由归纳假设，存在 $n-1$ 阶可逆阵 $C_1$ 使 $C_1^* S C_1 = \operatorname{diag}(d_2,\dots,d_n)$（各 $d_k\in\mathbb{R}$）。令 $C_2 = \operatorname{diag}(1, C_1)$，汇总各步可逆变换矩阵得 $C$，即有 $C^* A C = \operatorname{diag}(d_1,d_2,\dots,d_n)$，对角元全为实数。

### 定理 2：正定与半正定等价判据

**Step 1**　建立二次型与标准型之间的等价。由定理 1，存在可逆阵 $C$ 使 $C^* A C = \Lambda = \operatorname{diag}(d_1,\dots,d_n)$（$d_k\in\mathbb{R}$）。作可逆替换 $\alpha = C\beta$（$\alpha\ne 0 \iff \beta\ne 0$），则

$$
\alpha^* A \alpha = \beta^* (C^* A C) \beta = \sum_{k=1}^{n} d_k |\beta_k|^2.
$$

由此立见：
- 对所有 $\alpha\ne 0$ 有 $\alpha^* A \alpha > 0 \iff \forall k,\ d_k > 0$。此时取 $D = \operatorname{diag}(d_1^{-1/2},\dots,d_n^{-1/2})$，有 $(CD)^* A (CD) = I_n$，即 $A\simeq I_n$；反之若 $A \simeq I_n$，则存在可逆 $P$ 使 $A = P^* P$，故对非零 $\alpha$ 有 $\alpha^* A \alpha = \|P\alpha\|^2 > 0$。
- 对所有 $\alpha\ne 0$ 有 $\alpha^* A \alpha \ge 0 \iff \forall k,\ d_k \ge 0$。经置换将 $r$ 个正对角元移至前 $r$ 位并乘以 $d_k^{-1/2}$ 归一化，即得 $A\simeq \operatorname{diag}(I_r, O)$；反之若 $A = P^* \operatorname{diag}(I_r, O) P$，显然 $\alpha^* A \alpha = \sum_{k=1}^r |(P\alpha)_k|^2 \ge 0$。

**Step 2**　证明正定性与顺序主子式判据的等价性。记 $A_k$ 为 $A$ 的左上 $k\times k$ 顺序主子阵，$\Delta_k = \det(A_k)$。

必要性（正定 $\implies \Delta_k > 0$）：对任意非零 $\gamma\in\mathbb{C}^k$，补零构造 $\alpha = \begin{pmatrix}\gamma \\ 0\end{pmatrix}\in\mathbb{C}^n\setminus\{0\}$，则

$$
\gamma^* A_k \gamma = \alpha^* A \alpha > 0,
$$

故 $A_k$ 亦为正定 Hermite 阵，存在可逆 $P_k$ 使 $A_k = P_k^* P_k$，从而

$$
\Delta_k = \det(P_k^* P_k) = |\det(P_k)|^2 > 0.
$$

充分性（$\Delta_1,\dots,\Delta_n > 0 \implies A$ 正定）：对阶数 $n$ 归纳。当 $n=1$ 时，$\Delta_1 = a_{11} > 0$ 显然正定。假设对 $n-1$ 阶成立，现将 $A$ 按前 $n-1$ 阶与第 $n$ 阶分块：

$$
A = \begin{pmatrix}A_{n-1} & v \\ v^* & a_{nn}\end{pmatrix}.
$$

由归纳假设 $A_{n-1}$ 正定，特别地 $A_{n-1}$ 可逆且存在可逆 $Q$ 使 $Q^* A_{n-1} Q = I_{n-1}$。作分块上三角复相合：

$$
\begin{pmatrix}I_{n-1} & 0 \\ -v^* A_{n-1}^{-1} & 1\end{pmatrix} \begin{pmatrix}A_{n-1} & v \\ v^* & a_{nn}\end{pmatrix} \begin{pmatrix}I_{n-1} & -A_{n-1}^{-1} v \\ 0 & 1\end{pmatrix} = \begin{pmatrix}A_{n-1} & 0 \\ 0 & s\end{pmatrix},
$$

其中标量 Schur 补 $s = a_{nn} - v^* A_{n-1}^{-1} v \in \mathbb{R}$。两边取行列式得

$$
\Delta_n = \det(A) = \det(A_{n-1})\cdot s = \Delta_{n-1} s \implies s = \frac{\Delta_n}{\Delta_{n-1}} > 0.
$$

由此进一步作 $\operatorname{diag}(Q, s^{-1/2})$ 的复相合即得 $A \simeq I_n$，故 $A$ 正定。

> [!note]- Remark
> 顺序主子式均非负（$\Delta_k \ge 0$）并**不足以**保证半正定！反例：$A = \begin{pmatrix}0 & 0 \\ 0 & -1\end{pmatrix}$ 满足 $\Delta_1 = 0 \ge 0$、$\Delta_2 = 0 \ge 0$，但显然不是半正定的。半正定的行列式判据要求**全部主子式**（而不只是顺序主子式）均非负。

## 证明的直观思路

1. **定理 1（复相合对角化）**：对阶数 $n$ 施数学归纳法。若 $A=O$ 已为对角阵；否则先确保左上角对角元非零（若全对角元为零而存在 $a_{ij}\ne 0$，利用 $i,j$ 两行两列的复相合配项造出非零对角元），再用分块消元（Schur 补）将第一行与第一列其余元素清零，归结到 $(n-1)$ 阶 Hermite 阵。
2. **定理 2（正定与半正定判据）**：利用定理 1 将 $A$ 复相合化为实对角阵 $\Lambda=\operatorname{diag}(d_1,\dots,d_n)$，立得二次型正定（半正定）等价于全体 $d_k>0$（$d_k\ge 0$），再作实数缩放即可化为 $I_n$ 或 $\operatorname{diag}(I_r, O)$。对于顺序主子式判据，必要性通过限制向量到前 $k$ 个分量得到每个顺序主子阵均正定，充分性由阶数归纳结合分块上三角复相合（Schur 补）完成。

## 复盘

- **分块消元工具**：定理 1 与定理 2 的核心一步都依赖[[Schur 补与分块行列式消元|Schur 补]]，它在不破坏 Hermite 对称性的前提下实现降阶与行列式分解；这与第 1 章[[21 Laplace 展开定理与分块矩阵 Schur 补|分块矩阵 Schur 补]]的机制一脉相承。
- **结构桥梁**：本节的正定 Hermite 阵正是下一节[[02 酉空间、内积矩阵与正交补分解|酉空间]]中任意基下内积度规矩阵 $G$ 的标准原型。

## 补充

当起点和终点的矩阵元都是实数，[[04 实矩阵的复相合与实相合|让复相合的虚部消失]]可把换基矩阵也选成实矩阵，不必预设对称性。

反对称部分不贡献实二次型，因而[[从积分不等式恢复系数矩阵的椭圆性|从梯度能量恢复系数下界]]也只能恢复对称部分的下界。

## 推广

### 只限制到一部分方向时

设 $H$ 为 Hermite 矩阵，将型化成正、负和零三组平方项。正项个数 $p$ 恰为二次型在其上严格正定的子空间的最大维数。正坐标空间已达到 $p$ 维，任意维数大于 $p$ 的子空间都含正坐标全为零的非零向量，故达不到严格正定。对 $-H$ 同理。

若 $C$ 是任意相容的矩形矩阵，$C^*HC$ 在 $L$ 上严格正定，则 $C|_L$ 单射，否则核中非零向量的二次型值为零。于是 $CL$ 与 $L$ 等维，且 $H$ 在 $CL$ 上严格正定。由此
$$
i_+(C^*HC)\le i_+(H),\qquad i_-(C^*HC)\le i_-(H).
$$
$C$ 可逆时再对其逆应用一次就得到惯性指数不变。

## 注意

### 实二次型能看见矩阵的哪一部分

实矩阵 $A$ 满足 $x^TAx=x^T(A+A^T)x/2$。若略去对称性，矩阵
$$
\begin{pmatrix}0&1\\-1&0\end{pmatrix}
$$
的二次型恒为零，特征值却为 $\pm i$。反过来，$\begin{pmatrix}1&4\\0&1\end{pmatrix}$ 的全部主子式与特征值都为正，在 $x=(1,-1)^T$ 上二次型却为 $-2$。因此要把主子式、非负谱与平方和表示互相转化，必须保留实对称或复 Hermite 的前提。一般矩阵的判据应转向[[24 严格增生矩阵与 Hermite 部分|自伴部分]]。

## 应用和例子

**半正定时必须看全部主子式。** 若 $A=A^*\succeq0$，将主子阵上的向量在其余坐标补零，可知每个主子阵也半正定。加上 $tI$ 后，$t>0$ 时相应主子阵正定、行列式为正，令 $t\downarrow0$ 可知原主子式非负。反过来，假设全部主子式非负。对每个左上 $k$ 阶主子阵 $A_k$，按列展开可得
$$
\det(A_k+tI_k)=t^k+
\sum_{\varnothing\ne J\subseteq\{1,\ldots,k\}}
t^{k-|J|}\det A[J,J]>0,\qquad t>0.
$$
由顺序主子式正定判据，$A+tI$ 正定。对每个 $x$ 令 $t\downarrow0$，得 $x^*Ax\ge0$。只看顺序主子式非负则不够，$\operatorname{diag}(0,-1)$ 的两个顺序主子式都是零。

负定可归结为 $-A$ 正定，因而第 $k$ 阶顺序主子式的符号必须是 $(-1)^k$，反向也成立。若从 Hermite 矩阵推广到一般复矩阵，只要求二次型的实部为正，得到[[24 严格增生矩阵与 Hermite 部分|严格增生矩阵]]，此时应对 $(A+A^*)/2$ 应用顺序主子式判据。

若 $A=A^*$，取 $t>\max_i|\lambda_i(A)|$，则 $A+tI$ 正定，$A-tI$ 负定。这是因为在相同的标准正交特征基下，两个矩阵的对角元分别为 $\lambda_i+t$ 与 $\lambda_i-t$。

**练习**

1. 为什么在定理 1 的 Step 2 中，若 $A$ 对角元全为零但 $a_{ij}\ne 0$，仅做实数倍的初等行列变换有时造不出非零对角元？

> [!question]- 提示
> 试算二阶 Hermite 阵 $A = \begin{pmatrix}0 & i \\ -i & 0\end{pmatrix}$ 在实数倍变换 $c\in\mathbb{R}$ 下 $(A_1)_{11}$ 的值。

> [!tip]- 答案
> 若 $a_{12}=i$ 是纯虚数且取实数 $c\in\mathbb{R}$，则 $c a_{12} + \overline{c a_{12}} = 2\operatorname{Re}(ci) = 0$，新对角元仍为零。因此必须允许取复数倍（如取 $c = \overline{a_{12}} = -i$，得 $2|a_{12}|^2 = 2 > 0$）。这体现了复相合与实合同的一个细微差别。

2. 若 $A$ 为 $n$ 阶正定 Hermite 矩阵，其逆矩阵 $A^{-1}$ 是否仍为正定 Hermite 矩阵？

> [!question]- 提示
> 利用 $A = P^* P$（$P$ 可逆）直接写出 $A^{-1}$ 的分解。

> [!tip]- 答案
> 是的。因 $A \simeq I_n$，存在可逆矩阵 $P$ 使 $A = P^* P$，于是 $A^{-1} = P^{-1}(P^*)^{-1} = ((P^{-1})^*)^* (P^{-1})^*$，仍与 $I_n$ 复相合，故 $A^{-1}$ 正定 Hermite。

### 二阶行列式能表示哪些实二次型

实二次型 $q$ 能写成 $u_1u_4-u_2u_3$（各 $u_j$ 均为实线性型），当且仅当正、负惯性指数各不超过二。事实上每个乘积都能写成两个平方之差，故所得型是具有两个正、两个负方向的型经线性映射拉回，惯性指数只能减少。

反过来，按惯性定理把 $q$ 写成 $a^2+b^2-c^2-d^2$，不足的项用零补齐。则
$$
q=\det\begin{pmatrix}a+c&b+d\\d-b&a-c\end{pmatrix}.
$$
这里四个线性型无需独立。例如 $x_1^2+x_2^2-x_3^2$ 可以这样表示，虽然它对应的对称矩阵秩为三。若把两个乘积各自写成秩一矩阵，所得矩阵可以不对称，只有它的对称部分需要与原矩阵相等。

### 指定一个向量的正定像

给定非零实向量 $v$，存在实对称正定矩阵 $H$ 使 $Hv=u$ 当且仅当 $v^Tu>0$。必要性由正定性得到。反过来直接取
$$
H=\frac{uu^T}{v^Tu}+I-\frac{vv^T}{v^Tv}.
$$
它把 $v$ 送到 $u$。两项半正定，前一项的核为 $u^\perp$，后一项是到 $v^\perp$ 的正交投影，核为 $\mathbb Rv$。两核只交于零，故和正定。

---
[[32 循环子空间与根子空间的几何分层|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[02 酉空间、内积矩阵与正交补分解|下一页]]
