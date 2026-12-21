---
tags:
  - math
  - 矢量分析
  - 类型/定理
  - 细讲
顺序: 13
出处: 矢量分析.docx
原稿段: 94–103
原稿链接: "[矢量分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%9F%A2%E9%87%8F%E5%88%86%E6%9E%90.docx)"
原稿定位: ["原稿段 97"]
---

## 命题

**Stokes 公式**（设 $S$ 或 $\Sigma$ 为三维空间中分片光滑的有向曲面，边界 $L=\partial\Sigma$ 的定向与曲面法向 $\vec{n}$ 满足右手螺旋法则，$\vec{A}$ 或 $\vec{f}=(P,Q,R)$ 在包含 $\Sigma$ 的开区域上为 $C^1$）：

$$
\int_{S}(\nabla\times\vec{A})\cdot d\vec{S}=\oint_{L}\vec{A}\cdot d\vec{l},
$$

$$
\iint_{\Sigma}\operatorname{rot}\vec{f}\cdot\vec{n}\,dS=\oint_{\partial\Sigma}\vec{f}\cdot\vec{\tau}\,ds=\Gamma_{\partial\Sigma}
$$

（旋度的第二类曲面积分 $=$ 沿旋度方向的环量面密度的第一类曲面积分 $=$ 边界环量）。写成行列式与坐标形式即

$$
\iint_{\Sigma}(\nabla\times\vec{f})\cdot\vec{n}\,dS
=\iint_{\Sigma}\begin{vmatrix}
dy\wedge dz & dz\wedge dx & dx\wedge dy \\
\frac{\partial}{\partial x} & \frac{\partial}{\partial y} & \frac{\partial}{\partial z} \\
P & Q & R
\end{vmatrix}
=\oint_{\partial\Sigma} P\,dx+Q\,dy+R\,dz.
$$

**矢量积分推论 1（梯度的曲面积分）**：

$$
\int_{S} d\vec{S}\times\nabla\varphi=\oint_{L}\varphi\,d\vec{l}.
$$

**矢量积分推论 2（环路面积矢量公式）**：

$$
\int_{S} d\vec{S}=\frac{1}{2}\oint_{L}\vec{r}\times d\vec{l}, \qquad \vec{r}=x^{i}\vec{e_{i}}.
$$

> [!note]- Remark　（原稿记号说明）
> - 行列式首行中外积记为 $dy\Lambda dz$、$dz\Lambda dx$、$dx\Lambda dy$，此处统一写作标准外积楔号 $\wedge$；并且左侧 $\nabla\times f$ 补齐矢量箭头写作 $\nabla\times\vec{f}$，右端闭曲线积分明确写为 $\oint_{\partial\Sigma}$。
> - 右手螺旋定向法则：右手四指沿边界曲线 $L$ 的正向弯曲时，大拇指所指方向即为曲面 $S$ 的正法向 $\vec{n}$。

## 直观理解

- **Stokes 公式**就是弯曲曲面上的 Green 公式：无论以同一条空间闭环 $L$ 为边界张起一张多么弯曲、鼓胀的肥皂膜 $S$，旋度场 $\nabla\times\vec{A}$ 穿过该肥皂膜的总通量都严格相等，等于 $\vec{A}$ 沿边界环路 $L$ 的环量。
- **推论 2（$\int_S d\vec{S}=\frac{1}{2}\oint_L \vec{r}\times d\vec{l}$）**有鲜明的几何意义：从原点向环路 $L$ 上的一小段位移 $d\vec{l}$ 连出微小三角形，该三角形的有向面积矢量恰为 $\frac{1}{2}\vec{r}\times d\vec{l}$；环绕 $L$ 累加一周，正好合成以 $L$ 为边界的任意曲面 $S$ 的净投影面积矢量 $\int_S d\vec{S}$。若 $L$ 落在 $xy$ 平面上，取 $z$ 分量即还原出平面面积公式 $S=\frac{1}{2}\oint_L (x\,dy-y\,dx)$。

## proof

### 两条矢量积分推论

**Step 1**　（推论 1：令 $\vec{A}=\varphi\vec{c}$）　任取常矢量 $\vec{c}$，令 $\vec{A}=\varphi\vec{c}$，代入 Stokes 公式：

$$
\vec{c}\cdot\int_{S} d\vec{S}\times\nabla\varphi
=\int_{S}(\nabla\times\vec{A})\cdot d\vec{S}
=\oint_{L}\vec{A}\cdot d\vec{l}
=\vec{c}\cdot\oint_{L}\varphi\,d\vec{l}.
$$

由 $\vec{c}$ 的任意性即得 $\int_S d\vec{S}\times\nabla\varphi = \oint_L \varphi\,d\vec{l}$。

