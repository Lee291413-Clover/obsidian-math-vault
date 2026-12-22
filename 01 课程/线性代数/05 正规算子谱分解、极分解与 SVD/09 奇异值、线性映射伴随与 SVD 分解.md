---
tags:
- math
- 线性代数
- 类型/定理
顺序: 113
出处: 线性代数.docx
原稿段: '288–317'
原稿链接: "[线性代数.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0.docx)"
原稿定位: ["H303–306", "原稿第 312–313 段"]
---

## definition

**奇异值、线性映射伴随与 SVD 分解**

**定义（奇异值与左右奇异向量）**：设 $A\in\mathbb{R}^{m\times n}$，若非负实数 $\sigma \ge 0$ 与非零向量（通常取单位向量）$\alpha\in\mathbb{R}^{n}$、$\beta\in\mathbb{R}^{m}$ 满足耦合方程

$$
A\alpha = \sigma\beta, \qquad A'\beta = \sigma\alpha,
$$

则称 $\sigma$ 为 $A$ 的**奇异值**，$\alpha$ 为对应的**右奇异向量**，$\beta$ 为对应的**左奇异向量**。

## theorem

**定义与定理（不同内积空间之间线性映射的伴随）**：设 $V, U$ 为有限维欧氏空间，$\dim V = n$，$\dim U = m$，$\varphi: V\to U$ 为线性映射。则存在**唯一**的线性映射 $\varphi^{*}: U\to V$ 使得对一切 $v\in V, u\in U$ 成立

$$
(\varphi(v), u)_{U} = (v, \varphi^{*}(u))_{V},
$$

## definition · 伴随映射

称 $\varphi^{*}$ 为 $\varphi$ 的**伴随映射**。

## proposition

若 $V, U$ 分别取定标准正交基，且 $T(\varphi)=A$，则 $T(\varphi^{*})=A'$（复酉空间中为 $A^*=\overline{A'}$）。

## lemma

由此立得两条基本事实：
1. $\varphi^{*}\varphi$ 是 $V$ 上的半正定自伴随算子；$\varphi\varphi^{*}$ 是 $U$ 上的半正定自伴随算子；
2. 若 $\varphi(v)=\sigma u$ 且 $\varphi^*(u)=\sigma v$，则

$$
\varphi^{*}\varphi(v) = \varphi^{*}(\sigma u) = \sigma\varphi^{*}(u) = \sigma^{2} v \implies \sigma^{2}\text{ 是 }\varphi^{*}\varphi\text{ 的特征值，}v\text{ 是特征向量};
$$

同理，$\sigma^{2}$ 是 $\varphi\varphi^{*}$ 的特征值，$u$ 是特征向量。

## theorem · 奇异值分解

**SVD（奇异值分解）定理**：任意 $m\times n$ 实矩阵 $A$（设 $\operatorname{rank}(A)=r$）均可分解为

$$
A_{m\times n} = P\begin{pmatrix}S & O \\ O & O\end{pmatrix}_{m\times n} Q', \qquad S = \begin{pmatrix}\sigma_{1}&&\\&\ddots&\\&&\sigma_{r}\end{pmatrix},\quad \sigma_{1}\ge\sigma_{2}\ge\dots\ge\sigma_{r}>0,
$$

其中 $P$ 为 $m$ 阶正交矩阵，$Q$ 为 $n$ 阶正交矩阵，对角块 $\Sigma = \begin{pmatrix}S & O \\ O & O\end{pmatrix}_{m\times n}$ 的非零对角元 $\sigma_1,\dots,\sigma_r$ 是 $A$ 的全部正奇异值。

