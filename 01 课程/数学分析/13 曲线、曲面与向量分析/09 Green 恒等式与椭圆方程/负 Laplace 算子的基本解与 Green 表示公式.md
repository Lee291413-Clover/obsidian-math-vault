---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
知识大类: "曲线、曲面与向量分析"
大类序号: 13
专题: "Green 恒等式与椭圆方程"
专题序号: 9
专题内顺序: 2
专题内总数: 7
顺序: 599
---

## theorem

取 $n\ge2$，$\sigma=|\mathbb S^{n-1}|$ 为单位球面的面积。原点处单位点源所对应的 $-\Delta$ 的基本解可取为
$$
\Gamma(x)=
\begin{cases}
-\ln\|x\|/(2\pi),&n=2,\\
\|x\|^{2-n}/((n-2)\sigma),&n>2 .
\end{cases}
$$
设 $\Omega$ 为分片光滑的有界区域，$u$ 在 $\overline\Omega$ 的邻域内二阶连续可微。对 $x\in\Omega$，令 $G(y)=\Gamma(y-x)$，则
$$
u(x)=\int_{\partial\Omega}(G\partial_\nu u-u\partial_\nu G)\,dS
-\int_\Omega G\Delta u\,dy .
$$
特别地，若 $f\in C_c^2(\mathbb R^n)$，则 $U(x)=\int_{\mathbb R^n}\Gamma(x-y)f(y)\,dy$ 满足 $-\Delta U=f$。

## 直观理解

点以外的每个小区域都没有源，但环绕该点的每个球面都要有同样的总通量。半径越小，单位面积分到的通量就越大。基本解的奇性恰好使这个乘积保持为一。

## 证明

