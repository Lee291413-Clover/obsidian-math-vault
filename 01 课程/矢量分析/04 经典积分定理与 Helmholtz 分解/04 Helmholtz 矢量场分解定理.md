---
tags:
  - math
  - 矢量分析
  - 类型/定理
  - 细讲
顺序: 14
出处: 矢量分析.docx
原稿段: 105–109
原稿链接: "[矢量分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%9F%A2%E9%87%8F%E5%88%86%E6%9E%90.docx)"
原稿定位: ["原稿段 108"]
---

## 命题

**Helmholtz 定理**：设三维矢量场 $\vec{F}(\vec{R})$ 在全空间 $\mathbb{R}^3$ 上连续可微（且在无穷远处以足够快的速率衰减，使得下列积分收敛且无穷远边界项消失），则 $\vec{F}(\vec{R})$ 可分解为一个无散旋度场与一个无旋梯度场之和：

$$
\vec{F}(\vec{R})=\nabla\times\vec{A}(\vec{R})-\nabla\varphi(\vec{R}),
$$

其中矢量势 $\vec{A}(\vec{R})$ 与标量势 $\varphi(\vec{R})$ 分别为

$$
\vec{A}(\vec{R})=\frac{1}{4\pi}\int_{V'}\frac{\nabla'\times\vec{F}(\vec{R'})}{|\vec{R}-\vec{R'}|}\,dV',
\qquad
\varphi(\vec{R})=\frac{1}{4\pi}\int_{V'}\frac{\nabla'\cdot\vec{F}(\vec{R'})}{|\vec{R}-\vec{R'}|}\,dV'.
$$

## 直观理解

在物理学（尤其是电磁学与流体力学）中，Helmholtz 定理回答了一个根本问题：**确定一个三维矢量场，究竟需要知道它的哪些局部信息？**

答案极其简洁：只要知道它在空间各处的**散度（源密度 $\nabla\cdot\vec{F}$）**、**旋度（涡旋密度 $\nabla\times\vec{F}$）**以及**无穷远处的边界行为**，整个矢量场就被唯一锁死，而且可以干净地拆成两块互不干扰的成分：
- **纵场（无旋场）** $\vec{F}_\parallel=-\nabla\varphi$：完全由散度源决定（$\nabla\times\vec{F}_\parallel=\vec{0}$，$\nabla\cdot\vec{F}_\parallel=\nabla\cdot\vec{F}$），形如静电场；
- **横场（无散场）** $\vec{F}_\perp=\nabla\times\vec{A}$：完全由旋度涡旋决定（$\nabla\cdot\vec{F}_\perp=0$，$\nabla\times\vec{F}_\perp=\nabla\times\vec{F}$），形如静磁场。

从算子结构上看，Helmholtz 分解相当于三维矢量场空间上的正交分解：标量势 $\varphi$ 的核函数 $\frac{1}{4\pi|\vec{R}-\vec{R'}|}$ 正是 $-\nabla^2$ 的基本解（见[[03 三维 Dirac δ 函数与点源散度]]）。一旦把 $\vec{F}$ 写成 $-\nabla^2\vec{W}$，再借二阶恒等式 $-\nabla^2\vec{W}=-\nabla(\nabla\cdot\vec{W})+\nabla\times(\nabla\times\vec{W})$，便自然拆出了梯度部与旋度部。它也是电磁学 Maxwell 方程组（在静态情形下直接解耦为电势 Poisson 方程与磁矢势 Poisson 方程）以及流体力学不可压缩分解的数学根基。

## proof

**Step 1**　（有界区域 $V'$ 上的分解恒等式）　对包含场点 $\vec{R}$ 的区域 $V'$，展开 $\vec{F}(\vec{R})$ 得到含两项体积分余项的分解式：

$$
\vec{F}(\vec{R})
=-\nabla\varphi(\vec{R})+\nabla\times\vec{A}(\vec{R})
+\frac{1}{4\pi}\nabla\left[\int_{V'}\nabla'\cdot\frac{\vec{F}(\vec{R'})}{|\vec{R}-\vec{R'}|}\,dV'\right]
-\frac{1}{4\pi}\nabla\times\left[\int_{V'}\nabla'\times\frac{\vec{F}(\vec{R'})}{|\vec{R}-\vec{R'}|}\,dV'\right].
$$

**Step 2**　（无穷远边界项消失）　当 $V'$ 扩张至全空间（$R'\to\infty$）时，最后两个体积分可由 Gauss 散度定理及其旋度推论改写为闭曲面积分；在无穷远衰减条件下，这两个曲面积分趋于 $0$，从而得到 $\vec{F}(\vec{R})=\nabla\times\vec{A}(\vec{R})-\nabla\varphi(\vec{R})$。

> [!note]- Remark　（衰减条件的精确表述与唯一性）
> - 从 $\vec{F}(\vec{R})$ 推出四项恒等式的具体计算见下文。
> - 令 $V'$ 为半径 $R'$ 的大球、$S'=\partial V'$ 为其球面。面积元增长量级为 $O(R'^2)$，而 $\nabla\frac{1}{|\vec{R}-\vec{R'}|}=O(R'^{-2})$，因此曲面积分项趋于零只需 $|\vec{F}(\vec{R'})|\to 0$（当 $R'\to\infty$）；若同时要求体势积分 $\varphi(\vec{R})$ 与 $\vec{A}(\vec{R})$ 绝对收敛，充分条件为 $|\vec{F}(\vec{R'})|=O(R'^{-1-\varepsilon})$ 且 $|\nabla'\cdot\vec{F}|,|\nabla'\times\vec{F}|=O(R'^{-2-\varepsilon})$（$\varepsilon>0$）。
> - 若另一场 $\vec{G}$ 在全空间满足 $\nabla\cdot\vec{G}=\nabla\cdot\vec{F}$、$\nabla\times\vec{G}=\nabla\times\vec{F}$ 且无穷远处趋于零，则差场 $\vec{H}=\vec{F}-\vec{G}$ 同时无散无旋，故 $\vec{H}=-\nabla\psi$ 且 $\nabla^2\psi=0$；由调和函数 Liouville 定理及无穷远衰减即得 $\vec{H}\equiv\vec{0}$，分解与矢量场均唯一。

### 从 Dirac δ 函数到四项分解式及边界曲面转化

**Step 1**　（借助 Dirac δ 函数化为负 Laplacian）　记 $\nabla$ 对 $\vec{R}$ 求导、$\nabla'$ 对 $\vec{R'}$ 求导。利用[[03 三维 Dirac δ 函数与点源散度]]中的 $\delta(\vec{R}-\vec{R'})=-\frac{1}{4\pi}\nabla^2\frac{1}{|\vec{R}-\vec{R'}|}$，将 $\vec{R}\in V'$ 处的 $\vec{F}(\vec{R})$ 写作：

$$
\begin{aligned}
\vec{F}(\vec{R})
&= \int_{V'}\vec{F}(\vec{R'})\,\delta(\vec{R}-\vec{R'})\,dV' \\
&= -\frac{1}{4\pi}\int_{V'}\vec{F}(\vec{R'})\,\nabla^2\left(\frac{1}{|\vec{R}-\vec{R'}|}\right)dV'
= -\nabla^2\vec{W}(\vec{R}),
\end{aligned}
$$

其中辅助矢量势定义为

$$
\vec{W}(\vec{R}) := \frac{1}{4\pi}\int_{V'}\frac{\vec{F}(\vec{R'})}{|\vec{R}-\vec{R'}|}\,dV'.
$$

**Step 2**　（利用二阶矢量恒等式拆分为梯度与旋度）　由[[02 矢量积的梯度与旋度展开及二阶恒等式]]中的 $\nabla\times(\nabla\times\vec{W})=\nabla(\nabla\cdot\vec{W})-\nabla^2\vec{W}$，移项得：

$$
\vec{F}(\vec{R}) = -\nabla^2\vec{W}(\vec{R}) = -\nabla\bigl(\nabla\cdot\vec{W}(\vec{R})\bigr) + \nabla\times\bigl(\nabla\times\vec{W}(\vec{R})\bigr).
$$

**Step 3**　（把 $\nabla$ 转移到源坐标 $\nabla'$ 并分部拆分）　因 $\frac{1}{|\vec{R}-\vec{R'}|}$ 仅依赖于差矢量 $\vec{R}-\vec{R'}$，恒有

$$
\nabla\left(\frac{1}{|\vec{R}-\vec{R'}|}\right) = -\nabla'\left(\frac{1}{|\vec{R}-\vec{R'}|}\right).
$$

先处理第一项中的 $\nabla\cdot\vec{W}$。因 $\nabla$ 仅对 $\vec{R}$ 作用，将其移入积分号并转为 $-\nabla'$，再应用散度乘积法则 $\nabla'\cdot(f\vec{F})=f(\nabla'\cdot\vec{F})+\vec{F}\cdot\nabla' f$：

$$
\begin{aligned}
\nabla\cdot\vec{W}(\vec{R})
&= \frac{1}{4\pi}\int_{V'}\vec{F}(\vec{R'})\cdot\nabla\left(\frac{1}{|\vec{R}-\vec{R'}|}\right)dV' \\
&= -\frac{1}{4\pi}\int_{V'}\vec{F}(\vec{R'})\cdot\nabla'\left(\frac{1}{|\vec{R}-\vec{R'}|}\right)dV' \\
&= \frac{1}{4\pi}\int_{V'}\frac{\nabla'\cdot\vec{F}(\vec{R'})}{|\vec{R}-\vec{R'}|}\,dV' - \frac{1}{4\pi}\int_{V'}\nabla'\cdot\left(\frac{\vec{F}(\vec{R'})}{|\vec{R}-\vec{R'}|}\right)dV'.
\end{aligned}
$$

再处理第二项中的 $\nabla\times\vec{W}$，应用旋度乘积法则 $\nabla'\times(f\vec{F})=f(\nabla'\times\vec{F})+(\nabla' f)\times\vec{F}$：

$$
\begin{aligned}
\nabla\times\vec{W}(\vec{R})
&= \frac{1}{4\pi}\int_{V'}\nabla\left(\frac{1}{|\vec{R}-\vec{R'}|}\right)\times\vec{F}(\vec{R'})\,dV' \\
&= -\frac{1}{4\pi}\int_{V'}\nabla'\left(\frac{1}{|\vec{R}-\vec{R'}|}\right)\times\vec{F}(\vec{R'})\,dV' \\
&= \frac{1}{4\pi}\int_{V'}\frac{\nabla'\times\vec{F}(\vec{R'})}{|\vec{R}-\vec{R'}|}\,dV' - \frac{1}{4\pi}\int_{V'}\nabla'\times\left(\frac{\vec{F}(\vec{R'})}{|\vec{R}-\vec{R'}|}\right)dV'.
\end{aligned}
$$

将两式代回 Step 2，便得到四项恒等式：

$$
\vec{F}(\vec{R})
= -\nabla\varphi(\vec{R}) + \nabla\times\vec{A}(\vec{R})
+ \frac{1}{4\pi}\nabla\left[\int_{V'}\nabla'\cdot\frac{\vec{F}(\vec{R'})}{|\vec{R}-\vec{R'}|}\,dV'\right]
- \frac{1}{4\pi}\nabla\times\left[\int_{V'}\nabla'\times\frac{\vec{F}(\vec{R'})}{|\vec{R}-\vec{R'}|}\,dV'\right].
$$

**Step 4**　（化为边界曲面积分并取 $R'\to\infty$）　对后两个体积分分别应用[[02 Gauss 散度定理及其矢量积分推论|Gauss 散度定理]]与旋度体积分推论 $\int_{V'}\nabla'\times\vec{B}\,dV'=\mathop{\unicode{x222F}}_{S'} d\vec{S'}\times\vec{B}$：

$$
\int_{V'}\nabla'\cdot\frac{\vec{F}(\vec{R'})}{|\vec{R}-\vec{R'}|}\,dV'
= \mathop{\unicode{x222F}}_{S'}\frac{\vec{F}(\vec{R'})\cdot d\vec{S'}}{|\vec{R}-\vec{R'}|},
\qquad
\int_{V'}\nabla'\times\frac{\vec{F}(\vec{R'})}{|\vec{R}-\vec{R'}|}\,dV'
= \mathop{\unicode{x222F}}_{S'} d\vec{S'}\times\frac{\vec{F}(\vec{R'})}{|\vec{R}-\vec{R'}|}.
$$

从而对任意有界区域 $V'$，两项边界贡献为

$$
\frac{1}{4\pi}\nabla\mathop{\unicode{x222F}}_{S'}\frac{\vec{F}(\vec{R'})\cdot d\vec{S'}}{|\vec{R}-\vec{R'}|}
- \frac{1}{4\pi}\nabla\times\mathop{\unicode{x222F}}_{S'} d\vec{S'}\times\frac{\vec{F}(\vec{R'})}{|\vec{R}-\vec{R'}|}.
$$

当 $V'$ 取半径 $R'\to\infty$ 的球体且 $|\vec{F}(\vec{R'})|\to 0$ 时，固定 $\vec{R}$ 后被积因子对 $\vec{R}$ 求导带来 $O(R'^{-2})$ 衰减，抵消球面积 $4\pi R'^2$ 后再乘上 $|\vec{F}(\vec{R'})|\to 0$，两项边界积分均趋于 $\vec{0}$，故

$$
\vec{F}(\vec{R}) = \nabla\times\vec{A}(\vec{R}) - \nabla\varphi(\vec{R}).
$$

## 证明的直观思路

先用[[03 三维 Dirac δ 函数与点源散度|三维 Dirac δ 函数]]的筛选性与基本解等式 $\delta(\vec{R}-\vec{R'})=-\frac{1}{4\pi}\nabla^2\frac{1}{|\vec{R}-\vec{R'}|}$，把 $\vec{F}(\vec{R})$ 写成 $-\nabla^2\vec{W}(\vec{R})$；再利用二阶旋度恒等式 $-\nabla^2\vec{W}=-\nabla(\nabla\cdot\vec{W})+\nabla\times(\nabla\times\vec{W})$ 拆分；接着借助对称性 $\nabla\frac{1}{|\vec{R}-\vec{R'}|}=-\nabla'\frac{1}{|\vec{R}-\vec{R'}|}$ 将微分算符从场点 $\vec{R}$ 转移到源点 $\vec{R'}$，经由分部积分（乘积法则）拆出源的散度/旋度以及全散度/全旋度项；最后由[[02 Gauss 散度定理及其矢量积分推论|Gauss 散度定理及其旋度推论]]将后两项转为边界曲面积分，在无穷远处衰减条件下令其消失。

## 复盘

整段证明堪称矢量分析核心技术的总汇：第三章的[[03 三维 Dirac δ 函数与点源散度|点源基本解]]、第四章的[[02 Gauss 散度定理及其矢量积分推论|散度定理与旋度推论]]、第五章的[[01 微分算符分化法与一阶矢量恒等式|一阶乘积法则]]与[[02 矢量积的梯度与旋度展开及二阶恒等式|二阶双旋度恒等式]]环环相扣；其中把 $\nabla$ 经由核函数对称性换作 $-\nabla'$ 的手法，正是[[微分转移至积分核]]在三维势论中的经典示范。

## 应用和例子

**练习**

在上述 Helmholtz 分解中，验证矢量势 $\vec{A}(\vec{R})$ 自动满足 Coulomb 规范条件 $\nabla\cdot\vec{A}(\vec{R})=0$（设 $\vec{F}$ 在无穷远处足够快衰减）。

> [!question]- 提示
> 将 $\nabla\cdot$ 移入 $\vec{A}(\vec{R})$ 的积分号，用 $\nabla\frac{1}{|\vec{R}-\vec{R'}|}=-\nabla'\frac{1}{|\vec{R}-\vec{R'}|}$ 分部积分，再利用恒等式 $\nabla'\cdot(\nabla'\times\vec{F})=0$。

> [!tip]- 答案
> $$
> \begin{aligned}
> \nabla\cdot\vec{A}(\vec{R})
> &= -\frac{1}{4\pi}\int_{V'}(\nabla'\times\vec{F})\cdot\nabla'\left(\frac{1}{|\vec{R}-\vec{R'}|}\right)dV' \\
> &= \frac{1}{4\pi}\int_{V'}\frac{\nabla'\cdot(\nabla'\times\vec{F})}{|\vec{R}-\vec{R'}|}\,dV' - \frac{1}{4\pi}\mathop{\unicode{x222F}}_{S'}\frac{(\nabla'\times\vec{F})\cdot d\vec{S'}}{|\vec{R}-\vec{R'}|}.
> \end{aligned}
> $$
> 第一项因 $\nabla'\cdot(\nabla'\times\vec{F})\equiv 0$ 恒为零，第二项在无穷远衰减条件下趋于零，故 $\nabla\cdot\vec{A}=0$。

---
[[03 Stokes 公式与面积环路推论|上一页]]　·　[[矢量分析导读|矢量分析目录]]　·　[[01 微分算符分化法与一阶矢量恒等式|下一页]]
