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
专题内总数: 3
顺序: 436
原稿链接: "[数分.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%95%B0%E5%88%86.docx)"
---

## 命题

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

> [[00 曲线、曲面与向量分析总览|13 · 曲线、曲面与向量分析]]　›　[[00 曲线、曲面与向量分析总览#07 · Green、Gauss 与 Stokes 公式|Green、Gauss 与 Stokes 公式]]　·　专题内顺序 **01 / 03**

---
[[数学分析导读|数学分析导读]]　·　[[Gauss 散度定理|下一页]]
