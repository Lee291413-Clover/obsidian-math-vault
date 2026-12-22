---
tags:
- math
- 数学分析
- 类型/定理
- 细讲
出处: 数分.docx
原稿段: 458–463
理论块: 场论
理论代码: F
aliases:
- "09 Green 公式"
- "08 Green 公式"
块内顺序: 8
块内总数: 12
知识大类: "曲线、曲面与向量分析"
大类序号: 13
专题: "Green、Gauss 与 Stokes 公式"
专题序号: 7
专题内顺序: 1
专题内总数: 4
顺序: 586
原稿链接: "[数分.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%95%B0%E5%88%86.docx)"
---

## theorem

Green公式(2维) $\vec{f}=(P,Q)$ , $\operatorname{rot}\vec{f}=\nabla\times\vec{f}=\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}$

$\iint_{D} \operatorname{rot}\vec{f}\cdot\vec{n}dS=$ $\oint_{\partial D}\vec{f}\cdot\vec{\tau}ds=\Gamma_{\partial D}$

(旋度的第二类曲面积分=沿旋度方向的环量面密度的第一类曲面积分=边界环量)

$$
\iint_{D}(\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y})dx\,dy=\oint_{\partial D} P\,dx+Q\,dy
$$

设 $D$ 为有界平面区域，边界由有限条分片光滑简单闭曲线组成，$P,Q$ 在 $\overline D$ 附近为 $C^1$。按行走时区域在左的方向绕边界，外圈逆时针，内圈顺时针。

## 直观理解

左端的二重积分把区域内每一点的[[旋度与环量面密度|环量面密度]]累加起来：将区域剖分为细小网格后，相邻小块的公共边被反向各走一次，环量成对抵消，最终只剩下最外层边界上的环量。

![[07 数学插图/数学分析专题/数析-13-06 公共边相消后留下内外两圈.svg]]

## proof

### 先算能逐条切片的区域

**Step 1**　（$y$ 型区域算 $P\,dx$）　设 $D=\{(x,y): a<x<b,\ \phi(x)<y<\psi(x)\}$。按正向定向，下边界从左向右、上边界从右向左，竖直侧边上 $dx=0$；由微积分基本定理得：

$$
\begin{aligned}
\oint_{\partial D} P\,dx &= \int_a^b \bigl[P(x,\phi(x)) - P(x,\psi(x))\bigr]\,dx \\
&= -\int_a^b \left(\int_{\phi(x)}^{\psi(x)} P_y(x,y)\,dy\right)dx = -\iint_D P_y\,dx\,dy.
\end{aligned}
$$

**Step 2**　（$x$ 型区域算 $Q\,dy$ 并相加）　设 $D=\{(x,y): c<y<d,\ \alpha(y)<x<\beta(y)\}$。正向定向下右边界向上、左边界向下，水平侧边上 $dy=0$，同理得：

$$
\oint_{\partial D} Q\,dy = \int_c^d \bigl[Q(\beta(y),y) - Q(\alpha(y),y)\bigr]\,dy = \iint_D Q_x\,dx\,dy.
$$

若 $D$ 同时为 $x$ 型与 $y$ 型，两式相加立得 Green 公式：

$$
\oint_{\partial D} P\,dx + Q\,dy = \iint_D (Q_x - P_y)\,dx\,dy.
$$

**Step 3**　（剖分与一般区域）　对可剖分为有限个简单区域 $D=\bigcup_k D_k$ 的图形，逐块相加时内部公共边被反向各走一次而抵消，只余外边界 $\partial D$。至于一般光滑边界区域，可在边界附近将边界局部表为图像，再借[[00 紧耗尽与单位分拆|单位分拆]]归约到局部计算。

## 证明的直观思路

$P\,dx$ 只响应水平方向的位移，把上下边界上对应同一横坐标的两段配对，恰好凑出 $P$ 沿竖直方向的增量；$Q\,dy$ 同理。由此两次套用一元微积分基本定理，便直接导出了两个交叉偏导数。

## 复盘

为何被积式恰好是 $Q_x-P_y$？因为正向绕行时下边界从左向右、上边界从右向左，积分 $\int P\,dx$ 对应「下减上」，从而带出负号 $-P_y$；而右边界从下向上、左边界从上向下，积分 $\int Q\,dy$ 对应「右减左」，从而带出正号 $+Q_x$。若反转定向，两个符号同步反号。

**应用示例。** 若想用边界曲线积分求面积，只需选定满足 $Q_x-P_y=1$ 的向量场，例如取 $P=-y/2$、$Q=x/2$。代入椭圆参数方程 $(a\cos t,b\sin t)$，立得面积为 $\frac12\int_0^{2\pi}ab\,dt=\pi ab$。

## 补充

将同一条曲线的纵坐标理解成导数，面积积分就变成了[[以斜率为参数的隐式微分方程|由斜率恢复函数的参数积分]]。

## 可提炼出的技术和思想

若要选择区域使环量最大，先由 Green 公式转成面积积分，再用[[格运算与正部截断|正部截断]]估计上界。要使上界可达，正值区域的拓扑形状还要与题目允许的闭曲线数目、方向相符。

## 应用和例子

### 已知 Laplace 算子时的径向积分

