---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
顺序: 61
---

## lemma

设 $T$ 是 $n$ 维空间 $V$ 上的线性算子，记 $K_j=\ker T^j$，$R_j=\operatorname{im}T^j$，约定 $T^0=I$。存在最小的 $m\le n$，使 $K_m=K_{m+1}$。对所有 $j\ge m$ 都有

$$
K_j=K_m,\qquad R_j=R_m,\qquad V=K_m\oplus R_m.
$$

两个分量均在 $T$ 下不变，$T$ 在前者上幂零，在后者上可逆。

## 直观理解

像空间中的向量仍有可能在下一次作用时变成零。例如 $T(x,y)=(y,0)$ 的核与像都是横轴。若不断取幂，能在有限步内变成零的向量最终都归入核中，此后的像空间才不再损失维数。

## 证明

**Step 1**　由秩–零度定理，

$$
K_j\subseteq K_{j+1},\quad R_{j+1}\subseteq R_j,\qquad
\dim K_{j+1}-\dim K_j=\dim R_j-\dim R_{j+1}.
$$

因 $0=\dim K_0\le\dim K_j\le n$，严格增长至多 $n$ 次。取首次相等的下标 $m$，则 $R_m=R_{m+1}$。

**Step 2**　对 $k\ge0$，

$$
T^{m+k+1}x=0\Rightarrow T^kx\in K_{m+1}=K_m
\Rightarrow T^{m+k}x=0 .
$$

故 $K_{m+k+1}=K_{m+k}$，像也同步稳定。

**Step 3**　若 $x\in K_m\cap R_m$，写 $x=T^my$。则

$$
T^{2m}y=0\Longrightarrow y\in K_{2m}=K_m\Longrightarrow x=0 .
$$

由 $\dim K_m+\dim R_m=n$，得 $V=K_m\oplus R_m$。又

$$
TK_m\subseteq K_m,\quad T^m|_{K_m}=0,\qquad
TR_m=R_m\Longrightarrow T|_{R_m}\text{ 可逆}.
$$

> [!note]- Remark
> $m=0$ 对应 $T$ 已可逆，此时 $K_0=0$，$R_0=V$。稳定前仅有两维数相加为 $n$，并不能保证交为零。

## 证明的直观思路

核与像的维数和从第一次作用开始就等于空间维数，欠缺的是交集为零。若一个向量既是 $T^m$ 的输出，又被 $T^m$ 消去，它就来自 $K_{2m}$。所以只要让 $K_m$ 与 $K_{2m}$ 相等，交集的问题就解决了。

## 复盘

以 $T-\lambda I$ 替代 $T$，稳定核便是[[32 循环子空间与根子空间的几何分层|广义特征子空间]]。无须先求标准型，就能把与 $\lambda$ 有关的部分单独分出。

若 $T$ 有 $r$ 个不同的非零特征值，各取一个相应的特征向量。由 $Tv=\lambda v$ 且 $\lambda\ne0$ 可得 $v=T^j(\lambda^{-j}v)$，故这 $r$ 个线性无关的向量属于每个 $R_j$。由于像的维数从 $n$ 开始严格下降 $m$ 次，故 $m\le n-r$。更一般地，若 $T$ 本身不幂零，$R_m\ne0$，也有 $m\le n-1$。若 $n\ge1$ 且 $K_{n-1}\ne K_n$，则此前每一步都恰好增加一维，故 $\dim K_j=j$（$0\le j\le n$），且 $T^n=0$。

## 补充

### 自然映射何时成为同构

任取 $k\ge1$，维数公式都给出 $\dim(V/\operatorname{im}T^k)=\dim\ker T^k$，故两者抽象同构。若要求同构恰为 $x\mapsto x+\operatorname{im}T^k$ 在 $\ker T^k$ 上的限制，则因等维，只需检验单射，即
$$
\ker T^k\cap\operatorname{im}T^k=0\iff\ker T^{2k}=\ker T^k .
$$
等价性来自将交中的向量写成 $T^ky$。这正是核已稳定的条件。在 Jordan 形下，每个零特征值块的核每一步增长一维，直到填满该块，非零特征值块的核恒为零。故最小正整数 $k$ 为最大零块的长度，若 $T$ 可逆则取 $1$。

