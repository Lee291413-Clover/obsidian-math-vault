---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
顺序: 159
---

## theorem

设 $A\in M_m(F)$，$B\in M_n(F)$，$C\in F^{m\times n}$。记
$$
M=\begin{pmatrix}A&C\\0&B\end{pmatrix},\qquad
D=\begin{pmatrix}A&0\\0&B\end{pmatrix}.
$$
则 $AX-XB=C$ 有解当且仅当 $M$ 与 $D$ 相似。若允许两个独立的未知量，则 $AX-YB=C$ 有解当且仅当 $M$ 与 $D$ 相抵，即秩相等。

## 证明

**Step 1**　若 $AX-YB=C$，直接相乘得
$$
\begin{pmatrix}I&Y\\0&I\end{pmatrix}
M\begin{pmatrix}I&-X\\0&I\end{pmatrix}=D .
$$
当 $X=Y$，左右两阵互逆，得到相似。

**Step 2**　反过来，设 $M$ 与 $D$ 相似，比较两个交织映射空间
$$
\mathcal U=\{Z:DZ=ZB\},\qquad
\mathcal V=\{Z:MZ=ZB\},\qquad Z\in F^{(m+n)\times n}.
$$
若 $M=PDP^{-1}$，$Z\mapsto PZ$ 给出 $\mathcal U\cong\mathcal V$。置 $\pi\binom UV=V$，则
$$
\ker(\pi|_{\mathcal U})=\ker(\pi|_{\mathcal V})
=\left\{\binom U0:AU=UB\right\}.
$$
由[[04 秩–零度定理与矩阵相抵|秩与零度定理]]，$\dim\pi\mathcal U=\dim\pi\mathcal V$。

**Step 3**　比较下半块得 $\pi\mathcal V\subseteq\{V:BV=VB\}=\pi\mathcal U$，最后的等号取 $U=0$ 即知。由等维，包含为相等。取 $V=-I_n$，则存在 $U$ 使
$$
M\binom U{-I_n}=\binom U{-I_n}B
\ \Longrightarrow\ AU-C=UB .
$$
取 $X=U$ 即可。

**Step 4**　把 $\operatorname{im}M$ 投影到下半部，由 $M\binom xy=\binom{Ax+Cy}{By}$，
$$
\operatorname{rank} M
=\operatorname{rank}B+\dim\big(\operatorname{im}A+C(\ker B)\big).
$$
因此
$$
\operatorname{rank}M=\operatorname{rank}A+\operatorname{rank}B
\iff C(\ker B)\subseteq\operatorname{im}A .
$$
在 $\ker B$ 的基上分别取 $Cv$ 关于 $A$ 的原像，定出线性映射 $X$ 再延拓到全空间。于是 $AX-C$ 在 $\ker B$ 上为零，由[[07 线性映射的因子分解与单侧逆|核包含的因子分解]]有 $AX-C=YB$。

## 证明的直观思路

已知能用某个相似变换消去右上块，很难直接把这一个变换改成所需的形状。改为比较全部交织映射。相似保证解空间等维，投影核又不受右上块影响，因此下半块可以像对角情形一样任意指定为一个与 $B$ 交换的矩阵。

## 复盘

两谱不相交时，由[[10 矩阵的向量化与 Sylvester 方程|Sylvester 方程]]对每个 $C$ 都有唯一解。这里允许两谱重叠，只判断给定的 $C$ 能否消去。例如 $A=B=(1),C=(1)$，允许两个未知量时有解，要求同一个未知量就无解。

## 其它视角

### Sylvester 方程可解性的迹判据

把未知量 $X$ 与反向的矩阵 $Y\in F^{n\times m}$ 作[[20 矩阵的迹、循环不变性与迹配对|迹配对]]。循环移动因子给出
$$
\operatorname{tr}\big(Y(AX-XB)\big)
=\operatorname{tr}\big((YA-BY)X\big).
$$
于是在所有 $AX-XB$ 上取零的线性泛函，恰好由满足 $YA=BY$ 的 $Y$ 给出。这里没有漏掉泛函，因为取 $Y$ 为矩阵单位便能逐个读出 $X$ 的元素。若 $C$ 不在像空间中，给像空间的一组基添上 $C$，再扩充为全空间的基，就能构造在像上为零、在 $C$ 处为一的泛函。因此
$$
AX-XB=C\ \text{有解}
\iff
\operatorname{tr}(YC)=0\quad\text{对每个满足 }YA=BY\text{ 的 }Y .
$$
例如 $A=B=J_2(0)$，取上副对角元为一的约定。与它交换的矩阵全是 $aI+bA$，故条件恰为 $c_{11}+c_{22}=0$ 和 $c_{21}=0$。只用左右特征向量能查出后一条，漏掉了前一条。

## 可提炼出的技术和思想

在复数域取公共特征值 $\lambda$，设 $u^*A=\lambda u^*$、$Bv=\lambda v$，$u,v\ne0$。对 $AX-XB=C$ 作[[左右特征向量的配对|左右特征向量配对]]，必有 $u^*Cv=0$。取 $C=uv^*$ 便无解。

反过来，所有这样的配对都为零也可能无解。取 $A=B=J_2(0)$，$C=I_2$。左、右特征向量分别由 $e_2^*$ 和 $e_1$ 生成，所以配对为零。但对易子的迹为零，不能等于迹为二的 $I_2$。普通特征向量没有检验链内的关系。

---
[[11 Sylvester 算子的 Jordan 块与对易映射|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[13 乘法矩阵消元与 Hilbert 弱零点定理|下一页]]
