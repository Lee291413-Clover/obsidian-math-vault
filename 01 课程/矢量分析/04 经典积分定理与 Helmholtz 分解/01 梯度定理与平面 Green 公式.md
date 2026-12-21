---
tags:
  - math
  - 矢量分析
  - 类型/定理
  - 细讲
顺序: 11
出处: 矢量分析.docx
原稿段: 79–84
原稿链接: "[矢量分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%9F%A2%E9%87%8F%E5%88%86%E6%9E%90.docx)"
原稿定位: ["原稿段 80", "原稿段 81"]
---

## 命题

**梯度定理**（设 $L$ 是起点为 $a$、终点为 $b$ 的光滑有向曲线，$f\in C^1$）：

$$
\int_{L}\nabla f\cdot\vec{\tau}\,ds
=\int_{L}\frac{\partial f}{\partial x}\,dx+\frac{\partial f}{\partial y}\,dy+\frac{\partial f}{\partial z}\,dz
=\int_{\alpha}^{\beta}\left(\frac{\partial f}{\partial x}x'(t)+\frac{\partial f}{\partial y}y'(t)+\frac{\partial f}{\partial z}z'(t)\right)dt
=\int_{\alpha}^{\beta} f'(t)\,dt
=f(b)-f(a).
$$

**平面 Green 公式**：设平面向量场 $\vec{f}=(P,Q)$ 在平面有界闭区域 $\overline{D}$ 上为 $C^1$，其 $z$ 向旋度为

$$
\operatorname{rot}\vec{f}=\nabla\times\vec{f}=\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y},
$$

且边界 $\partial D$ 取正向（沿边界前进时区域 $D$ 始终在左侧），则

$$
\iint_{D}\operatorname{rot}\vec{f}\cdot\vec{n}\,dS=\oint_{\partial D}\vec{f}\cdot\vec{\tau}\,ds=\Gamma_{\partial D}
$$

（旋度的第二类曲面积分 $=$ 沿旋度方向的环量面密度的第一类曲面积分 $=$ 边界环量）。写成坐标形式即

$$
\iint_{D}\left(\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\right)dx\,dy=\oint_{\partial D} P\,dx+Q\,dy.
$$

> [!note]- Remark　（符号细节与拓扑前提）
> - 这里$f'(t)$ 表示复合函数 $g(t):=f(x(t),y(t),z(t))$ 对参数 $t$ 的一元导数，$a=\vec{r}(\alpha)$、$b=\vec{r}(\beta)$ 分别为曲线的起点与终点。
> - 将平面场嵌入三维视作 $(P,Q,0)$，此时 $\nabla\times\vec{f}=\left(0,0,\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\right)$，点乘单位法向 $\vec{n}=(0,0,1)$ 即得标量 $\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}$。
> - Green 公式同样适用于带「洞」的复连通区域，但内边界必须取顺时针方向，使区域 $D$ 仍位于前进方向的左侧；若区域内存在奇点（如原点处的 $\vec{f}=\frac{(-y,x)}{x^2+y^2}$），则不可直接套用，详见[[局部恰当性与全局拓扑障碍]]。

## 直观理解

- **梯度定理**是一元 Newton–Leibniz 公式在高维曲线上的直接翻版：无论从 $a$ 爬山到 $b$ 绕了多少弯路，沿途累计的高度增量只取决于终起点海拔之差 $f(b)-f(a)$，这正是保守场做功与路径无关的根本原因（参见[[路径无关与势函数的等价性]]）。
- **Green 公式**把平面区域 $D$ 切分成密密麻麻的微小网格：每个小方格内的「局部旋转强度 $\times$ 面积」等于它四条边上的逆时针环量；相邻方格的公共边被反方向走过两次，环量严格相消，最后只剩下最外圈边界 $\partial D$ 的总环量（参见[[三角剖分的内部边界抵消]]）。

## proof

### 梯度定理

**Step 1**　（参数化并应用链式法则）　设光滑曲线 $L$ 的参数方程为 $\vec{r}(t)=(x(t),y(t),z(t))$，$t\in[\alpha,\beta]$，且 $\vec{r}(\alpha)=a$、$\vec{r}(\beta)=b$。将 $\nabla f\cdot\vec{\tau}\,ds=\nabla f\cdot d\vec{r}$ 代入参数表达式：

