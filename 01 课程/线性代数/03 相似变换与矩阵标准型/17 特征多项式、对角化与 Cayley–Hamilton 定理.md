---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
aliases:
  - Cayley–Hamilton 定理
  - 特征多项式与对角化
顺序: 65
出处: 线性代数.docx
原稿段: 85–92
原稿链接: "[线性代数.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0.docx)"
原稿定位: ["H87", "原稿段 87"]
---

## definition

**特征多项式与相似不变量：** 设 $A\in M_n(\mathbb{C})$，其特征多项式定义为

$$
f_A(\lambda)=|\lambda I_n - A|=\lambda^n+a_1\lambda^{n-1}+\cdots+a_{n-1}\lambda+a_n=(\lambda-\lambda_1)\cdots(\lambda-\lambda_n),
$$

其中 $\lambda_1,\dots,\lambda_n$ 为 $A$ 的全部特征值（计重数）。

## proposition

特征值满足 Vieta 关系

$$
\lambda_1+\cdots+\lambda_n = \operatorname{tr}(A) = -a_1, \qquad \lambda_1\cdots\lambda_n = |A| = (-1)^n a_n.
$$

相似矩阵拥有相同的特征多项式与相同的极小多项式：

$$
A\sim B \implies |\lambda I_n-A|=|\lambda I_n-B| \quad\text{且}\quad m_A(x)=m_B(x).
$$

> [!note]- Remark
> **蕴含方向：** 上式写作 $A\sim B\iff |\lambda I_n-A|=|\lambda I_n-B|\iff m_A(x)=m_B(x)$，这是**单向蕴含而非充要条件**：
> - 特征多项式相同不能推出极小多项式相同（如 $I_2$ 与 $\begin{pmatrix}1&1\\0&1\end{pmatrix}$）。
> - 即使特征多项式与极小多项式**同时**相同，在 $n\ge 4$ 时仍不能推出 $A\sim B$。典型反例是两个 $4$ 阶幂零阵：
> $$
> A=\begin{pmatrix}0&1&0&0\\0&0&0&0\\0&0&0&1\\0&0&0&0\end{pmatrix},\qquad
> B=\begin{pmatrix}0&1&0&0\\0&0&0&0\\0&0&0&0\\0&0&0&0\end{pmatrix}.
> $$
> 二者均有 $f_A(\lambda)=f_B(\lambda)=\lambda^4$ 与 $m_A(\lambda)=m_B(\lambda)=\lambda^2$，但 $\operatorname{rank}(A)=2\ne 1=\operatorname{rank}(B)$，故不相似。只有当 $n\le 3$ 时，特征多项式与极小多项式共同决定相似类；一般 $n$ 阶矩阵的完全相似不变量是下一节的[[19 λ-矩阵的行列式因子、不变因子与初等因子|不变因子组]]。

## definition · 特征子空间

**特征子空间与对角化：** 属于特征值 $\lambda_i$ 的特征向量集合（添上零向量）为特征子空间 $\ker(\lambda_i I_n-A)$。

## proposition · 对角化与上三角矩阵

若 $A$ 可对角化，即存在可逆矩阵 $P$ 使

$$
\Lambda = P^{-1}AP = \operatorname{diag}(\lambda_1,\dots,\lambda_n),
$$

则 $P$ 的列向量恰构成由 $A$ 的特征向量组成的 $\mathbb{C}^n$ 的一组基。

**上三角矩阵的多项式与逆：** 若 $A$ 为上三角矩阵，则对任意多项式 $f(x)$（以及当对角元全非零时的逆矩阵 $A^{-1}$）有

$$
A=\begin{pmatrix}a_{11}&&*\\&\ddots&\\&&a_{nn}\end{pmatrix}
\implies
f(A)=\begin{pmatrix}f(a_{11})&&*\\&\ddots&\\&&f(a_{nn})\end{pmatrix},\qquad
A^{-1}=\begin{pmatrix}a_{11}^{-1}&&*\\&\ddots&\\&&a_{nn}^{-1}\end{pmatrix}.
$$

## theorem

**Cayley–Hamilton 定理：** 任意方阵都满足自身的特征方程 $f_A(A)=0$；等价地，矩阵的极小多项式 $m_A(x)$ 整除其特征多项式 $f_A(x)$：

$$
m_A(x)\mid f_A(x).
$$

## 直观理解

