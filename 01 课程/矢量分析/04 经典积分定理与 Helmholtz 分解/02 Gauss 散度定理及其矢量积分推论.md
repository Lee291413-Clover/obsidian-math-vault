---
tags:
  - math
  - 矢量分析
  - 类型/定理
  - 细讲
顺序: 12
出处: 矢量分析.docx
原稿段: 86–92
原稿链接: "[矢量分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%9F%A2%E9%87%8F%E5%88%86%E6%9E%90.docx)"
原稿定位: ["原稿段 88", "原稿段 86、89–92"]
---

## 命题

**Gauss 散度定理**（设 $V$ 或 $\Omega$ 为三维有界区域，边界 $S=\partial\Omega$ 分片光滑并取外法向 $\vec{n}$，$d\vec{S}=\vec{n}\,dS$，矢量场 $\vec{A}$ 或 $\vec{f}=(P,Q,R)$ 在闭区域上为 $C^1$）：

$$
\int_{V}\nabla\cdot\vec{A}\,dV=\mathop{\unicode{x222F}}_{S}\vec{A}\cdot d\vec{S},
$$

$$
\iiint_{\Omega}\operatorname{div}\vec{f}\,dV=\mathop{\unicode{x222F}}_{\partial\Omega}\vec{f}\cdot\vec{n}\,dS=\Phi_{\partial\Omega}
\quad\text{（散度的体积分等于边界通量）},
$$

$$
\iiint_{\Omega}\nabla\cdot\vec{f}\,dx\,dy\,dz
=\iiint_{\Omega}\left(\frac{\partial P}{\partial x}+\frac{\partial Q}{\partial y}+\frac{\partial R}{\partial z}\right)dx\,dy\,dz
=\mathop{\unicode{x222F}}_{\partial\Omega} P\,dy\wedge dz+Q\,dz\wedge dx+R\,dx\wedge dy.
$$

**矢量积分推论 1（梯度体积分）**：

$$
\int_{V}\nabla\varphi\,dV=\mathop{\unicode{x222F}}_{S}\varphi\,d\vec{S}.
$$

**矢量积分推论 2（旋度体积分）**：

$$
\int_{V}\nabla\times\vec{B}\,dV=\mathop{\unicode{x222F}}_{S} d\vec{S}\times\vec{B}.
$$

> [!note]- Remark　（原稿记号说明）
> - 这里的外积写为 $P\,dy\Lambda dz+Q\,dz\Lambda dx+R\,dx\Lambda dy$，此处规范为标准外积楔号 $\wedge$。
> - 这里沿用物理教材简记，用 $\int_V$ 表示三重体积分、用 $\oint_S$ 表示闭曲面积分；为清晰区分闭合曲面积分与曲线积分，本页公式统一用 $\mathop{\unicode{x222F}}_S$ 表示闭曲面积分。

## 直观理解

- **Gauss 散度定理本体**将局部与整体贯通：区域内部每一处微小源头净流出的流量累加起来，必然等于穿过最外层闭曲面的总通量。
- **两条矢量推论**则把标量形式的 Gauss 定理拓展到了矢量等式：
  - 推论 1 在流体静力学中有直观的浮力解释——浸没于压强场 $p(\vec{r})$ 中的物体所受总表面压力为 $-\mathop{\unicode{x222F}}_S p\,d\vec{S}=-\int_V \nabla p\,dV$。当液体受重力作用满足 $\nabla p=\rho\vec{g}$ 时，总浮力恰好等于排开液体的重量（Archimedes 原理）。
  - 推论 2 在[[04 Helmholtz 矢量场分解定理]]的证明中起着关键作用，能把旋度的体积分直接转化为边界曲面积分。

## proof

### 两条矢量积分推论

**Step 1**　（推论 1：令 $\vec{A}=\varphi\vec{c}$）　任取常矢量 $\vec{c}$，令 $\vec{A}=\varphi\vec{c}$。代入 Gauss 散度定理：