> [!note]- Remark
> 1. **复矩阵推广**：原稿此处以实欧氏空间和实矩阵 $A\in\mathbb{R}^{m\times n}$ 为例，故写作 $A=P\Sigma Q'$ 与 $A'A, AA'$。对任意复矩阵 $A\in\mathbb{C}^{m\times n}$，结论完全平行：只需把正交阵 $P, Q$ 换成**酉矩阵**，把转置 $Q'$、$A'$ 全部换成共轭转置 $Q^*$、$A^*$，即 $A = P\Sigma Q^*$，其中 $\sigma_i^2$ 为半正定 Hermite 阵 $A^* A$（与 $A A^*$）的正特征值。
> 2. **计算第 3 步与第 4 步的配对陷阱**：原稿同时列出了两种求左奇异向量 $P$ 的办法——第 3 步独立解 $\ker(AA'-\lambda_i I)$，第 4 步用 $p_i = \frac{1}{\sigma_i} A q_i$ 生成再扩充。**实算中强烈推荐第 4 步**！因为对某个重奇异值（甚至单奇异值的符号 $\pm p_i$），若分别独立求解 $A'A$ 与 $AA'$ 的特征向量，所得 $p_i$ 与 $q_i$ 未必满足同步配对条件 $A q_i = +\sigma_i p_i$（可能差一个负号或子空间内的正交旋转），会导致 $P\Sigma Q' \ne A$。用 $p_i = \frac{1}{\sigma_i} A q_i$（$i=1,\dots,r$）直接由 $q_i$ 计算前 $r$ 个左奇异向量，再用 $\ker(A') = (\operatorname{Im}A)^\perp$ 的标准正交基补足 $p_{r+1},\dots,p_m$，则永远精准无误！

**SVD 计算步骤**：
1. 计算奇异值：求 $\det(A'A - \lambda I)=0$ 的全部非负特征值 $\lambda_1\ge\dots\ge\lambda_r > 0 = \lambda_{r+1}=\dots=\lambda_n$，令 $\sigma_i = \sqrt{\lambda_i}$；
2. 求右奇异向量：解 $\ker(A'A - \lambda_i I)$ 并单位正交化，按 $\lambda_i$ 降序排列成正交矩阵 $Q = (q_1,\dots,q_n)$；
3. （或由 $\ker(AA'-\lambda_i I)$ 求左奇异向量并核对配对符号）更稳妥的做法是第 4 步：
4. 对每个正奇异值 $\sigma_i>0$（$1\le i\le r$），直接计算 $p_i = \frac{1}{\sigma_i} A q_i$，再将标准正交组 $\{p_1,\dots,p_r\}$ 扩充为 $\mathbb{R}^m$ 的标准正交基 $\{p_1,\dots,p_m\}$，拼成正交矩阵 $P=(p_1,\dots,p_m)$。

**$A=P\Sigma Q'$ 的几何意义**：设线性映射 $\varphi: V_{\{f\}}\to U_{\{g\}}$ 在标准正交基下矩阵为 $T(\varphi)=A$。正交矩阵对向量的作用保内积、保范数、保角度，且由[[05 实正规矩阵的正交标准型与特例|推论 1]]知正交阵正交相似于 $\operatorname{diag}(A_1,\dots,A_s, I_p, -I_q)$，几何上即「旋转 + 反射」。对任意 $\vec{v}\in V$（在旧基下坐标为 $x$），$Ax = P\Sigma Q' x$ 分三步完成：
1. **换基/旋转（$x_Q = Q'x = Q^{-1}x$）**：将 $Q=(q_1,\dots,q_n)$ 视为从自然基 $\{e_i\}_{1}^{n}$ 到右奇异基 $\{q_i\}_{1}^{n}$ 的过渡矩阵，则 $x = x_1 e_1+\dots+x_n e_n$ 经 $Q'x$ 得到向量在 $\{q_i\}$ 基下的坐标（亦等价于把原坐标系刚体旋转到右奇异轴对齐）：

$$
x_{Q} = Q'x = \begin{pmatrix}c_{1}\\\vdots\\c_{n}\end{pmatrix}\quad \text{（其中 }c_{i} = (x, q_{i})\text{）};
$$

2. **沿坐标轴缩放与维数截断/补零（$\Sigma x_Q$）**：

$$
\Sigma x_{Q} = \begin{pmatrix}\sigma_{1} c_{1}\\\vdots\\\sigma_{r} c_{r}\\0\\\vdots\\0\end{pmatrix}_{m\times 1},
$$

即把前 $r$ 个分量按奇异值 $\sigma_1,\dots,\sigma_r$ 拉伸或压缩，并丢弃核空间方向（$r+1\dots n$）、补足到 $m$ 维；

3. **目标空间旋转摆放（$P(\Sigma x_Q)$）**：

$$
P(\Sigma x_{Q}) = \sigma_{1}c_{1}p_{1} + \dots + \sigma_{r}c_{r}p_{r} = \begin{pmatrix}a_{1}\\\vdots\\a_{m}\end{pmatrix},
$$

即将拉伸后的向量沿着目标空间 $U$ 的左奇异正交基 $\{p_i\}_{1}^{m}$ 摆放出来；

4. 最终 $Ax = (a_1,\dots,a_m)' \iff \varphi(\vec{v}) = a_1 g_1 + \dots + a_m g_m$。

![[奇异值分解中的换基伸缩与摆放.svg]]

[打开图 14 的交互版，拖动黄点和进度条](file:///D:/obsidian%E7%AC%94%E8%AE%B0/%E6%95%B0%E5%AD%A6/07%20%E6%95%B0%E5%AD%A6%E6%8F%92%E5%9B%BE/14-%E5%A5%87%E5%BC%82%E5%80%BC%E5%88%86%E8%A7%A3-%E4%BA%A4%E4%BA%92%E7%89%88.html)

先看黄点。它对应的单位向量是 $x=0.6q_1+0.8q_2$。换到 $q_1,q_2$ 这组基下，直接读出 $Q^{\mathsf T}x=(0.6,0.8)^{\mathsf T}$。图里把新坐标也画在同一张方格纸上，所以看起来像把圆上的点一起转了一次。

接着，$\Sigma$ 把这两个坐标分别乘以 $\sigma_1\approx1.618$ 和 $\sigma_2\approx0.618$，得到约 $(0.971,0.494)^{\mathsf T}$。最后，$P$ 把这两个分量分别沿 $p_1,p_2$ 摆放，黄点就到了 $Ax$。在这个例子中，最后一步只转动椭圆，两条半轴的长度都没变。

> [!note]- Remark
> 上文同时用 $x_1,\dots,x_n$ 记 $\{e_i\}$ 与 $\{q_i\}$ 两套基下的坐标分量，容易混淆；上述整理中将 $Q'x$ 的分量改记为 $c_i = (x,q_i)$（即 $x = \sum_{i=1}^n c_i q_i$），清晰区分自然基坐标 $x_i$ 与右奇异基坐标 $c_i$。

## 直观理解

上图中两个奇异值都大于零，所以单位圆周变成了椭圆周。若有一个奇异值为零，圆周会变成什么？

![[把单位圆投影到横轴.svg]]

例如把平面正交投影到横轴，令 $A(x,y)=(x,0)$。给定 $t\in[-1,1]$，圆周上的点 $(t,\sqrt{1-t^2})$ 就映到 $(t,0)$。图中两个橙点的横坐标都是 $1/2$。虽然只取了圆周上的点，投影却覆盖了整条线段。

一般地，设 $A:\mathbb R^n\to\mathbb R^m$ 的秩为 $r$。单位闭球的像是 $\operatorname{im}A$ 中的实心椭球，主半轴向量为 $Aq_i=\sigma_i p_i$（$1\le i\le r$）。若 $r=n$，单位球面的像恰好是这个椭球在像空间中的边界。

若 $r<n$，取单位向量 $w\in\ker A$。对任意满足 $\|x\|\le1$ 的向量，沿着 $w$ 移动到球面上，输出始终是 $A(x+tw)=Ax$。因此球面与闭球的像相同。

- **四个基本子空间的正交标准基一次打包**：设 $\operatorname{rank}(A)=r$，从 $A = P\Sigma Q^T$ 直接读出矩阵论中全部四个基本子空间的标准正交基：
  - 列空间 $\operatorname{Im}(A) = \operatorname{span}\{p_1,\dots,p_r\}$；
  - 左零空间 $\ker(A^T) = (\operatorname{Im}A)^\perp = \operatorname{span}\{p_{r+1},\dots,p_m\}$；
  - 行空间 $\operatorname{Im}(A^T) = (\ker A)^\perp = \operatorname{span}\{q_1,\dots,q_r\}$；
  - 零空间 $\ker(A) = \operatorname{span}\{q_{r+1},\dots,q_n\}$。
- **最佳低秩逼近与谱范数**：将 SVD 写成秩一外积和 $A = \sum_{i=1}^r \sigma_i p_i q_i^T$，最大奇异值 $\sigma_1 = \max_{\|x\|=1}\|Ax\|$ 正是算子 2-范数 $\|A\|_2$；截断前 $k$ 项 $A_k = \sum_{i=1}^k \sigma_i p_i q_i^T$ 便是在谱范数与 Frobenius 范数下对 $A$ 的最优秩 $k$ 逼近（Eckart–Young 定理），这是主成分分析（PCA）与矩阵压缩的数学基石。

## proof

### 定理 1：线性映射伴随的存在唯一性与 $\varphi^*\varphi$ 半正定性

**Step 1**　在 $V, U$ 中分别取标准正交基 $\{e_1,\dots,e_n\}$ 与 $\{g_1,\dots,g_m\}$，设 $T(\varphi) = A\in\mathbb{C}^{m\times n}$（实情形为 $\mathbb{R}^{m\times n}$）。对 $v = \{e\}x$、$u = \{g\}y$：

$$
(\varphi(v), u)_U = (Ax)^T \overline{y} = x^T A^T \overline{y} = x^T \overline{(\overline{A^T} y)} = (v, \varphi^*(u))_V,
$$

其中 $\varphi^*: U\to V$ 定义为在上述标准正交基下矩阵为 $A^* = \overline{A^T}$（实情形为 $A^T$）的线性映射。若另有 $\psi: U\to V$ 满足 $(v,\psi(u))_V = (\varphi(v),u)_U$，则 $(v, \varphi^*(u)-\psi(u))_V = 0$ 对一切 $v\in V$ 成立，取 $v=\varphi^*(u)-\psi(u)$ 立得 $\psi=\varphi^*$，故唯一。

**Step 2**　验证 $\varphi^*\varphi\in\mathcal{L}(V)$ 与 $\varphi\varphi^*\in\mathcal{L}(U)$ 的半正定自伴随性：对任意 $v_1,v_2\in V$，

$$
(\varphi^*\varphi(v_1),\ v_2)_V = (\varphi(v_1),\ \varphi(v_2))_U = (v_1,\ \varphi^*\varphi(v_2))_V,
$$

故 $(\varphi^*\varphi)^* = \varphi^*\varphi$；取 $v_1=v_2=v$ 得 $(\varphi^*\varphi(v), v)_V = \|\varphi(v)\|_U^2 \ge 0$。完全同理 $\varphi\varphi^*$ 是 $U$ 上的半正定自伴随算子。

### 定理 2：SVD 存在性完整证明（实/复统一版）

**Step 1**　对 $n\times n$ 半正定 Hermite（实对称）矩阵 $A^* A$ 应用谱分解。其全部特征值均为非负实数，按降序排列为

$$
\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_r > 0 = \lambda_{r+1} = \dots = \lambda_n,
$$

并存在对应的标准正交特征向量组 $\{q_1,\dots,q_n\}$，满足 $A^* A q_j = \lambda_j q_j$（$j=1,\dots,n$）。令 $Q = (q_1,\dots,q_n)$（酉/正交矩阵），且对 $1\le i\le r$ 记 $\sigma_i = \sqrt{\lambda_i} > 0$。

**Step 2**　检验像向量 $\{A q_1,\dots,A q_n\}$ 的正交性与范数。对任意 $i, j\in\{1,\dots,n\}$ 计算内积：

$$
(A q_i,\ A q_j) = (A^* A q_i,\ q_j) = (\lambda_i q_i,\ q_j) = \lambda_i \delta_{ij}.
$$

由此立刻推出两条结论：
- 当 $i > r$ 时，$\|A q_i\|^2 = \lambda_i = 0 \implies A q_i = 0$；
- 当 $1\le i,j\le r$ 时，定义 $p_i = \frac{1}{\sigma_i} A q_i$，则

$$
(p_i,\ p_j) = \frac{1}{\sigma_i\sigma_j}(A q_i,\ A q_j) = \frac{\lambda_i}{\sigma_i\sigma_j}\delta_{ij} = \delta_{ij}.
$$

因此 $\{p_1,\dots,p_r\}$ 是目标空间中的标准正交向量组（且顺带得出 $r \le \min(m,n)$ 与 $\operatorname{rank}(A)=r$）。

**Step 3**　扩充左奇异基并验证矩阵等式。通过正交补将 $\{p_1,\dots,p_r\}$ 扩充为目标空间的标准正交基 $\{p_1,\dots,p_m\}$，记 $P = (p_1,\dots,p_m)$（$m$ 阶酉/正交矩阵），记 $m\times n$ 分块对角矩阵 $\Sigma = \begin{pmatrix}S & O \\ O & O\end{pmatrix}$，其中 $S = \operatorname{diag}(\sigma_1,\dots,\sigma_r)$。逐列核对 $A Q$ 与 $P \Sigma$：

$$
(AQ)_{\cdot j} = A q_j = \begin{cases}\sigma_j p_j, & 1\le j\le r,\\ 0, & r < j\le n,\end{cases} \qquad (P\Sigma)_{\cdot j} = \begin{cases}\sigma_j p_j, & 1\le j\le r,\\ 0, & r < j\le n.\end{cases}
$$

于是 $A Q = P \Sigma$。右乘 $Q^* = Q^{-1}$（实情形为 $Q'$），即得

$$
A = P \Sigma Q^*.
$$

顺带检查 $A^* p_i$：对 $1\le i\le r$，由 $A^* = Q\Sigma^T P^*$ 立刻得到 $A^* p_i = \sigma_i q_i$，对 $i>r$ 则 $A^* p_i = 0$，与奇异值定义式的两个耦合方程完全吻合。

## 证明的直观思路

1. **线性映射伴随的存在唯一性**：取定 $V, U$ 的标准正交基后，$(\varphi(v),u)_U = (Ax)^T \overline{y} = x^T \overline{(A^* y)}$，直接由矩阵 $A^*$ 确立存在性；唯一性仍由内积非退化性立得。
2. **SVD 存在性证明（与计算步骤完全同构）**：
   - 先考察 $V$ 上的半正定自伴随算子 $A^* A$，由谱分解得一组标准正交特征基 $\{q_1,\dots,q_n\}$，对应特征值降序排列为 $\lambda_1\ge\dots\ge\lambda_r > 0 = \lambda_{r+1}=\dots=\lambda_n$，令 $\sigma_i = \sqrt{\lambda_i}$；
   - 核对 $A q_1,\dots,A q_r$ 两两正交且范数恰为 $\sigma_i$，于是 $p_i = \frac{1}{\sigma_i}A q_i$（$1\le i\le r$）构成 $\mathbb{C}^m$（或 $\mathbb{R}^m$）中的标准正交组，而对 $i>r$ 有 $\|A q_i\|^2 = (A^* A q_i, q_i) = 0 \implies A q_i = 0$；
   - 将 $\{p_1,\dots,p_r\}$ 扩充为整个目标空间的标准正交基 $\{p_1,\dots,p_m\}$，逐列检验 $A Q = P\Sigma$，右乘 $Q^*$ 即得 $A = P\Sigma Q^*$。

## 复盘

- **从单空间到双空间的终极松绑**：特征值分解 $A = P\Lambda P^{-1}$ 要求输入和输出共用**同一组基**，这只有在方阵且无亏格时才能做到；SVD 松开了「同一组基」的束缚，允许定义域用基 $Q$、值域用基 $P$，代价仅仅是两套标准正交基，回报则是对**所有** $m\times n$ 矩阵无一例外地对角化！
- **与实分析的连通**：在实分析[[11 有界线性算子与算子范数|有界线性算子与算子范数]]中，线性算子的谱范数 $\|A\| = \sup_{\|x\|=1}\|Ax\|$ 恰等于最大奇异值 $\sigma_1$；而在[[30 可逆线性变换下的体积与积分|可逆线性变换下的体积与积分]]中，$|\det A| = \prod_{i=1}^n \sigma_i$ 正是 $n$ 维单位球映成椭球时的体积伸缩倍率。

## 补充

两块矩阵的 Gram 矩阵之和为单位阵时，可以[[10 余弦正弦分解与两个子空间的主角|共用右奇异向量]]，两套长度正好成对给出余弦和正弦。

### 截断奇异值分解与最佳低秩逼近

设 $A$ 的奇异值分解为 $A=\sum_{j=1}^r\sigma_j p_jq_j^*$，$\sigma_1\ge\cdots\ge\sigma_r>0$，$0\le k<r$。只保留前 $k$ 项，记所得矩阵为 $A_k$。删去最小的几项很自然，难处在于，另选 $k$ 个倾斜的方向会不会更好？对[[03 谱范数、Frobenius 范数与酉不变性|谱范数与 Frobenius 范数]]，有

$$
\begin{aligned}
\min_{\operatorname{rank}B\le k}\|A-B\|_2
&=\|A-A_k\|_2=\sigma_{k+1},\\
\min_{\operatorname{rank}B\le k}\|A-B\|_F^2
&=\|A-A_k\|_F^2=\sum_{j=k+1}^{r}\sigma_j^2 .
\end{aligned}
$$

这就是 Eckart–Young 定理。右端的误差从 $A-A_k$ 的奇异值直接算得。以下固定任意满足 $\operatorname{rank}B\le k$ 的矩阵 $B$，分别证明两个下界。

**Step 1**　谱范数只须找到一个损失足够大的方向。设 $A$ 有 $n$ 列，$E=\operatorname{span}\{q_1,\ldots,q_{k+1}\}$。由[[子空间维数与非零交向量|维数公式]]，

$$
\dim(E\cap\ker B)\ge(k+1)+(n-k)-n=1 .
$$

取交中的单位向量 $x=\sum_{j=1}^{k+1}c_jq_j$，则

$$
\|A-B\|_2^2\ge\|(A-B)x\|^2
=\sum_{j=1}^{k+1}\sigma_j^2|c_j|^2\ge\sigma_{k+1}^2 .
$$

**Step 2**　Frobenius 范数累计所有方向上的损失。记 $P$ 为到 $\operatorname{im}B$ 的正交投影，$a_j=\|Pp_j\|^2$。逐列作正交分解得

$$
\begin{aligned}
\|A-B\|_F^2
&=\|(I-P)A\|_F^2+\|PA-B\|_F^2\\
&\ge\sum_{j=1}^r\sigma_j^2(1-a_j),\\
0\le a_j&\le1,\qquad \sum_{j=1}^r a_j\le\|P\|_F^2=\operatorname{rank}P\le k .
\end{aligned}
$$

将 $p_1,\ldots,p_r$ 补成标准正交基便得到上面的总和界。故

$$
\sum_{j=k+1}^{r}\sigma_j^2a_j
\le\sigma_{k+1}^2\sum_{j=1}^{k}(1-a_j)
\le\sum_{j=1}^{k}\sigma_j^2(1-a_j).
$$

移项即得 $\|A-B\|_F^2\ge\sum_{j=k+1}^{r}\sigma_j^2$。

> [!note]- Remark
> 取 $A=\operatorname{diag}(3,2,1)$，只保留一个方向。最小谱误差是 $2$，最小 Frobenius 误差是 $\sqrt5$。改用 $B=\operatorname{diag}(2,0,0)$，谱误差仍为 $2$，Frobenius 误差却增至 $\sqrt6$。即使奇异值互异，谱范数下的最优矩阵也可能不唯一。

## 其它视角

### 主成分分析与正交投影

设 $m\ge2$，实矩阵 $X$ 的每一行都是一个减去样本均值后的观测向量，共 $m$ 行。记 $q_j$ 为 $X$ 的右奇异向量，取 $1\le k<\operatorname{rank}X$。选一个 $k$ 维子空间，用正交投影 $P$ 保留每行在其中的分量。保留的总方差与重构误差满足

$$
\begin{aligned}
C&=\frac{X^TX}{m-1},\qquad
\operatorname{tr}(PC)=\frac{\|XP\|_F^2}{m-1},\\
\|X-XP\|_F^2&=\|X\|_F^2-(m-1)\operatorname{tr}(PC).
\end{aligned}
$$

由于 $\operatorname{rank}(XP)\le k$，前面证明的下界仍然成立。取 $P=\sum_{j=1}^k q_jq_j^T$，恰有 $XP=X_k$。因此协方差矩阵 $C$ 的前 $k$ 个特征方向同时使保留的方差最大、平均平方重构误差最小。例如数据为 $(\pm2,0),(0,\pm1)$ 四点时，$X^TX=\operatorname{diag}(8,2)$。投到横轴仅损失两个纵坐标的平方，平均损失为 $2/4$。

## 高阶/现代视角

### 紧算子为何还能逐项截断

在 Hilbert 空间中，单位球面可能不紧，逐次挑选伸长最大的方向还可行吗？设 $T:H\to K$ 为有界线性算子。若每个有界序列的像都有收敛子列，称 $T$ 为**紧算子**。尽管不能直接从单位球面上选出收敛子列，仍可以从像序列出发寻找极值。

**Step 1**　设 $s=\|T\|>0$。取单位向量 $x_n$ 使 $\|Tx_n\|\to s$，选子列使 $Tx_n\to y$，$\|y\|=s$。由[[02 平行四边形恒等式与内积范数的判别|平行四边形恒等式]]，

$$
1\ge\left\|\frac{x_n+x_m}{2}\right\|
\ge\frac{\|Tx_n+Tx_m\|}{2s}\to1,\qquad
\frac{\|x_n-x_m\|^2}{4}
=1-\left\|\frac{x_n+x_m}{2}\right\|^2\to0 .
$$

故 $x_n\to q_1$，$\|q_1\|=1$，$Tq_1=s p_1$，其中 $p_1=y/s$。若 $v\perp q_1$，对任意标量 $t$ 有

$$
\|T(q_1+tv)\|^2\le s^2(1+|t|^2\|v\|^2).
$$

比较实数 $t$ 在零点两侧的一次项，得 $\operatorname{Re}(Tv,p_1)=0$。复情形再将 $v$ 换成 $iv$，故 $Tv\perp p_1$。

**Step 2**　在 $q_1^\perp$ 上重复，以后每次都限制在已选向量张成空间的正交补上。每次限制仍紧，所得 $q_j$ 与 $p_j$ 分别正交归一，$Tq_j=s_jp_j$，$s_1\ge s_2\ge\cdots$。若限制算子为零便终止。否则

$$
i\ne j\Longrightarrow \|Tq_i-Tq_j\|^2=s_i^2+s_j^2
\quad\Longrightarrow\quad s_j\to0,
$$

因为若 $s_j$ 有正下界，像序列便没有收敛子列。记 $P_k$ 为到前 $k$ 个 $q_j$ 张成空间的正交投影。因为 $T_k=TP_k$，误差 $T(I-P_k)$ 的范数恰为 $T$ 在余下子空间上的范数，在 $q_{k+1}$ 处达到。于是

$$
T_k x=\sum_{j=1}^{k}s_j(x,q_j)p_j,\qquad
\|T-T_k\|=s_{k+1}\to0 .
$$

例如在 $\ell^2$ 上令 $Te_j=e_j/j$。对任一有界序列，逐坐标取收敛子列并取对角子列，像的第 $k$ 项之后的尾部范数至多为原序列范数上界除以 $k+1$，故像子列在 $\ell^2$ 中收敛。此时截断误差为 $1/(k+1)$。相反，恒等算子把标准正交列原样保留，任意两项相距 $\sqrt2$。每个有限秩算子 $B$ 都有非零核，因而 $\|I-B\|\ge1$。

## 应用和例子

**左右奇异向量须配对。** 若 $A=U\Sigma V^*$，则 $AA^*=U\Sigma\Sigma^*U^*$，$A^*A=V\Sigma^*\Sigma V^*$。故对 $\sigma_j>0$，右奇异向量 $v_j$ 从 $A^*A$ 中取出后，左奇异向量必须取 $u_j=Av_j/\sigma_j$。若分别任取两边的标准正交特征基，即使重数相同也可能失败。例如 $A=I_2$ 时，取 $V=I_2$，$U$ 为交换两坐标的置换矩阵，二者各自都是特征基，但 $U I_2 V^*\ne A$。

由对角元的平方和有 $\operatorname{tr}(A^*A)=\sum_{\sigma_j>0}\sigma_j^2$。若 $A$ 是 $m\times n$ 且 $m<n$，即使通常列出的 $\min(m,n)$ 个奇异值均非零，$A^*A$ 仍至少有 $n-m$ 个零特征值。这时 $A$ 满行秩，不能满列秩。

将 $A$ 竖直叠放两份得到 $B=\begin{pmatrix}A\\A\end{pmatrix}$，则 $B^*B=2A^*A$。所以正奇异值变为 $\sqrt2\,\sigma_j$，右奇异向量不变，左奇异向量相应变为 $2^{-1/2}\binom{u_j}{u_j}$，再将它们扩充为标准正交基即可。

无需求出分解也能确定两个乘积矩阵的秩。由 $x^*A^*Ax=\|Ax\|^2$，$\ker(A^*A)=\ker A$，故 $\operatorname{rank}(A^*A)=\operatorname{rank}A$。将 $A$ 换成 $A^*$，再用行列秩相等，同样得到 $\operatorname{rank}(AA^*)=\operatorname{rank}A$。

**左右酉等价。** 两个同型复矩阵 $A,B$ 有完全相同的奇异值（计重数），当且仅当存在酉矩阵 $U,V$ 使 $A=UBV$。若 $A=P_1\Sigma Q_1^*$、$B=P_2\Sigma Q_2^*$，取 $U=P_1P_2^*$、$V=Q_2Q_1^*$ 即可。反过来 $A^*A=V^*B^*BV$，故二者的特征值相同。实数情形改用正交矩阵。

**奇异值与矩阵幂。** 方阵满足 $\sigma_n\|x\|\le\|Ax\|\le\sigma_1\|x\|$，因为在右奇异基下 $\|Ax\|^2=\sum_j\sigma_j^2|(x,q_j)|^2$。取特征向量便知 $\sigma_n\le|\lambda|\le\sigma_1$。不过 $A=\begin{pmatrix}0&5\\0&0\end{pmatrix}$ 的特征值全是零，奇异值却为 $5,0$，而 $A^2=0$。第一次作用把第二个坐标方向送到第一个方向，下一次恰好将它消去，故各次作用的伸缩倍数不能逐项相乘。

对非零奇异值取倒数，并将其余方向的系数置零，所得[[15 Moore–Penrose 逆与最小范数最小二乘解|Moore–Penrose 逆]]同时排除了无法拟合的分量与不影响拟合的核分量。

**练习**

1. 设 $A\in\mathbb{R}^{m\times n}$ 且 $\operatorname{rank}(A)=r$，证明 $A^T A$ 与 $A A^T$ 拥有完全相同的非零特征值（含重数）。

> [!question]- 提示
> 将 $A = P\Sigma Q^T$ 直接代入 $A^T A$ 与 $A A^T$ 化简即可。

> [!tip]- 答案
> 代入 SVD 得 $A^T A = Q (\Sigma^T \Sigma) Q^T$ 与 $A A^T = P (\Sigma \Sigma^T) P^T$。直接计算分块乘积：$\Sigma^T \Sigma = \operatorname{diag}(\sigma_1^2,\dots,\sigma_r^2, 0,\dots,0)_{n\times n}$，而 $\Sigma \Sigma^T = \operatorname{diag}(\sigma_1^2,\dots,\sigma_r^2, 0,\dots,0)_{m\times m}$。两者正交相似于仅相差零特征值个数的对角阵，故非零特征值及其代数重数完全一致，均为 $\sigma_1^2,\dots,\sigma_r^2$。

2. 若实矩阵 $A$ 是 $n$ 阶对称正定矩阵，它的奇异值分解 $A = P\Sigma Q^T$ 与正交谱分解 $A = Q\Lambda Q^T$ 有什么关系？若 $A$ 只是实对称矩阵（允许负特征值），两者又有什么差别？

> [!question]- 提示
> 奇异值强制要求 $\sigma_i \ge 0$，负特征值的符号必须吸收到哪里？

> [!tip]- 答案
> 当 $A$ 对称正定时，特征值全为正数，两种分解完全重合（$P = Q$，$\Sigma = \Lambda$）。当 $A$ 有负特征值 $\lambda_i < 0$ 时，奇异值为 $\sigma_i = |\lambda_i| = -\lambda_i > 0$，此时对应列满足 $p_i = -q_i$（把负号吸收到左奇异向量里），而 $P$ 与 $Q$ 不再相等。

酉相抵的等价关系可以直接验证。恒等变换给出 $A=IAI$。若 $B=UAV$，则 $A=U^*BV^*$。若另有 $C=XBY$，则 $C=(XU)A(VY)$，两侧的乘积仍为酉矩阵。这里左右两侧可以独立选取，所以不能由酉相抵推出特征值相同，例如 $I$ 与 $-I$。

**从删去一个奇异方向到指定失效方向。** 若 $A$ 满列秩且 $k=n-1$，截断时删去的最后一项给出 $A_k-A=-\sigma_n p_nq_n^*$。若预先要求某个单位向量 $v$ 进入核，代价会改为 $\|Av\|_2$，达到它的改动为 $-(Av)v^*$，见[[最小增益与秩一扰动|最小增益与秩一扰动]]。只有 $v$ 位于最小奇异值对应的右奇异子空间时，这一代价才等于 $\sigma_n$。

### 从一次乘积相等找出共同的最大伸缩方向

设 $A$ 为复方阵，$X_1\cdots X_m$ 与 $Y_1\cdots Y_m$ 都由 $A,A^*$ 这两个字母排成，长度相同。第一列字母严格交替，两列字母至少一处不同。若两个乘积相等，则 $A$ 正规。

对维数归纳。$A=0$ 或一维时显然，其余情形同除以 $\|A\|_2$，设最大奇异值为一。记
$$
V=\ker(I-A^*A),\qquad U=\ker(I-AA^*).
$$
由奇异值分解，$V$ 是 $A$ 保长的全部方向，$U$ 是 $A^*$ 保长的全部方向，且 $A:V\to U$ 与 $A^*:U\to V$ 是互逆等距映射。

取最靠右的不同位置 $j$。必要时交换 $A,A^*$ 的名称，设 $X_j=A,\ Y_j=A^*$。记 $W$ 为 $X_m$ 的保长空间，$C=X_{j+1}\cdots X_m$。因第一串交替，从右向左每一步都是 $V$ 到 $U$ 或 $U$ 到 $V$ 的等距双射，故 $C:W\to V$ 是等距满射。空后缀取 $C=I$，此时 $W=V$。

任取 $v\in V$，取 $w\in W$ 使 $Cw=v$。第一串每步保长，第二串各步不增加长度，故
$$
\|v\|=\|w\|=\|X_1\cdots X_mw\|
=\|Y_1\cdots Y_mw\|\le\|A^*v\|\le\|v\|.
$$
故 $v\in U$，即 $V\subseteq U$。由等维得 $V=U$。

这个非零空间及其正交补都同时对 $A,A^*$ 不变。在前者上 $A$ 为酉算子，在后者上原乘积关系照旧，可用归纳假设。于是整个 $A$ 正规。这个论证不能把公共后缀当可逆矩阵消去，只需用到它在所选空间上满射。

### 把奇异值化为角度

设非零复方阵 $A=U\Sigma V^*$，$L=\|A\|_2$。令 $\sigma_j=L\cos\theta_j$，取 $D_\pm=\operatorname{diag}(e^{\pm i\theta_j})$，便有
$$
A=\tfrac L2(UD_+V^*+UD_-V^*).
$$
两项都是酉矩阵的同一倍数，因而每个复方阵都是两个酉矩阵的线性组合。

实数域中可用四个正交矩阵。把奇异值两两配成 $(s,t)$，若阶数为奇数，单留一个最大的 $L$。对每对取 $\cos\alpha=(s+t)/(2L)$、$\cos\beta=(s-t)/(2L)$，并记
$$
R_\theta=\begin{pmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{pmatrix},\qquad
S_\theta=\begin{pmatrix}\cos\theta&\sin\theta\\\sin\theta&-\cos\theta\end{pmatrix}.
$$
两类矩阵均正交，且 $\operatorname{diag}(s,t)=\frac L2(R_\alpha+R_{-\alpha}+S_\beta+S_{-\beta})$。四个位置分别作分块直和。若有最后一维，在四个位置依次添 $1,1,1,-1$，其和乘 $L/2$ 正好为 $L$。最后左右各乘回正交矩阵即得结论。零矩阵取零系数即可。

### 一个矩阵幂恒等式中的取等

设实方阵 $A$ 满足 $A^{2k+1}=A(A^TA)^k$，$k\ge1$。当 $A=0$ 时各正次幂均对称。下设 $A\ne0$，令 $\sigma=\|A\|_2>0$，$E=\ker(A^TA-\sigma^2 I)$。若 $x\in E$，则
$$
\|A^{2k+1}x\|=\sigma^{2k}\|Ax\|=\sigma^{2k+1}\|x\|.
$$
另一方面，
$$
\|A^{2k+1}x\|\le\sigma^{2k-1}\|A^2x\|
\le\sigma^{2k}\|Ax\|=\sigma^{2k+1}\|x\|.
$$
两端相等，故 $\|A(Ax)\|=\sigma\|Ax\|$。由奇异值分解，$\|Ay\|=\sigma\|y\|$ 当且仅当 $y\in E$。取 $y=Ax$ 得 $AE\subseteq E$。而 $A$ 在 $E$ 上是 $\sigma$ 倍的等距映射，有限维性给出 $AE=E$。若 $y\perp E$，则对 $x\in E$ 有 $\langle Ay,Ax\rangle=\sigma^2\langle y,x\rangle=0$。所以 $E^\perp$ 也不变。

在正交补上重复以上过程，直到剩下零块。于是 $A$ 正交相似于若干 $\sigma_j Q_j$ 与零块的直和，$Q_j$ 正交。代回原式，得到 $Q_j^{2k}=I$。故 $Q_j^k=(Q_j^k)^T$，从而 $A^k$ 对称。反过来，维数至少二时取平面旋转角 $\pi/k$，其余补零，则 $A^m$ 对称恰在 $k\mid m$ 时成立。所以对全体这样的矩阵，能保证对称的正整数次幂正是 $k$ 的倍数。一阶矩阵的所有幂都对称。

### 将最坏的几种伸缩方向先排除

设 $\sigma_1(A)\ge\cdots\ge\sigma_n(A)$ 且 $\sigma_1(A)\le1$。对任意 $j$，在第 $j$ 到第 $n$ 个右奇异向量张成的 $n-j+1$ 维空间上，
$$
\|(I-A)x\|\ge\|x\|-\|Ax\|\ge(1-\sigma_j(A))\|x\|.
$$
把[[16 Rayleigh 商与 Courant–Fischer 极值原理|极大极小原理]]用于 $(I-A)^*(I-A)$，得 $\sigma_{n-j+1}(I-A)\ge1-\sigma_j(A)$。相乘即
$$
|\det(I-A)|\ge\prod_{j=1}^n(1-\sigma_j(A)).
$$
若 $A$ 为实矩阵，实特征值不超过一，非实特征值成共轭对，故 $\det(I-A)\ge0$，可以去掉绝对值。

---
[[08 线性算子的极分解定理|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[10 余弦正弦分解与两个子空间的主角|下一页]]
