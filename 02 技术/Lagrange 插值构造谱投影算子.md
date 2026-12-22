---
tags:
- math
- 类型/技术
- tool_idea
- 细讲
aliases:
- Lagrange 谱投影构造
- 多项式谱投影
---

## 命题

设有限维线性空间 $V$ 上的线性算子 $T$ 可对角化，互异特征值为 $\lambda_1,\dots,\lambda_k$，于是空间分解为特征子空间的直和 $V = V_{\lambda_1}\oplus\cdots\oplus V_{\lambda_k}$。沿着这一直和分解，到每个特征子空间 $V_{\lambda_j}$ 的投影算子 $P_j$ 看似依赖特征向量的具体选取；然而借助 **Lagrange 插值多项式**，每个谱投影 $P_j$ 都可以完全无坐标地写成**关于 $T$ 的多项式**。这一技术把许多算子构造（伴随算子的多项式表示、半正定平方根、算子函数）转化为纯粹的标量多项式插值问题。

对互异特征值 $\lambda_1,\dots,\lambda_k\in\mathbb{F}$，定义第 $j$ 个 Lagrange 基多项式：

$$
L_j(x) := \prod_{\substack{1\le r\le k \\ r\neq j}} \frac{x - \lambda_r}{\lambda_j - \lambda_r} \qquad (j = 1,\dots,k).
$$

每个 $L_j(x)$ 的次数不超过 $k-1$，并在谱点集 $\{\lambda_1,\dots,\lambda_k\}$ 上满足 Kronecker 插值条件 $L_j(\lambda_r) = \delta_{jr}$。令

$$
P_j := L_j(T) \in \mathbb{F}[T].
$$ 则 $P_j$ 是沿其余特征子空间之和到 $V_{\lambda_j}$ 的投影。

## proof

因 $T$ 可对角化，其极小多项式为 $m_T(x) = \prod_{r=1}^k (x - \lambda_r)$（无重根）。于是谱投影的全部性质无需取基，仅靠多项式整除便可一步验完：

**Step 1**　单位分解：多项式 $q(x) = \sum_{j=1}^k L_j(x) - 1$ 次数不超过 $k-1$，却在 $k$ 个互异点 $\lambda_1,\dots,\lambda_k$ 处全为零，故 $q(x)\equiv 0$。代入 $T$ 即得

$$
\sum_{j=1}^k P_j = I.
$$

**Step 2**　两两正交与幂等性：当 $i\neq j$ 时，乘积 $L_i(x)L_j(x)$ 包含全部因子 $(x-\lambda_1),\dots,(x-\lambda_k)$，即 $m_T(x)\mid L_i(x)L_j(x)$。由 $m_T(T) = 0$ 立得

$$
P_i P_j = 0 \qquad (i\neq j).
$$

在 $\sum_{r=1}^k P_r = I$ 两端左乘 $P_j$，立即推出幂等性 $P_j^2 = P_j$。

**Step 3**　像空间正是特征子空间：注意到 $(x-\lambda_j)L_j(x)$ 恰为 $m_T(x)$ 的常数倍，故 $(T - \lambda_j I)P_j = 0$，即 $\operatorname{im} P_j \subseteq \ker(T - \lambda_j I)$。反之，若 $v\in\ker(T-\lambda_j I)$，则对每个 $r$ 有 $P_r v = L_r(\lambda_j)v = \delta_{rj}v$，于是 $v = P_j v \in \operatorname{im} P_j$。从而 $\operatorname{im} P_j = V_{\lambda_j}$。

**Step 4**　谱分解与算子函数：对任意函数值 $c_1,\dots,c_k\in\mathbb{F}$，多项式 $g(x) = \sum_{j=1}^k c_j L_j(x)$ 满足 $g(\lambda_j) = c_j$，代入 $T$ 得

$$
g(T) = \sum_{j=1}^k c_j P_j.
$$

特别取 $c_j = \lambda_j$ 即得谱分解 $T = \sum_{j=1}^k \lambda_j P_j$；对酉空间上的正规算子（参见[[02 复正规矩阵的酉谱分解]]），每个 $P_j$ 同时满足 $P_j^* = P_j$，因而正是沿正交直和的[[03 子空间正交投影矩阵与误差分解|正交投影算子]]。