Cayley–Hamilton 定理说的是：一个 $n$ 阶矩阵 $A$ 的高次幂并不是自由生长的，一旦算到 $A^n$，它必定可以被低次幂 $I,A,\dots,A^{n-1}$ 线性表出，而且组合系数恰好就是特征多项式的系数。

初学时最常见的陷阱是「把 $\lambda=A$ 直接代入 $f_A(\lambda)=|\lambda I-A|$ 得 $|AI-A|=|0|=0$」。这之所以是错的，是因为等式左端 $f_A(A)$ 是一个 **$n\times n$ 矩阵**，而右端 $|AI-A|$ 是一个**标量 $0$**，类型根本不匹配；而且把矩阵代入行列式内部也不满足普通标量的交换规则。真正的证明需要借助矩阵环上的多项式恒等式（伴随矩阵法）或上三角化。

极小多项式 $m_A(x)$ 定义为所有使 $g(A)=0$ 的非零多项式中次数最低的首一多项式。由多项式环 $\mathbb{F}[x]$ 的带余除法（参见[[良序性与带余除法]]），任意化零多项式 $g(x)$ 必被 $m_A(x)$ 整除。因此 $f_A(A)=0$ 与 $m_A(x)\mid f_A(x)$ 完全等价。进一步地，$m_A(x)$ 与 $f_A(x)$ 拥有完全相同的不可约因子（从而在 $\mathbb{C}$ 上拥有相同的根集，即相同的特征值集合），而 $A$ 在 $\mathbb{C}$ 上可对角化的充要条件是 $m_A(x)$ 无重根。

## proof

**Step 1**　（Vieta 公式与相似不变性）

在 $f_A(\lambda)=|\lambda I_n-A|$ 的 Leibniz 展开中，含 $\lambda^n$ 与 $\lambda^{n-1}$ 的项只能来自主对角线乘积 $\prod_{i=1}^n(\lambda-a_{ii})$（任何非恒等置换至少错开两个主对角元，最高次不超过 $n-2$），因此

$$
f_A(\lambda)=\lambda^n-\left(\sum_{i=1}^n a_{ii}\right)\lambda^{n-1}+\cdots+f_A(0).
$$

比较系数得 $a_1=-\operatorname{tr}(A)$，而 $f_A(0)=|-A|=(-1)^n|A|$，对比 $(\lambda-\lambda_1)\cdots(\lambda-\lambda_n)$ 的展开立得 $\sum\lambda_i=\operatorname{tr}(A)$ 与 $\prod\lambda_i=|A|$。

若 $B=P^{-1}AP$，则 $|\lambda I_n-B|=|P^{-1}(\lambda I_n-A)P|=|\lambda I_n-A|$；又对任意多项式 $g(x)$ 有 $g(B)=P^{-1}g(A)P$，故 $g(B)=0\iff g(A)=0$，二者拥有相同的化零多项式集合，从而 $m_A(x)=m_B(x)$。

**Step 2**　（对角化与上三角矩阵性质）

将可逆阵 $P$ 按列写作 $P=(p_1,\dots,p_n)$，则

$$
P^{-1}AP=\operatorname{diag}(\lambda_1,\dots,\lambda_n) \iff AP=P\operatorname{diag}(\lambda_1,\dots,\lambda_n) \iff Ap_j=\lambda_j p_j\;\;(j=1,\dots,n).
$$

因此 $A$ 可对角化当且仅当存在由特征向量构成的 $\mathbb{C}^n$ 的基。

对两个同阶上三角矩阵 $U=(u_{ij}),V=(v_{ij})$，乘积 $(UV)_{ik}=\sum_{j=1}^n u_{ij}v_{jk}$ 在 $i>k$ 时每项皆有 $i>j$ 或 $j>k$ 而为零，在 $i=k$ 时仅余 $j=i$ 一项 $u_{ii}v_{ii}$。由归纳法，$A^k$ 仍为上三角阵且对角元为 $a_{ii}^k$，线性组合即得 $f(A)$ 为上三角阵且对角元为 $f(a_{ii})$。当所有 $a_{ii}\ne 0$ 时，$|A|=\prod a_{ii}\ne 0$，$A$ 可逆；用伴随矩阵或待定系数法逐列求解 $AX=I_n$ 可直接看出 $A^{-1}$ 仍为上三角阵且对角元满足 $a_{ii}(A^{-1})_{ii}=1$，即 $(A^{-1})_{ii}=a_{ii}^{-1}$。

**Step 3**　（Cayley–Hamilton 定理：伴随矩阵望远镜求和证法）

