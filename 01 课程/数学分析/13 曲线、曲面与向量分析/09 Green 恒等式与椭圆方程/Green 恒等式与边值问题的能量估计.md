---
tags:
  - math
  - 数学分析
  - 类型/公式
  - 细讲
知识大类: "曲线、曲面与向量分析"
大类序号: 13
专题: "Green 恒等式与椭圆方程"
专题序号: 9
专题内顺序: 1
专题内总数: 7
顺序: 598
---

## theorem

设 $\Omega\subset\mathbb R^n$ 是有界连通区域，边界分片光滑，$\nu$ 表示单位外法向，$\partial_\nu u=\nabla u\cdot\nu$。设实函数 $u,v$ 在闭区域的邻域内二阶连续可微。则
$$
\begin{aligned}
\int_\Omega(\nabla u\cdot\nabla v+u\Delta v)\,dx
&=\int_{\partial\Omega}u\,\partial_\nu v\,dS,\\
\int_\Omega(u\Delta v-v\Delta u)\,dx
&=\int_{\partial\Omega}(u\partial_\nu v-v\partial_\nu u)\,dS .
\end{aligned}
$$
若 $u|_{\partial\Omega}=0$，任给 $c>0$ 都有
$$
2\int_\Omega\|\nabla u\|^2\,dx
\le c\int_\Omega u^2\,dx+c^{-1}\int_\Omega(\Delta u)^2\,dx .
$$

## 证明

**Step 1**　为了出现梯度的内积，将 $u$ 乘到 $\nabla v$ 上。乘积法则与[[Gauss 散度定理|散度定理]]给出
$$
\int_{\partial\Omega}u\partial_\nu v\,dS
=\int_\Omega\sum_{j=1}^n\partial_j(u\,\partial_jv)\,dx
=\int_\Omega(\nabla u\cdot\nabla v+u\Delta v)\,dx .
$$
把 $u,v$ 互换再相减，梯度内积消去，得到第二式。

**Step 2**　令 $v=u$。零边值使边界项消失，因此
$$
2\int_\Omega\|\nabla u\|^2\,dx=-2\int_\Omega u\Delta u\,dx .
$$
右边与所求上界的差可由完全平方看出，
$$
c\int_\Omega u^2\,dx+c^{-1}\int_\Omega(\Delta u)^2\,dx
-2\int_\Omega\|\nabla u\|^2\,dx
=c^{-1}\int_\Omega|\Delta u+cu|^2\,dx .
$$
等号恰在 $\Delta u=-cu$ 时成立。

> [!note]- Remark
> 对复函数，在第一式中以 $\overline u$ 代替 $u$。令 $v=u$ 后取实部，便得到模平方的版本。只在开集内可微并不自动保证边界法向导数有意义。

## 证明的直观思路

从二阶导数逐点估计一阶导数容易丢掉边界条件。把一个导数转移到乘在旁边的函数上，得到的正是要估计的能量。需要研究两个解的关系时，再用交换后的公式消去同一个交叉项。

## 复盘

若 $u\Delta u=0$ 且边界上 $u\,\partial_\nu u=0$，第一式就迫使梯度平方的积分为零。由连续性与[[连通开集上零梯度函数的常值性|零梯度的常值性]]，$u$ 为常数。这里无需在 $u=0$ 的点除以 $u$。

若 $\Delta u=\lambda u$ 且 $\partial_\nu u=au$，$a<0$，则
$$
\lambda\int_\Omega u^2\,dx
=a\int_{\partial\Omega}u^2\,dS-\int_\Omega\|\nabla u\|^2\,dx .
$$
非零解必有 $\lambda<0$，因为右侧等于零时，$u$ 必为常数且边界值为零。若 $a=0$，非零常数对应 $\lambda=0$。

## 补充

[[负 Laplace 算子的基本解与 Green 表示公式|负 Laplace 算子的基本解]]在挖孔区域调和，第二恒等式中的内边界项趋于所求点值。

从平均值不等式出发，即使没有二阶导数也能证明[[次调和函数的比较原理与圆周最大值关于对数半径的凸性|次调和函数的比较原理]]。

## 推广

### 只有零边值连续，怎样避免直接使用法向导数

设 $u\in C^2(\Omega)\cap C(\overline\Omega)$，$u=0$ 于边界且 $\Delta u\in L^2(\Omega)$。取连续函数 $\eta:[0,\infty)\to[0,1]$，在 $[0,1]$ 等于零，在 $[2,\infty)$ 等于一，中间线性连接。令 $T_\varepsilon(t)=\int_0^t\eta(|s|/\varepsilon)\,ds$。