$$
\int_{L}\nabla f\cdot\vec{\tau}\,ds
=\int_{L}\frac{\partial f}{\partial x}\,dx+\frac{\partial f}{\partial y}\,dy+\frac{\partial f}{\partial z}\,dz
=\int_{\alpha}^{\beta}\left(\frac{\partial f}{\partial x}x'(t)+\frac{\partial f}{\partial y}y'(t)+\frac{\partial f}{\partial z}z'(t)\right)dt.
$$

**Step 2**　（一元微积分基本定理）　记 $g(t)=f(\vec{r}(t))$，由多元复合求导法则，被积函数恰为 $g'(t)$，从而

$$
\int_{\alpha}^{\beta} g'(t)\,dt = g(\beta) - g(\alpha) = f(b) - f(a).
$$

> [!note]- Remark　（分片光滑曲线的推广）
> 若 $L$ 由有限段光滑曲线首尾相接而成（接点为 $a=p_0,p_1,\dots,p_m=b$），逐段使用上述等式后相邻端点值构成[[望远镜求和]]，中间项两两抵消，仍有 $\int_L \nabla f\cdot d\vec{r}=f(b)-f(a)$。

### 平面 Green 公式

**Step 1**　（在 $y$ 型简单区域上算 $P\,dx$）　设 $D=\{(x,y): a\le x\le b,\ \varphi_1(x)\le y\le \varphi_2(x)\}$。沿正向边界 $\partial D$：下边界 $y=\varphi_1(x)$ 从 $a$ 到 $b$，上边界 $y=\varphi_2(x)$ 从 $b$ 到 $a$，左右竖直边上 $dx=0$ 无贡献。由 Fubini 定理与一元微积分基本定理：

$$
\begin{aligned}
\iint_D \frac{\partial P}{\partial y}\,dx\,dy
&= \int_a^b \left(\int_{\varphi_1(x)}^{\varphi_2(x)} \frac{\partial P}{\partial y}(x,y)\,dy\right)dx \\
&= \int_a^b \Bigl[P\bigl(x,\varphi_2(x)\bigr) - P\bigl(x,\varphi_1(x)\bigr)\Bigr]dx \\
&= -\int_b^a P\bigl(x,\varphi_2(x)\bigr)\,dx - \int_a^b P\bigl(x,\varphi_1(x)\bigr)\,dx
= -\oint_{\partial D} P\,dx.
\end{aligned}
$$

故 $\oint_{\partial D} P\,dx = -\iint_D \frac{\partial P}{\partial y}\,dx\,dy$。

**Step 2**　（在 $x$ 型简单区域上算 $Q\,dy$ 并相加）　若 $D$ 同时可写为 $D=\{(x,y): c\le y\le d,\ \psi_1(y)\le x\le \psi_2(y)\}$，则沿正向边界 $\partial D$，右边界 $x=\psi_2(y)$ 从 $c$ 到 $d$，左边界 $x=\psi_1(y)$ 从 $d$ 到 $c$，上下水平边上 $dy=0$。同理算得：

$$
\begin{aligned}
\iint_D \frac{\partial Q}{\partial x}\,dx\,dy
&= \int_c^d \left(\int_{\psi_1(y)}^{\psi_2(y)} \frac{\partial Q}{\partial x}(x,y)\,dx\right)dy \\
&= \int_c^d \Bigl[Q\bigl(\psi_2(y),y\bigr) - Q\bigl(\psi_1(y),y\bigr)\Bigr]dy
= \oint_{\partial D} Q\,dy.
\end{aligned}
$$

将 Step 1 与 Step 2 两式相加，立得

$$
\iint_D \left(\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right)dx\,dy = \oint_{\partial D} P\,dx + Q\,dy.
$$

**Step 3**　（剖分推广到一般区域）　对可剖分为有限个同时为 $x$ 型与 $y$ 型的子区域 $D=\bigcup_{k=1}^m D_k$，在各 $D_k$ 上分别应用上式并求和：左端二重积分直接合并为 $\iint_D$，右端所有内部公共边界均被相邻两子区域按相反方向各积分一次而相互抵消，仅剩外边界（及可能的内洞边界）的定向积分 $\oint_{\partial D}$。

## 证明的直观思路

梯度定理已由原稿一步通过多元链式法则化为一元微积分基本定理。对 Green 公式，先处理同时是 $x$ 型与 $y$ 型的简单区域，将 $P\,dx$ 与 $Q\,dy$ 分开计算：按 $y$ 积分 $P_y$ 恰好抵消上下边界之差，按 $x$ 积分 $Q_x$ 恰好抵消左右边界之差，两式相减即得结论；一般区域则通过剖分为有限个简单子区域并消去内部公共边完成。

## 复盘

梯度定理与 Green 公式分别对应一维流形与二维平面流形上的外微分 Stokes 定理 $\int_M d\omega=\int_{\partial M}\omega$（参见[[矢量微积分与微分形式外微分的统一]]，以及数学分析里的[[梯度定理]]与[[Green 公式]]）。观察 Step 1 中的负号来源尤为有益：上边界在正向遍历中沿 $x$ 轴**递减**，正是这一反向定向决定了 $\partial P/\partial y$ 前的减号，而非人为强记。

## 应用和例子

**练习**

利用 Green 公式，说明平面闭区域 $D$ 的面积为何可由边界线积分表示为 $S(D)=\frac{1}{2}\oint_{\partial D} (x\,dy - y\,dx)$。

> [!question]- 提示
> 取向量场 $(P,Q)=(-\frac{1}{2}y,\,\frac{1}{2}x)$，计算 $\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}$。

> [!tip]- 答案
> 令 $P=-\frac{1}{2}y$、$Q=\frac{1}{2}x$，则 $\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}=\frac{1}{2}-\left(-\frac{1}{2}\right)=1$。由 Green 公式立即得
> $$
> S(D) = \iint_D 1\,dx\,dy = \frac{1}{2}\oint_{\partial D}(x\,dy - y\,dx).
> $$

---
[[03 三维 Dirac δ 函数与点源散度|上一页]]　·　[[矢量分析导读|矢量分析目录]]　·　[[02 Gauss 散度定理及其矢量积分推论|下一页]]