$$
\vec{c}\cdot\int_{V}\nabla\varphi\,dV
=\int_{V}\nabla\cdot\vec{A}\,dV
=\mathop{\unicode{x222F}}_{S}\vec{A}\cdot d\vec{S}
=\vec{c}\cdot\mathop{\unicode{x222F}}_{S}\varphi\,d\vec{S}.
$$

由于 $\vec{c}$ 为任意常矢量，消去 $\vec{c}$ 即得 $\int_V\nabla\varphi\,dV=\mathop{\unicode{x222F}}_S\varphi\,d\vec{S}$。

> [!note]- Remark　（Step 1 中隐含的乘积法则）
> 因为 $\vec{c}$ 是常矢量，$\nabla\cdot\vec{c}=0$，由散度乘积法则（见[[01 微分算符分化法与一阶矢量恒等式]]）得：
> $$
> \nabla\cdot(\varphi\vec{c}) = (\nabla\varphi)\cdot\vec{c} + \varphi(\nabla\cdot\vec{c}) = \vec{c}\cdot\nabla\varphi.
> $$
> 又因常矢量可从积分号内线性提取，故 $\int_V (\vec{c}\cdot\nabla\varphi)\,dV = \vec{c}\cdot\int_V\nabla\varphi\,dV$；右端 $\mathop{\unicode{x222F}}_S (\varphi\vec{c})\cdot d\vec{S} = \vec{c}\cdot\mathop{\unicode{x222F}}_S \varphi\,d\vec{S}$。

**Step 2**　（推论 2：令 $\vec{A}=\vec{B}\times\vec{c}$）　任取常矢量 $\vec{c}$，令 $\vec{A}=\vec{B}\times\vec{c}$。代入 Gauss 散度定理：

$$
\vec{c}\cdot\int_{V}\nabla\times\vec{B}\,dV
=\int_{V}\nabla\cdot\vec{A}\,dV
=\mathop{\unicode{x222F}}_{S}\vec{A}\cdot d\vec{S}
=\vec{c}\cdot\mathop{\unicode{x222F}}_{S} d\vec{S}\times\vec{B}.
$$

由 $\vec{c}$ 的任意性即得 $\int_V\nabla\times\vec{B}\,dV=\mathop{\unicode{x222F}}_S d\vec{S}\times\vec{B}$。

> [!note]- Remark　（Step 2 中隐含的恒等式与混合积顺序）
> - 左端用到叉积散度公式（见[[02 矢量积的梯度与旋度展开及二阶恒等式]]）及 $\nabla\times\vec{c}=\vec{0}$：
>   $$
>   \nabla\cdot(\vec{B}\times\vec{c}) = \vec{c}\cdot(\nabla\times\vec{B}) - \vec{B}\cdot(\nabla\times\vec{c}) = \vec{c}\cdot(\nabla\times\vec{B}).
>   $$
> - 右端用到标量三重积循环不变性：
>   $$
>   (\vec{B}\times\vec{c})\cdot d\vec{S} = (d\vec{S}\times\vec{B})\cdot\vec{c} = \vec{c}\cdot(d\vec{S}\times\vec{B}).
>   $$
>   注意 $d\vec{S}\times\vec{B}$ 的次序不能写反，否则右端差一个负号。

### Gauss 散度定理本体

**Step 1**　（$z$ 型简单区域验证 $R$ 分量）　设 $\Omega=\{(x,y,z):(x,y)\in D,\ \phi(x,y)<z<\psi(x,y)\}$。在上下表面 $\Sigma_+$、$\Sigma_-$ 上，外法向分别满足 $n_z\,dS=+dx\,dy$ 与 $n_z\,dS=-dx\,dy$，竖直侧面上 $n_z=0$。由 Fubini 定理与一元微积分基本定理：

$$
\begin{aligned}
\iiint_\Omega \frac{\partial R}{\partial z}\,dx\,dy\,dz
&= \iint_D \left(\int_{\phi(x,y)}^{\psi(x,y)} \frac{\partial R}{\partial z}\,dz\right)dx\,dy \\
&= \iint_D \Bigl[R\bigl(x,y,\psi(x,y)\bigr) - R\bigl(x,y,\phi(x,y)\bigr)\Bigr]dx\,dy \\
&= \iint_{\Sigma_+} R\,n_z\,dS + \iint_{\Sigma_-} R\,n_z\,dS
= \mathop{\unicode{x222F}}_{\partial\Omega} R\,n_z\,dS.
\end{aligned}
$$

