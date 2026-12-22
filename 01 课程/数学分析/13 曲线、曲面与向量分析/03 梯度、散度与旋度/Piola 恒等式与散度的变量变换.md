---
tags:
  - math
  - 数学分析
  - 类型/公式
  - 细讲
知识大类: "曲线、曲面与向量分析"
大类序号: 13
专题: "梯度、散度与旋度"
专题序号: 3
专题内顺序: 3
专题内总数: 4
顺序: 577
---

## theorem

设 $T:U\subset\mathbb R^n\to\mathbb R^n$ 在开集 $U$ 上二阶连续可微，$J_{ij}=\partial_jT_i$，$C_{ij}=(-1)^{i+j}\det J_{\widehat i,\widehat j}$ 是删去第 $i$ 行第 $j$ 列后所得的代数余子式。则 $C$ 的每一行都是无散场，
$$
\sum_{j=1}^n\partial_j C_{ij}=0.
$$
若 $g$ 是定义在 $T(U)$ 的邻域上的 $C^1$ 向量场，则
$$
\operatorname{div}_x\!\left(C^{\mathsf T}g(T(x))\right)
=\det J(x)\,(\operatorname{div}g)(T(x)).
$$

## 证明

**Step 1**　固定 $i$。由[[21 Laplace 展开定理与分块矩阵 Schur 补|行列式的排列展开]]，
$$
C_{ij}=\sum_{\pi(i)=j}\operatorname{sgn}(\pi)\prod_{k\ne i}\partial_{\pi(k)}T_k .
$$
将乘积求导，得
$$
\begin{aligned}
\sum_j\partial_j C_{ij}
 &=\sum_{\pi}\sum_{k\ne i}A_{\pi,k},\\
A_{\pi,k}&=\operatorname{sgn}(\pi)
\,\partial_{\pi(i)}\partial_{\pi(k)}T_k
\prod_{\ell\ne i,k}\partial_{\pi(\ell)}T_\ell .
\end{aligned}
$$
对每个 $k\ne i$，令 $\tau=\pi\circ(i\,k)$。因[[Clairaut 定理与矩形差商|混合偏导相等]]且排列符号相反，
$$
A_{\tau,k}=-A_{\pi,k},\quad \tau\ne\pi,\quad \tau\circ(i\,k)=\pi .
$$
各项两两抵消。

> [!note]- Remark
> 在二维，第一行为 $(\partial_2T_2,-\partial_1T_2)$，散度就是 $\partial_1\partial_2T_2-\partial_2\partial_1T_2$。若把余子式矩阵与伴随矩阵混用，就会误取列的散度。

**Step 2**　由乘积法则，含 $\partial_j C_{ij}$ 的项全部消失。剩余项用链式法则展开，
$$
\begin{aligned}
\sum_{i,j}C_{ij}\partial_j(g_i\circ T)
&=\sum_{i,k}(\partial_k g_i)(T)\sum_j C_{ij}J_{kj}\\
&=\det J\sum_i(\partial_i g_i)(T).
\end{aligned}
$$
最后一步中，$k=i$ 时内和是行列式按行展开，$k\ne i$ 时内和是两行相同的行列式。

## 证明的直观思路

在二维，第一行是 $(\partial_2 T_2,-\partial_1 T_2)$，散度为零恰好就是两次求导可交换。高维时一个余子式含多个乘积，先找出被微分的那一行，就能沿用二维的抵消方式。

## 复盘

按行计算散度时，输入场应乘 $C^{\mathsf T}$。例如 $T(x,y)=(x^2,y)$ 时，$C=\operatorname{diag}(1,2x)$，变换后的场是 $(g_1(x^2,y),2xg_2(x^2,y))$，散度确为 $2x(\operatorname{div}g)(x^2,y)$。在 $x=0$ 也成立，因为整个证明没有除以 $\det J$。这是带符号的通量恒等式，标量体积换元中的绝对值不能直接移到这里。

## 推广

### 只有一阶连续偏导数时