将 $\lambda I_n-A$ 视为以多项式为元素的矩阵，记其经典伴随矩阵为 $B(\lambda)=(\lambda I_n-A)^*$。$B(\lambda)$ 的每个元素是 $(\lambda I_n-A)$ 的 $(n-1)$ 阶代数余子式，因而是次数不超过 $n-1$ 的多项式。按 $\lambda$ 的幂次合并同类项，可将 $B(\lambda)$ 写作矩阵系数多项式：

$$
B(\lambda)=B_{n-1}\lambda^{n-1}+B_{n-2}\lambda^{n-2}+\cdots+B_1\lambda+B_0, \qquad B_k\in M_n(\mathbb{F}).
$$

由[[27 矩阵算子的交换律与伴随矩阵性质|伴随矩阵基本恒等式]]，在多项式矩阵环 $M_n(\mathbb{F})[\lambda]$ 中恒有

$$
(\lambda I_n-A)B(\lambda)=|\lambda I_n-A|I_n = f_A(\lambda)I_n = (\lambda^n+a_1\lambda^{n-1}+\cdots+a_n)I_n.
$$

展开左端：

$$
(\lambda I_n-A)\sum_{k=0}^{n-1}B_k\lambda^k = B_{n-1}\lambda^n+\sum_{k=1}^{n-1}(B_{k-1}-AB_k)\lambda^k - AB_0.
$$

比较等式两端 $\lambda^n,\lambda^{n-1},\dots,\lambda^1,\lambda^0$ 的矩阵系数，得 $n+1$ 个矩阵等式：

$$
\begin{cases}
B_{n-1} = I_n, \\
B_{n-2}-AB_{n-1} = a_1 I_n, \\
\qquad\vdots \\
B_0 - AB_1 = a_{n-1}I_n, \\
-AB_0 = a_n I_n.
\end{cases}
$$

自上而下依次左乘 $A^n, A^{n-1}, \dots, A^1, I_n$ 并全部相加，左端发生完全的[[望远镜求和]]抵消：

$$
\begin{aligned}
0 &= A^n B_{n-1} + \sum_{k=1}^{n-1}(A^k B_{k-1} - A^{k+1} B_k) - A B_0 \\
  &= A^n + a_1 A^{n-1} + \cdots + a_{n-1} A + a_n I_n = f_A(A).
\end{aligned}
$$

**Step 4**　（推出 $m_A(x)\mid f_A(x)$）

由多项式带余除法，存在唯一多项式 $q(x),r(x)$ 满足

$$
f_A(x) = q(x)m_A(x) + r(x), \qquad r(x)=0 \text{ 或 } \deg r < \deg m_A.
$$

代入矩阵 $A$，因 $f_A(A)=0$ 且 $m_A(A)=0$，得 $r(A)=0$。若 $r(x)\ne 0$，则它是一个次数严格低于 $m_A(x)$ 的非零化零多项式，与极小多项式的定义矛盾。故 $r(x)=0$，即 $m_A(x)\mid f_A(x)$。

## 证明的直观思路

先验证 Vieta 公式、相似不变性、对角化条件与上三角矩阵的多项式/求逆结构；随后用**伴随矩阵多项式法**证明 Cayley–Hamilton 定理：将 $(\lambda I_n - A)$ 的经典伴随矩阵写作以矩阵为系数的多项式 $B(\lambda)=\sum_{k=0}^{n-1}B_k\lambda^k$，在多项式等式 $(\lambda I_n-A)B(\lambda)=f_A(\lambda)I_n$ 中逐项比较 $\lambda^k$ 的矩阵系数，再左乘 $A^k$ 作望远镜求和，直接消成 $f_A(A)=0$。

## 复盘

伴随矩阵望远镜证法有两个突出优点：一是完全不依赖复数域的代数封闭性（对任意交换环上的方阵皆有效），二是一眼化解了「直接代 $\lambda=A$」为何非法——我们并未往行列式里代入矩阵，而是在先拆出矩阵系数 $B_k$ 后，用左乘 $A^k$ 保留了非交换乘法次序。结合后续第 5 章的[[01 正规算子的基本性质与 Schur 三角化定理|Schur 三角化定理]]，复矩阵还存在另一条极其直观的证法：将 $A$ 化为上三角阵 $T$ 后直接观察 $(T-\lambda_1 I)\cdots(T-\lambda_n I)$ 逐列清零。

## 补充

由[[18 Newton 恒等式与矩阵幂的迹|Newton 恒等式]]先求出特征多项式，再用矩阵满足自身特征方程，可以从有限个迹等式判定幂零性。

