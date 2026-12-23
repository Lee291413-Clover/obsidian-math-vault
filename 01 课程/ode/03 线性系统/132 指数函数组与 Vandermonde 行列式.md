---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/例子
  - 细讲
顺序: 332
---

## proposition

设 $\lambda_1,\ldots,\lambda_n\in\mathbb C$ 两两不同。函数 $\varphi_j(t)=e^{\lambda_jt}$ 的 Wronski 行列式满足

$$
W(t)=e^{(\lambda_1+\cdots+\lambda_n)t}\det(\lambda_j^{i-1})_{i,j=1}^n\ne0\quad(t\in\mathbb R).
$$

特别地，对互异节点，Vandermonde 矩阵可逆。

## 证明

**Step 1**　**例四。Vandermonde 行列式**　互异 $\lambda_j$ 对应的 $e^{\lambda_jt}$ 是 $\prod_j(D-\lambda_j)x=0$ 的基本解组。逐列提出指数，

$$
0\ne W(t)=e^{(\sum_j\lambda_j)t}\det(\lambda_j^{i-1})_{i,j=1}^n .
$$

> [!note]- Remark　为什么导数恰好给出 Vandermonde 矩阵
> 第 $j$ 列为 $e^{\lambda_jt}(1,\lambda_j,\ldots,\lambda_j^{n-1})^{\mathsf T}$。因此每列各提出一次 $e^{\lambda_jt}$。若根重合，直接重复同一列就会使行列式为零，此时要改取含 $t$ 幂次的解。

^r332-1

**Step 2**　所以右边的 Vandermonde 行列式非零。

## 证明的直观思路

把各列看成指数函数在同一时刻的各阶导数。原来关于幂次的代数问题就变成一组已知基本解能否在某时刻退化。

## 复盘

这里推出的是行列式非零。要得到各差因子的乘积公式，还需要代数上的因式分解或归纳。

## 补充

**Vandermonde 行列式的精确系数**

将 $V_n=\det(\lambda_j^{i-1})_{i,j=1}^n$ 看成最后一个节点 $\lambda_n$ 的多项式，先固定前 $n-1$ 个互异节点。它的次数至多为 $n-1$，在每个 $\lambda_n=\lambda_j$（$j<n$）处因两列相同而为零。展开最后一列，最高次项系数恰为 $V_{n-1}$，于是

$$
V_n=V_{n-1}\prod_{j<n}(\lambda_n-\lambda_j)=\prod_{i<j}(\lambda_j-\lambda_i).
$$

这同时核对了符号。若前面已有重复节点，两侧都为零，公式仍成立。

## 应用和例子

**例五。摆**　$\cos\omega t,\sin\omega t$ 的 $W=\omega$ 与时间无关，恰好呼应了相流保面积。一般的体积变化该看矩阵的哪一部分？

---
[[131 标量函数的 Wronski 行列式|← 标量函数的 Wronski 行列式]]　·　[[ode导读|课程导读]]　·　[[133 Liouville 定理与体积演化|Liouville 定理与体积演化 →]]
