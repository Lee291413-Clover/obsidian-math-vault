---
tags:
  - math
  - 线性代数
  - 类型/定理
顺序: 31
---

## lemma

设 $A\in\mathbb F^{m\times n}$，$B\in\mathbb F^{n\times p}$。记 $r(T)=\dim\operatorname{im}T$。有

$$
r(AB)=r(B)-\dim(\operatorname{im}B\cap\ker A).
$$

## theorem

因此
$$
r(A)+r(B)-n\le r(AB)\le\min\{r(A),r(B)\}.
$$

左端称为 **Sylvester 秩不等式**。若还有 $C\in\mathbb F^{p\times q}$，则有 **Frobenius 秩不等式**
$$
r(AB)+r(BC)\le r(B)+r(ABC).
$$

## 直观理解

能经过 $B$ 到达中间空间的向量只有 $\operatorname{im}B$ 中的那些。即使 $\ker A$ 很大，只要它与这一部分没有非零交点，左乘 $A$ 就不会使秩下降。

## 证明

**Step 1**　将 $A$ 的定义域限制为 $W=\operatorname{im}B$。限制映射的像是 $\operatorname{im}(AB)$，核是 $W\cap\ker A$。由秩与零度的关系，

$$
r(B)=\dim W=\dim(W\cap\ker A)+r(AB).
$$

> [!note]- Remark
> 这一维数等式也可直接从基看出。把 $W\cap\ker A$ 的一组基扩充成 $W$ 的基，新增基向量的像张成 $A(W)$。若这些像有一个非平凡线性关系，相应的新增向量组合就属于原来的核，与扩充后各向量线性无关矛盾。

**Step 2**　由于 $A(W)\subseteq\operatorname{im}A$，且
$$
0\le\dim(W\cap\ker A)\le\dim\ker A=n-r(A),
$$
乘积秩的上下界同时成立。

**Step 3**　用 $BC$ 代替 $B$，中间空间从 $W$ 缩小到 $\operatorname{im}(BC)\subseteq W$。于是
$$
\begin{aligned}
r(BC)-r(ABC)
&=\dim(\operatorname{im}(BC)\cap\ker A)\\
&\le\dim(\operatorname{im}B\cap\ker A)=r(B)-r(AB).
\end{aligned}
$$

## 证明的直观思路

单凭两个秩不能确定乘积秩。例如 $P=\operatorname{diag}(1,0)$，$Q=\operatorname{diag}(0,1)$ 都有秩一，而 $P^2=P$，$PQ=0$。两个乘积的差别在于第一步的像与第二步的核怎样相交。把第二个映射限制到实际能到达的空间，比较秩的问题便化为比较两个子空间的包含关系。

## 复盘

$r(AB)=r(B)$ 当且仅当 $A$ 在 $\operatorname{im}B$ 上单射。Sylvester 下界取等当且仅当 $\ker A\subseteq\operatorname{im}B$。若 $AB=0$，则包含关系反过来，$\operatorname{im}B\subseteq\ker A$，此时 $r(A)+r(B)=n$ 恰好表示这两个空间相等。

## 补充

同型矩阵 $A,D$ 满足
$$
|r(A)-r(D)|\le r(A+D)\le r(A)+r(D).
$$
右端来自 $\operatorname{im}(A+D)\subseteq\operatorname{im}A+\operatorname{im}D$。把 $A=(A+D)-D$ 和 $D=(A+D)-A$ 代回右端便得左端。尤其，秩一修正至多使秩改变一，这也解释了[[34 矩阵的低秩更新与 Sherman–Morrison–Woodbury 公式|低秩更新]]中为何只需另查少数方向。

对于分块矩阵 $M=\begin{pmatrix}A&X\\0&D\end{pmatrix}$，把 $\operatorname{im}M$ 投影到下半部，像为 $\operatorname{im}D$，核包含 $\operatorname{im}A\times\{0\}$。所以 $r(M)\ge r(A)+r(D)$。当 $X=0$ 时取等。

