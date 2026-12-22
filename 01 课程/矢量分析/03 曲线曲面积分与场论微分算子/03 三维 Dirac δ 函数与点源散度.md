---
tags:
  - math
  - 矢量分析
  - 类型/定义
  - 细讲
顺序: 10
出处: 矢量分析.docx
原稿段: 73–76
原稿链接: "[矢量分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%9F%A2%E9%87%8F%E5%88%86%E6%9E%90.docx)"
原稿定位: ["原稿段 76", "原稿段 74"]
---

## 命题

**三维 Dirac $\delta$ 函数**：

$$
\delta(\vec{r})=\begin{cases} +\infty, & \vec{r}=\vec{0},\\ 0, & \vec{r}\ne\vec{0}, \end{cases}
\qquad
\int_{V}\delta(\vec{r})\,dV=\begin{cases} 1, & \vec{0}\in V,\\ 0, & \vec{0}\notin V. \end{cases}
$$

**点源散度与 Poisson 基本解恒等式**：

$$
\delta(\vec{r}):=\frac{1}{4\pi}\nabla\cdot\frac{\vec{r}}{r^{3}}=-\frac{1}{4\pi}\nabla^{2}\frac{1}{r}.
$$

**截断性（筛选性）**：

$$
\int_{V}\varphi(\vec{r})\delta(\vec{r}-\vec{r'})\,dV=\begin{cases} \varphi(\vec{r'}), & \vec{r'}\in V,\\ 0, & \vec{r'}\notin V. \end{cases}
$$