## 可提炼出的技术和思想

除了对矩阵幂的每个元素插值，还可对特征多项式使用[[行列式中的零点与次数估计|行列式的次数估计]]。在 $\det(sI-A-tB)$ 中，$s^{n-k}$ 的系数关于 $t$ 至多为 $k$ 次，因为已有 $n-k$ 个因子选了 $s$。所以同时检验全部非首项系数时，最后一个常数项需要的点最多。单独检验常数项却只能判定奇异性。

## 应用和例子

**特征多项式与零化多项式的分工。** 由[[19 行列式的交错多线性与乘法公式|主子式展开]]，$\det(tI-A)$ 的 $t^{n-k}$ 项系数等于全部 $k$ 阶主子式之和乘 $(-1)^k$。这个多项式记录代数重数。若要判断能否对角化，重复出现的根究竟需要保留几次才是关键。

由[[12 极小多项式、零化理想与逆算子的多项式表示|极小多项式判据]]，只要找到一个在基域上分裂、没有重根的零化多项式 $p$，就知道 $m_A\mid p$，于是 $A$ 可对角化。这里不要求 $p$ 是特征多项式。

例如 $A^2=kA$ 且 $k\ne0$ 时，$A$ 可对角化。若 $k=0$，则非零且平方为零的矩阵不可能对角化，因为对角阵平方为零便已为零。复矩阵 $A^m=I$ 时，$t^m-1$ 与导数 $mt^{m-1}$ 无公共根，故 $A$ 可对角化。换到实数域还须检查分裂条件，例如 $A^2-A+2I=0$ 对应的多项式在复数域有两个不同的根，但正维实空间上的此类算子没有实特征向量。

若已知两个不同特征值 $\alpha,\beta$，还可直接检验 $\operatorname{rank}(\alpha I-A)+\operatorname{rank}(\beta I-A)=n$。此时两个核的维数相加为 $n$ 且交为零，故它们的直和就是全空间。

**练习**

设 $A\in M_n(\mathbb{C})$ 可逆，如何仅用 Cayley–Hamilton 定理把 $A^{-1}$ 表示成 $A$ 的次数不超过 $n-1$ 的多项式？

> [!question]- 提示
> 写出 $f_A(A)=A^n+a_1A^{n-1}+\cdots+a_{n-1}A+a_n I_n=0$，注意常数项 $a_n=(-1)^n|A|\ne 0$。

> [!tip]- 答案
> 因 $A$ 可逆，故 $a_n=(-1)^n|A|\ne 0$。将 $f_A(A)=0$ 移项提取公因子 $A$：
> $$
> A\big(A^{n-1}+a_1A^{n-2}+\cdots+a_{n-1}I_n\big) = -a_n I_n.
> $$
> 两边同除以 $-a_n$ 即得 $A^{-1}=-\dfrac{1}{a_n}\big(A^{n-1}+a_1A^{n-2}+\cdots+a_{n-1}I_n\big)$。

### 经典伴随在零特征值处怎样取值

设 $\chi_A(t)=t^n+c_{n-1}t^{n-1}+\cdots+c_0$，$q(t)=(\chi_A(t)-c_0)/t$。则
$$
\operatorname{adj}A=(-1)^{n-1}q(A),\qquad
\sigma(\operatorname{adj}A)=\left\{\prod_{j\ne i}\lambda_j:1\le i\le n\right\}
$$
其中右式按重数列出，$\operatorname{adj}$ 表示[[27 矩阵算子的交换律与伴随矩阵性质|经典伴随]]。可逆时，由 $Aq(A)=-c_0I$ 和 $c_0=(-1)^n\det A$ 即得第一式。对一般矩阵，将 $A$ 换成 $A+sI$，相等两边都是 $s$ 的多项式，除有限个 $s$ 外恒等，所以 $s=0$ 时也相等。

把 $A$ 在复数域上三角化，则 $q(A)$ 的对角元依次为 $q(\lambda_i)$。若 $\lambda_i\ne0$，代入得 $(-1)^{n-1}q(\lambda_i)=\det A/\lambda_i$。若 $\lambda_i=0$，则 $q(t)=\prod_{j\ne i}(t-\lambda_j)$，直接取常数项仍给出其余特征值的积。后一情形说明为什么不能一律写成商。

### 验证整条矩阵直线都幂零需要几个点

