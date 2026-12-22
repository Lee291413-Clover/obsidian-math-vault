---
tags:
- math
- 数学分析
- 类型/定理
- 细讲
出处: 数分.docx
原稿段: 468–472
理论块: 场论
理论代码: F
aliases:
- "11 Stokes 公式"
- "10 Stokes 公式"
块内顺序: 10
块内总数: 12
知识大类: "曲线、曲面与向量分析"
大类序号: 13
专题: "Green、Gauss 与 Stokes 公式"
专题序号: 7
专题内顺序: 3
专题内总数: 4
顺序: 588
原稿链接: "[数分.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%95%B0%E5%88%86.docx)"
---

## theorem

Stokes公式(3维)

$$
\iint_{\sum} \operatorname{rot}\vec{f}\cdot\vec{n}dS=\oint_{\partial\sum}\vec{f}\cdot\vec{\tau}ds=\Gamma_{\partial\sum}
$$

(旋度的第二类曲面积分=沿旋度方向的环量面密度的第一类曲面积分=边界环量)

$$
\begin{aligned}&\iint_{\sum}(\nabla\times f)\cdot\vec{n}dS=\iint_{\sum}\left|\begin{matrix}dy\Lambda dz&dz\Lambda dx&dx\Lambda dy\\\frac{\partial}{\partial x}&\frac{\partial}{\partial y}&\frac{\partial}{\partial z}\\P&Q&R\end{matrix}\right|\\&\quad =\int_{\partial\sum} P\,dx+Q\,dy+R\,dz\end{aligned}
$$

给定紧的定向分片光滑曲面 $\Sigma$，边界分片光滑，$\mathbf F$ 在附近为 $C^1$。边界方向由右手定则决定。也可以想象头朝向所选法向，沿边界行走时让曲面在左侧。

## 直观理解

左端累加曲面上各点处局部环量面密度在法向上的分量，右端则是外边界上的总环量。由此立得一个实用推论：只要两张有向曲面共享同一条定向边界，且向量场在包含两张曲面的区域内光滑，旋度通量在两张曲面上的积分值必然相等。

## proof

### 在参数平面上用 Green 公式

**Step 1**　（拉回至参数域边界）　在一张 $C^2$ 正则参数片 $\mathbf r: D\to\Sigma$ 上，定义拉回 1-形式的系数 $A,B$，将空间边界曲线积分化为参数域边界积分：

$$
A := \mathbf F(\mathbf r)\cdot\mathbf r_u, \qquad B := \mathbf F(\mathbf r)\cdot\mathbf r_v \implies \oint_{\partial\Sigma} \mathbf F\cdot d\mathbf r = \oint_{\partial D} A\,du + B\,dv.
$$

**Step 2**　（应用 Green 公式与抵消二阶项）　对参数域 $D$ 施用[[Green 公式|Green 公式]]，按乘积法则展开 $B_u - A_v$ 并利用 $C^2$ 对称性 $\mathbf r_{vu}=\mathbf r_{uv}$ 消去二阶混合偏导项：

$$
\begin{aligned}
B_u - A_v &= \bigl[(J_{\mathbf F}\mathbf r_u)\cdot\mathbf r_v + \mathbf F\cdot\mathbf r_{vu}\bigr] - \bigl[(J_{\mathbf F}\mathbf r_v)\cdot\mathbf r_u + \mathbf F\cdot\mathbf r_{uv}\bigr] \\
&= (J_{\mathbf F}\mathbf r_u)\cdot\mathbf r_v - (J_{\mathbf F}\mathbf r_v)\cdot\mathbf r_u = (\nabla\times\mathbf F)\cdot(\mathbf r_u\times\mathbf r_v).
\end{aligned}
$$

代回二重积分并识别有向面积微元 $\mathbf n\,dS = (\mathbf r_u\times\mathbf r_v)\,du\,dv$，即得单片上的 Stokes 公式：

$$
\oint_{\partial\Sigma} \mathbf F\cdot d\mathbf r = \iint_D (B_u-A_v)\,du\,dv = \iint_D (\nabla\times\mathbf F)\cdot(\mathbf r_u\times\mathbf r_v)\,du\,dv = \iint_\Sigma (\nabla\times\mathbf F)\cdot\mathbf n\,dS.
$$

> [!note]- Remark
> 以分量 $P$ 为例，其贡献为 $(P_y y_u+P_z z_u)x_v-(P_y y_v+P_z z_v)x_u$（含 $P_x$ 的项 $P_x x_u x_v - P_x x_v x_u$ 恰好抵消）。按 $P_y,P_z$ 合并同类项，分别得到 $-P_y(x_uy_v-x_vy_u)$ 与 $P_z(z_ux_v-z_vx_u)$；$Q,R$ 两分量循坐标轮换即得完整叉积内积。

