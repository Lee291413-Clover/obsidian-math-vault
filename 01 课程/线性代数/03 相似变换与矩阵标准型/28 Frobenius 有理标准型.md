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
顺序: 76
出处: 线性代数.docx
原稿段: 124–130
原稿链接: "[线性代数.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0.docx)"
原稿定位: ["H126/H129", "H129"]
---

## theorem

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

[[20 Jordan 标准型与矩阵多项式函数|Jordan 标准型]]很简洁，但有一个绕不开的限制：它必须把特征多项式分解为一次因子，因此离开复数域（例如在 $\mathbb{Q}$ 或 $\mathbb{R}$ 上研究旋转矩阵 $\begin{pmatrix}0&-1\\1&0\end{pmatrix}$）就可能根本不存在。

Frobenius 有理标准型彻底摆脱了对求根和扩域的依赖：只需在原数域 $\mathbb{F}$ 内用多项式除法算出不变因子 $d_1(\lambda),\dots,d_k(\lambda)$，直接把系数抄进友矩阵末行，就能在 $\mathbb{F}$ 上完成相似化简——「有理」二字正是指整个构造只用到域内的四则有理运算，绝不引入无理数或复数。

Frobenius 标准型与 Jordan 标准型的对照关系清晰展现了「不变因子」与「初等因子」的分工：

| 维度 | Frobenius 有理标准型 | [[20 Jordan 标准型与矩阵多项式函数]] |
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

因 $d_1\mid d_2\mid\cdots\mid d_k$，右端正是 $\lambda I_n - A$ 的 Smith 标准型。于是 $(\lambda I_n-A)\cong(\lambda I_n-F)$，由[[19 λ-矩阵的行列式因子、不变因子与初等因子|相似等价定理]]即得在数域 $\mathbb{F}$ 上 $A\sim F$。

## 证明的直观思路

先计算单个 $m$ 阶 Frobenius 块 $F_i$ 的特征矩阵 $\lambda I_m - F_i$：划去末行首列即见 $(m-1)$ 阶子式为常数 $(-1)^{m-1}$，锁定 $D_1=\cdots=D_{m-1}=1$；再通过一次列倍加消元直接算出 $|\lambda I_m - F_i|=d_i(\lambda)$，同时确立 $m_{F_i}=d_i$；最后把全部块拼成 $F=\operatorname{diag}(F_1,\dots,F_k)$，借[[19 λ-矩阵的行列式因子、不变因子与初等因子|λ-矩阵相似等价定理]]推出 $A\sim F$。

## 复盘

Step 3 中观察 $e_1^T F_i^s = e_{s+1}^T$ 透露了 Frobenius 块的几何本质：每一个 Frobenius 块都对应一个完整的循环子空间（与[[32 循环子空间与根子空间的几何分层]]相呼应，参见[[循环子空间与不变量分解]]）。只不过 Jordan 块把循环分解推到不可约幂次粒度，而 Frobenius 块把不同特征值的循环块按整除链打包成尽可能少的大循环块，从而留在原数域 $\mathbb{F}$ 之内。

## 补充

当最后一个不变因子占满整个特征多项式，[[29 循环算子的判别与全部不变子空间|全部不变子空间]]就能由这个多项式的首一因子逐个列出。

若首一整系数多项式的**全部复根**均在闭单位圆内，则其友矩阵各次正整数幂的特征多项式仍为首一整系数多项式，且各系数绝对值由相应的二项式系数控制。于是只可能出现有限多个特征值。任一非零根的幂必有重复，这就说明[[13 分圆多项式的不可约性与有理矩阵的有限阶|闭单位圆内的非零根只能是单位根]]。

只知道某个根在圆内还不够。例如 $x^2-3x+1$ 的两根为 $(3\pm\sqrt5)/2$，较小的根严格介于零与一之间，较大的根却在单位圆外。

## 推广

### 同一个换基矩阵要满足许多等式

设 $F$ 为无限域，$K$ 为扩域，$A_\alpha,B_\alpha\in M_n(F)$。若存在同一个 $P\in GL_n(K)$ 使 $P^{-1}A_\alpha P=B_\alpha$ 对所有 $\alpha$ 成立，则可取同一个 $Q\in GL_n(F)$ 达到同样目的。

逐对计算标准型只能分别给出不同的换基。改写为[[23 矩阵交织方程的解空间与 Jordan 链|交织方程]] $A_\alpha X=XB_\alpha$ 后，除可逆性外的全部要求已经是关于 $n^2$ 个未知数的齐次线性方程。即使指标无限，也只要从系数行中选一组极大无关组，至多 $n^2$ 行。其余行在 $F$ 上已是这些行的线性组合，放到 $K$ 上仍然如此。

在 $F$ 上消元，依次令一个自由变量为一、其余为零，得基础解系 $X_1,\ldots,X_s$。同一消元在 $K$ 上仍可用，因此 $P$ 是它们的 $K$ 线性组合。故
$$
f(t_1,\ldots,t_s)=\det\left(\sum_i t_iX_i\right)
$$
是 $F$ 上的非零多项式。把它看成关于最后一个变量的多项式，归纳地在 $F$ 内给前面各变量赋值，使某个非零系数不消失，再在 $F$ 内[[引入参数避开有限个例外值|避开有限个根]]。所得非零值对应的矩阵就是 $Q$。无限性用在最后一次取值，不能只凭形式多项式非零就断言它在任意域都有非零函数值。