$T_\varepsilon(u)$ 在域内紧支，故直接逐坐标积分，
$$
\int_\Omega\eta(|u|/\varepsilon)\|\nabla u\|^2\,dx
=-\int_\Omega T_\varepsilon(u)\Delta u\,dx .
$$
右端受 $|u\Delta u|$ 控制，左端随 $\varepsilon\downarrow0$ 单调增加到 $\int_{\{u\ne0\}}\|\nabla u\|^2$。在 $\{u=0,\nabla u\ne0\}$ 上，由[[隐函数定理|隐函数定理]]每点附近的零集是图像，可数个图像覆盖此集，各图像由切片可知体积为零。其余零点的梯度本就为零。故第二步仍成立。

## 其它视角

### 为什么解 Poisson 方程就是使能量最小

对固定边界值的光滑实函数，令
$$
J(v)=\int_\Omega\left(\tfrac12\|\nabla v\|^2-fv\right)dx,\qquad f\in C(\overline\Omega).
$$
若 $v=u+h$，则 $h$ 在边界为零。第一恒等式给出
$$
J(u+h)-J(u)=\frac12\int_\Omega\|\nabla h\|^2\,dx
-\int_\Omega h(\Delta u+f)\,dx .
$$
所以满足 $-\Delta u=f$ 的光滑解一旦存在，就在同边值的函数中唯一地使 $J$ 最小。等号要求 $h$ 为常数，边界值又迫使它为零。取 $f=0$ 就得到调和函数的 Dirichlet 原理。

反过来，若光滑极小元存在，把 $h$ 换成 $t\varphi$，其中 $\varphi$ 光滑紧支。一次项必须对每个 $\varphi$ 都为零，否则选适当符号的小 $t$ 就能降低能量。若 $\Delta u+f$ 在某点非零，在同号的小球内选非负且不恒为零的 $\varphi$ 即得矛盾。这个推导判定了极小元应满足的方程，存在性仍需另证。

## 可提炼出的技术和思想

[[差分转移与分部积分|分部积分]]前先写期望出现的内积。若目标是 $\int u^2$ 且边界值为零，改用向量场 $(x-p)u^2$。设 $R=\sup_\Omega\|x-p\|$，对光滑到边界的 $u$，
$$
n\int_\Omega u^2=-2\int_\Omega u(x-p)\cdot\nabla u
\le 2R\|u\|_2\|\nabla u\|_2.
$$
因此 $\|u\|_2\le(2R/n)\|\nabla u\|_2$。这是一个不要求最佳常数的 Poincaré 估计。区间上求最佳常数则可参看[[Wirtinger-Poincaré不等式：投影平方与π平方常数的三个版本|Wirtinger 不等式]]。

## 应用和例子

### 球面平均和球体平均的次序

取 $u\in C^2(\Omega)$，$\overline{B_r(p)}\subset\Omega$，$\sigma=|\mathbb S^{n-1}|$。沿用[[12 调和函数的平均值性质与强极值原理|球面平均的求导公式]]，设 $M(t)$ 是 $\partial B_t(p)$ 上的平均，则
$$
M'(t)=\frac1{\sigma t^{n-1}}\int_{B_t(p)}\Delta u\,dx .
$$
若 $\Delta u\ge0$（称 $u$ 次调和），则 $M$ 单调不减，故
$$
u(p)\le\frac n{r^n}\int_0^r t^{n-1}M(t)\,dt
=\frac1{|B_r|}\int_{B_r(p)}u\,dx\le M(r).
$$
若 $\Delta u\le0$ 则不等式反向。反过来，由 $\Delta u$ 的连续性，$M'(t)=t(\Delta u(p)+o(1))/n$。若每个中心的充分小球上都有 $M(t)\ge u(p)$，则比较 $M(t)-u(p)$ 的二阶项得到 $\Delta u(p)\ge0$。

### 二维 Dirichlet 能量的保角不变性

设 $T:U\to V$ 是平面间的 $C^1$ 微分同胚，其分量满足 Cauchy–Riemann 方程。由[[22 线性映射的保角与保定向|保角线性映射]]，$DT=\lambda Q$，其中 $\lambda>0$，$Q$ 为正交矩阵。对 $u\in C^1(V)$，
$$
\int_U\|\nabla(u\circ T)\|^2\,ds
=\int_U\lambda^2\|\nabla u(T(s))\|^2\,ds
=\int_V\|\nabla u\|^2\,dx.
$$
第一步由 $\nabla(u\circ T)=DT^{\mathsf T}\nabla u(T)$，第二步用 $|\det DT|=\lambda^2$。若在 $n$ 维作同样的局部相似变换，恰与体积因子匹配的幂次是 $n$。

### 不可压缩流动中输运项的总功

