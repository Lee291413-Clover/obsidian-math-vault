---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
aliases:
  - Frobenius 标准型
  - 有理标准型
  - 友矩阵
顺序: 51
出处: 线性代数.docx
原稿段: 124–130
原稿链接: "[线性代数.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0.docx)"
原稿定位: ["H126/H129", "H129"]
---

## 命题

**Frobenius 有理标准型定理：** 设数域 $\mathbb{F}$ 上的 $n$ 阶方阵 $A\in M_n(\mathbb{F})$ 的不变因子组为 $1,\dots,1,\,d_1(\lambda),\dots,d_k(\lambda)$，其中每个非常数不变因子 $d_i(\lambda)$ 首一、次数 $\deg d_i(\lambda)=m_i\ge 1$，且满足整除链 $d_1(\lambda)\mid d_2(\lambda)\mid\cdots\mid d_k(\lambda)$。记

$$
d_i(\lambda)=\lambda^{m_i}+a_1\lambda^{m_i-1}+\cdots+a_{m_i},
$$

则 $A$ 在数域 $\mathbb{F}$ 上相似于分块对角阵 $F=\operatorname{diag}(F_1,\dots,F_k)$：

$$
A\sim \begin{pmatrix}F_1&&&\\&F_2&&\\&&\ddots&\\&&&F_k\end{pmatrix}, \qquad
F_i=\begin{pmatrix}
0 & 1 &  &  \\
 & 0 & \ddots &  \\
 &  & \ddots & 1 \\
-a_{m_i} & -a_{m_i-1} & \cdots & -a_1
\end{pmatrix}_{m_i\times m_i},
$$

其中每个 **Frobenius 块**（亦称 $d_i(\lambda)$ 的**友矩阵**）$F_i$ 的行列式因子（实指不变因子，末行列式因子同为 $d_i(\lambda)$）为 $1,\dots,1,d_i(\lambda)$，且其极小多项式与特征多项式皆等于

$$
m_{F_i}(\lambda)=f_{F_i}(\lambda)=d_i(\lambda).
$$

在不计各块顺序（通常已按整除链 $d_1\mid\cdots\mid d_k$ 固定排列）的意义下，Frobenius 有理标准型 $F$ 在 $\mathbb{F}$ 上唯一确定。

> [!note]- Remark
> **Frobenius 块排布约定说明：**
> 1. 原稿中将多项式系数 $(-a_{m_i},\dots,-a_1)$ 放在 $F_i$ 的**末行**、$1$ 放在主对角线上方（上斜线）。许多代数教材采用其转置形式（$1$ 放在下斜线、系数放在末列）：
> $$
> F_i^T=\begin{pmatrix}
> 0 &  &  & -a_{m_i} \\
> 1 & 0 &  & -a_{m_i-1} \\
>  & \ddots & \ddots & \vdots \\
>  &  & 1 & -a_1
> \end{pmatrix}.
> $$
> 由于任意方阵与其转置拥有完全相同的特征矩阵行列式因子，二者在 $\mathbb{F}$ 上相似，因此末行友矩阵与末列友矩阵完全等价（几何上，$F_i^T$ 对应列向量形式的循环基 $v,Av,\dots,A^{m_i-1}v$，而 $F_i$ 对应行向量循环基或对偶作用）。
> 2. 这里写「$F_i$ 的行列式因子 $=1,\dots,1,d_i(\lambda)$」，此处对单块恰好成立：因为 $D_1=\cdots=D_{m_i-1}=1$ 且 $D_{m_i}=d_i(\lambda)$，其行列式因子组与不变因子组完全重合。

## 直观理解

[[16 Jordan 标准型与矩阵多项式函数|Jordan 标准型]]很简洁，但有一个绕不开的限制：它必须把特征多项式分解为一次因子，因此离开复数域（例如在 $\mathbb{Q}$ 或 $\mathbb{R}$ 上研究旋转矩阵 $\begin{pmatrix}0&-1\\1&0\end{pmatrix}$）就可能根本不存在。

Frobenius 有理标准型彻底摆脱了对求根和扩域的依赖：只需在原数域 $\mathbb{F}$ 内用多项式除法算出不变因子 $d_1(\lambda),\dots,d_k(\lambda)$，直接把系数抄进友矩阵末行，就能在 $\mathbb{F}$ 上完成相似化简——「有理」二字正是指整个构造只用到域内的四则有理运算，绝不引入无理数或复数。

Frobenius 标准型与 Jordan 标准型的对照关系清晰展现了「不变因子」与「初等因子」的分工：