> [!note]- Remark　多项式系数的唯一性与 Vandermonde 矩阵
> 要求 $\deg g \le k-1$ 且 $g(\lambda_j) = c_j$（$j=1,\dots,k$）等价于求解系数矩阵为 Vandermonde 阵的线性方程组。由[[23 Cramer 法则与 Vandermonde 行列式|Vandermonde 行列式]]非零可知，插值多项式 $g(x)$ 唯一存在，而 Lagrange 公式正是该方程组的显式解。

## 证明的直观思路

逐一解出特征向量能写出投影矩阵，却依赖所选基。希望直接用 $T$ 的多项式表示投影，只须让多项式在目标特征值处取 $1$、在其余特征值处取 $0$。这恰好是一个插值问题。

## 复盘

可对角化使算子多项式由它在各个特征值上的取值确定。若存在非平凡的 Jordan 块，只比较函数值就会遗漏幂零部分，还要匹配相应阶数的导数。

## 应用和例子

只要矩阵可对角化，插值就能分离各特征空间。[[08 可对角化矩阵的左右特征向量与斜谱投影|左、右特征向量的配对]]说明，不同特征空间之间未必正交，此时所得投影一般不自伴。若特征值处还有非平凡 Jordan 块，[[03 矩阵函数的 Hermite 插值与谱映射|重节点插值]]还须匹配导数。

### 1. 正规算子的伴随多项式表示

设 $T$ 是有限维酉空间上的正规算子，互异特征值为 $\lambda_1,\dots,\lambda_k$。取插值值 $c_j = \overline{\lambda_j}$，构造多项式 $p(x) = \sum_{j=1}^k \overline{\lambda_j} L_j(x)$。结合 $T = \sum_j \lambda_j P_j$ 与 $P_j^* = P_j$，立得

$$
T^* = \sum_{j=1}^k \overline{\lambda_j} P_j = p(T).
$$

这正是[[06 投影算子谱分解与伴随算子的多项式表示|伴随算子的多项式表示定理]]：正规算子的伴随 $T^*$ 必定是 $T$ 的多项式。由此立即推得一条关键交换律——任何与 $T$ 交换的线性算子 $S$ 自动与 $T^*$ 交换（Fuglede 定理的有限维版本）。

### 2. 半正定算子的平方根唯一性

设 $A$ 是半正定算子，互异非负特征值为 $\lambda_1,\dots,\lambda_k \ge 0$。构造插值多项式 $q(x) = \sum_{j=1}^k \sqrt{\lambda_j} L_j(x)$，令 $B = q(A) = \sum_{j=1}^k \sqrt{\lambda_j} P_j$。容易验证 $B^* = B$、$B\ge 0$ 且 $B^2 = A$。更妙的是，若 $C\ge 0$ 是任意满足 $C^2 = A$ 的半正定算子，同样可以用 Lagrange 插值把 $C$ 写为 $C^2$ 的多项式吗？由于 $C$ 与 $C^2 = A$ 交换，而 $B = q(A)$ 是 $A$ 的多项式，故 $B$ 与 $C$ 必可交换，从而在两者同时酉对角化后立得 $C = B$（参见[[07 正定算子与半正定平方根的唯一性]]）。

### 3. 推广到不可对角化情形：Bézout 分解与 Jordan–Chevalley 分解

若 $T$ 不可对角化，其极小多项式含有重根 $m_T(x) = \prod_{j=1}^k (x - \lambda_j)^{r_j}$。此时令 $q_j(x) = m_T(x)/(x-\lambda_j)^{r_j}$，则 $q_1,\dots,q_k$ 互素。由多项式环的[[良序性与带余除法|带余除法与 Bézout 等式]]，存在多项式 $u_1,\dots,u_k$ 使 $\sum_{j=1}^k u_j(x)q_j(x) = 1$。记 $E_j(x) := u_j(x)q_j(x)$，则 $P_j = E_j(T)$ 仍是一组彼此正交且和为 $I$ 的多项式投影算子，把全空间分解为广义特征子空间 $\ker(T-\lambda_j I)^{r_j}$ 的直和。进而令

$$
S := \sum_{j=1}^k \lambda_j P_j \in \mathbb{F}[T], \qquad N := T - S \in \mathbb{F}[T],
$$

