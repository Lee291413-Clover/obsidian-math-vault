---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
aliases:
  - Cramer 法则
  - Vandermonde 行列式
顺序: 23
出处: 线性代数.docx
原稿段: 23–29
原稿链接: "[线性代数.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0.docx)"
---

## theorem

**Cramer 法则：** 设 $n$ 元线性方程组 $Ax=b$ 写作

$$
\begin{bmatrix}a_{11}&\cdots&a_{1n}\\\vdots&&\vdots\\a_{n1}&\cdots&a_{nn}\end{bmatrix}\begin{bmatrix}x_{1}\\\vdots\\x_{n}\end{bmatrix}=\begin{bmatrix}b_{1}\\\vdots\\b_{n}\end{bmatrix}.
$$

当系数矩阵的行列式 $|A|\ne 0$ 时，方程组有唯一解，其分量为

$$
x_{1}=\frac{|A_{1}|}{|A|},\;\ldots,\;x_{n}=\frac{|A_{n}|}{|A|}, \qquad |A_{i}|=\begin{vmatrix}a_{11}&\cdots&b_{1}&\cdots&a_{1n}\\\vdots&&\vdots&&\vdots\\a_{n1}&\cdots&b_{n}&\cdots&a_{nn}\end{vmatrix},
$$

其中 $A_i$ 是将 $A$ 的第 $i$ 列替换为常数列向量 $b$ 所得的 $n\times n$ 矩阵。

**Vandermonde 行列式：** 对任意 $x_1,x_2,\dots,x_n$，有

$$
V(x_1,\dots,x_n)=\begin{vmatrix}1&x_{1}&x_{1}^{2}&\cdots&x_{1}^{n-1}\\1&x_{2}&x_{2}^{2}&\cdots&x_{2}^{n-1}\\\vdots&\vdots&\vdots&&\vdots\\1&x_{n}&x_{n}^{2}&\cdots&x_{n}^{n-1}\end{vmatrix}=\prod_{1\le i<j\le n}(x_{j}-x_{i}).
$$

> [!note]- Remark
> 当 $n=1$ 时空乘积约定为 $1$。注意原稿中的 Vandermonde 矩阵是以「每行是同一变量 $x_i$ 的幂次」写出的，它与每列是 $x_i$ 幂次的形式互为转置，行列式值完全相同。

## 直观理解

Cramer 法则具有清晰的几何含义：将 $Ax=b$ 写作列向量的线性组合 $x_1\mathbf{a}_1+\cdots+x_n\mathbf{a}_n=\mathbf{b}$。在二维平面上，$|\mathbf{a}_1,\mathbf{a}_2|$ 是由 $\mathbf{a}_1,\mathbf{a}_2$ 张成的有向面积；把 $\mathbf{a}_1$ 换成 $\mathbf{b}=x_1\mathbf{a}_1+x_2\mathbf{a}_2$ 后，沿 $\mathbf{a}_2$ 方向的切变不改变面积，因而 $|\mathbf{b},\mathbf{a}_2|=x_1|\mathbf{a}_1,\mathbf{a}_2|$，两面积之比正是坐标 $x_1$。

Vandermonde 行列式则是多项式插值存在唯一性的代数引擎：求不超过 $n-1$ 次的多项式 $p(x)=c_0+c_1x+\cdots+c_{n-1}x^{n-1}$ 满足 $p(x_i)=y_i$（$i=1,\dots,n$），其系数矩阵正是 Vandermonde 矩阵。$V(x_1,\dots,x_n)\ne 0$ 当且仅当节点 $x_1,\dots,x_n$ 互不相同，于是再配合 Cramer 法则就保证了插值多项式唯一存在。

## proof

### Cramer 法则

**Step 1**　（存在唯一性）

因 $|A|\ne 0$，矩阵 $A$ 可逆，方程 $Ax=b$ 存在唯一解 $x=A^{-1}b$。

**Step 2**　（列替换矩阵的乘积恒等式）

记 $X_i$ 为将单位矩阵 $I_n$ 的第 $i$ 列替换为解向量 $x=(x_1,\dots,x_n)^T$ 所得的矩阵：

$$
X_i=\begin{pmatrix}
1 & \cdots & x_1 & \cdots & 0 \\
\vdots & \ddots & \vdots & & \vdots \\
0 & \cdots & x_i & \cdots & 0 \\
\vdots & & \vdots & \ddots & \vdots \\
0 & \cdots & x_n & \cdots & 1
\end{pmatrix}.
$$