若 $n$ 阶矩阵 $A+tB$ 在 $n+1$ 个不同标量处都幂零，则每个线性组合 $sA+tB$ 都幂零。事实上，令 $P(t)=(A+tB)^n$，虽然 $A,B$ 未必交换，逐项相乘后每个矩阵元仍然是次数至多 $n$ 的多项式。在给定各点，由幂零矩阵的 $n$ 次幂为零知 $P$ 取零，由[[17 多项式空间中的线性约束与次数|多项式的零点数限制]]，各系数均为零。首项系数是 $B^n$，常数项是 $A^n$。当 $s\ne0$ 时 $(sA+tB)^n=s^nP(t/s)=0$，$s=0$ 时用 $B^n=0$。

这个点数不能统一减少。令 $Pe_j=e_{j+1}$，末下标按循环回到一，取互异标量 $t_1,\ldots,t_n$，令 $A+tB=P\operatorname{diag}(t-t_1,\ldots,t-t_n)$。连续作用 $n$ 次，每个坐标恰走一圈，故 $(A+tB)^n=\prod_j(t-t_j)I$。指定的 $n$ 个参数处均幂零，但 $B=P$ 可逆。

### 从迹限制旋转角

设 $A$ 为二阶整数矩阵且 $\det A=1$。若 $A^m=I$，则极小多项式整除无重根的 $x^m-1$，故在复数域可对角化。两个特征值互为倒数且模为一，所以 $\operatorname{tr}A=2\cos\theta$ 是 $-2,-1,0,1,2$ 之一。对应的阶分别为 $2,3,4,6,1$。两端可取 $\pm I$，中间三种取 $\begin{pmatrix}0&-1\\1&t\end{pmatrix}$，$t=-1,0,1$，其特征多项式为 $x^2-tx+1$。无限阶也可能，如 $\begin{pmatrix}1&1\\0&1\end{pmatrix}$ 的 $k$ 次幂右上元为 $k$。

同一思路还说明，若 $\theta/\pi$ 与 $\cos\theta$ 都有理，则 $2\cos\theta$ 必为整数。令 $u=2\cos\theta$，$P_0=2,P_1=x,P_{k+1}=xP_k-P_{k-1}$，则 $P_k(u)=2\cos(k\theta)$，且 $k\ge1$ 时 $P_k$ 是首一整系数多项式。取正整数 $k$ 使 $k\theta$ 为 $2\pi$ 的整数倍，故 $u$ 是 $P_k-2$ 的有理根。将既约分数代入并清分母，分母整除分子幂，只能为一。

### 有理角的一个推论

若正整数 $n$ 满足 $\theta=\arccos(1/\sqrt n)$ 是 $\pi$ 的有理倍数，则 $2\cos(2\theta)=4/n-2$ 有理。由上面的首一整系数多项式判据，它必为整数，故 $n\mid4$。反过来，$n=1,2,4$ 依次给出 $\theta=0,\pi/4,\pi/3$。

### 两种幂何时永远相等

记 $A^{[k]}=(a_{ij}^k)$。若 $n$ 阶方阵在 $1\le k\le n+1$ 时有 $A^k=A^{[k]}$，则对所有正整数 $k$ 都成立。事实上令 $p(t)=t^n+\sum_{j=0}^{n-1}c_jt^j$ 为特征多项式，$Ap(A)=0$ 的每个位置给出 $a_{ij}p(a_{ij})=0$。于是对 $m\ge1$ 有
$$
A^{[n+m]}=-\sum_{j=0}^{n-1}c_j A^{[j+m]}.
$$
而普通矩阵幂由 $A^mp(A)=0$ 满足同样的递推。初值相同，逐项相同。这里从一次开始比较，绕开了逐项零次幂与单位矩阵的区别。

### 二次关系下的多倍角

若 $A^2-\alpha A+I=0$，$-2\le\alpha\le2$，则 $A^{-1}=\alpha I-A$。令 $S_j=A^j+A^{-j}$，有 $S_0=2I,\ S_1=\alpha I,\ S_{j+1}=\alpha S_j-S_{j-1}$。写 $\alpha=2\cos\theta$，由余弦递推可知 $S_j=2\cos(j\theta)I$。乘以 $A^j$ 即得
$$
A^{2j}-2\cos(j\theta)A^j+I=0.
$$
中间的标量由 $A^j$ 可逆而唯一。这一推导也包括 $\alpha=\pm2$ 可能出现非平凡 Jordan 块的情形。

---
[[16 共轭线性对合与复空间的实结构|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[18 Newton 恒等式与矩阵幂的迹|下一页]]