设 $f_1,\ldots,f_{n-1}\in C^1(\mathbb R^n)$，$\varphi\in C_c^\infty(\mathbb R^n)$。记 $T=(f_1,\ldots,f_{n-1},\varphi)$。则
$$
\int_{\mathbb R^n}\det DT\,dx=0 .
$$

**Step 1**　当各 $f_i$ 光滑时，沿末行展开。因 $\varphi$ 紧支，分部积分无边界项，由本页恒等式，
$$
\int_{\mathbb R^n}\det DT
=\sum_j\int_{\mathbb R^n} C_{nj}\partial_j\varphi
=-\int_{\mathbb R^n}\varphi\sum_j\partial_j C_{nj}=0.
$$

**Step 2**　一般情形，用[[Bernstein 多项式与连续函数的一致逼近|积分为一的光滑紧支核]]将 $f_i$ 卷积光滑化。导数等于核与原导数的卷积。原导数在 $\operatorname{supp}\varphi$ 的闭单位邻域上一致连续，故半径 $\delta$ 的核带来的导数误差至多为该邻域上导数的连续模 $\omega(\delta)\to0$。行列式是矩阵元的多项式，因而在这个固定支集上一致收敛，支集外末行仍为零。取极限即得结论。这里积分的是带符号的行列式。

## 其它视角

### 余子式怎样记录穿过曲面的通量

在三维中，取曲面参数 $x=X(s,t)$，定向面积向量为 $X_s\times X_t$。对任意三阶矩阵 $J$，若 $C$ 为正文的代数余子式矩阵，则
$$
(Ju)\times(Jv)=C(u\times v).
$$
当 $J$ 可逆时，两边与任意 $Jw$ 作内积，左边是混合积 $\det J\,w\cdot(u\times v)$，右边由 $J^{\mathsf T}C=(\det J)I$ 得到同一数值。两边都是矩阵元的多项式，故奇异时也成立。

于是 $y=T(X(s,t))$ 满足
$$
g(y)\cdot(y_s\times y_t)
=g(T(x))\cdot C(X_s\times X_t)
=\bigl(C^{\mathsf T}g(T(x))\bigr)\cdot(X_s\times X_t).
$$
这就解释了转置的位置。若 $T$ 是保向微分同胚，分别对变换前后的区域用[[Gauss 散度定理|散度定理]]，再对体积分换元，可知两个散度表达式在每个小球上积分相等。由连续性，二者逐点相等。若 $T$ 反转定向，则参数诱导的定向与外法向相反，比较外向通量时多出一个负号，恰将换元中的 $|\det J|$ 改为 $\det J$。

这也给出了三维情形的一个局部证明。在 $\det J(x_0)\ne0$ 处，由反函数定理，取足够小的球就能作上述换元。若 $\det J(x_0)=0$，改用 $T_\varepsilon(x)=T(x)+\varepsilon(x-x_0)$。多项式 $\det(J(x_0)+\varepsilon I)$ 的首项为 $\varepsilon^3$，可选 $\varepsilon\to0$ 使它非零。由于 $T_\varepsilon(x_0)=T(x_0)$，两边在 $x_0$ 处只涉及 $g$ 在此像点的值和一阶导数，以及 $T_\varepsilon$ 的前两阶导数。取极限就得到原式。

例如 $J=\operatorname{diag}(a,b,c)$，$a,b,c>0$，则 $C=\operatorname{diag}(bc,ca,ab)$。垂直于第一坐标轴的小面元只随另两个方向伸缩，这正是 $bc$ 的几何意义。

## 可提炼出的技术和思想

用[[张量指标缩并法（Einstein 与 ε-δ）|交错指标的缩并]]来找相消项。先固定二阶导数所作用的分量，再交换两次微分的坐标指标。混合偏导不变，而余子式的排列符号反向，所以每一项都有一个相消的伙伴。

> [[00 曲线、曲面与向量分析总览|13 · 曲线、曲面与向量分析]]　›　[[00 曲线、曲面与向量分析总览#03 · 梯度、散度与旋度|梯度、散度与旋度]]　·　专题内顺序 **03 / 04**

---
[[散度与通量体密度|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[旋度与环量面密度|下一页]]