设 $\Omega$ 为有界区域，边界分片光滑，$u,v$ 在闭区域附近连续可微，$\nu$ 为单位外法向。若速度场 $v$ 满足 $\operatorname{div}v=0$ 且 $v\cdot\nu=0$ 于边界，则
$$
\begin{aligned}
\int_\Omega ((v\cdot\nabla)u)\cdot u
&=\tfrac12\int_\Omega v\cdot\nabla\|u\|^2\\
&=\tfrac12\int_{\partial\Omega}\|u\|^2 v\cdot\nu
-\tfrac12\int_\Omega\|u\|^2\operatorname{div}v=0 .
\end{aligned}
$$
取 $u=v$ 就是速度场的对流项不改变总动能。若另知 $\|u\|$ 为常数，则被积函数在每一点就已为零。

### 调和函数的加权平方平均

设 $\alpha\ge2$，$u$ 在全空间二阶连续可微，记 $w=r^2-\|x\|^2$，
$$
H(r)=\int_{B_r}u^2w^\alpha,\qquad
I(r)=\int_{B_r}\|\nabla u\|^2 w^{\alpha+1}.
$$
用正部 $w_+^\alpha$ 将积分域固定在稍大的球上，局部有界性允许求导，得 $H'=2\alpha r\int_{B_r}u^2w^{\alpha-1}$。另一方面，令 $x=ry$，
$$
H(r)=r^{2\alpha+n}\int_{B_1}u(ry)^2(1-\|y\|^2)^\alpha\,dy .
$$
在单位球上求导，用 $r\,\partial_r u(ry)=x\cdot\nabla u(x)$ 并换回原变量，
$$
rH'=(2\alpha+n)H+2\int_{B_r}u\,x\cdot\nabla u\,w^\alpha .
$$
若 $\Delta u=0$，将 $w^{\alpha+1}u\nabla u$ 的散度积分，边界项为零，因而 $I=2(\alpha+1)\int_{B_r}u\,x\cdot\nabla u\,w^\alpha$。于是
$$
\frac{d}{dr}\left(r^{-2\alpha-n}H(r)\right)
=\frac{I(r)}{(\alpha+1)r^{2\alpha+n+1}}\ge0 .
$$

### 从球体平均回到球面平均

若连续函数 $u$ 在每个内含小球上都有球体平均等于球心值，固定球心 $p$。对
$$
\int_0^r\!\int_{\partial B_s(p)}u\,dS\,ds=|B_r|u(p)
$$
关于 $r$ 求导，由连续性得到球面平均也等于 $u(p)$。此处并没有求 $u$ 的导数。随后用[[12 调和函数的平均值性质与强极值原理|径向磨光恢复光滑性]]即得调和性。

若 $\Delta u=x+x^2+y^2$ 在单位圆盘内成立且 $u$ 连续到边界，减去一个特解 $v=x^3/6+(x^2+y^2)^2/16$。由 $\Delta v=x+x^2+y^2$，$u-v$ 调和。对较小同心圆盘取平均再令半径趋于一，得
$$
\int_{B_1}u\,dA=\pi u(0)+\frac{2\pi}{16}\int_0^1r^5\,dr
=\pi u(0)+\frac{\pi}{48}.
$$
由于方程允许随意加常数，未指定 $u(0)$ 时积分也无法唯一确定。

### 让边界项自动为零的权

在三维单位球 $B$ 内设 $\Delta f(x)=g(|x|^2)$，其中 $f\in C^2(\overline B)$。要计算 $\int_B x\cdot\nabla f$，取 $u=(|x|^2-1)/2$。它满足 $\nabla u=x$，又在球面上为零。因此
$$
\begin{aligned}
\int_B x\cdot\nabla f\,dx
&=-\int_Bu\Delta f\,dx\\
&=2\pi\int_0^1(1-r^2)g(r^2)r^2\,dr
=\pi\int_0^1\sqrt t(1-t)g(t)\,dt .
\end{aligned}
$$
取 $f(x)=|x|^2/6$ 检验，$g=1$，两边都是 $4\pi/15$。分部积分的负号把 $r^2-1$ 变成了 $1-r^2$。同一个权在平面圆盘上也适用。若先求每个小圆上的通量，再按半径积分，就得到[[Green 公式|径向积分的另一种推导]]。

> [[00 曲线、曲面与向量分析总览|13 · 曲线、曲面与向量分析]]　›　[[00 曲线、曲面与向量分析总览#09 · Green 恒等式与椭圆方程|Green 恒等式与椭圆方程]]　·　专题内顺序 **01 / 07**

---
[[数学分析导读|数学分析导读]]　·　[[负 Laplace 算子的基本解与 Green 表示公式|下一页]]