## 推广

### 每一步损失的维数只会减少

令 $r_j=\operatorname{rank}A^j$，$A^0=I$。把 $A$ 限制在 $\operatorname{im}A^j$ 上，由[[04 秩–零度定理与矩阵相抵|秩与零度]]，
$$
r_j-r_{j+1}=\dim(\operatorname{im}A^j\cap\ker A).
$$
右端随 $j$ 增大不增，故 $r_{j+1}-r_j$ 递增。对 $m\ge1$，把 $j=1,\ldots,m+1$ 的相邻差相加，
$$
r_{m+2}-r_1\ge(m+1)(r_2-r_1).
$$
等号恰在 $\operatorname{im}A\cap\ker A=\operatorname{im}A^{m+1}\cap\ker A$ 时成立，因为这些交空间逐级包含。这个论证在任意域上都成立。

## 高阶/现代视角

在这个直和上定义 $S=0\oplus(T|_{R_m})^{-1}$。分别检查两个分量得

$$
ST=TS=P_{R_m\parallel K_m},\qquad STS=S,\qquad T^{m+1}S=T^m .
$$

这个算子称为 **Drazin 逆**。它保留可逆部分并舍去幂零部分，定义不需要选内积。例如非零的幂零 Jordan 块的 Drazin 逆为零，而它的 Moore–Penrose 逆非零。

## 可提炼出的技术和思想

要从迭代得到直和，先找核第一次停止增长的时刻，再用 $K_{2m}=K_m$ 排除非零交向量。这个判据正是[[循环子空间与不变量分解|根子空间分解]]中把一个谱点单独分出的步骤。

限制到像空间上可以解释每一步为什么损失得越来越少。若还要反过来构造矩阵，再对这些损失[[幂秩序列的判定与差分反演|取一次差]]。第 $j$ 次比第 $j+1$ 次多损失的维数，正是所需的 $j$ 阶幂零块数。

## 注意