便无须化出整个 Jordan 标准型就直接构造出了[[31 Jordan–Chevalley 分解|Jordan–Chevalley 分解]]（若还需计算 $f(T)$，则将 Lagrange 插值升级为带导数匹配的 Hermite 插值，见[[20 Jordan 标准型与矩阵多项式函数]]）。

考察实对称矩阵 $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$，其特征多项式为 $(\lambda - 3)(\lambda - 1)$，互异特征值为 $\lambda_1 = 3$、$\lambda_2 = 1$。无需解特征方程，直接写出 Lagrange 基多项式与谱投影：

$$
L_1(x) = \frac{x - 1}{3 - 1} = \frac{x - 1}{2}, \qquad L_2(x) = \frac{x - 3}{1 - 3} = \frac{3 - x}{2}.
$$

代入 $A$ 得两个正交投影矩阵：

$$
P_1 = \frac{1}{2}(A - I) = \frac{1}{2}\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}, \qquad P_2 = \frac{1}{2}(3I - A) = \frac{1}{2}\begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix}.
$$

直接验证可见 $P_1 + P_2 = I$、$P_1 P_2 = 0$、$P_j^2 = P_j = P_j^T$。进而任意函数 $f(A)$ 立即可写，例如唯一正定平方根与矩阵指数为：

$$
A^{1/2} = \sqrt{3}P_1 + P_2 = \frac{1}{2}\begin{pmatrix} \sqrt{3}+1 & \sqrt{3}-1 \\ \sqrt{3}-1 & \sqrt{3}+1 \end{pmatrix}, \qquad e^A = e^3 P_1 + e P_2.
$$

**练习**

设酉空间上的正规算子 $T$ 的互异特征值为 $\{1, i, -i\}$。试用 Lagrange 插值构造一个次数不超过 $2$ 的复系数多项式 $p(x)$，使得 $T^* = p(T)$。

> [!question]- 提示
> 要求 $p(1) = 1$、$p(i) = -i$、$p(-i) = i$。分别写出三个节点处的 Lagrange 基多项式再线性组合，或设 $p(x) = a x^2 + b x + c$ 代入三个条件解出系数。

> [!tip]- 答案
> 三个 Lagrange 基多项式为：
>
> $$
> L_1(x) = \frac{(x-i)(x+i)}{(1-i)(1+i)} = \frac{x^2+1}{2}, \quad L_2(x) = \frac{(x-1)(x+i)}{(i-1)(2i)}, \quad L_3(x) = \frac{(x-1)(x-i)}{(-i-1)(-2i)}.
> $$
>
> 更简便地，设 $p(x) = a x^2 + b x + c$，代入 $p(i) = -i$ 与 $p(-i) = i$ 相加得 $-2a + 2c = 0$（即 $c=a$），相减得 $2bi = -2i$（即 $b=-1$）；再代入 $p(1) = 1$ 得 $2a - 1 = 1$（即 $a=c=1$）。故
>
> $$
> p(x) = x^2 - x + 1, \qquad T^* = T^2 - T + I.
> $$
>
> 直接检验：$p(1) = 1$、$p(i) = -1 - i + 1 = -i$、$p(-i) = -1 + i + 1 = i$，完全吻合。

对[[05 特征空间的直和与可对角化判据|特征空间的直和]]，先把一个零和式中的其余分量全部消掉。对[[22 单谱算子与单个 Jordan 块的不变子空间|单谱算子的不变子空间]]，同一投影把子空间中的向量按方向拆开。再把投影限制到另一个算子的特征空间，便能证明[[09 可交换算子的共同特征向量与同时对角化|可交换的可对角化算子可以同时对角化]]。

若要同时处理同一谱点上的重根，[[Bézout 恒等式与互素分解|互素分解]]要求 $e_j$ 在模 $(t-\lambda_j)^{r_j}$ 的意义下等于 $1$。此时 $P_iP_j=0$（$i\ne j$）表达的是投影的乘积为零，不必有 $P_i^*=P_i$。

- 若另一个算子可以对角化，用[[10 交换算子族的共同不变旗与同时三角化|插值投影在共同不变空间内分解向量]]。投影为算子的多项式，所以不会离开原来的不变空间。