若 $B$ 满行秩，则 $W$ 已是整个中间空间，故 $r(AB)=r(A)$。若 $A$ 满列秩，则 $\ker A=0$，故 $r(AB)=r(B)$。例如 $A$ 的各列是一组基向量，$B$ 的各列是待考察向量的坐标，后一个等式说明向量组和坐标矩阵具有相同的秩。反过来，若 $A$ 为 $m\times n$，$B$ 为 $n\times m$ 且 $m>n$，则 $AB$ 的秩至多为 $n$，因而必奇异。

## 推广

### 交换性怎样使秩的上界更小

对同阶方阵 $A,B$，记 $U=\operatorname{im}A$，$V=\operatorname{im}B$。总有 $\operatorname{im}(A+B)\subseteq U+V$。若 $AB=BA$，还有 $\operatorname{im}(AB)\subseteq U\cap V$。因此由[[02 基扩充定理与子空间维数公式|子空间维数公式]]，
$$
r(A+B)+r(AB)\le\dim(U+V)+\dim(U\cap V)=r(A)+r(B).
$$
两个包含都成为等号才取等。实际只用到 $A$ 把 $V$ 映回 $V$，故这一较弱条件已足够。若去掉限制，取 $A=E_{12},B=E_{21}$，左边为三，右边为二。

### 两个矩阵的秩何时可以相加

设 $A,B:F^n\to F^m$ 的秩分别为 $r,s$。总有
$$
\operatorname{im}(A+B)\subseteq\operatorname{im} A+\operatorname{im} B,\qquad
\operatorname{rank}(A+B)\le r+s.
$$
等号成立当且仅当两列空间交为零、两行空间也交为零。必要性来自上式的维数估计和对转置的同一估计。

反过来，设两个交均为零。令 $T(x)=(Ax,Bx)$，由行空间条件，
$$
\operatorname{rank}T=\operatorname{rank}\binom AB=r+s
=\dim(\operatorname{im}A\times\operatorname{im}B).
$$
故 $T$ 满射到此乘积空间。由列空间条件，两像的基 $u_i,v_j$ 合在一起仍线性无关。选 $(u_i,0),(0,v_j)$ 的原像，再补上 $\ker A\cap\ker B$ 的基。前两组经 $T$ 映成像的一组基，其余补足核，故得到定义域的一组基。

在陪域中将 $u_i,v_j$ 合在一起扩成基。以定义域和陪域中新基的向量为列分别作 $P,Q$，由[[04 秩–零度定理与矩阵相抵|定义域和值域分别换基]]得
$$
Q^{-1}AP=\begin{pmatrix}I_r&0&0\\0&0&0\\0&0&0\end{pmatrix},
\qquad
Q^{-1}BP=\begin{pmatrix}0&0&0\\0&I_s&0\\0&0&0\end{pmatrix}.
$$
两式使用同一对 $P,Q$，相加即得 $\operatorname{rank}(A+B)=\operatorname{rank}(Q^{-1}(A+B)P)=r+s$。只检查列空间不够，例如 $E_{11}$ 与 $E_{21}$ 的列空间交为零，和仍只有一列非零。

### 单向相消已经足够

若 $n$ 阶矩阵 $A_1,\ldots,A_m$ 满足对**全部** $1\le i<j\le m$ 有 $A_iA_j=0$，则
$$
\sum_{i=1}^m r(A_i^2)\le n .
$$
令 $U_i=\sum_{j=i}^m\operatorname{im}A_j$，$U_{m+1}=0$。因 $A_iU_{i+1}=0$ 且 $A_iU_i=\operatorname{im} A_i^2$，得 $r(A_i^2)\le\dim U_i-\dim U_{i+1}$。累加即得。若各 $A_i$ 可对角化，则 $r(A_i)=r(A_i^2)$，故至多 $n$ 个矩阵非零。不能只对前面一部分下标施加条件，例如前 $n$ 个取 $E_{11},\ldots,E_{nn}$，后面再放 $n$ 个单位阵。

