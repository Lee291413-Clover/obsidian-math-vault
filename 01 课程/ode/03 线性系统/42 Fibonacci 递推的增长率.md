---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/例子
  - 细讲
顺序: 242
---

## proposition

设 $a_0=0,\ a_1=1,\ a_{m+2}=a_{m+1}+a_m$（$m\ge0$）。令 $\lambda_\pm=(1\pm\sqrt5)/2$。则

$$
a_m=\frac{\lambda_+^m-\lambda_-^m}{\sqrt5},\qquad \lim_{m\to\infty}\frac{\log a_m}m=\log\lambda_+ .
$$

## 直观理解

把相邻两项作为状态，对所有 $m\ge1$ 有

$$
\binom{a_m}{a_{m-1}}=
\begin{pmatrix}1&1\\1&0\end{pmatrix}^{m-1}
\binom10 .
$$

连续时间的演化矩阵 $e^{tA}$ 换成迭代矩阵 $A^m$，特征坐标中的演化因子也从 $e^{\lambda_i t}$ 换成 $\lambda_i^m$。

## 证明

**Step 1**　转移矩阵的特征方程是 $\lambda^2-\lambda-1=0$。两根不同，对应的向量 $(\lambda,1)$ 构成特征基。

> [!note]- Remark　为什么特征向量按这个顺序排列
> 把状态取为 $X_m=(a_{m+1},a_m)^{\mathsf T}$，则
>
> $$
> X_{m+1}=\begin{pmatrix}1&1\\1&0\end{pmatrix}X_m,\qquad X_0=\binom10.
> $$
>
> 将 $(\lambda,1)^{\mathsf T}$ 代入，第一分量要求 $\lambda+1=\lambda^2$，第二分量自动满足。若反过来排列状态，矩阵与向量都要相应换序。

^r242-1

**Step 2**　两根 $\lambda_\pm=(1\pm\sqrt5)/2$ 互异。由 $a_m=c_+\lambda_+^m+c_-\lambda_-^m$ 和前两项得

$$
a_m=\frac{\lambda_+^m-\lambda_-^m}{\sqrt5},\qquad
\lim_{m\to\infty}\frac{\log a_m}m=\log\lambda_+ .
$$

**Step 3**　因为 $|\lambda_-/\lambda_+|<1$，把 $\lambda_+^m$ 提出后，余因子趋于正数 $1/\sqrt5$。取对数除以 $m$，余因子的贡献消失。

> [!note]- Remark　主特征值何时不会主导增长
> 把初值改为 $a_0=u,\ a_1=v$，则 $\lambda_+^m$ 的系数为 $(v-\lambda_-u)/\sqrt5$。当 $v=\lambda_-u$，整个增长项消失，序列只剩 $u\lambda_-^m$。按谱判断某个特定解的增长率，必须先看初值在主特征方向上的分量。

^r242-2

## 证明的直观思路

递推缺少一步记忆。把前两项放在一起，就把这份记忆变成当前状态，得到可以直接迭代的线性变换。

## 复盘

标量数列增长的主项来自初值在最大模特征方向上的非零投影。若投影为零，必须改看其余根。

## 推广

任意 $k$ 阶常系数递推也可把相邻 $k$ 项作为状态。首行按递推式算新值，其余各行把旧值下移一格。若特征方程出现非实根，就需要先弄清实空间与复空间之间的关系。

---
[[41 离散时间的矩阵幂|← 离散时间的矩阵幂]]　·　[[ode导读|课程导读]]　·　[[43 复向量空间与复线性算子的实化|复向量空间与复线性算子的实化 →]]