在多项式空间 $\mathbb R[t]\oplus\mathbb R[t]$ 上取 $T(p,q)=(p',tq)$。此时 $K_j$ 是所有 $(p,0)$ 且 $\deg p<j$ 的向量所成的空间（包括零向量），$R_j=\mathbb R[t]\oplus t^j\mathbb R[t]$。前者严格递增，后者严格递减。有限维性在确定停止时刻时不可缺少。

## 应用和例子

**复数域上的根子空间分解。** 对非零有限维复空间，先取一个特征值 $\lambda$，记 $G_\lambda=\ker(T-\lambda I)^n$，$W=\operatorname{im}(T-\lambda I)^n$。上面的分解使 $T-\lambda I$ 在 $W$ 上可逆，因此 $\lambda$ 不会再次出现。若 $\mu\ne\lambda$，则 $T-\mu I$ 在 $G_\lambda$ 上形如 $(\lambda-\mu)I+N$，其中 $N^n=0$。由有限几何级数可知该限制可逆。故任一属于 $\mu$ 的广义特征向量在 $G_\lambda$ 上的分量为零，必属于 $W$。对 $W$ 递归便有

$$
V=\bigoplus_{\lambda}G_\lambda,\qquad
T|_{G_\lambda}=\lambda I+N_\lambda,\quad N_\lambda^n=0.
$$

因此仅有特征值零的复算子必幂零。实空间中直角旋转与一维零算子的直和，唯一的实特征值也是零，但它并非幂零。

还可直接判别复算子何时可对角化。若每个非零广义特征向量都是普通特征向量，便有 $G_\lambda=\ker(T-\lambda I)$，对每个分量取基即可。反之，若已有特征基，则 $(T-\lambda I)^n$ 的对角元为 $(\mu-\lambda)^n$，恰在 $\mu=\lambda$ 时为零，故广义特征空间不会比普通特征空间大。

**从稳定步数估计谱点个数。** 设 $n\ge2$，$r$ 为不同非零特征值的个数。对应这些非零根的 $r$ 个特征向量线性无关，且属于 $R_m$。又 $0=K_0\subsetneq\cdots\subsetneq K_m$，故 $m\le\dim K_m=n-\dim R_m\le n-r$。于是

$$
K_{n-2}\ne K_{n-1}\Longrightarrow n-1\le m\le n-r\Longrightarrow r\le1 .
$$

连同零在内，至多有两个不同的特征值。反过来，若 $3,8$ 都是特征值，则 $r\ge2$，故 $m\le n-2$，从而 $V=K_{n-2}\oplus R_{n-2}$。

### 代数重数怎样保留奇数维

**Step 1**　对任意域上的算子 $T$，若 $\lambda$ 是它的 $r$ 重特征值，对 $S=T-\lambda I$ 作 Fitting 分解。$S$ 在稳定像上可逆，所以这一块的特征多项式不含零因子 $t$。记 $n=\dim V,\ W=\ker S^n$。在 $W$ 上 $S$ 幂零，按核链扩充基得严格上三角阵，故
$$
\det(tI-S)=t^{\dim W}\det(tI-S|_{\operatorname{im}S^n}),\qquad
\det(-S|_{\operatorname{im}S^n})\ne0 .
$$
比较零根重数得 $\dim W=r$。因 $(S|_W)^r=0$ 而 $S$ 在稳定像上可逆，所有 $j\ge r$ 都有 $\ker S^j=W$。

**Step 2**　由此，奇数维实空间上任意一族两两交换的算子必有共同实特征向量。先从全族选出其线性张成空间的一组基 $A_1,\ldots,A_s$，只需求这有限个成员的共同方向。若没有非零成员则结论显然。按 $s$ 归纳，单个成员的实特征多项式为奇次，非实根成共轭对，必有一个奇重实根。

**Step 3**　取 $A_1$ 的奇重实根 $\lambda$，则 $W=\ker(A_1-\lambda I)^n$ 仍为奇数维，且因交换而被其余各算子保持。在 $W$ 上对 $A_2,\ldots,A_s$ 用归纳假设，得实数 $\lambda_2,\ldots,\lambda_s$ 使
$$
L=W\cap\bigcap_{j=2}^s\ker(A_j-\lambda_jI)\ne0.
$$
由交换性 $A_1L\subseteq L$，故
$$
\big((A_1-\lambda I)|_L\big)^n=0
\quad\Longrightarrow\quad
L\cap\ker(A_1-\lambda I)\ne0 .
$$
取交中任一非零向量即得所求。

> [!note]- Remark　为什么不直接取普通特征空间？
> $J_2(0)\oplus(0)$ 的零特征值代数重数为三，普通核却只有两维。限制到这个核上，不能再由奇数维推出存在实特征值。

### 幂零算子不能满射到非零不变子空间

若 $A$ 幂零，$AB=BA$ 且 $\operatorname{rank}(AB)=\operatorname{rank}B$，则 $\operatorname{im}B$ 对 $A$ 不变，秩相等说明 $A$ 在其上满射。反复作用仍满射，但足够高次的幂为零，故 $\operatorname{im}B=0$。去掉交换性就未必成立，如 $A=E_{12},B=E_{22}$。

### 让两个幂之和不再损失方向

若 $A,B$ 为有限维复空间上的交换算子，则存在正整数 $m$ 使
$$
\operatorname{im}(A^m+B^m)=\operatorname{im}A^m+\operatorname{im}B^m .
$$
对 $A$ 作 Fitting 分解，核与像两块都被 $B$ 保持。在幂零块上取充分大的 $m$，只剩 $B^m$。在可逆块上写成 $A^m(I+(A^{-1}B)^m)$。令 $m$ 是该块中 $A^{-1}B$ 的所有单位根特征值之阶的公倍数，并取得充分大。单位根的 $m$ 次幂都变成一，其余特征值的 $m$ 次幂也不可能等于 $-1$。故这一块可逆，等式成立。数域上可先扩到复数，因为所比较的是 $A^m+B^m$ 与 $[A^m\ \ B^m]$ 的秩。

若去掉有限维性，取可数基 $e_j$，令 $A=I,\ Be_j=e_{j+1}$。每个 $I+B^m$ 的像都不含 $e_1$，因为非零有限线性组合最高项的下标必增加 $m$。

---
[[12 极小多项式、零化理想与逆算子的多项式表示|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[14 实向量空间的复化与共轭特征值|下一页]]