若 $u\in C^2(\overline{B_1})$，$B_r$ 为原点为心的平面圆盘，取 $P=-u_y,\ Q=u_x$，得到 $\int_{\partial B_r}\partial_\nu u\,ds=\int_{B_r}\Delta u\,dA$，其中 $\nu$ 为外单位法向。由 $xu_x+yu_y=r\partial_\nu u$ 再按半径分层，得
$$
\begin{aligned}
\int_{B_1} (xu_x+yu_y)\,dA
&=\int_0^1r\left(\int_{B_r}\Delta u\,dA\right)dr\\
&=\tfrac12\int_{B_1}(1-x^2-y^2)\Delta u\,dA.
\end{aligned}
$$
若 $\Delta u=e^{-x^2-y^2}$，则右边为 $\frac\pi2\int_0^1(1-s)e^{-s}\,ds=\pi/(2e)$。同一通量等式也解释了[[12 调和函数的平均值性质与强极值原理|调和函数的圆周平均]]为何不随半径改变。

### 怎样选闭曲线使环量最大

正向简单闭曲线所围区域为 $D$。记 $g=Q_x-P_y$，总有 $\iint_Dg\le\iint_{\mathbb R^2}g_+$，其中 $g_+=\max(g,0)$。等号要求除零测集外包含正值区并避开负值区。若正值区本身就有一条合乎要求的边界，便找到了极值。

例如 $P=y^3-y,\ Q=-2x^3$，则 $g=1-6x^2-3y^2$，正值区是椭圆内部。令 $u=\sqrt6x,\ v=\sqrt3y$，最大值为
$$
\frac{2\pi}{\sqrt{18}}\int_0^1(1-r^2)r\,dr=\frac{\pi}{6\sqrt2}.
$$
若正值区有几个分离的分支，单条简单闭曲线未必能实现这个上界。

### 只对真正出现的分量求导

正向边界上 $\mathbf n\,ds=(dy,-dx)$，所以 $\int_{\partial D}(f,g)\cdot\mathbf n\,ds=\int_D(f_x+g_y)\,dA$。常向量场的总通量为零。逐条切片的证明也说明，对可分成有限个简单区域的 $D$，$P,Q$ 连续到边界，且 $P_y,Q_x$ 连续到边界就够了。

在菱形 $|x|+|y|\le1$ 上取 $P=x^2-|x|y,\ Q=2x|y|+y^2$，只需 $P_y=-|x|$ 和 $Q_x=2|y|$，故环量为 $3\int_D|x|\,dA=12\int_0^1 x(1-x)\,dx=2$。若只走从 $(0,1)$ 经 $(-1,0),(0,-1)$ 到 $(1,0)$ 的三条边，要减去末边的
$$
\int_1^0(P(x,1-x)-Q(x,1-x))\,dx
=\int_1^0(3x^2-x-1)\,dx=\tfrac12.
$$
即使沿空间曲线 $z=(4/\pi)\arctan(x+y)$，再加 $(3-x-y+e^{-z^2})\,dz$，结果仍为 $3/2$。因为 $x+y=\tan(\pi z/4)$，这项仅依赖 $z$，沿路两端的 $z$ 都为一。此处无需假定系数为偶函数。

### 可积性允许挖去一个边界点

在 $0\le x\le\pi,\ 0\le y\le\sin x$ 上取 $r=\sqrt{x^2+y^2}$，$P=r,\ Q=y(xy+\ln(x+r))$。原点处按连续性补零，因为 $r\le x+r\le2r$，$r|\ln r|\to0$。在 $x>0$ 时 $Q_x-P_y=y^2+y/r-y/r=y^2$。

先取 $x\ge\varepsilon$，新增竖边长至多 $\varepsilon$，两条删去的边弧长也都是 $O(\varepsilon)$，而场有界。所以取极限可得环量 $\frac13\int_0^\pi\sin^3x\,dx=4/9$。对更一般的截面条件，可参看[[Gauss 散度定理|沿坐标轴切片的散度公式]]。

### 用过结点的直线参数化曲线

设 $a>0$，考察 $x^3+y^3=3axy$。过原点作 $y=tx$，约去已知的二重交点，得到
$$
x=\frac{3at}{1+t^3},\qquad y=\frac{3at^2}{1+t^3}.
$$
$t>0$ 时曲线从原点出发又回到原点，各射线只遇到一个非零点，因而构成第一象限的简单环。由 $x\,dy-y\,dx=x^2dt$，环面积为
$$
\tfrac12\int_0^\infty\frac{9a^2t^2}{(1+t^3)^2}\,dt=\frac{3a^2}2.
$$
同一参数也能确定渐近线。只有 $t\to-1$ 时坐标可能无界，而此时 $x+y=3at/(1-t+t^2)\to-a$，所以渐近线为 $x+y=-a$。

> [[00 曲线、曲面与向量分析总览|13 · 曲线、曲面与向量分析]]　›　[[00 曲线、曲面与向量分析总览#07 · Green、Gauss 与 Stokes 公式|Green、Gauss 与 Stokes 公式]]　·　专题内顺序 **01 / 04**

---
[[数学分析导读|数学分析导读]]　·　[[Gauss 散度定理|下一页]]