> [!note]- Remark　（Step 1 中的旋度与混合积细节）
> 因为 $\vec{c}$ 为常矢量，$\nabla\times\vec{c}=\vec{0}$，故由旋度乘积法则得 $\nabla\times(\varphi\vec{c})=\nabla\varphi\times\vec{c}$。再由混合积循环不变性：
> $$
> (\nabla\times\vec{A})\cdot d\vec{S} = (\nabla\varphi\times\vec{c})\cdot d\vec{S} = (d\vec{S}\times\nabla\varphi)\cdot\vec{c} = \vec{c}\cdot(d\vec{S}\times\nabla\varphi).
> $$

**Step 2**　（推论 2：令 $\vec{A}=\vec{r}\times\vec{c}$ 并算旋度）　任取常矢量 $\vec{c}$，令 $\vec{A}=\vec{r}\times\vec{c}$，代入 Stokes 公式左端：

$$
\int_{S}(\nabla\times\vec{A})\cdot d\vec{S}=\int_{S}\bigl[\nabla\times(\vec{r}\times\vec{c})\bigr]\cdot d\vec{S}.
$$

利用叉积旋度展开公式及常矢量导数为零：

$$
\nabla\times(\vec{r}\times\vec{c})=(\vec{c}\cdot\nabla)\vec{r}-(\nabla\cdot\vec{r})\vec{c}=-2\vec{c}.
$$

> [!note]- Remark　（验证 $(\vec{c}\cdot\nabla)\vec{r}=\vec{c}$ 与 $\nabla\cdot\vec{r}=3$）
> 在直角坐标下，第 $i$ 分量满足
> $$
> \bigl[(\vec{c}\cdot\nabla)\vec{r}\bigr]_i = c_j\frac{\partial x_i}{\partial x_j} = c_j\delta_{ij} = c_i,
> \qquad
> \nabla\cdot\vec{r} = \frac{\partial x_j}{\partial x_j} = \delta_{jj} = 3,
> $$
> 且因 $\vec{c}$ 为常数，完整公式（见[[02 矢量积的梯度与旋度展开及二阶恒等式]]）中的 $-(\vec{r}\cdot\nabla)\vec{c}+\vec{r}(\nabla\cdot\vec{c})$ 恒为零，故 $\nabla\times(\vec{r}\times\vec{c})=\vec{c}-3\vec{c}=-2\vec{c}$。

**Step 3**　（化简右端并消去常矢量 $\vec{c}$）　由 Stokes 公式与混合积循环性得：

$$
-2\int_{S}\vec{c}\cdot d\vec{S}
=\oint_{L}(\vec{r}\times\vec{c})\cdot d\vec{l}
=-\oint_{L}(\vec{r}\times d\vec{l})\cdot\vec{c}.
$$

> [!note]- Remark　（混合积负号检查）
> $(\vec{r}\times\vec{c})\cdot d\vec{l} = \vec{c}\cdot(d\vec{l}\times\vec{r}) = -\vec{c}\cdot(\vec{r}\times d\vec{l})$。两边同除以 $-2$，再利用常矢量 $\vec{c}$ 的任意性，立得 $\int_S d\vec{S}=\frac{1}{2}\oint_L \vec{r}\times d\vec{l}$。

### Stokes 公式本体（参数化拉回至平面 Green 公式）

**Step 1**　（设参数化并拉回边界线积分）　设光滑曲面 $\Sigma$ 由 $C^2$ 映射 $\vec{r}(u,v)=(x(u,v),y(u,v),z(u,v))$ 参数化，$(u,v)\in D\subset\mathbb{R}^2$，定向使 $\vec{r_u}\times\vec{r_v}$ 与 $\vec{n}$ 同向，且 $\partial D$ 的正向映为 $\partial\Sigma$ 的正向。将 $P\,dx$ 项拉回到 $\partial D$：

$$
\oint_{\partial\Sigma} P\,dx = \oint_{\partial D} P(u,v)\left(\frac{\partial x}{\partial u}\,du + \frac{\partial x}{\partial v}\,dv\right) = \oint_{\partial D} \left(P x_u\,du + P x_v\,dv\right).
$$

**Step 2**　（在参数平面 $D$ 上套用 Green 公式）　对 $(P x_u,\, P x_v)$ 应用[[01 梯度定理与平面 Green 公式|平面 Green 公式]]，并利用 $C^2$ 混合偏导对称性 $x_{uv}=x_{vu}$：