**Step 2**　（轮换坐标并合并）　若 $\Omega$ 同时为 $x$ 型与 $y$ 型简单区域，同理可得

$$
\iiint_\Omega \frac{\partial P}{\partial x}\,dV = \mathop{\unicode{x222F}}_{\partial\Omega} P\,n_x\,dS,
\qquad
\iiint_\Omega \frac{\partial Q}{\partial y}\,dV = \mathop{\unicode{x222F}}_{\partial\Omega} Q\,n_y\,dS.
$$

三式相加，得到

$$
\iiint_\Omega \nabla\cdot\vec{f}\,dV = \mathop{\unicode{x222F}}_{\partial\Omega} (P n_x + Q n_y + R n_z)\,dS = \mathop{\unicode{x222F}}_{\partial\Omega} \vec{f}\cdot\vec{n}\,dS.
$$

**Step 3**　（一般区域的剖分与抵消）　若 $\Omega$ 可剖分为有限个简单块 $\Omega_k$，逐块应用上式后求和，相邻两块在公共内界面上的外法向严格相反，通量逐点抵消，仅留下外部与内腔的真实边界 $\partial\Omega$ 上的总通量。

## 证明的直观思路

散度定理本体可先在简单区域上按三个坐标分量分别化为一元微积分基本定理，再对一般区域剖分并消去公共面（亦见数学分析[[Gauss 散度定理]]）。两条矢量推论则采用极为精炼的[[常矢量试探法（积分定理矢量推广）]]：引入任意常矢量 $\vec{c}$，分别构造辅助场 $\vec{A}=\varphi\vec{c}$ 与 $\vec{A}=\vec{B}\times\vec{c}$ 代入标量散度定理，利用乘积微分法则与混合积循环性把常矢量 $\vec{c}$ 提到积分号外，再由 $\vec{c}$ 的任意性消去 $\vec{c}$。

## 复盘

将本页三条公式并排观察，会发现它们共享同一个算符替换模式：

$$
\int_V (\nabla \star X)\,dV = \mathop{\unicode{x222F}}_S (d\vec{S} \star X), \qquad \star \in \{\text{数乘},\ \cdot,\ \times\}.
$$

这并非巧合，而是欧氏空间常基矢下线性对偶的直接结果——借助[[常矢量试探法（积分定理矢量推广）]]，任意矢量积分恒等式都可以降维成标量积分定理来证明；而当 $\vec{c}$ 依次取三个标准基矢 $\vec{e_1},\vec{e_2},\vec{e_3}$ 时，本质上就是对每个笛卡尔分量分别应用散度定理。

## 应用和例子

**练习**

利用 Gauss 散度定理计算三维有界区域 $V$ 的体积与边界曲面积分的关系，证明 $\operatorname{Vol}(V)=\frac{1}{3}\mathop{\unicode{x222F}}_S \vec{r}\cdot d\vec{S}$，其中 $\vec{r}=(x,y,z)$。

> [!question]- 提示
> 取 $\vec{A}=\vec{r}$，计算 $\nabla\cdot\vec{r}$。

> [!tip]- 答案
> 因为 $\nabla\cdot\vec{r}=\frac{\partial x}{\partial x}+\frac{\partial y}{\partial y}+\frac{\partial z}{\partial z}=3$，由 Gauss 散度定理得
> $$
> 3\operatorname{Vol}(V) = \int_V \nabla\cdot\vec{r}\,dV = \mathop{\unicode{x222F}}_S \vec{r}\cdot d\vec{S},
> $$
> 两边同除以 $3$ 即证。

---
[[01 梯度定理与平面 Green 公式|上一页]]　·　[[矢量分析导读|矢量分析目录]]　·　[[03 Stokes 公式与面积环路推论|下一页]]
