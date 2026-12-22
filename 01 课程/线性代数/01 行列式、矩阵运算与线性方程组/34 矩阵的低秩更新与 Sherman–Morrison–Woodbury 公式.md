---
tags:
  - math
  - 线性代数
  - 类型/定理
顺序: 34
---

## theorem

设 $A\in\mathbb F^{n\times n}$ 可逆，$U\in\mathbb F^{n\times k}$，$V\in\mathbb F^{k\times n}$。令 $S=I_k+VA^{-1}U$，则
$$
\det(A+UV)=\det A\cdot\det S.
$$
故 $A+UV$ 可逆当且仅当 $S$ 可逆。此时
$$
(A+UV)^{-1}=A^{-1}-A^{-1}US^{-1}VA^{-1}.
$$

## 直观理解

若已能解 $Ax=b$，更新后多出的未知量是 $UVx$。它只能沿 $U$ 的各列改变右端，所以先求 $k$ 个系数 $Vx$ 就够了。

## 证明

**Step 1**　对同一分块矩阵分别以 $I_k$ 和 $A$ 为主块，应用[[21 Laplace 展开定理与分块矩阵 Schur 补|分块行列式公式]]，
$$
\det\begin{pmatrix}A&U\\-V&I_k\end{pmatrix}
=\det(A+UV)=\det A\det(I_k+VA^{-1}U).
$$

**Step 2**　设 $S$ 可逆。在 $(A+UV)x=b$ 中令 $y=Vx$，则
$$
x=A^{-1}b-A^{-1}Uy,\qquad
(I_k+VA^{-1}U)y=VA^{-1}b.
$$
将 $y=S^{-1}VA^{-1}b$ 代回，因 $b$ 任意，便得到逆矩阵公式。

> [!note]- Remark
> 若已保存 $A$ 的三角分解，可以解 $AZ=U$ 与 $Aw=b$，再解 $(I_k+VZ)y=Vw$，最后取 $x=w-Zy$。这一路径无须求出整个逆矩阵。

## 证明的直观思路

直接展开 $(A+UV)^{-1}$ 看不出哪一项决定可逆性。把 $Vx$ 单独记作未知量后，原方程就有了两类未知量 $x,y$。先消去 $y$ 恢复原式，先消去 $x$ 则只剩小矩阵 $S$。两种消元共用的系数矩阵正是第一步所需的分块矩阵。

## 复盘

因式分解 $UV$ 指出了更新影响哪些方向。判别奇异性只需计算 $k$ 阶行列式，实际解方程时只需分别用 $A$ 和 $S$ 作系数矩阵，无须逐项计算两个逆矩阵。

## 推广

### 同时控制多个秩一更新

设 $u_j,v_j\in\mathbb C^n$，$A_j=u_jv_j^*$，$U=[u_1\ \cdots\ u_m],\ V=[v_1\ \cdots\ v_m]$，则
$$
\left|\det\left(I+\sum_j A_j\right)\right|\le\prod_j(1+\|A_j\|_2).
$$
由低秩更新公式，左边为 $|\det(I_m+V^*U)|$。按主子式展开，
$$
\det(I_m+V^*U)=\sum_{S\subseteq\{1,\ldots,m\}}\det(V_S^*U_S).
$$
下标表示选取相应的列。空集贡献一，$|S|>n$ 时秩至多为 $n$，该项为零。对 $1\le|S|\le n$，由[[22 Cauchy–Binet 公式与子式乘积|Cauchy–Binet 公式]]将它写成两组子式的内积，再用 Cauchy 不等式，得
$$
|\det(V_S^*U_S)|^2\le\det(V_S^*V_S)\det(U_S^*U_S)
\le\prod_{j\in S}\|v_j\|^2\|u_j\|^2 .
$$
末步因 Gram 行列式是逐次正交化后的长度平方之积，线性相关时为零。又 $\|u_jv_j^*\|_2=\|u_j\|\|v_j\|$，当 $v_j\ne0$ 时由 Cauchy 不等式在 $v_j$ 方向取等得到，$v_j=0$ 时两边均为零。故
$$
|\det(I_m+V^*U)|\le\sum_S\prod_{j\in S}\|A_j\|_2
=\prod_{j=1}^m(1+\|A_j\|_2).
$$