$$
\begin{aligned}
\oint_{\partial\Sigma} P\,dx
&= \iint_D \left[\frac{\partial}{\partial u}(P x_v) - \frac{\partial}{\partial v}(P x_u)\right]du\,dv \\
&= \iint_D \bigl(P_u x_v + P x_{vu} - P_v x_u - P x_{uv}\bigr)\,du\,dv \\
&= \iint_D (P_u x_v - P_v x_u)\,du\,dv.
\end{aligned}
$$

展开链式法则 $P_u = P_x x_u + P_y y_u + P_z z_u$ 与 $P_v = P_x x_v + P_y y_v + P_z z_v$，注意到 $P_x(x_u x_v - x_v x_u)=0$：

$$
\begin{aligned}
P_u x_v - P_v x_u
&= P_y(y_u x_v - y_v x_u) + P_z(z_u x_v - z_v x_u) \\
&= -P_y\frac{\partial(x,y)}{\partial(u,v)} + P_z\frac{\partial(z,x)}{\partial(u,v)}.
\end{aligned}
$$

**Step 3**　（轮换 $Q\,dy$、$R\,dz$ 并合并）　对 $Q\,dy$ 与 $R\,dz$ 循指标轮换可得同构表达式，三式相加：

$$
\begin{aligned}
\oint_{\partial\Sigma} P\,dx+Q\,dy+R\,dz
&= \iint_D \left[(R_y-Q_z)\frac{\partial(y,z)}{\partial(u,v)} + (P_z-R_x)\frac{\partial(z,x)}{\partial(u,v)} + (Q_x-P_y)\frac{\partial(x,y)}{\partial(u,v)}\right]du\,dv \\
&= \iint_\Sigma (\nabla\times\vec{f})\cdot\vec{n}\,dS.
\end{aligned}
$$

若曲面由多张坐标片拼成，逐片叠加时内部公共接缝定向相反、线积分抵消，仍得整体 Stokes 公式。

## 证明的直观思路

两条矢量推论均由原稿使用[[常矢量试探法（积分定理矢量推广）]]直接导出：分别构造 $\vec{A}=\varphi\vec{c}$ 与 $\vec{A}=\vec{r}\times\vec{c}$ 代入 Stokes 公式。Stokes 公式本体则可通过参数化把曲面 $\Sigma$ 拉回到参数平面区域 $D$，化为参数平面上的[[01 梯度定理与平面 Green 公式|平面 Green 公式]]，借助二阶混合偏导对称性消去曲率项完成（亦可对照数学分析[[Stokes 公式]]）。

## 复盘

关键的抵消发生在 $P(x_{vu}-x_{uv})=0$：参数化本身弯曲了曲面，本来会引入二阶导数（曲率信息），却因混合偏导可交换而彻底抵消。这说明 Stokes 公式的成立完全依赖拉回映射与外微分的自然交换性 $f^*(d\omega)=d(f^*\omega)$，详见[[矢量微积分与微分形式外微分的统一]]。而推论 1、2 与上一节 Gauss 定理的推论一样，共同体现了[[常矢量试探法（积分定理矢量推广）]]的统一结构：

$$
\int_S (d\vec{S}\times\nabla)\star X = \oint_L d\vec{l}\star X.
$$

## 应用和例子

**练习**

设 $S$ 为任意闭合光滑曲面（无边界，$\partial S=\varnothing$），根据 Stokes 公式与推论 2，直接推断 $\mathop{\unicode{x222F}}_S (\nabla\times\vec{A})\cdot d\vec{S}$ 与 $\mathop{\unicode{x222F}}_S d\vec{S}$ 等于什么？

> [!question]- 提示
> 用一条闭曲线 $L$ 将闭曲面 $S$ 剖分为定向一致的上、下半片 $S_1,S_2$，观察 $L$ 对两片各自充当边界时的定向关系。

> [!tip]- 答案
> 闭曲线 $L$ 对 $S_1$ 与 $S_2$ 诱导出的边界定向恰好相反，两片积分相加时环路积分完全相消，故对任意闭曲面 $S$ 恒有：
> $$
> \mathop{\unicode{x222F}}_S (\nabla\times\vec{A})\cdot d\vec{S} = 0, \qquad \mathop{\unicode{x222F}}_S d\vec{S} = \vec{0}.
> $$
> 前者亦与 Gauss 散度定理结合 $\nabla\cdot(\nabla\times\vec{A})=0$ 吻合；后者亦可由推论 $\int_V\nabla(1)\,dV=\mathop{\unicode{x222F}}_S d\vec{S}=\vec{0}$ 印证。

---
[[02 Gauss 散度定理及其矢量积分推论|上一页]]　·　[[矢量分析导读|矢量分析目录]]　·　[[04 Helmholtz 矢量场分解定理|下一页]]
