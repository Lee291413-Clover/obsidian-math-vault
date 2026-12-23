---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/方法
  - 细讲
顺序: 280
---

## proposition

设 $A\in M_n(\mathbb R)$，复特征值按代数重数为 $\lambda_1,\ldots,\lambda_n$。在实二次型空间 $\mathcal Q_n$ 上定义

$$
\mathcal L_A:\mathcal Q_n\to\mathcal Q_n,\qquad (\mathcal L_AQ)(x)=dQ_x(Ax).
$$

该线性算子的全部复特征值按重数为 $\lambda_i+\lambda_j$（$1\le i\le j\le n$）。因此当且仅当这些和均不为零时，$\mathcal L_A$ 可逆。若所有 $\operatorname{Re}\lambda_i>0$，则方程

$$
A^{\mathsf T}P+PA=I
$$

在实对称矩阵中有唯一解，此解正定。相应二次型 $Q(x)=x^{\mathsf T}Px$ 满足 $\mathcal L_A Q(x)=\|x\|^2$。

## 证明

**Step 1**　令 $Q=x^\mathsf TPx$，$P=P^\mathsf T$，则 $\mathcal L_AQ=x^\mathsf T(A^\mathsf TP+PA)x$。把复化后的 $A$ 写成上三角，按字典序排列 $x_i x_j$。乘积求导使原单项式的系数为 $\lambda_i+\lambda_j$，其余项只会把一个下标增大。

> [!note]- Remark　二次型空间里的特征值为何相加
> 先看 $A$ 对角的情形。沿流 $x_i(t)x_j(t)=e^{(\lambda_i+\lambda_j)t}x_i(0)x_j(0)$。在 $t=0$ 求导得到对应系数。若矩阵上三角，$\dot x_i$ 的额外项只含更大下标，故仍保持三角结构。因 $x_ix_j=x_jx_i$，只需保留 $i\le j$，恰有 $n(n+1)/2$ 个。

^r280-1

**Step 2**　因而三角矩阵的对角元就是这些和。只要没有一对根互为相反数，$\mathcal L_A$ 可逆，给定右端就能唯一求解。

**Step 3**　实部全正时，由前面的双边估计，$e^{sA}x$ 在 $s\to-\infty$ 时趋零。沿轨道积分，

$$
Q(x)=\int_{-\infty}^{0}\|e^{sA}x\|^2\,ds>0\quad(x\ne0).
$$

> [!note]- Remark　从积分式恢复矩阵并核对符号
> 令 $s=-t$，二次型的积分表示给出
>
> $$
> P=\int_0^\infty e^{-tA^{\mathsf T}}e^{-tA}\,dt .
> $$
>
> 前面得到的指数衰减保证收敛。将被积矩阵记为 $B(t)$，则 $B'=-A^{\mathsf T}B-BA$。积分得 $A^{\mathsf T}P+PA=B(0)-B(\infty)=I$。这里采用负时间，是因为本页的谱在右半平面。

^r280-2

## 证明的直观思路

与其猜测长度再检验导数，也能先规定导数，反过来求哪一个长度会产生它。沿轨道积分解释了为何求得的 $Q$ 一定为正。

## 复盘

可逆性解决存在和唯一，反向衰减解决正定性。这里借用了刚证明的估计。若独立使用本方法，可先从三角方程逐行积分得反向衰减。

## 补充

**算一遍带剪切项的二阶例子**

令 $A=\left(\begin{smallmatrix}1&b\\0&1\end{smallmatrix}\right)$，设 $P=\left(\begin{smallmatrix}r&s\\s&u\end{smallmatrix}\right)$。比较 $A^{\mathsf T}P+PA=I$ 的三个独立元素，得到

$$
2r=1,\qquad br+2s=0,\qquad 2bs+2u=1 .
$$

于是 $r=1/2,\ s=-b/4,\ u=1/2+b^2/4$，且 $\det P=1/4+b^2/16>0$。即使 $|b|$ 很大，$P$ 仍正定，沿解恰有 $\dot V=x_1^2+x_2^2$。这是按方程直接构造一族递增椭圆的办法。

---
[[79 Lyapunov 函数的构造与导数估计|← Lyapunov 函数的构造与导数估计]]　·　[[ode导读|课程导读]]　·　[[81 用截面交点和经过时间定义共轭|用截面交点和经过时间定义共轭 →]]