## 可提炼出的技术和思想

[[Schur 补与分块行列式消元|把低秩更新变成小规模消元]]。先看更新项真正依赖于 $x$ 的哪几个线性组合。令它们成为新的未知量，回代时只需求解一个 $k$ 维系统。

若更新项只通过 $Vx$ 读取输入，就先求这几个量。更一般地，$\ker V\subseteq\ker B$ 恰好意味着 $Bx$ 可以由 $Vx$ 恢复，见[[核与像决定的因子分解|核与因子分解]]。当 $V$ 的行还有冗余时，可先删去相关的观测量，再构造小系统。

## 应用和例子

取 $U=u$，$V=v^T$ 时，得到 **Sherman–Morrison 公式**
$$
(A+uv^T)^{-1}
=A^{-1}-\frac{A^{-1}uv^TA^{-1}}{1+v^TA^{-1}u}.
$$
若 $1+v^TA^{-1}u=0$，则 $u\ne0$ 且
$$
(A+uv^T)A^{-1}u=u(1+v^TA^{-1}u)=0.
$$
由[[31 矩阵乘积的秩与 Sylvester、Frobenius 不等式|秩的加法估计]]知此时秩恰为 $n-1$，整个核即为 $\operatorname{span}\{A^{-1}u\}$。

### 对所有元素同时平移

若 $A$ 的主对角元为 $d$，上三角元恒为 $u$，下三角元恒为 $v$，$u\ne v$，取全一矩阵 $J$。由列的多线性，$D(t)=\det(A+tJ)$ 至多一次，因为选出两列 $J$ 就有重复列。此时
$$
D(-u)=(d-u)^n,\qquad D(-v)=(d-v)^n,
$$
故 $\det A=[v(d-u)^n-u(d-v)^n]/(v-u)$。例如整数矩阵模 $3$ 后若 $d=0,u=1,v=-1$，则行列式模 $3$ 等于 $(1+(-1)^n)/2$，恰在奇数阶时被 $3$ 整除。

在上下三角部分分别恒为 $u,v$ 的情形，将各个对角元换为 $x_i$，同样的两次取值给出
$$
\det A=\frac{v\prod_i(x_i-u)-u\prod_i(x_i-v)}{v-u}\qquad(u\ne v).
$$
若 $u=v$，直接把 $A$ 写成 $\operatorname{diag}(x_i-u)+u\mathbf1\mathbf1^T$，用[[21 Laplace 展开定理与分块矩阵 Schur 补|秩一扰动的无分母公式]]得 $\prod_i(x_i-u)+u\sum_j\prod_{i\ne j}(x_i-u)$。即使某一对角差为零也成立。

### 去掉对角元以后

设 $a=(a_1,\ldots,a_n)^T$ 为实向量，$n\ge2$，$B=a\mathbf1^T+\mathbf1 a^T$。它的秩至多为二，所以 $n>2$ 时行列式为零，$n=2$ 时为 $-(a_1-a_2)^2$。若把对角元全改成零，所得矩阵为 $D+UV$，其中
$$
D=-2\operatorname{diag}(a_i),\qquad U=[a\ \ \mathbf1],\qquad V=[\mathbf1\ \ a]^T.
$$
暂设 $a_i\ne0$。用二阶行列式代替原行列式，得
$$
\begin{aligned}
I_2+VD^{-1}U&=\begin{pmatrix}1-n/2&-\frac12\sum_i1/a_i\\-\frac12\sum_i a_i&1-n/2\end{pmatrix},\\
\det(D+UV)&=(-2)^{n-2}\left[(n-2)^2\prod_i a_i-\Big(\sum_i a_i\Big)\sum_i\prod_{j\ne i}a_j\right].
\end{aligned}
$$
末式两端都是多项式，故有零分量时仍成立。

---
[[33 非负秩与平方距离矩阵的零点模式|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[35 线性方程组的初等行变换解法与通解结构|下一页]]
