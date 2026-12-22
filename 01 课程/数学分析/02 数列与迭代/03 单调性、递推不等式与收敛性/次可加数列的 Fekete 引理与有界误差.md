---
tags:
  - math
  - 数学分析
  - 类型/引理
  - 细讲
知识大类: "数列与迭代"
大类序号: 2
专题: "单调性、递推不等式与收敛性"
专题序号: 3
专题内顺序: 3
专题内总数: 7
顺序: 39
---

## lemma

设 $b_n\in\mathbb R$，$b_{m+n}\le b_m+b_n$，则在扩充实数系中
$$
\lim_{n\to\infty}\frac{b_n}{n}=\inf_{k\ge1}\frac{b_k}{k}.
$$
若 $a_{m+n}\le a_m+a_n+C$，$C\ge0$ 固定，则 $a_n/n$ 也有极限。

## 证明

**Step 1**　固定 $k\ge1$，令 $b_0=0$。写 $n=qk+r$，$0\le r<k$，有
$$
b_n\le q b_k+b_r,\qquad
\limsup_n\frac{b_n}{n}\le\frac{b_k}{k}.
$$
这里 $q/n\to1/k$，而 $b_r$ 只有有限种取值。

**Step 2**　对 $k$ 取下确界，
$$
\limsup_n\frac{b_n}{n}
\le\inf_k\frac{b_k}k\le\liminf_n\frac{b_n}{n}.
$$
有误差时令 $b_n=a_n+C$，就有 $b_{m+n}\le b_m+b_n$，且 $b_n/n-a_n/n\to0$。

## 证明的直观思路

从 $n$ 与 $n+1$ 的关系只能读出单步上界 $b_1$。若某个长度 $k$ 的平均代价更小，就该把 $n$ 拆成尽可能多的 $k$，最后只余一个短段。先固定 $k$，才能保证短段的影响消失。

## 复盘

[[单侧增量估计与补偿数列|单侧增量估计]]常用补偿项恢复单调性。这里一个常数就够，因为每次把一段分成两段，右侧恰好多出一份补偿量。若 $0\le a_{m+n}\le a_m+a_n+1/m+1/n$，取 $C=2$ 即可，所得极限有限且非负。

## 推广

若 $|a_{m+n}-a_m-a_n|\le C$，分别对 $a_n+C$ 和 $-a_n+C$ 应用上式。由于 $|a_n-na_1|\le (n-1)C$，极限 $q=\lim a_n/n$ 有限，且对每个 $n$，
$$
\frac{a_n-C}{n}\le q\le\frac{a_n+C}{n},
\qquad |a_n-nq|\le C.
$$
因而加法误差即使逐次出现，选对斜率后，整列偏离直线的距离依然有统一上界。

对正数列 $x_{m+n}\le x_m x_n$，取对数便有 $\lim x_n^{1/n}=\inf x_n^{1/n}$，允许极限为零。对局部上有界的次可加函数 $f:[0,\infty)\to\mathbb R$，固定 $h>0$，写 $x=nh+r$，则
$$
f(x)\le n f(h)+\sup_{0\le t\le h}f(t).
$$
同样得到 $\lim_{x\to\infty} f(x)/x=\inf_{h>0}f(h)/h$。

### 只比较整数倍时

若 $a_n$ 非减且 $a_{qk}\ge q a_k$ 对任意正整数 $q,k$ 成立，则仍有
$$
\lim_{n\to\infty}a_n/n=\sup_{k\ge1}a_k/k,
$$
允许右侧为 $+\infty$。事实上，取 $n=qk+r$，$0\le r<k$，当 $n\ge k$ 时有 $a_n/n\ge qa_k/n$。固定 $k$ 令 $n\to\infty$，下极限至少为 $a_k/k$，再对 $k$ 取上确界。这里单调性只负责从整块的末端走到余下的几个位置。

## 高阶/现代视角

### 为什么矩阵幂的增长率存在

若矩阵范数满足 $\|AB\|\le\|A\|\|B\|$，而 $A$ 不是幂零矩阵，则 $b_n=\log\|A^n\|$ 次可加。于是
$$
\lim_{n\to\infty}\|A^n\|^{1/n}=\inf_{n\ge1}\|A^n\|^{1/n}.
$$
幂零时两端都是零。到这里完全不需要知道特征值。[[04 Gelfand 公式与矩阵幂的增长率|Gelfand 公式]]进一步确定这个极限就是最大特征值模 $\rho(A)$。

例如 $A=\begin{pmatrix}1&M\\0&1\end{pmatrix}$，$M>0$，则
$$
A^n=\begin{pmatrix}1&nM\\0&1\end{pmatrix},\qquad
\|A^n\|_\infty^{1/n}=(1+nM)^{1/n}\to1 .
$$
这里 $\|\cdot\|_\infty$ 表示最大绝对行和范数。矩阵幂本身无界，每个有限步的根值又严格大于一。次可加性保证了指数增长率存在，既不保证下确界能取到，也不控制多项式增长。

## 可提炼出的技术和思想

在[[固定块长与带余分解]]里，若 $u_n$ 次乘且为正，取 $b_n=\log u_n$ 就回到了这里。应用到矩阵幂时，某个幂为零要先单列处理，其余情形才可取对数。

## 应用和例子

### 单调提升的平均位移

设 $F:\mathbb R\to\mathbb R$ 单调不减且 $F(x+1)=F(x)+1$。记 $d_n(x)=F^n(x)-x$，其中 $F^n$ 表示迭代。若 $y-x=k+r$，$k\in\mathbb Z,\ 0\le r<1$，则
$$
F^n(x)+k\le F^n(y)\le F^n(x)+k+1,\qquad
-r\le d_n(y)-d_n(x)\le 1-r .
$$
故 $M_n=\sup d_n,\ m_n=\inf d_n$ 有限且 $M_n-m_n\le1$。再由
$$
d_{n+j}(x)=d_n(F^j(x))+d_j(x)
$$
可知 $M_{n+j}\le M_n+M_j$，$m_{n+j}\ge m_n+m_j$。分别对 $M_n,-m_n$ 用本页引理，得
$$
\rho=\lim_n\frac{d_n(x)}n=\inf_n\frac{M_n}n=\sup_n\frac{m_n}n,\qquad
|F^n(x)-x-n\rho|\le1 .
$$
最后一个估计来自 $m_n\le n\rho\le M_n$，对所有初值同时成立。

> [[00 数列与迭代总览|02 · 数列与迭代]]　›　[[00 数列与迭代总览#03 · 单调性、递推不等式与收敛性|单调性、递推不等式与收敛性]]　·　专题内顺序 **03 / 07**

---
[[单侧增量估计与补偿数列|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[三正数的算术几何调和迭代：共同极限存在|下一页]]
