---
tags:
  - math
  - 数学分析
  - 类型/公式
  - 细讲
知识大类: "曲线、曲面与向量分析"
大类序号: 13
专题: "重积分换元与等值面分层"
专题序号: 8
专题内顺序: 8
专题内总数: 8
顺序: 597
---

## theorem

设 $f_1,\ldots,f_n,g_1,\ldots,g_n$ 在闭区间 $[a,b]$ 上连续，$M_{ij}=\int_a^b f_i(t)g_j(t)\,dt$。则
$$
\det M=\frac1{n!}\int_{[a,b]^n}
\det(f_i(x_j))_{i,j=1}^n\det(g_i(x_j))_{i,j=1}^n\,dx_1\cdots dx_n .
$$

## 证明

**Step 1**　将区间等分成 $m\ge n$ 段，段长为 $h$，第 $j$ 段的右端点为 $t_j$。记 $F_{ij}=f_i(t_j),\ G_{ij}=g_i(t_j)$。矩阵 $hFG^T$ 的第 $(i,j)$ 元就是 $M_{ij}$ 的 Riemann 和。由[[22 Cauchy–Binet 公式与子式乘积|Cauchy–Binet 公式]]，
$$
\det(hFG^T)=h^n\sum_{1\le j_1<\cdots<j_n\le m}
\det(f_i(t_{j_k}))_{i,k}\det(g_i(t_{j_k}))_{i,k}.
$$

**Step 2**　记 $H(x_1,\ldots,x_n)=\det(f_i(x_j))\det(g_i(x_j))$。交换两个变量时，两行列式同时变号，故 $H$ 对称。若两变量相同，则 $H=0$。所以
$$
\begin{aligned}
\det(hFG^T)
&=h^n\sum_{j_1<\cdots<j_n}H(t_{j_1},\ldots,t_{j_n})\\
&=\frac{h^n}{n!}\sum_{j_1,\ldots,j_n=1}^m H(t_{j_1},\ldots,t_{j_n}).
\end{aligned}
$$
每组互异下标在第二个和中出现 $n!$ 次，$h^n$ 为小立方体体积。令 $m\to\infty$，由矩阵元与行列式的连续性，左边趋于 $\det M$，右边趋于 $\frac1{n!}\int_{[a,b]^n}H$。

## 证明的直观思路

一维积分各自取样，却共用同一张网格。行列式只保留从中选出的互异节点组。将无序选择恢复成有序的 $n$ 元组，每一组都有 $n!$ 种编号，这就是系数的来历。

## 复盘

也可以先将右边两行列式按列展开。由[[10 Fubini 定理|Fubini 定理]]逐个变量积分，排列 $\sigma,\tau$ 给出 $\prod_jM_{\sigma(j),\tau(j)}$，符号为 $\operatorname{sgn}(\tau\sigma^{-1})$。固定 $\sigma$，对 $\tau$ 求和恰为 $\det M$，再对 $\sigma$ 求和又得到 $n!$ 倍。此证法还适用于每个乘积 $f_i g_j$ 都绝对可积的情形，因分离变量后每一项的绝对积分都是有限个一维绝对积分的乘积。

## 高阶/现代视角

### 平均特征多项式为何正交

设 $w$ 为 $[a,b]$ 上非负连续且不恒为零的权，$a<b$。写 $V_n(x)=\prod_{i<j}(x_j-x_i)$，取 $n$ 个点的联合密度为
$$
\frac{1}{Z_n}V_n(x)^2\prod_{i=1}^n w(x_i),\qquad
Z_n=n!\det\left(\int_a^b t^{i+j}w(t)\,dt\right)_{0\le i,j<n}.
$$
归一化正是上面的恒等式。$Z_n>0$，因为在 $w>0$ 的一段区间内能选到 $n$ 个相异点。对角矩阵 $\operatorname{diag}(x_1,\ldots,x_n)$ 的平均特征多项式
$$
P_n(z)=\mathbb E\prod_{j=1}^n(z-x_j)
$$
恰是权 $w$ 的 $n$ 次首一[[26 正交多项式的实零点与三项递推|正交多项式]]。

它显然首一。检验 $\int_a^b z^kP_n(z)w(z)\,dz$ 时，把一个 $V_n$ 与 $\prod_j(z-x_j)$ 合成 $V_{n+1}(x,z)$。对所有 $n+1$ 个变量的排列取平均，权及积分域不变，$V_{n+1}$ 只变一个符号。于是另一个因子 $V_n(x)z^k$ 变成它的带符号平均，按末行展开就是
$$
\frac1{n+1}\det(y_j^{\,r_i})_{i,j=1}^{n+1},
\qquad y=(x_1,\ldots,x_n,z),\quad r=(0,1,\ldots,n-1,k).
$$
固定最后一个变量由哪一个 $y_j$ 担任，其余位置有 $n!$ 种排列，故系数为 $1/(n+1)$。当 $0\le k<n$ 时两行相同，积分为零。若去掉 $V_n^2$ 后重新归一化，改成独立同分布抽样，平均多项式只剩 $(z-\mathbb E x_1)^n$。

## 可提炼出的技术和思想

交换两个取样点时，两个行列式的符号同时改变，乘积不变。限制到[[从有序积分区域看迭代中的阶乘|有序积分区域]] $a<x_1<\cdots<x_n<b$，就恰好消去 $1/n!$。若只有一个交错行列式且 $n\ge2$，全立方体上的积分反而为零。

即使把积分换成 $[a,b]$ 上的有限正测度，仍可限制到 $a\le x_1<\cdots<x_n\le b$。这次对角线未必是零测集，可一旦两个取样点相等，行列式本身就为零。两端点可能有质量，不能也一起删掉。

## 应用和例子

设 $w$ 为非负连续权，取 $f_i(t)=g_i(t)=t^{i-1}\sqrt{w(t)}$，记 $\mu_k=\int_a^b t^k w(t)\,dt$。由[[23 Cramer 法则与 Vandermonde 行列式|Vandermonde 行列式]]得
$$
\det(\mu_{i+j})_{0\le i,j<n}
=\frac1{n!}\int_{[a,b]^n}\prod_{i<j}(x_j-x_i)^2\prod_{i=1}^n w(x_i)\,dx_1\cdots dx_n.
$$
若 $a<b$ 且 $w$ 不恒为零，取正权区间中 $n$ 个相异内点，乘积在它们附近严格为正。故每阶[[06 Toeplitz 矩阵、Hankel 矩阵与矩方法|Hankel 矩阵]]的顺序主子式都严格为正。

> [[00 曲线、曲面与向量分析总览|13 · 曲线、曲面与向量分析]]　›　[[00 曲线、曲面与向量分析总览#08 · 重积分换元与等值面分层|重积分换元与等值面分层]]　·　专题内顺序 **08 / 08**

---
[[单纯形的重心坐标与 Dirichlet 积分|上一页]]　·　[[数学分析导读|数学分析导读]]