| 维度 | Frobenius 有理标准型 | [[16 Jordan 标准型与矩阵多项式函数]] |
|---|---|---|
| 依赖数域 | 任意数域 $\mathbb{F}$ | 需包含全部特征值（如 $\mathbb{C}$） |
| 代数对应 | 非常数不变因子 $d_1\mid\cdots\mid d_k$ | 复初等因子 $(\lambda-\lambda_i)^{r_i}$ |
| 块数 | 最少（等于非常数不变因子个数） | 按特征值拆细 |
| 相似判据应用 | 直接判定两矩阵在 $\mathbb{Q}$ 或 $\mathbb{R}$ 上是否相似 | 方便计算 $A^k$、$e^A$ 与幂级数 |

特别地，一个直接推论是：**两个实（或有理）矩阵在复数域 $\mathbb{C}$ 上相似，当且仅当它们在实数域 $\mathbb{R}$（或有理数域 $\mathbb{Q}$）上相似**——因为不变因子组在扩域下保持不变，从而它们在原域上就相似于同一个 Frobenius 标准型！

## proof

**Step 1**　（单块的前 $m-1$ 阶行列式因子）

固定下标 $i$，简记 $m=m_i$、$F_i$ 为 $m$ 阶 Frobenius 块。写出其特征矩阵：

$$
\lambda I_m - F_i = \begin{pmatrix}
\lambda & -1 & 0 & \cdots & 0 \\
0 & \lambda & -1 & \cdots & 0 \\
\vdots & \vdots & \ddots & \ddots & \vdots \\
0 & 0 & \cdots & \lambda & -1 \\
a_m & a_{m-1} & \cdots & a_2 & \lambda+a_1
\end{pmatrix}.
$$

划去第 $m$ 行与第 $1$ 列，余下的 $(m-1)\times(m-1)$ 子矩阵为下三角阵，主对角线元素全为 $-1$，故其行列式等于 $(-1)^{m-1}\ne 0$。由于首一最大公因式整除常数 $(-1)^{m-1}$，遂得

$$
D_1(\lambda)=D_2(\lambda)=\cdots=D_{m-1}(\lambda)=1.
$$

**Step 2**　（单块的特征多项式与 Smith 标准型）

在 $\lambda I_m - F_i$ 中做初等列变换：将第 $2$ 列的 $\lambda$ 倍、第 $3$ 列的 $\lambda^2$ 倍、……、第 $m$ 列的 $\lambda^{m-1}$ 倍依次加到第 $1$ 列上（即 $c_1\leftarrow c_1+\sum_{s=2}^{m}\lambda^{s-1}c_s$）。检验第 $1$ 列各行元素变化：

- 对第 $r$ 行（$1\le r\le m-1$）：原第 $r$ 列为 $\lambda$、第 $r+1$ 列为 $-1$，其余列为 $0$，新元素为 $\lambda^{r-1}\cdot\lambda+\lambda^r\cdot(-1)=0$；
- 对第 $m$ 行：新元素为 $a_m+a_{m-1}\lambda+\cdots+a_2\lambda^{m-2}+(\lambda+a_1)\lambda^{m-1}=\lambda^m+a_1\lambda^{m-1}+\cdots+a_m=d_i(\lambda)$。

因此变换后第一列仅第 $(m,1)$ 元为 $d_i(\lambda)$，其余全零。按第一列展开计算行列式：

$$
|\lambda I_m - F_i| = (-1)^{m+1} d_i(\lambda)\cdot \begin{vmatrix}-1&0&\cdots&0\\\lambda&-1&\cdots&0\\\vdots&\ddots&\ddots&\vdots\\0&\cdots&\lambda&-1\end{vmatrix}_{(m-1)\times(m-1)}
= (-1)^{m+1}(-1)^{m-1} d_i(\lambda) = d_i(\lambda).
$$

结合 Step 1，$D_m(\lambda)=d_i(\lambda)$，从而

$$
\lambda I_m - F_i \cong \operatorname{diag}\big\{1,\dots,1,d_i(\lambda)\big\}.
$$

**Step 3**　（单块的极小多项式 $m_{F_i}(\lambda)=d_i(\lambda)$）

由 Cayley–Hamilton 定理知 $d_i(F_i)=0$，故 $m_{F_i}(\lambda)\mid d_i(\lambda)$。设任意非零多项式 $g(\lambda)=\sum_{s=0}^{p} c_s \lambda^s$ 满足次数 $p\le m-1$。考虑标准基向量 $e_m=(0,\dots,0,1)^T$ 在 $F_i^T$ 下——或直接考察行向量 $e_1^T=(1,0,\dots,0)$ 右乘 $F_i$ 的轨道：

