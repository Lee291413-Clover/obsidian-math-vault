---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
顺序: 65
---

## 命题

设 $A=A^*$ 为 $n$ 阶 Hermite 矩阵，特征值按重数排列为 $\lambda_1\ge\cdots\ge\lambda_n$。对 $x\ne0$，定义 **Rayleigh 商**
$$
R_A(x)=\frac{x^*Ax}{x^*x}.
$$
则对 $1\le k\le n$，
$$
\lambda_k=
\max_{\dim L=k}\ \min_{0\ne x\in L} R_A(x)
=
\min_{\dim M=n-k+1}\ \max_{0\ne x\in M} R_A(x).
$$

## 直观理解

要找最大的特征值，只需找到一个方向，使二次型在单位向量上尽量大。可若要找第二大的特征值，沿最优方向微微偏转，所得数值仍可任意接近第一大。因此要选两个独立方向张成平面，并考察整个平面中最小的值。无论平面怎样选，其中总有方向与第一特征向量正交。

## 证明

**Step 1**　由[[11 自伴随算子与 Hermite 矩阵的酉对角化|自伴随算子的谱定理]]，取标准正交特征基 $(u_i)$。$R_A$ 在任意非零子空间的单位球面上连续，球面紧，故极值存在。记 $E=\operatorname{span}(u_1,\ldots,u_k)$，$F=\operatorname{span}(u_k,\ldots,u_n)$。则

$$
\begin{gathered}
x=\sum_i c_i u_i\ne0
\Longrightarrow R_A(x)=\frac{\sum_i\lambda_i|c_i|^2}{\sum_i|c_i|^2},\\
\min_{E\setminus\{0\}}R_A=R_A(u_k)=\lambda_k
=\max_{F\setminus\{0\}}R_A.
\end{gathered}
$$

> [!note]- Remark
> 即使 $\lambda_k$ 是重根，也可以在它的特征空间中任取一组标准正交基，再按编号截取 $E,F$。例如 $A=\operatorname{diag}(3,2,2)$，$k=2$ 时，$E=\operatorname{span}(e_1,u)$ 中的 $u$ 可取后两个坐标张成的平面内任一单位向量。极值确定，达到极值的子空间未必唯一。

**Step 2**　任取 $k$ 维子空间 $L$，由于
$$
\dim(L\cap F)\ge k+(n-k+1)-n=1,
$$
可取 $0\ne x\in L\cap F$。于是
$$
\min_{0\ne y\in L}R_A(y)\le R_A(x)\le\lambda_k.
$$
取 $L=E$ 即达到上界，第一式成立。

> [!note]- Remark
> 这里无需让 $L$ 整体落入 $F$。要限制 $L$ 上的最小值，找到一个满足上界的方向就够了。维数计算保证任意候选 $L$ 都有这样一个方向。

**Step 3**　同样，任意 $n-k+1$ 维子空间 $M$ 与 $E$ 有非零交向量 $z$，故
$$
\max_{0\ne y\in M}R_A(y)\ge R_A(z)\ge\lambda_k.
$$
取 $M=F$ 达到下界，第二式成立。

## 证明的直观思路

把 Rayleigh 商写成加权平均，马上就知道怎样选出一个最小值为 $\lambda_k$ 的 $k$ 维空间。难点在于另一个斜着的空间会不会做得更好。若它的每一个方向都严格优于 $\lambda_k$，它就必须避开由后 $n-k+1$ 个特征向量张成的空间。两个维数之和比环境维数多一，正好排除了这种可能。

## 复盘

极值公式的用处在于比较两个矩阵时，可以在**同一个子空间**上先比较二次型，再取极值。两矩阵不必有共同的特征向量。

## 高阶/现代视角

若 $H$ 是有限维量子系统的 Hamilton 算子，最低能量为 $E_0=\lambda_n(H)$。只在试探子空间 $L$ 中寻找归一化态，所得能量只能偏高，

$$
E_0\le\min_{\psi\in L,\,\|\psi\|=1}\psi^*H\psi .
$$

若 $L_1\subseteq L_2$，把试探空间从 $L_1$ 扩到 $L_2$ 会使上界下降或不变。试探空间 $L\ne\{0\}$ 上的极小值等于 $E_0$，当且仅当 $L$ 含有非零基态。两个嵌套空间的上界也可能相等而都高于 $E_0$。例如 $H=\operatorname{diag}(0,1,2)$，将 $\langle e_2\rangle$ 扩大为 $\langle e_2,e_3\rangle$，上界仍为 $1$。这解释了变分法为何能在不知道精确基态时给出可比较的能量上界。

## 可提炼出的技术和思想

由[[齐次性与单位球面上的极值|齐次性]]可将搜索限制到单位球面，再由有限维球面的紧性和商的连续性保证极值能取到。[[子空间维数与非零交向量|维数交叠]]则为每个候选空间找出一个无法避开的方向。两步分别解决极值存在与极值最优的问题。

## 应用和例子

在[[05 Toeplitz 矩阵、Hankel 矩阵与矩方法|Hilbert 矩阵的矩表示]]中，选取多项式 $(1-t)^n$ 的系数向量试算商值，就能看出最小特征值为什么会很小。

**特征值的摄动界。** 若 $H=H^*$，由第一步，
$$
R_A(x)+\lambda_n(H)\le R_{A+H}(x)\le R_A(x)+\lambda_1(H).
$$
在每个 $k$ 维空间上取最小再取最大，便得
$$
\lambda_k(A)+\lambda_n(H)\le\lambda_k(A+H)\le\lambda_k(A)+\lambda_1(H).
$$

**Cauchy 交错定理。** 取 $Q\in\mathbb C^{n\times(n-1)}$，$Q^*Q=I$，令 $B=Q^*AQ$。由于 $R_B(y)=R_A(Qy)$，求 $B$ 的极值相当于只准在 $\operatorname{im}Q$ 内选子空间。第一式的候选 $k$ 维空间变少，最大值不会变大。第二式的候选 $n-k$ 维空间变少，最小值不会变小。因此
$$
\lambda_k(A)\ge\lambda_k(B)\ge\lambda_{k+1}(A)\qquad(1\le k<n).
$$
特别地，从单位矩阵删去一列作为 $Q$，就得到删去 $A$ 同一行和同一列后主子矩阵的特征值界。

---
[[11 自伴随算子与 Hermite 矩阵的酉对角化|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[13 正定矩阵对的同时相合与广义特征值|下一页]]