### 从一个循环向量到多个生成元

设 $T$ 的非常数不变因子为 $d_1\mid\cdots\mid d_s$。要使 $v_j,Tv_j,T^2v_j,\ldots$ 合在一起张成整个空间，所需起始向量的最少个数恰为 $s$。

每个友矩阵块取一个循环向量就足够。反过来取 $d_1$ 在分裂域中的一个根 $\lambda$。在每个友矩阵块上，$T-\lambda I$ 的核恰为一维，因为行列式为零且去掉首行末列的子式非零。将空间扩到分裂域，记为 $V_L$。由秩与零度关系，
$$
\dim_L V_L/(T-\lambda I)V_L=\dim_L\ker(T-\lambda I)=s.
$$
在该商空间中，$[T^k v_j]=\lambda^k[v_j]$，一条轨道至多贡献一个方向。原域中张成全空间的向量扩域后仍张成全空间，故至少要 $s$ 个起始向量。

例如对 $(x^2+1)^j$（$1\le j\le9$）的九个友矩阵作直和，则任取八个向量都落在某个非平凡真不变子空间中，九个却可以生成全空间。若八个向量不全为零，取其迭代所张成的子空间即可。若全为零，任取一个友矩阵块对应的子空间即可。

## 可提炼出的技术和思想

有理数域上的友矩阵若有 $d$ 维不变子空间，特征多项式就有 $d$ 次有理因子。对首一整系数情形，可以先[[模素数约化与因子次数的限制|用几个素数分别限制因子次数]]。即使每次约化都能分解，允许出现的非平凡次数也可能没有交集。

## 应用和例子

将一元多项式的根看成友矩阵的特征值，便可用[[14 友矩阵的奇异值与多项式根的模|友矩阵的奇异值]]同时约束若干个根的模之积。

**练习**

设 $A\in M_n(\mathbb{Q})$ 满足 $A^3=2I_n$，写出 $A$ 的可能 Frobenius 有理标准型结构（提示：考虑 $x^3-2$ 在 $\mathbb{Q}$ 上的不可约性）。

> [!question]- 提示
> $x^3-2$ 在 $\mathbb{Q}[x]$ 上由 Eisenstein 判别法不可约，故 $A$ 的极小多项式 $m_A(x)$ 只能是 $x^3-2$。

> [!tip]- 答案
> 因 $A^3-2I_n=0$，故 $m_A(x)\mid (x^3-2)$。又 $x^3-2$ 在 $\mathbb{Q}[x]$ 上不可约，因此 $m_A(x)=x^3-2$。$A$ 的每个非常数不变因子 $d_i(x)$ 都整除 $d_k(x)=m_A(x)=x^3-2$，从而每个 $d_i(x)$ 只能等于 $x^3-2$。由此必有 $3\mid n$，且 $A$ 在 $\mathbb{Q}$ 上相似于 $n/3$ 个相同的 $3$ 阶 Frobenius 块 $\begin{pmatrix}0&1&0\\0&0&1\\2&0&0\end{pmatrix}$ 组成的分块对角阵。

把循环基写成 $1,t,\ldots,t^{d-1}$，[[用商空间中的乘法算子消元|模首一多项式的乘法算子]]在列坐标下将系数放在末列。改用这里的末行约定就取转置。这样也能看出最后一步为何由多项式的全部低次系数决定。

### 不拆根也能写出一串块

取首一多项式 $q$，$\deg q=d$。在 $F[x]/(q^s)$ 中按 $j=0,\ldots,s-1$ 依次取
$$
q^j,\ xq^j,\ldots,x^{d-1}q^j .
$$
这些多项式首一，次数依次为 $0,\ldots,ds-1$，所以构成基。写 $q=x^d+\sum_{k<d}a_kx^k$，乘 $x$ 后每组最后一个向量变为
$$
x^dq^j=q^{j+1}-\sum_{k<d}a_kx^kq^j .
$$
于是主对角块都是末列型友矩阵 $C_q$，下方相邻块只有右上角一个 $1$，最后一组的 $q^s$ 为零。在普通幂基下，同一乘法算子的矩阵是 $C_{q^s}$，这就给出相似性。取 $q=x^2+px+r$ 时每个对角块为 $\begin{pmatrix}0&-r\\1&-p\end{pmatrix}$。把第 $j$ 组基向量同乘 $a^{-j}$ 可将连接处的 $1$ 换成任意 $a\ne0$。若 $s>1$ 且连接全为零，极小多项式则从 $q^s$ 降到 $q$。

### 多项式乘法怎样变成矩阵乘法

设 $p$ 首一、次数为 $n$，取其下副对角线为一的友矩阵 $C$。在[[11 多项式的带余除法与商空间|余式空间]]的基 $1,x,\ldots,x^{n-1}$ 下，乘以 $x$ 再模 $p$ 的矩阵就是 $C$。前 $n-1$ 列只把幂次上移，最后一列用 $p(x)\equiv0$ 代换 $x^n$。若 $[g]$ 表示余式的升幂系数列，反复作用即得
$$
[fg]=f(C)[g]=g(C)[f].
$$
取同一个 $C$ 即可同时完成这两种计算。

---
[[27 能写成任意非常数实多项式之值的矩阵|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[29 循环算子的判别与全部不变子空间|下一页]]