**Step 1**　记 $r=\|y-x\|$，$G(y)=\gamma(r)$。对 $r>0$，两种维数下都有
$$
\gamma'(r)=-\frac1{\sigma r^{n-1}},\quad
\nabla_yG=-\frac{y-x}{\sigma r^n},\quad
\Delta_yG=\frac{(r^{n-1}\gamma')'}{r^{n-1}}=0 .
$$
乘上[[34 径向积分公式|径向体积元]]后，在 $0<r<1$ 有
$$
r^{n-1}|\gamma'(r)|=\frac1\sigma,\qquad
r^{n-1}|\gamma(r)|=
\begin{cases}
r|\ln r|/(2\pi),& n=2,\\
r/((n-2)\sigma),& n>2.
\end{cases}
$$
故 $\Gamma,\nabla\Gamma$ 都局部可积。

**Step 2**　令 $D_\varepsilon=\Omega\setminus\overline{B_\varepsilon(x)}$，其中 $\overline{B_\varepsilon(x)}\subset\Omega$。由[[Green 恒等式与边值问题的能量估计|第二 Green 恒等式]]，
$$
\begin{aligned}
\int_{D_\varepsilon}G\Delta u\,dy
&=\int_{\partial\Omega}(G\partial_\nu u-u\partial_\nu G)\,dS+I_\varepsilon,\\
I_\varepsilon
&=\gamma(\varepsilon)\int_{\partial B_\varepsilon(x)}\partial_\nu u\,dS
-\frac{\int_{\partial B_\varepsilon(x)}u\,dS}{\sigma\varepsilon^{n-1}} .
\end{aligned}
$$
内球面上 $\nu=-(y-x)/\varepsilon$，故 $\partial_\nu G=-\gamma'(\varepsilon)>0$。由第一步及 $u$ 连续，
$$
\varepsilon^{n-1}|\gamma(\varepsilon)|\to0,\qquad
I_\varepsilon\to-u(x),\qquad
\int_{D_\varepsilon}G\Delta u\to\int_\Omega G\Delta u .
$$
移项即得表示公式。

**Step 3**　令 $\Omega$ 为同时包住 $x$ 和 $f$ 支集的大球。代入 $u=f$，边界项消失，于是
$$
-\int_{\mathbb R^n}\Gamma(x-y)\Delta f(y)\,dy=f(x).
$$
把 $U$ 改写成 $\int\Gamma(z)f(x-z)\,dz$。$x$ 在任意固定小球内变化时，两阶以内的导数均受 $C|\Gamma(z)|\mathbf1_{\{\|z\|\le M\}}$ 控制。由[[梯度散度旋度与积分换序|积分号下的逐坐标求导]]，$-\Delta U=f$。

> [!note]- Remark
> 直接求核的二阶导数会遇到量级 $r^{-n}$。例如 $\partial_{11}\Gamma=(n x_1^2/r^2-1)/(\sigma r^n)$ 在靠近第一轴的锥中绝对积分发散。把导数移到 $f$ 上可以绕过这一障碍。

## 证明的直观思路

若在整个区域里把 $\Delta G$ 当成零，式中根本不会出现 $u(x)$。挖球的目的是保留内边界，归一化常数要使内边界项恰为球面平均。这一选择也解释了二维为什么出现对数。

## 复盘

在[[03 三维 Dirac δ 函数与点源散度|三维点源]]中，$\sigma=4\pi$，上式写成 $-\Delta(1/(4\pi r))=\delta_0$。它的精确含义是对任意光滑紧支 $\phi$ 有 $\int\Gamma(-\Delta\phi)=\phi(0)$。平面上若用 $-\ln r$ 作奇性部分，[[21 Green 表示公式、互易性与调和测度|Green 表示公式]]中的 $1/(2\pi)$ 就需写在积分外面。

## 其它视角

### 沿每条半径恢复中心值

对单位圆盘上连续可微到边界的函数 $u$，若边界值为零，由 $x\cdot\nabla u=r\partial_ru$，
$$
-\frac1{2\pi}\int_{\varepsilon<\|x\|<1}\frac{x\cdot\nabla u}{\|x\|^2}\,dx
=-\frac1{2\pi}\int_0^{2\pi}\!\int_\varepsilon^1\partial_ru\,dr\,d\theta
=\frac1{2\pi}\int_0^{2\pi}u(\varepsilon\cos\theta,\varepsilon\sin\theta)\,d\theta .
$$
左端在被挖去的小圆盘内所少的积分绝对值至多为
$$
\frac{\|\nabla u\|_\infty}{2\pi}\int_{\|x\|<\varepsilon}\frac{dx}{\|x\|}
=\varepsilon\|\nabla u\|_\infty\longrightarrow0 .
$$
故左端趋于全圆盘上的积分，右端由连续性趋于 $u(0)$。这个一阶公式只用沿半径的微积分基本定理，保留了对数基本解的梯度与球面平均之间的联系。

## 高阶/现代视角

### 把一个瞬时热源从零时刻积到无穷远

取全空间热核
$$
H_t(x)=(4\pi t)^{-n/2}\exp\!\left(-\frac{\|x\|^2}{4t}\right),\qquad t>0 .
$$
直接求导得 $\partial_tH_t=\Delta H_t$。累积点源的响应便有
$$
-\Delta\int_\varepsilon^T H_t\,dt=H_\varepsilon-H_T .
$$
对光滑紧支函数积分，首项用 $x=\sqrt\varepsilon\,z$ 换元，因高斯核总质量为一，极限是函数在零点的值。末项受 $O(T^{-n/2})$ 乘函数绝对积分控制，趋于零。

固定 $r=\|x\|>0$。当 $n>2$，用 $s=r^2/(4t)$ 换元及[[37 单位球体积与球面面积|球面面积公式]]得
$$
\int_0^\infty H_t(x)\,dt
=\frac{\Gamma(n/2-1)}{4\pi^{n/2}}r^{2-n}
=\frac{r^{2-n}}{(n-2)\sigma}.
$$
这里 $\Gamma(n/2-1)$ 表示 Gamma 函数。二维的大时间主项 $1/(4\pi t)$ 不可积，却与位置无关。取一个单位向量 $e$ 作参照，再令 $s=1/(4t)$，就有
$$
\int_0^\infty (H_t(x)-H_t(e))\,dt
=\frac1{4\pi}\int_0^\infty\frac{e^{-r^2s}-e^{-s}}s\,ds
=-\frac{\ln r}{2\pi}.
$$
最后一步将商写成 $\int_{r^2}^1 e^{-as}\,da$ 后换序。对每个固定的 $x\ne0$，被减的两项之差在所有 $t>0$ 上同号。因此截断积分的绝对值至多为 $|\ln r|/(2\pi)$。高维的截断积分也不超过上面的幂核。两种界都局部可积，故与光滑紧支函数配对时可以取极限。减去参照值只改变空间常数，点源的强度没有改变。

## 可提炼出的技术和思想

取 $G(y)=\Gamma(y-a)-\Gamma(y-b)$，$a,b$ 是两个不同内点。用[[穿孔区域的散度定理与小球通量|小球通量]]时要分别挖球。两个孔上的主项趋于 $-u(a)$ 与 $u(b)$，移项后得到 $u(a)-u(b)$。只有试验函数在两点取同值时才抵消。大边界的净通量只能读出总强度，分不出两处点源。

## 应用和例子

取 $\Omega=B_R(0)$，$x=0$，将 $G$ 改为 $\Gamma(y)-\gamma(R)$，它在外球面为零，内球面通量不变。若 $-\Delta u=f$、边界值为 $g$，则
$$
u(0)=\frac1{\sigma R^{n-1}}\int_{\partial B_R}g\,dS
+\int_{B_R}[\gamma(\|y\|)-\gamma(R)]f(y)\,dy .
$$
这里若 $u$ 只在开球内二阶连续可微、连续到边界，且 $f$ 有界，先对 $s<R$ 使用公式。由一致连续性和 $0\le\gamma(\|y\|)-\gamma(s)\le\gamma(\|y\|)-\gamma(R)$（$\|y\|<s$），令 $s\uparrow R$ 即可。$f=0$ 时正是[[12 调和函数的平均值性质与强极值原理|调和函数的球面平均]]。

> [[00 曲线、曲面与向量分析总览|13 · 曲线、曲面与向量分析]]　›　[[00 曲线、曲面与向量分析总览#09 · Green 恒等式与椭圆方程|Green 恒等式与椭圆方程]]　·　专题内顺序 **02 / 07**

---
[[Green 恒等式与边值问题的能量估计|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[球内的径向积分估计与 Morrey 不等式|下一页]]
