---
tags:
  - math
  - 线性代数
  - 类型/定理
顺序: 17
---

## 命题

设 $A\in\mathbb F^{m\times n}$，$B\in\mathbb F^{n\times p}$。记 $r(T)=\dim\operatorname{im}T$。有

$$
r(AB)=r(B)-\dim(\operatorname{im}B\cap\ker A).
$$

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
右端来自 $\operatorname{im}(A+D)\subseteq\operatorname{im}A+\operatorname{im}D$。把 $A=(A+D)-D$ 和 $D=(A+D)-A$ 代回右端便得左端。尤其，秩一修正至多使秩改变一，这也解释了[[19 矩阵的低秩更新与 Sherman–Morrison–Woodbury 公式|低秩更新]]中为何只需另查少数方向。

对于分块矩阵 $M=\begin{pmatrix}A&X\\0&D\end{pmatrix}$，把 $\operatorname{im}M$ 投影到下半部，像为 $\operatorname{im}D$，核包含 $\operatorname{im}A\times\{0\}$。所以 $r(M)\ge r(A)+r(D)$。当 $X=0$ 时取等。

若 $B$ 满行秩，则 $W$ 已是整个中间空间，故 $r(AB)=r(A)$。若 $A$ 满列秩，则 $\ker A=0$，故 $r(AB)=r(B)$。例如 $A$ 的各列是一组基向量，$B$ 的各列是待考察向量的坐标，后一个等式说明向量组和坐标矩阵具有相同的秩。反过来，若 $A$ 为 $m\times n$，$B$ 为 $n\times m$ 且 $m>n$，则 $AB$ 的秩至多为 $n$，因而必奇异。

## 其它视角

把 $A$ 限制在 $\operatorname{im}B$ 上，再取商，得到

$$
\operatorname{im}B/(\operatorname{im}B\cap\ker A)\cong\operatorname{im}(AB).
$$

因此两种中间结果只要相差一个被 $A$ 消去的向量，最终结果就完全相同。这个描述在无限维中仍成立，无须相减两个可能无穷的维数。

## 可提炼出的技术和思想

[[子空间维数与非零交向量|在中间空间比较维数]]。若 $\dim\operatorname{im}B+\dim\ker A>n$，则必有某个 $Bx\ne0$ 被 $A$ 消去。精确的损失量就是 $\dim(\operatorname{im}B\cap\ker A)$，所以研究乘积降秩时应同时看这两个空间。

---
[[16 全矩阵代数的中心、双边理想与对易子|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[18 矩阵的满秩分解与列空间坐标|下一页]]