按列分块计算乘积 $AX_i$：第 $k$ 列（$k\ne i$）是 $Ae_k=\mathbf{a}_k$，第 $i$ 列是 $Ax=b$，因而

$$
AX_i = A_i.
$$

**Step 3**　（取行列式求解 $x_i$）

将 $X_i$ 按第 $i$ 行展开，该行仅在第 $i$ 列处为 $x_i$，其余元素均为 $0$，对应的余子式为 $I_{n-1}$，故 $|X_i|=x_i$。对 $AX_i=A_i$ 两边取行列式：

$$
|A|\cdot x_i = |A||X_i| = |AX_i| = |A_i|.
$$

由 $|A|\ne 0$ 两边同除以 $|A|$，即得 $x_i=\dfrac{|A_i|}{|A|}$（$i=1,\dots,n$）。

### Vandermonde 行列式

**Step 1**　（归纳奠基）

当 $n=2$ 时，

$$
V(x_1,x_2)=\begin{vmatrix}1&x_1\\1&x_2\end{vmatrix}=x_2-x_1=\prod_{1\le i<j\le 2}(x_j-x_i),
$$

命题成立。

**Step 2**　（自右向左消元）

假设对 $n-1$ 阶 Vandermonde 行列式结论成立。对 $n$ 阶矩阵，从第 $n$ 列开始依次向左（$k=n,n-1,\dots,2$）将第 $k-1$ 列的 $x_1$ 倍从第 $k$ 列中减去。这一系列初等列变换不改变行列式的值，且将第 $i$ 行第 $k$ 列元素变为 $x_i^{k-1}-x_1x_i^{k-2}=x_i^{k-2}(x_i-x_1)$：

$$
V(x_1,\dots,x_n)=\begin{vmatrix}
1 & 0 & 0 & \cdots & 0 \\
1 & x_2-x_1 & x_2(x_2-x_1) & \cdots & x_2^{n-2}(x_2-x_1) \\
\vdots & \vdots & \vdots & & \vdots \\
1 & x_n-x_1 & x_n(x_n-x_1) & \cdots & x_n^{n-2}(x_n-x_1)
\end{vmatrix}.
$$

**Step 3**　（展开并提取公因子完成归纳）

按第一行展开，再从剩余 $(n-1)$ 阶行列式的第 $2,\dots,n$ 行分别提取公因子 $(x_2-x_1),\dots,(x_n-x_1)$：

$$
\begin{aligned}
V(x_1,\dots,x_n)
&=\prod_{j=2}^{n}(x_j-x_1)\cdot
\begin{vmatrix}
1 & x_2 & \cdots & x_2^{n-2} \\
\vdots & \vdots & & \vdots \\
1 & x_n & \cdots & x_n^{n-2}
\end{vmatrix} \\
&=\left(\prod_{j=2}^{n}(x_j-x_1)\right)\cdot V(x_2,\dots,x_n) \\
&=\left(\prod_{j=2}^{n}(x_j-x_1)\right)\prod_{2\le i<j\le n}(x_j-x_i)=\prod_{1\le i<j\le n}(x_j-x_i).
\end{aligned}
$$

由数学归纳法，公式对一切正整数 $n$ 成立。

## 证明的直观思路

Cramer 法则有两种同样简短的证法：既可用行列式对列的线性与交错性直接构造矩阵乘积 $AX_i=A_i$，也可由[[27 矩阵算子的交换律与伴随矩阵性质|伴随矩阵公式]] $A^{-1}=\frac{1}{|A|}A^*$ 直接计算 $x=A^{-1}b$。Vandermonde 行列式采用对阶数 $n$ 的数学归纳法：自右向左逐列减去前一列的 $x_1$ 倍，使第一行化为 $(1,0,\dots,0)$ 后按第一行展开，提取公因子即降阶至 $n-1$。

## 复盘

Cramer 法则把求逆问题显式化为行列式之比，虽在大规模数值计算中远不如[[35 线性方程组的初等行变换解法与通解结构|初等行变换]]与[[36 矩阵的 LU 三角分解|LU 分解]]高效，但在理论推导中极为关键：它直接说明当 $A$ 的元素是参数的连续、光滑或全纯函数且 $|A|\ne 0$ 时，解向量 $x$ 随之保持同样的正则性。Vandermonde 行列式则在后续证明不同特征值对应的特征向量线性无关以及[[Lagrange 插值构造谱投影算子]]时充当核心工具。

