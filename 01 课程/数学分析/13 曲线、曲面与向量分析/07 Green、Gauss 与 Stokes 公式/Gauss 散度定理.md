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
专题内总数: 3
顺序: 464
原稿链接: "[数分.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%95%B0%E5%88%86.docx)"
---

## 命题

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

## 应用和例子

例如径向场 $\mathbf F=(x,y,z)$ 在半径为 $a$ 的球面上有 $\mathbf F\cdot\mathbf n=a$，向外总通量为 $a\cdot 4\pi a^2=4\pi a^3$；另一方面 $\operatorname{div}\mathbf F\equiv 3$，乘以球体体积 $\frac43\pi a^3$ 得到同一结果。

> [!note]- Remark　区域内有奇点
> 平方反比场 $\mathbf F=X/\|X\|^3$ 在原点之外处处散度为零，却在任意以原点为心的球面上都有通量 $4\pi$（原点是奇点，不能直接对实心球套用公式）。若从大球中挖去一个以原点为心的小球，在球壳上应用散度定理即可看出：内外两个球面的通量大小相等、方向相反，恰相抵消，更一般地，若光滑闭曲面包围原点且取外法向，挖去内部的小球后同样得到通量 $4\pi$。若原点在所围区域之外，则通量为零。

![[07 数学插图/数学分析专题/数析-13-07 球壳内外两面的法向与通量.svg]]

> [[00 曲线、曲面与向量分析总览|13 · 曲线、曲面与向量分析]]　›　[[00 曲线、曲面与向量分析总览#07 · Green、Gauss 与 Stokes 公式|Green、Gauss 与 Stokes 公式]]　·　专题内顺序 **02 / 03**

---
[[Green 公式|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[Stokes 公式|下一页]]