> [!note]- Remark　（原稿笔误与广义函数说明）
> - 这里写作 $\delta(r-\vec{r'})$，漏写了前一个位置矢量 $r$ 上的箭头，应为 $\delta(\vec{r}-\vec{r'})$。
> - 用分段函数描述 $\delta(\vec{r})$ 属于物理直观记法；在严格数学中，不存在逐点取 $0$ 仅在单点取 $+\infty$ 却积分为 $1$ 的普通函数（单点集 Lebesgue 测度为零）。$\delta(\vec{r})$ 是在**分布（广义函数）意义**下定义的线性泛函，由它对全体光滑紧支检验函数 $\varphi\in C_c^\infty(\mathbb{R}^3)$ 的筛选作用 $\langle\delta,\varphi\rangle=\varphi(\vec{0})$ 唯一确定；等式 $\nabla^2\left(\frac{1}{r}\right)=-4\pi\delta(\vec{r})$ 同样在分布意义下成立。
> - 若 $\vec{r'}$ 恰好落在区域边界 $\partial V$ 上，积分结果依赖边界的立体角（光滑边界上为 $\frac{1}{2}\varphi(\vec{r'})$），故筛选公式中的「$\vec{r'}\in V$」与「$\vec{r'}\notin V$」分别指 $\vec{r'}$ 在 $V$ 的内部与外部。

## 直观理解

把全部单位电荷 $q=1$ 压缩到原点处的几何点上，空间中单位体积的电荷密度在原点以外处处为零，而任意包含原点的区域的积分总电荷恒为 $1$——这正是三维 $\delta(\vec{r})$ 的物理原型。

与此同时，该点电荷激发的静电场 $\vec{E}=\frac{1}{4\pi}\frac{\vec{r}}{r^3}$ 与电势 $\Phi=\frac{1}{4\pi r}$ 在原点外处处无源（$\nabla\cdot\vec{E}=0$），但穿过任何包围原点的闭合球面的总通量却顽固地保持为 $1$。将这股集中在原点的奇异通量密度吸收进散度中，就得到了 $\nabla\cdot\left(\frac{\vec{r}}{r^3}\right)=4\pi\delta(\vec{r})$。

恒等式 $-\frac{1}{4\pi}\nabla^2\left(\frac{1}{|\vec{r}-\vec{r'}|}\right)=\delta(\vec{r}-\vec{r'})$ 表明：函数 $G(\vec{r},\vec{r'})=\frac{1}{4\pi|\vec{r}-\vec{r'}|}$ 正是三维负 Laplace 算子 $-\nabla^2$ 的**基本解（自由空间 Green 函数）**。借助[[线性叠加原理]]，它把求解三维 Poisson 方程 $-\nabla^2 u=\rho$ 转化为一次卷积积分 $u(\vec{r})=\frac{1}{4\pi}\int \frac{\rho(\vec{r'})}{|\vec{r}-\vec{r'}|}\,dV'$，同时也是[[04 Helmholtz 矢量场分解定理]]中把任意矢量场写成标量势与矢量势的唯一钥匙。

## proof

### 点源散度与分布意义下的 $-\frac{1}{4\pi}\nabla^2\frac{1}{r}=\delta(\vec{r})$

**Step 1**　（$r>0$ 处的经典微分计算）　记 $r=\sqrt{x_1^2+x_2^2+x_3^2}$，则 $\frac{\partial r}{\partial x_i}=\frac{x_i}{r}$。对 $r>0$ 计算梯度与散度：

$$
\nabla\left(\frac{1}{r}\right) = \vec{e_i}\frac{\partial}{\partial x_i}(r^{-1}) = -\frac{x_i\vec{e_i}}{r^3} = -\frac{\vec{r}}{r^3},
$$

$$
\nabla\cdot\left(\frac{\vec{r}}{r^3}\right) = \frac{\partial}{\partial x_i}\left(\frac{x_i}{r^3}\right) = \frac{\delta_{ii}}{r^3} + x_i\left(-3r^{-4}\frac{x_i}{r}\right) = \frac{3}{r^3} - \frac{3r^2}{r^5} = 0.
$$

从而对一切 $r>0$，有 $\nabla^2\left(\frac{1}{r}\right) = \nabla\cdot\nabla\left(\frac{1}{r}\right) = -\nabla\cdot\left(\frac{\vec{r}}{r^3}\right) = 0$。

**Step 2**　（包围原点的球面通量）　设 $B_\varepsilon=\{\vec{r}:|\vec{r}|\le\varepsilon\}$，$S_\varepsilon=\partial B_\varepsilon$ 的外法向为 $\vec{n}=\frac{\vec{r}}{\varepsilon}$。在 $S_\varepsilon$ 上计算通量：

$$
\mathop{\unicode{x222F}}_{S_\varepsilon}\frac{\vec{r}}{r^3}\cdot\vec{n}\,dS
= \mathop{\unicode{x222F}}_{S_\varepsilon}\frac{\vec{r}}{\varepsilon^3}\cdot\frac{\vec{r}}{\varepsilon}\,dS
= \frac{1}{\varepsilon^2}\mathop{\unicode{x222F}}_{S_\varepsilon} dS
= \frac{1}{\varepsilon^2}\cdot 4\pi\varepsilon^2 = 4\pi.
$$

对任意包含原点于内部的有界区域 $V$，取足够小的 $\varepsilon$ 使 $B_\varepsilon\subset V$。在无奇点区域 $V\setminus B_\varepsilon$ 上由 [[02 Gauss 散度定理及其矢量积分推论|Gauss 散度定理]]，因内部散度恒为零，内外边界通量抵消，故

$$
\mathop{\unicode{x222F}}_{\partial V}\frac{\vec{r}}{r^3}\cdot\vec{n}\,dS = \mathop{\unicode{x222F}}_{S_\varepsilon}\frac{\vec{r}}{r^3}\cdot\vec{n}\,dS = 4\pi.
$$

若 $\vec{0}\notin\overline{V}$，则整个 $V$ 内无奇点，直接由 Gauss 定理得通量为 $0$。

**Step 3**　（分布意义下验证 $\langle\nabla^2(1/r),\varphi\rangle=-4\pi\varphi(\vec{0})$）　任取光滑紧支函数 $\varphi\in C_c^\infty(\mathbb{R}^3)$，按分布导数定义并借控制收敛（$1/r$ 在三维原点附近局部可积，因为 $\int_{B_1}\frac{1}{r}\,r^2\sin\theta\,dr\,d\theta\,d\varphi < \infty$）：

$$
\left\langle\nabla^2\left(\frac{1}{r}\right),\,\varphi\right\rangle
= \int_{\mathbb{R}^3}\frac{1}{r}\nabla^2\varphi\,dV
= \lim_{\varepsilon\to 0^+}\int_{\mathbb{R}^3\setminus B_\varepsilon}\frac{1}{r}\nabla^2\varphi\,dV.
$$

在 $\mathbb{R}^3\setminus B_\varepsilon$ 上，$\nabla^2(1/r)=0$ 且 $\varphi$ 在无穷远处为零，利用恒等式 $\frac{1}{r}\nabla^2\varphi - \varphi\nabla^2\left(\frac{1}{r}\right)=\nabla\cdot\left(\frac{1}{r}\nabla\varphi - \varphi\nabla\frac{1}{r}\right)$ 及 Gauss 定理（注意区域 $\mathbb{R}^3\setminus B_\varepsilon$ 在 $S_\varepsilon$ 上的外法向指向原点，为 $-\vec{n}=-\hat{e_r}$）：

$$
\begin{aligned}
\int_{\mathbb{R}^3\setminus B_\varepsilon}\frac{1}{r}\nabla^2\varphi\,dV
&= -\mathop{\unicode{x222F}}_{S_\varepsilon}\left(\frac{1}{r}\frac{\partial\varphi}{\partial r} - \varphi\frac{\partial}{\partial r}\left(\frac{1}{r}\right)\right)dS \\
&= -\frac{1}{\varepsilon}\mathop{\unicode{x222F}}_{S_\varepsilon}\frac{\partial\varphi}{\partial r}\,dS - \frac{1}{\varepsilon^2}\mathop{\unicode{x222F}}_{S_\varepsilon}\varphi\,dS.
\end{aligned}
$$

由于 $\varphi\in C_c^\infty$，$\left|\frac{\partial\varphi}{\partial r}\right|\le M$，第一项受控于 $\frac{1}{\varepsilon}\cdot M\cdot 4\pi\varepsilon^2 = 4\pi M\varepsilon\to 0$；第二项由连续性及平均定理收敛于 $-4\pi\varphi(\vec{0})$：

$$
\left\langle\nabla^2\left(\frac{1}{r}\right),\,\varphi\right\rangle = -4\pi\varphi(\vec{0}) = -4\pi\langle\delta,\,\varphi\rangle.
$$

因此，在分布意义下严格成立

$$
\delta(\vec{r}) = \frac{1}{4\pi}\nabla\cdot\frac{\vec{r}}{r^3} = -\frac{1}{4\pi}\nabla^2\frac{1}{r}.
$$

## 证明的直观思路

直接在 $r=0$ 处求导会遭遇奇性，因此采用「挖去半径 $\varepsilon$ 的小球 $B_\varepsilon$、在无奇点区域做经典微分与分部积分（Gauss 散度定理）、再令 $\varepsilon\to 0^+$」的正则化策略：先在 $r>0$ 算清 $\nabla(1/r)=-\vec{r}/r^3$ 与 $\nabla\cdot(\vec{r}/r^3)=0$，再对任意检验函数 $\varphi\in C_c^\infty(\mathbb{R}^3)$ 在 $\mathbb{R}^3\setminus B_\varepsilon$ 上使用 Green 第二恒等式，令 $\varepsilon\to 0^+$ 时小球面上的法向导数积分恰好筛出 $-4\pi\varphi(\vec{0})$。

## 复盘

这一论证中起决定作用的是**挖球正则化**与**微分转移**（参见[[微分转移至积分核]]）：无法直接对奇异函数求二阶导，就借助分部积分把导数移到光滑检验函数上，再用极限提取边界上残余的奇异贡献。同样的现象在数学分析[[Gauss 散度定理]]的奇点警告中已有伏笔，这里则通过分布理论把它变成了可精确计算的恒等式。

## 补充

[[负 Laplace 算子的基本解与 Green 表示公式|任意维的点源势]]从小球上的单位通量推导核的归一化，并说明为何卷积求二阶导数时要把导数移到源函数上。

## 应用和例子

**练习**

在二维平面中，径向无源场为 $\frac{\vec{\rho}}{\rho^2}$（其中 $\rho=\sqrt{x^2+y^2}$），对应对数势 $\ln\rho$。仿照上述步骤，求出二维分布等式 $\nabla^2(\ln\rho)=c\,\delta(\vec{\rho})$ 中的常数 $c$。

> [!question]- 提示
> 先算 $\rho>0$ 处的 $\nabla(\ln\rho)$，再算半径 $\varepsilon$ 的圆周上 $\oint_{C_\varepsilon}\frac{\vec{\rho}}{\rho^2}\cdot\vec{n}\,ds$ 的通量。

> [!tip]- 答案
> 对 $\rho>0$ 有 $\nabla(\ln\rho)=\frac{\vec{\rho}}{\rho^2}$ 且 $\nabla^2(\ln\rho)=0$。半径 $\varepsilon$ 的圆周上法向导数为 $\frac{\partial}{\partial\rho}(\ln\rho)=\frac{1}{\varepsilon}$，圆周长为 $2\pi\varepsilon$，故通量恒为 $2\pi$，从而 $\nabla^2(\ln\rho)=2\pi\delta(\vec{\rho})$，即 $c=2\pi$。

---
[[02 梯度、散度、旋度与方向导数|上一页]]　·　[[矢量分析导读|矢量分析目录]]　·　[[01 梯度定理与平面 Green 公式|下一页]]