## 补充

把多项式列换成倒数型的列后，清去一行的分母，[[24 Cauchy 行列式与有理函数插值|Cauchy 行列式]]仍能由节点重合时的零点确定。

将一元插值的最高次系数公式沿每个变量各用一次，便得到[[26 组合零点定理与网格上的系数提取|组合零点定理]]，总次数限制会消去其余单项式。

## 推广

### 广义 Vandermonde 行列式的符号

若 $0<x_1<\cdots<x_n$ 且 $\lambda_1<\cdots<\lambda_n$ 为实数，则
$$
\det(x_j^{\lambda_i})_{i,j=1}^n>0.
$$
先证含 $r$ 个非零项的实幂和 $f(x)=\sum_{i=1}^r c_i x^{\mu_i}$（指数递增）至多有 $r-1$ 个不同的正根。$r=1$ 显然。除以 $x^{\mu_1}$ 不改变正根，求导后
$$
\left(x^{-\mu_1}f(x)\right)'=\sum_{i=2}^r c_i(\mu_i-\mu_1)x^{\mu_i-\mu_1-1}
$$
恰有 $r-1$ 项。若原有 $r$ 个正根，[[罗尔定理与拉格朗日中值定理|Rolle 定理]]给出至少 $r-1$ 个导函数正根，与归纳假设矛盾。

若行列式为零，行的非平凡实线性关系会给出在所有 $x_j$ 处消失的幂和，故行列式非零。令 $\mu_i(t)=(1-t)\lambda_i+t(i-1)$。对 $0\le t\le1$，
$$
\mu_{i+1}(t)-\mu_i(t)=(1-t)(\lambda_{i+1}-\lambda_i)+t>0 .
$$
所以 $D(t)=\det(x_j^{\mu_i(t)})$ 连续且不为零。由 $D(1)=\prod_{i<j}(x_j-x_i)>0$ 得 $D(0)>0$。任取递增排列的行列子集仍满足原条件，因此每个方子式也为正。

若 $A=(x_j^{\lambda_i})$，$J$ 为全一矩阵，则 $\det(A+tJ)$ 关于 $t$ 至多一次，因为取两列来自 $J$ 就出现相同列。因此 $\det(A+J)+\det(A-J)=2\det A>0$。

## 其它视角

### 换一行多项式时，先看余式

记 $V=\det(x_j^{i-1})$，$p(t)=\prod_j(t-x_j)=t^n-e_1t^{n-1}+e_2t^{n-2}-\cdots$，其中 $e_i$ 为初等对称和。若 $f_i$ 的次数均小于 $n$，将它们的系数按升幂排列成各行，得矩阵 $C$，则
$$
\det(f_i(x_j))=\det(C)V .
$$
若次数更高，可先将各 $f_i$ 模 $p$ 取余。即使节点重合，该恒等式仍然成立。

例如把末行换为 $f(x_j)$，答案仅需 $[t^{n-1}](f\bmod p)$ 乘 $V$。取 $f=t^{n+1}$，先用 $t^n\equiv e_1t^{n-1}-e_2t^{n-2}+\cdots$，再乘一次 $t$，系数为 $e_1^2-e_2$（$n=1$ 时 $e_2=0$）。取 $f=(1+t)^n$ 则为 $n+e_1$。若在 $0,\ldots,n$ 的幂次中删去 $i-1$ 次，其余幂按递增排列，末行 $t^n$ 只留下 $t^{i-1}$ 的系数 $(-1)^{n-i}e_{n-i+1}$，再将该行移回第 $i$ 行，两次符号相消，结果为 $e_{n-i+1}V$。

**三角函数的取值行列式。** 取 $x_j=\cos\theta_j$。由和角公式，$\cos(k\theta)=T_k(x)$ 与 $\sin((k+1)\theta)=\sin\theta\,U_k(x)$ 中的两族多项式都满足 $P_{k+1}=2xP_k-P_{k-1}$。初值分别是 $(1,x)$ 与 $(1,2x)$，故 $T_k$ 在 $k\ge1$ 时首项系数为 $2^{k-1}$，$U_k$ 为 $2^k$。系数矩阵为下三角阵，得到
$$
\det(\cos((i-1)\theta_j))=2^{(n-1)(n-2)/2}V,\qquad
\det(\sin(i\theta_j))=2^{n(n-1)/2}V\prod_j\sin\theta_j .
$$
第二式直接从各列提出因子，并不需要除以可能为零的正弦。