### 乘积的秩可以在什么范围内变化

设 $B$ 的目标空间和 $A$ 的出发空间同为 $n$ 维的 $V$，令 $P$ 遍历 $V$ 上的可逆算子。若 $r(A)=a,\ r(B)=b$，则
$$
r(APB)\ \text{恰好取遍}\ \max(0,a+b-n),\ldots,\min(a,b).
$$
事实上 $P(\operatorname{im}B)$ 可以是任意 $b$ 维子空间 $W$，只要把两组基分别扩充，再令 $P$ 对应地送过去。而 $r(APB)=b-\dim(W\cap\ker A)$。在 $\ker A$ 的基中选 $j$ 个，在其补空间的基中选 $b-j$ 个，它们的张成空间与 $\ker A$ 的交恰为 $j$ 维。可选的整数 $j$ 正好满足 $0\le j\le n-a,\ 0\le b-j\le a$，由维数公式也不可能超出这个范围。

特别地，非零方阵 $A$ 若使 $r(APA)$ 与可逆矩阵 $P$ 无关，则 $\max(0,2a-n)=a>0$，只能有 $a=n$。

## 其它视角

把 $A$ 限制在 $\operatorname{im}B$ 上，再取商，得到

$$
\operatorname{im}B/(\operatorname{im}B\cap\ker A)\cong\operatorname{im}(AB).
$$

因此两种中间结果只要相差一个被 $A$ 消去的向量，最终结果就完全相同。这个描述在无限维中仍成立，无须相减两个可能无穷的维数。

## 可提炼出的技术和思想

[[子空间维数与非零交向量|在中间空间比较维数]]。若 $\dim\operatorname{im}B+\dim\ker A>n$，则必有某个 $Bx\ne0$ 被 $A$ 消去。精确的损失量就是 $\dim(\operatorname{im}B\cap\ker A)$，所以研究乘积降秩时应同时看这两个空间。

## 应用和例子

### 给对称矩阵添一行一列

设 $A=A^T$ 的秩为 $r$，$M=\begin{pmatrix}A&b\\b^T&c\end{pmatrix}$。新增一列是否独立，决定了行与列能否同时消掉。

若 $b=Ax$，用最后一列减去前面各列按 $x$ 的线性组合，再对行作对应操作，得到
$$
\begin{pmatrix}I&0\\-x^T&1\end{pmatrix}
M\begin{pmatrix}I&-x\\0&1\end{pmatrix}
=\begin{pmatrix}A&0\\0&c-b^Tx\end{pmatrix}.
$$
因此 $c=b^Tx$ 时秩为 $r$，否则为 $r+1$。若换一个解，两解之差 $z$ 满足 $Az=0$，所以 $b^Tz=x^TAz=0$，判据与解的选取无关。这把[[Schur 补与分块行列式消元|Schur 补消元]]中的逆矩阵换成了一个相容方程的解。

若 $b\notin\operatorname{im}A$，前面各行组成的矩阵 $(A\ b)$ 已有秩 $r+1$。若最后一行是它们的线性组合，只看前面各列就有 $b^T=y^TA$，转置即矛盾。故秩为 $r+2$。特别地，$A$ 的秩比阶数小一时，加边后可逆恰当 $Ax=b$ 无解。

### 交换乘积的最大秩差

对 $n$ 阶方阵，
$$
2r(AB)\le r(A)+r(B)\le n+r(BA).
$$
若 $r(AB)\ge r(BA)$，减去 $2r(BA)$，再交换两者的角色便有 $|r(AB)-r(BA)|\le\lfloor n/2\rfloor$。取 $\lfloor n/2\rfloor$ 组 $A=E_{11},B=E_{12}$ 的二阶直和，奇数阶时补一维零块。每组有 $AB=E_{12},BA=0$，故界可达。

---
[[30 矩阵单位的乘法关系与矩阵代数的表示|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[32 矩阵的满秩分解与列空间坐标|下一页]]
