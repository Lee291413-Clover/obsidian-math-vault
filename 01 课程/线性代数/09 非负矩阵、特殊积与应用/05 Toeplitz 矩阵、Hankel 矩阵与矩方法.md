---
tags:
  - math
  - 线性代数
  - 类型/定理
顺序: 107
---

## 命题

下标从 $0$ 开始。若矩阵元素只依赖 $i-j$，称为 Toeplitz 矩阵。若只依赖 $i+j$，称为 Hankel 矩阵。对同阶方阵，反转列序即可在两种结构之间转换。

取不同实节点 $t_1,\ldots,t_m$，正权 $w_l$，定义矩 $s_k=\sum_l w_lt_l^k$。则

$$
H=(s_{i+j})_{0\le i,j\le n}
$$

半正定，且正定当且仅当 $m\ge n+1$。

## 证明

**Step 1**　令 $Je_j=e_{n-j}$。则

$$
(HJ)_{ij}=s_{n+i-j},\qquad
(TJ)_{ij}=t_{i+j-n}\quad(T_{ij}=t_{i-j}),\qquad J^2=I.
$$

**Step 2**　令 $V_{lj}=t_l^j$，$W=\operatorname{diag}(w_l)$，$p(t)=\sum_{j=0}^n c_jt^j$。则

$$
H=V'WV,\qquad c'Hc=\sum_{l=1}^m w_l p(t_l)^2\ge0.
$$

$$
\begin{aligned}
m>n:\quad & c'Hc=0\Rightarrow p(t_l)=0\ (\forall l)\Rightarrow p=0\Rightarrow c=0,\\
m\le n:\quad &p(t)=\prod_{l=1}^m(t-t_l)\Rightarrow \deg p\le n,\ c\ne0,\ c'Hc=0.
\end{aligned}
$$

> [!note]- Remark
> 相同节点须合并并相加其权重。重复测量同一点只改变这一个平方项的系数，无法增加独立的取值条件。

## 证明的直观思路

Hankel 结构本身完全不排除奇异性，例如所有元素都为一时秩只有一。这里可利用的是矩的来源。指数相加恰好等于两个幂函数相乘，所以矩阵实质上是单项式在离散内积下的 Gram 矩阵。

## 复盘

拟合数据 $(t_l,y_l)$ 时，令误差与每个单项式正交，得到
$$
Hc=V'Wy.
$$
这与[[06 多项式的最小二乘逼近与正交展开|连续区间上的最小二乘逼近]]使用同一原理。若将离散加权和改为在 $[0,1]$ 上积分，则 $s_k=1/(k+1)$，所得 Hilbert 矩阵 $H$ 正定，因为非零多项式的平方在某个子区间上严格为正。

这个正定矩阵的[[05 线性方程组的条件数与扰动估计|条件数]]随阶数迅速增长。取常数多项式 $1$，由[[12 Rayleigh 商与 Courant–Fischer 极值原理|Rayleigh 商]]得 $\lambda_{\max}(H)\ge1$。再取 $p(t)=(1-t)^n$，其系数向量 $c$ 满足
$$
\|c\|_2^2=\sum_{j=0}^n\binom nj^2=\binom{2n}n,\qquad
c'Hc=\int_0^1(1-t)^{2n}\,dt=\frac1{2n+1}.
$$
第一个等式中的组合恒等式可通过比较 $(1+t)^n(1+t)^n$ 的 $t^n$ 项系数得到。因 $\lambda_{\min}(H)\le c'Hc/\|c\|_2^2$，有
$$
\kappa_2(H)\ge(2n+1)\binom{2n}n\ge4^n.
$$
最后一步用到中央二项式系数是 $(1+t)^{2n}$ 中最大的系数，所以不小于全部 $2n+1$ 个系数的平均值。

## 可提炼出的技术和思想

[[Gram 表示与半正定性|把矩阵认成一组向量的 Gram 矩阵]]，这里第 $j$ 个向量是 $(\sqrt{w_l}\,t_l^j)_l$。正定性于是化成一个插值问题，条件数则取决于这些向量有多接近线性相关。

---
[[04 单调矩阵、非奇异 M 矩阵与比较原理|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[06 Kronecker 积的混合乘法与谱|下一页]]