## 可提炼出的技术和思想

若一行各项是参数 $t$ 的多项式，其余各行固定，行列式本身也是多项式。与已有行重合会产生根。再问[[行列式中的零点与次数估计|每个根至少有几重、总次数有多大]]。即使无法把行列式直接化成 Vandermonde 形式，这两项信息有时也只留下一个常数待定。

## 应用和例子

**练习**

设 $n$ 阶矩阵 $A$ 有 $n$ 个互不相同的特征值 $\lambda_1,\dots,\lambda_n$，对应的特征向量为 $v_1,\dots,v_n$。如何直接用 Vandermonde 行列式证明 $v_1,\dots,v_n$ 线性无关？

> [!question]- 提示
> 对等式 $c_1v_1+\cdots+c_nv_n=0$ 依次左乘 $I,A,A^2,\dots,A^{n-1}$。

> [!tip]- 答案
> 设 $\sum_{i=1}^n c_i v_i=0$。反复左乘 $A$ 共 $k$ 次（$k=0,1,\dots,n-1$），利用 $A^k v_i=\lambda_i^k v_i$ 得 $\sum_{i=1}^n \lambda_i^k (c_i v_i)=0$。对向量的每个坐标分量，这都是以 Vandermonde 矩阵的转置为系数矩阵的齐次线性方程组；因 $\lambda_1,\dots,\lambda_n$ 互异，其行列式 $V(\lambda_1,\dots,\lambda_n)\ne 0$，故对所有 $i$ 有 $c_i v_i=0$。再由 $v_i\ne 0$ 得 $c_1=\cdots=c_n=0$。

### 先认出逆矩阵的行表示哪个多项式

取 $V_{jk}=x_k^{j-1}$，$1\le j,k\le n$，节点互异。令 $p(t)=\prod_k(t-x_k)$。若第 $i$ 行 $z$ 满足 $zV=e_i^T$，则 $\sum_j z_j t^{j-1}$ 在各 $x_k$ 上取值 $\delta_{ik}$。由[[Lagrange 插值、插值余项与 Chebyshev 节点|Lagrange 插值]]的唯一性，
$$
\sum_j(V^{-1})_{ij} t^{j-1}
=\frac{\prod_{k\ne i}(t-x_k)}{p'(x_i)}.
$$
所以 $(V^{-1})_{ij}=(-1)^{n-j}e_{n-j}^{(i)}/p'(x_i)$，其中 $e_s^{(i)}$ 表示删除 $x_i$ 后其余节点的 $s$ 次初等对称和，$e_0^{(i)}=1$。若原矩阵把节点排在行上，公式也要转置。

特别地，对任意多项式 $f$，在各节点插值与模 $p$ 取余给出同一个次数小于 $n$ 的多项式。比较 $t^{n-1}$ 的系数，
$$
\sum_{i=1}^n\frac{f(x_i)}{p'(x_i)}=[t^{n-1}]\big(f(t)\bmod p(t)\big).
$$
取 $f=t^k$，$k<n-1$ 时为零，$k=n-1$ 时为一，$k=n$ 时由余式 $t^n-p(t)$ 得 $\sum_i x_i$。更高次照样先取余，无须逐项求和。

### 平移所有元素与分开两个节点

令 $F(a)=\det(a+x_i^j)_{i,j=1}^n$，$V(x)=\prod_{i<j}(x_j-x_i)$。加上的全一矩阵秩为一，故 $F$ 至多一次。$a=0$ 时从各行提出 $x_i$。$a=-1$ 时提出 $x_i-1$，剩下的各列是首一多项式 $1+x+\cdots+x^{j-1}$ 的取值，次数依次递增。于是
$$
F(a)=(1+a)F(0)-aF(-1)
=\left[(1+a)\prod_i x_i-a\prod_i(x_i-1)\right]V(x).
$$
若矩阵元是 $\sum_{k=0}^{n-1}w_k x_i^k y_j^k$，则将两组幂分到左右两个取值矩阵，中间夹 $\operatorname{diag}(w_k)$，行列式即 $V(x)V(y)\prod_k w_k$。特别地，取 $w_k=1$ 给出 $(1-(x_i y_j)^n)/(1-x_iy_j)$ 的情形，$x_i y_j=1$ 时直接按有限和取值 $n$。

---
[[22 Cauchy–Binet 公式与子式乘积|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[24 Cauchy 行列式与有理函数插值|下一页]]
