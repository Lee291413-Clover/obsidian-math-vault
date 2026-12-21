---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
aliases:
  - Cramer 法则
  - Vandermonde 行列式
顺序: 14
出处: 线性代数.docx
原稿段: 23–29
原稿链接: "[线性代数.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0.docx)"
---

## 命题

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

Cramer 法则有两种同样简短的证法：既可用行列式对列的线性与交错性直接构造矩阵乘积 $AX_i=A_i$，也可由[[15 矩阵算子的交换律与伴随矩阵性质|伴随矩阵公式]] $A^{-1}=\frac{1}{|A|}A^*$ 直接计算 $x=A^{-1}b$。Vandermonde 行列式采用对阶数 $n$ 的数学归纳法：自右向左逐列减去前一列的 $x_1$ 倍，使第一行化为 $(1,0,\dots,0)$ 后按第一行展开，提取公因子即降阶至 $n-1$。

## 复盘

Cramer 法则把求逆问题显式化为行列式之比，虽在大规模数值计算中远不如[[20 线性方程组的初等行变换解法与通解结构|初等行变换]]与[[21 矩阵的 LU 三角分解|LU 分解]]高效，但在理论推导中极为关键：它直接说明当 $A$ 的元素是参数的连续、光滑或全纯函数且 $|A|\ne 0$ 时，解向量 $x$ 随之保持同样的正则性。Vandermonde 行列式则在后续证明不同特征值对应的特征向量线性无关以及[[Lagrange 插值构造谱投影算子]]时充当核心工具。

## 应用和例子

**练习**

设 $n$ 阶矩阵 $A$ 有 $n$ 个互不相同的特征值 $\lambda_1,\dots,\lambda_n$，对应的特征向量为 $v_1,\dots,v_n$。如何直接用 Vandermonde 行列式证明 $v_1,\dots,v_n$ 线性无关？

> [!question]- 提示
> 对等式 $c_1v_1+\cdots+c_nv_n=0$ 依次左乘 $I,A,A^2,\dots,A^{n-1}$。

> [!tip]- 答案
> 设 $\sum_{i=1}^n c_i v_i=0$。反复左乘 $A$ 共 $k$ 次（$k=0,1,\dots,n-1$），利用 $A^k v_i=\lambda_i^k v_i$ 得 $\sum_{i=1}^n \lambda_i^k (c_i v_i)=0$。对向量的每个坐标分量，这都是以 Vandermonde 矩阵的转置为系数矩阵的齐次线性方程组；因 $\lambda_1,\dots,\lambda_n$ 互异，其行列式 $V(\lambda_1,\dots,\lambda_n)\ne 0$，故对所有 $i$ 有 $c_i v_i=0$。再由 $v_i\ne 0$ 得 $c_1=\cdots=c_n=0$。

---
[[13 Cauchy–Binet 公式与子式乘积|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[15 矩阵算子的交换律与伴随矩阵性质|下一页]]
