---
tags:
- math
- 数学分析
- 类型/定理
- 细讲
出处: 数分.docx
原稿段: 464–467
理论块: 场论
理论代码: F
aliases:
- "10 Gauss 散度定理"
- "09 Gauss 散度定理"
块内顺序: 9
块内总数: 12
知识大类: "曲线、曲面与向量分析"
大类序号: 13
专题: "Green、Gauss 与 Stokes 公式"
专题序号: 7
专题内顺序: 2
专题内总数: 4
顺序: 587
原稿链接: "[数分.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%95%B0%E5%88%86.docx)"
---

## theorem

Gauss公式(3维)

$\iiint_{\Omega} \operatorname{div}\vec{f}dV=\mathop{∯}_{\partial\Omega}\vec{f}\cdot\vec{n}dS=\Phi_{\partial\Omega}$ (散度的体积分=边界通量)

$$
\begin{aligned}&\iiint_{\Omega}\nabla\cdot\vec{f}dx\,dy\,dz=\iiint_{\Omega}(\frac{\partial P}{\partial x}+\frac{\partial Q}{\partial y}+\frac{\partial R}{\partial z})dx\,dy\,dz\\&\quad =\mathop{∯}_{\partial\Omega} P\,dy\Lambda dz+Q\,dz\Lambda dx+R\,dx\Lambda dy\end{aligned}
$$

设 $\Omega$ 为有界三维区域，边界分片光滑，$\mathbf n$ 为外单位法向，$\mathbf F=(P,Q,R)$ 在闭区域附近为 $C^1$。

## 直观理解

等式左端累加三维区域内部各处的源汇净产生率，右端统计穿过整个外边界的净流出通量。若区域内部挖有空腔，空腔壁的外法向指向区域外部，也就是指向空腔内部。

## proof

### 为什么体积分里出现偏导

**Step 1**　（$z$ 型简单区域算 $R$ 分量）　设 $\Omega=\{(x,y,z): (x,y)\in D,\ \phi(x,y)<z<\psi(x,y)\}$。上表面 $n_z\,dS=+dx\,dy$，下表面 $n_z\,dS=-dx\,dy$，竖直侧面 $n_z=0$ 无贡献；由一元微积分基本定理得：

$$
\begin{aligned}
\iint_{\partial\Omega} R\,n_z\,dS &= \iint_D \bigl[R(x,y,\psi(x,y)) - R(x,y,\phi(x,y))\bigr]\,dx\,dy \\
&= \iint_D \left(\int_{\phi(x,y)}^{\psi(x,y)} R_z(x,y,z)\,dz\right)dx\,dy = \iiint_\Omega R_z\,dV.
\end{aligned}
$$

**Step 2**　（轮换 $P,Q$ 分量并求和）　若 $\Omega$ 同时为 $x$ 型与 $y$ 型，分别向 $yz$ 与 $zx$ 平面投影可得同构等式，三式相加即得散度定理：

$$
\iint_{\partial\Omega} P\,n_x\,dS = \iiint_\Omega P_x\,dV, \qquad \iint_{\partial\Omega} Q\,n_y\,dS = \iiint_\Omega Q_y\,dV,
$$

$$
\iint_{\partial\Omega} \mathbf F\cdot\mathbf n\,dS = \iiint_\Omega (P_x + Q_y + R_z)\,dV = \iiint_\Omega \operatorname{div}\mathbf F\,dV.
$$

**Step 3**　（剖分与一般区域）　对可剖分为有限个简单块 $\Omega=\bigcup_k \Omega_k$ 的区域，逐块相加时相邻块在内部公共面上取相反外法向，通量成对抵消；一般光滑边界区域则可在边界附近局部化为图像，借助[[00 紧耗尽与单位分拆|单位分拆]]归约到上述计算。

## 证明的直观思路

先单独取出 $\mathbf F$ 的竖直分量 $R$：上下两表面外法向的 $z$ 分量正好异号，而 $n_z\,dS$ 又恰好等于有向投影面积 $\pm dx\,dy$，因此可以在同一张水平底面 $D$ 上直接相减，再用一元微积分基本定理化为 $R_z$ 的体积分；另两个分量循坐标轮换即可。

## 复盘

三维剖分时，相邻子块公共面上的外法向恰好反向，因此两块在公共面上的通量逐点相消——这正是[[三角剖分的内部边界抵消]]在三维中的体现。由此也立即可见：内部空腔壁虽然位于外轮廓之内，却没有另一侧的体块与之抵消，因此必须作为边界的一部分计入总通量。