$$
e_1^T F_i = e_2^T,\quad e_1^T F_i^2 = e_3^T,\quad \dots,\quad e_1^T F_i^{m-1} = e_m^T.
$$

于是 $e_1^T g(F_i) = \sum_{s=0}^{p} c_s e_{s+1}^T = (c_0,c_1,\dots,c_p,0,\dots,0)\ne 0$，故 $g(F_i)\ne 0$。这表明任意非零化零多项式次数至少为 $m$，从而 $m_{F_i}(\lambda)=d_i(\lambda)$。

**Step 4**　（拼合全部块证明 $A\sim F$）

记 $F=\operatorname{diag}(F_1,\dots,F_k)$，因为各块阶数之和 $\sum_{i=1}^k m_i = \deg\prod_{i=1}^k d_i(\lambda) = \deg f_A(\lambda)=n$，$F$ 为 $n$ 阶方阵。由 Step 2，对每一块分别施以相抵变换并重排对角元，得

$$
\lambda I_n - F = \operatorname{diag}(\lambda I_{m_1}-F_1,\dots,\lambda I_{m_k}-F_k)
\cong \operatorname{diag}\big\{1,\dots,1,\,d_1(\lambda),\dots,d_k(\lambda)\big\}.
$$

因 $d_1\mid d_2\mid\cdots\mid d_k$，右端正是 $\lambda I_n - A$ 的 Smith 标准型。于是 $(\lambda I_n-A)\cong(\lambda I_n-F)$，由[[15 λ-矩阵的行列式因子、不变因子与初等因子|相似等价定理]]即得在数域 $\mathbb{F}$ 上 $A\sim F$。

## 证明的直观思路

先计算单个 $m$ 阶 Frobenius 块 $F_i$ 的特征矩阵 $\lambda I_m - F_i$：划去末行首列即见 $(m-1)$ 阶子式为常数 $(-1)^{m-1}$，锁定 $D_1=\cdots=D_{m-1}=1$；再通过一次列倍加消元直接算出 $|\lambda I_m - F_i|=d_i(\lambda)$，同时确立 $m_{F_i}=d_i$；最后把全部块拼成 $F=\operatorname{diag}(F_1,\dots,F_k)$，借[[15 λ-矩阵的行列式因子、不变因子与初等因子|λ-矩阵相似等价定理]]推出 $A\sim F$。

## 复盘

Step 3 中观察 $e_1^T F_i^s = e_{s+1}^T$ 透露了 Frobenius 块的几何本质：每一个 Frobenius 块都对应一个完整的循环子空间（与[[23 循环子空间与根子空间的几何分层]]相呼应，参见[[循环子空间与不变量分解]]）。只不过 Jordan 块把循环分解推到不可约幂次粒度，而 Frobenius 块把不同特征值的循环块按整除链打包成尽可能少的大循环块，从而留在原数域 $\mathbb{F}$ 之内。

## 应用和例子

将一元多项式的根看成友矩阵的特征值，便可用[[10 友矩阵的奇异值与多项式根的模|友矩阵的奇异值]]同时约束若干个根的模之积。

**练习**

设 $A\in M_n(\mathbb{Q})$ 满足 $A^3=2I_n$，写出 $A$ 的可能 Frobenius 有理标准型结构（提示：考虑 $x^3-2$ 在 $\mathbb{Q}$ 上的不可约性）。

> [!question]- 提示
> $x^3-2$ 在 $\mathbb{Q}[x]$ 上由 Eisenstein 判别法不可约，故 $A$ 的极小多项式 $m_A(x)$ 只能是 $x^3-2$。

> [!tip]- 答案
> 因 $A^3-2I_n=0$，故 $m_A(x)\mid (x^3-2)$。又 $x^3-2$ 在 $\mathbb{Q}[x]$ 上不可约，因此 $m_A(x)=x^3-2$。$A$ 的每个非常数不变因子 $d_i(x)$ 都整除 $d_k(x)=m_A(x)=x^3-2$，从而每个 $d_i(x)$ 只能等于 $x^3-2$。由此必有 $3\mid n$，且 $A$ 在 $\mathbb{Q}$ 上相似于 $n/3$ 个相同的 $3$ 阶 Frobenius 块 $\begin{pmatrix}0&1&0\\0&0&1\\2&0&0\end{pmatrix}$ 组成的分块对角阵。

把循环基写成 $1,t,\ldots,t^{d-1}$，[[用商空间中的乘法算子消元|模首一多项式的乘法算子]]在列坐标下将系数放在末列。改用这里的末行约定就取转置。这样也能看出最后一步为何由多项式的全部低次系数决定。

---
[[20 可逆复矩阵的多项式开方|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[22 Jordan–Chevalley 分解|下一页]]