**Step 3**　（分片拼接）　对分片曲面 $\Sigma=\bigcup_k\Sigma_k$ 逐片选取与既定定向相容的参数，将各片等式相加；内部公共接缝因诱导定向相反成对抵消，从而得到整张曲面的 Stokes 公式。这也顺带解释了原稿为何把三个有向投影写在三阶行列式的第一行。

## 证明的直观思路

将曲面边界上的空间曲线积分拉回二维参数平面，便可直接套用平面上的 Green 公式；剩下的全部工作，就是把参数平面上的 $B_u-A_v$ 展开重组，验证它恰好等于三维旋度与有向面积向量 $\mathbf r_u\times\mathbf r_v$ 的内积。

## 复盘

曲面取向先决定边界的正向。分片使用公式时，公共边界上的两段积分恰因方向相反而抵消。因此可以换用同一有向边界的另一张曲面，前提是向量场在所用曲面附近都满足光滑性条件。

## 补充

[[参数曲面的有向立体角与球面覆盖次数|参数曲面的有向立体角]]将球面面积元写成局部旋度，小孔边界上的方向决定每次覆盖的符号。

### 换一张曲面来算

取 $\mathbf F=(-y,x,0)$，求旋度穿过取外法向的上半单位球面的通量：将其替换为共享同一逆时针赤道边界、取向上法向的单位圆盘，由 $\nabla\times\mathbf F=(0,0,2)$ 立得通量为 $2\pi$。

采用「换面法」时必须同时核对两件事：新旧曲面的诱导边界定向完全一致，且向量场在所替换的新曲面上处处光滑无奇点。

![[07 数学插图/数学分析专题/数析-13-08 同一条定向边界上的换面法.svg]]

## 可提炼出的技术和思想

在曲面上额外补线时，相邻两块沿公共边的诱导方向必须相反。[[三角剖分的内部边界抵消]]解释为什么最后只剩原来的边界。若两块都按同一个参数方向走，补线反会被计算两次。

## 应用和例子

### 图像上的环量与投影方向

在 $z=h(x,y)$ 上，代入 $dz=h_x\,dx+h_y\,dy$，
$$
P\,dx+Q\,dy+R\,dz=(P+Rh_x)\,dx+(Q+Rh_y)\,dy .
$$
各系数都须代入 $z=h(x,y)$。取向上法向时，投影区域的外边界逆时针，内边界顺时针。只投影路径却遗漏 $R\,dz$ 会改变答案。

例如沿 $x+z=1,\ x^2+y^2+z^2=1,\ y\ge0$ 从 $(1,0,0)$ 走到 $(0,0,1)$，$y\,dx+z\,dy+x\,dz$ 变成 $(y-x)\,dx+(1-x)\,dy$。投影是 $2(x-1/2)^2+y^2=1/2$ 的上半弧。用从零到一的横轴线段补成正向边界，平面旋度为 $-2$，半椭圆面积为 $\pi/(4\sqrt2)$，补线积分为 $-1/2$。故原积分为
$$
-2\cdot\frac{\pi}{4\sqrt2}-\int_0^1(-x)\,dx
=\frac12-\frac{\pi}{2\sqrt2}.
$$

### 先看旋度沿法向是否为常数

同一向量场 $\mathbf F=(y,z,x)$ 有 $\nabla\times\mathbf F=(-1,-1,-1)$。若边界改为单位球与 $x+y+z=1$ 的交圆，取法向 $(1,1,1)/\sqrt3$，截面半径平方为 $1-1/3$，故
$$
\oint\mathbf F\cdot d\mathbf r
=-\sqrt3\,\pi(1-1/3)=-\frac{2\pi}{\sqrt3}.
$$

即使旋度不恒定，也可能在平面上简化。对 $\mathbf F=(y^2-z^2,z^2-x^2,x^2-y^2)$，旋度与 $(1,1,1)$ 的内积为 $-4(x+y+z)$。在单位立方体内截面 $x+y+z=3/2$ 上取向上法向，有向面积元为 $(1,1,1)\,dx\,dy$。投影从单位正方形去掉两个直角边长为 $1/2$ 的角，故
$$
\oint\mathbf F\cdot d\mathbf r
=-4\cdot\frac32\left(1-2\cdot\frac12\left(\frac12\right)^2\right)
=-\frac92.
$$

> [[00 曲线、曲面与向量分析总览|13 · 曲线、曲面与向量分析]]　›　[[00 曲线、曲面与向量分析总览#07 · Green、Gauss 与 Stokes 公式|Green、Gauss 与 Stokes 公式]]　·　专题内顺序 **03 / 04**

---
[[Gauss 散度定理|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[参数曲面的有向立体角与球面覆盖次数|下一页]]