## 补充

[[Piola 恒等式与散度的变量变换|散度的变量变换]]解释了体积分中的行列式与边界通量中的余子式为什么相互对应。

[[牛顿球壳定理与均匀实心球的势|均匀实心球的势]]求梯度后，球内的场强正比于到球心的距离，球外则满足平方反比律。

[[Green 恒等式与边值问题的能量估计|Green 恒等式]]把向量场取成 $u\nabla v$，从边界通量得到梯度能量与二阶导数的关系。

把[[重积分换元的区域、重数与体积因子|边界方程作为坐标]]时，体积元由雅可比行列式给出。要从体积分转到边界的通量，还要辨明哪一侧是外侧。

## 推广

### 沿坐标轴切片

设 $n\ge2$，$V\subset\mathbb R^n$ 开，边界在正则点附近由 $C^1$ 函数 $g=0$ 描述，$\nabla g\ne0$，且 $V$ 为 $g<0$ 的一侧。记单位外法向为 $\nu$，$P_k$ 删除第 $k$ 个坐标，记 $x=(x',t)$，$t=x_k$。假设非正则边界在 $P_k$ 下的投影为零测集。若 $f\in C^1(V)\cap C(\overline V)$，$f,\partial_k f$ 在 $V$ 绝对可积，$f\nu_k$ 在正则边界绝对可积，则
$$
\int_V\partial_k f\,dx=\int_{\partial_{\rm reg} V} f\nu_k\,dS .
$$

**Step 1**　在 $\nu_k\ne0$ 处，局部可写 $t=\varphi(x')$。切向量的 Gram 矩阵为 $I+\nabla\varphi\,\nabla\varphi^{\mathsf T}$，沿梯度方向特征值为 $1+|\nabla\varphi|^2$，其余为一，故
$$
dS=\sqrt{1+|\nabla\varphi|^2}\,dx'=\frac{dx'}{|\nu_k|},
\qquad \nu_k\,dS=\operatorname{sgn}(\nu_k)\,dx'.
$$
正连续的密度说明坐标域中的零测集与该片的面积零测集相互对应。坐标同胚又保持 Borel 可测性，故完备化后的可测集也相互对应。$\nu_k=0$ 正是该投影限制在曲面上的临界点，由[[一维 Sard 定理与临界值集|等维 Sard 定理]]在可数个坐标片中逐片应用可知，其投影为零测集。

**Step 2**　略去上述例外投影，直线与 $V$ 的交是至多可数个不交区间 $(a_j,b_j)$。每个有限右端外法向的第 $k$ 分量为正，左端为负。因此
$$
\int_{V_{x'}}\partial_kf(x',t)\,dt
=\sum_j \bigl(f(x',b_j)-f(x',a_j)\bigr).
$$
由 Fubini 定理，几乎每条线上 $f$ 与 $\partial_k f$ 均绝对可积。若某端为无穷，导数可积使函数有有限极限，函数可积迫使该极限为零，上式中相应端值取零。

**Step 3**　把 $\nu_k\ne0$ 的边界按可数个图像片逐次扣除先前各片，得到互不相交的可测片。由第一步的面积因子与非负积分的可加性，
$$
\int_{\mathbb R^{n-1}}\sum_j\big(|f(x',b_j)|+|f(x',a_j)|\big)\,dx'
=\int_{\partial_{\rm reg}V}|f\nu_k|\,dS<\infty .
$$
故可将第二步的端点和逐项积分。有限右端取正号，有限左端取负号，正好恢复 $f\nu_k$ 的面积分。

> [!note]- Remark
> 若沿几乎所有切片仅有连续性、除可数点外可导，仍可用[[49 至多可数个不可微点与微积分基本定理|可数例外点下的微积分基本定理]]，此时还须明确各有限端点取连续延拓的值，并保留导数可测可积的条件。

### 另一种处理无穷远的方法

取[[欧氏开集上的光滑单位分解|光滑截断]] $0\le\chi\le1$，在单位球上为一、半径 $2$ 的球外为零，令 $\chi_R(x)=\chi(x/R)$。先对 $\chi_Rf$ 局部化，乘积求导多出的项满足
$$
\left|\int_V f\partial_k\chi_R\right|\le \|f\|_1\|\nabla\chi\|_\infty/R\longrightarrow0.
$$
其余各项用控制收敛即可。一维时直接把开集分成至多可数个不交开区间，逐段积分并按端点方向求和。

### 用径向权重汇总每个球上的通量

设 $u$ 在 $\overline{B_R}\subset\mathbb R^n$ 的邻域内二阶连续可微，$g\in C[0,R^2]$，球心为原点。在半径 $t$ 的球面上 $x\cdot\nabla u=t\partial_\nu u$。按[[33 极坐标与球面测度|半径分层]]后逐球使用散度公式，
$$
\int_{B_R}(x\cdot\nabla u)g(\|x\|^2)\,dx
=\int_0^R t g(t^2)\left(\int_{B_t}\Delta u\,dx\right)dt .
$$
当 $\Delta u=h(\|x\|^2)$ 时，内层积分就是 $|\mathbb S^{n-1}|\int_0^t h(s^2)s^{n-1}\,ds$。若只知开球内的正则性，先在较小球上应用公式，另行核对趋近边界时的可积性。

## 可提炼出的技术和思想

把内部空腔缩到一点时，面积趋零仍可能留下通量。先用[[穿孔区域的散度定理与小球通量|小球通量]]检查法向分量的大小。若它按 $r^{1-n}$ 增长，球面的 $r^{n-1}$ 恰好抵消这个因子，符号则由空腔的法向决定。

## 注意

### 奇点恰在补面上

取 $\mathbf F=X/\|X\|^3$。一张光滑曲面与 $z=0$ 上的一块底面围成上方立体，原点在底面的相对内部，且立体在原点附近恰占上半球。去掉半径 $\varepsilon$ 的小上半球，余下底面上 $\mathbf F\cdot n=0$。内半球 $H_\varepsilon$ 的外法向指向原点，$n=-X/\varepsilon$。因挖去原点后 $\operatorname{div}\mathbf F=0$，
$$
\int_{H_\varepsilon}\mathbf F\cdot n\,dS
=-\frac{2\pi\varepsilon^2}{\varepsilon^2}=-2\pi,\qquad
\int_{\text{原曲面}}\mathbf F\cdot n\,dS=2\pi.
$$

同样对 $X/\|X\|$，挖掉半径 $\varepsilon$ 的小球时，内球面的通量量级只有 $\varepsilon^2$。又其散度 $2/\|X\|$ 在三维局部可积，故即使原点在立体内部，也不会多出点源项。

### 散度里消去的项，通量未必存在

取 $V=\{6+x^2+z^2<y<8-x^2-z^2\}$，$f\in C^1(\mathbb R)$，令
$$
\mathbf F=\left(\frac{f(x/y)}y,\frac{f(x/y)}x,z\right).
$$
记三个分量为 $P,Q,R$。在 $x\ne0$ 处散度为一。若 $f(0)=0$，第二分量 $Q$ 的连续延拓满足
$$
Q(x,y)=\frac1y\int_0^1 f'(sx/y)\,ds,\qquad
Q(0,y)=\frac{f'(0)}y .
$$
在 $x\ne0$ 处对 $f(x/y)/x$ 求 $y$ 偏导，在 $x=0$ 处对 $f'(0)/y$ 求导，统一得到
$$
Q_y=-f'(x/y)/y^2,\qquad P_x+Q_y+R_z=1.
$$
逐坐标积分，第二分量只需沿 $y$ 的切片用微积分基本定理。故外通量等于体积
$$
2\pi\int_0^1(2-2r^2)r\,dr=\pi .
$$
若 $f(0)\ne0$，先减去常数 $f(0)$。余下部分按前述计算，被减去的场 $(f(0)/y,f(0)/x,0)$ 在上下图像上分别含 $\pm f(0)/x$ 乘 $dx\,dz$。它的正负部都不可积。用 $|x|>\varepsilon$ 对称截断时，这个场的通量因关于 $x$ 为奇而为零，所得 $\pi$ 只是这套截断的主值。

### 用任意小半球检测场

设 $\mathbf F=(P,0,R)\in C^1(\mathbb R^3)$ 在每个上半球曲面上的外通量均为零。以任意 $p$ 为球心，记上半球体为 $V_r$，底盘为 $D_r$。补底面后
$$
-\int_{D_r}R\,dA=\int_{V_r}(P_x+R_z)\,dV .
$$
除以 $\pi r^2$ 令 $r\downarrow0$，右端为 $O(r)$，左端趋于 $-R(p)$，故 $R\equiv0$。再除以半球体积取极限，就有 $P_x(p)=0$。反之这两个条件也足以使任意上半球的通量为零。

## 应用和例子

例如径向场 $\mathbf F=(x,y,z)$ 在半径为 $a$ 的球面上有 $\mathbf F\cdot\mathbf n=a$，向外总通量为 $a\cdot 4\pi a^2=4\pi a^3$；另一方面 $\operatorname{div}\mathbf F\equiv 3$，乘以球体体积 $\frac43\pi a^3$ 得到同一结果。

> [!note]- Remark　区域内有奇点
> 平方反比场 $\mathbf F=X/\|X\|^3$ 在原点之外处处散度为零，却在任意以原点为心的球面上都有通量 $4\pi$（原点是奇点，不能直接对实心球套用公式）。若从大球中挖去一个以原点为心的小球，在球壳上应用散度定理即可看出：内外两个球面的通量大小相等、方向相反，恰相抵消，更一般地，若光滑闭曲面包围原点且取外法向，挖去内部的小球后同样得到通量 $4\pi$。若原点在所围区域之外，则通量为零。

![[07 数学插图/数学分析专题/数析-13-07 球壳内外两面的法向与通量.svg]]

### 非负函数的内部零点

若 $u\in C^2(B_1)$、$u\ge0$、$u(0)=0$，且 $\Delta u\le\alpha u$ 对某个常数 $\alpha>0$ 成立，则 $u\equiv0$。令 $\phi(r)$ 为 $u(r\omega)$ 在单位球面上的平均值。记单位球面面积为 $\sigma$，对半径求导并用散度定理与[[33 极坐标与球面测度|球坐标积分]]，得
$$
r^{n-1}\phi'(r)=\frac{1}{\sigma}\int_{B_r}\Delta u\,dx
\le\alpha\int_0^r s^{n-1}\phi(s)\,ds .
$$
若 $M(r)=\max_{0\le s\le r}\phi(s)$，则 $0<t\le r$ 时 $\phi'(t)\le\alpha tM(r)/n$。自零积分再取最大值得
$$
0\le M(r)\le\frac{\alpha r^2}{2n}M(r).
$$
对充分小的 $r$，必有 $M(r)=0$。由非负性和连续性，球面平均为零迫使球面上处处为零。对任一内部零点平移重复论证，零点集既开又相对闭，由连通性即得结论。与[[二阶椭圆算子的弱极值原理与比较法|边界比较]]相比，这里一个内部零点已足以确定全域。

### 在开球内先对较小的球计算

记 $B_r=\{x\in\mathbb R^3:\|x\|<r\}$。设 $u\in C^2(B_1)$，$\Delta u=\|x\|$。

**Step 1**　取 $0<r<1$，球面上 $\nu=x/r$。由散度公式，
$$
\int_{\partial B_r}\partial_\nu u\,dS
=\int_{B_r}\Delta u\,dx
=4\pi\int_0^r t^3\,dt=\pi r^4.
$$

**Step 2**　由 $x\cdot\nabla u=r\partial_\nu u$，对 $0<s<1$ 按半径分层，
$$
\int_{B_s}x\cdot\nabla u\,dx
=\int_0^s r\,dr\int_{B_r}\Delta u\,dx
=\int_0^s\pi r^5\,dr=\pi s^6/6.
$$
因而同心球截断极限为 $\pi/6$。若另有 $x\cdot\nabla u\in L^1(B_1)$，才可以直接把它当作整个开球上的有限积分。

> [!note]- Remark
> 只要求内部二阶连续可微并不够。例如 $u(x)=\|x\|^3/12+\partial_{x_3}(1/\|x-e_3\|)$ 在开球中仍满足同一方程。第一项由直接求导验证，第二项是调和函数的偏导。令 $y=x-e_3$，则
> $$
> x\cdot\nabla\left(\frac{-y_3}{\|y\|^3}\right)
> =\frac{3(y_3/\|y\|)^2-1}{\|y\|^3}+\frac{2y_3}{\|y\|^3}.
> $$
> 在 $0<r=\|y\|<1/4$、$y_3/r<-9/10$ 的小锥内，$\|x\|^2=1+2y_3+r^2<1$，且上式右边至少为
> $$
> r^{-3}\big(3(9/10)^2-1-2r\big)\ge \tfrac12 r^{-3}.
> $$
> 小锥的立体角为正，径向积分含 $\int_0^{1/4}dr/r=\infty$。加上第一项产生的有界函数也不能恢复绝对可积性。

> [[00 曲线、曲面与向量分析总览|13 · 曲线、曲面与向量分析]]　›　[[00 曲线、曲面与向量分析总览#07 · Green、Gauss 与 Stokes 公式|Green、Gauss 与 Stokes 公式]]　·　专题内顺序 **02 / 04**

---
[[Green 公式|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[Stokes 公式|下一页]]
