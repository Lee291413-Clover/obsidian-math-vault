---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/定理
  - 细讲
顺序: 301
---

## theorem

设 $m\ge1,\ \lambda\in\mathbb C$，$J=\lambda I+N\in M_m(\mathbb C)$，其中 $N_{i,i+1}=1$，其余项为零。则对所有 $t\in\mathbb R$ 和 $1\le i,j\le m$，

$$
\begin{gathered}
e^{tJ}=e^{\lambda t}\left(I+tN+\cdots+\frac{t^{m-1}}{(m-1)!}N^{m-1}\right), \\[3pt]
(e^{tJ})_{ij}=
\begin{cases}
e^{\lambda t}t^{j-i}/(j-i)!,&j\ge i,\\
0,&j<i .
\end{cases}
\end{gathered}
$$

## 证明

**Step 1**　$\lambda I$ 与 $N$ 交换，故 $e^{tJ}=e^{\lambda t}e^{tN}$。由于 $N^m=0$，第二个指数在第 $m-1$ 次幂后截断。

**Step 2**　在标准基里 $Ne_j=e_{j-1}$，约定 $e_0=0$。因此 $N^k$ 只在第 $k$ 条上对角线上有 $1$，这给出矩阵元公式。

> [!note]- Remark　从哪一个初值能读到最高次幂
> 以最后一个基向量 $e_m$ 为初值，$N^{m-1}e_m=e_1$，第一分量就有 $e^{\lambda t}t^{m-1}/(m-1)!$。若初值改为 $e_1$，所有正次幂都被消掉。块长给出最高可能次数，实际出现几次还由初值决定。

^r301-1

## 证明的直观思路

当基向量不够时，把“沿链前进一格”的操作单独分出来。反复应用它总会走到头，指数级数因此变成有限和。

## 复盘

链长限制时间多项式的最高次数。根重复并不自动产生正次幂。

## 补充

**从 Jordan 块读出线性稳定性的完整判据**

在有限维中，零解 Lyapunov 稳定等价于 $\sup_{t\ge0}\|e^{tA}\|<\infty$。有界时按放大倍数选初始球即可。反之，取 $\epsilon=1$ 对应的 $\delta$，将每个单位向量先缩到 $\delta/2$，再利用线性放回去，就得到统一上界 $2/\delta$。

对一个 Jordan 块，若 $\operatorname{Re}\lambda<0$，每个 $t^je^{\lambda t}$ 都趋零。若 $\operatorname{Re}\lambda=0$，块长大于一就出现无界的 $te^{\lambda t}$。若实部为正，连特征向量方向也增长。因此

$$
\begin{aligned}\text{稳定}\ &\Longleftrightarrow\ \operatorname{Re}\lambda\le0\ \text{且虚轴上的块均为一阶},\\ \text{渐近稳定}\ &\Longleftrightarrow\ \operatorname{Re}\lambda<0\ \text{对所有根成立}.\end{aligned}
$$

对实矩阵可以在复化后检验，因为复解的实部与虚部都是实解。固定的可逆换基只改变范数估计中的常数。

## 应用和例子

例如二阶块中 $\dot x_2=\lambda x_2,\ \dot x_1=\lambda x_1+x_2$。先解 $x_2=c_2e^{\lambda t}$，再算 $(e^{-\lambda t}x_1)'=c_2$，便得 $x_1=(c_1+c_2t)e^{\lambda t}$。每多一级链就多做一次积分。

[[18 幂零算子及其有限指数级数|幂零算子及其有限指数级数]]　幂零部分的指数级数截断，决定了重根解中多项式的最高次数。

[[152 由周期矩阵的迹判定稳定性|由周期矩阵的迹判定稳定性]]　临界周期矩阵的非平凡二阶块会在迭代中产生线性增长。

---
[[100 交换算子的指数可以拆开|← 交换算子的指数可以拆开]]　·　[[ode导读|课程导读]]　·　[[102 任意常矩阵的指数与解的拟多项式表示|任意常矩阵的指数与解的拟多项式表示 →]]
