---
tags:
- math
- 复分析
- 类型/引理
- 细讲
aliases:
- 复参数积分求导的莱布尼茨引理
- 莱布尼茨积分求导引理
- Leibniz rule for complex parameters
顺序: 59
出处: 复分析.docx
原稿段: 184–191
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## lemma

Lemma(Leibniz rule): $D\subset\mathbb{C}$ open, continuous $f:[a,b]\times D\to\mathbb{C}$ is analytic in $D$ for any fixed

$t\in[a,b]$ ,assume $\frac{\partial f}{\partial z}:[a,b]\times D\to\mathbb{C}$ is continuous

then $g(z):=\int_{a}^{b} f(t,z)dt$ is analytic in $D$ and ${g'}(z)=\int_{a}^{b}\frac{\partial f(t,z)}{\partial z}dt$

这里 $\partial f/\partial z$ 是固定 $t$ 后的复导数。$t$ 是积掉的实变量，$z$ 是积分后保留下来的复变量。

## 直观理解

如果把一族全纯函数加起来，有限和仍然全纯。把有限和换成积分，结论还成立吗？即使成立，我们能直接把每一项求导再积分吗？

来看 $G(z)=\int_0^1 e^{tz}\,dt$。当 $z\ne0$ 时，$G(z)=(e^z-1)/z$；商式写法在 $0$ 处需要另行补充定义，而积分表达式在 $0$ 处直接得到 $G(0)=1$。若允许在积分号下求导，连 $G'(0)$ 也只需计算 $\int_0^1t\,dt=1/2$。

### 这个引理揭示了什么

在这组条件下，连续地把一族全纯函数叠加起来，仍然得到全纯函数。更重要的是，若我们只想知道积分随 $z$ 如何变化，完全可以先在被积函数上做局部计算。上例中求 $G'(0)$ 就不必先求出 $G(z)$，也不用处理商式在 $0$ 处的极限。

## proof

**Step 1**

$z=x+iy$ , $f(t,z)=u(t,x,y)+iv(t,x,y)$ , $\frac{\partial u}{\partial x}=\frac{\partial v}{\partial y}$ , $\frac{\partial u}{\partial y}=-\frac{\partial v}{\partial x}$

> [!note]- Remark
> 由 $f_z=u_x+iv_x$ 以及 $u_x=v_y,\ u_y=-v_x$，四个实偏导数都能用 $f_z$ 的实部和虚部表示。所以假设中只写一个复导数联合连续，就足够使用实变量的法则。

**Step 2**

$g(z)=\int_{a}^{b}(u+iv)dt:=U+iV$ ,we can use Leibniz rule on real-value functions

$\frac{\partial U}{\partial x}=\int_{a}^{b}\frac{\partial u}{\partial x}dt$ ……verify $g$ satisfies C-R equations, thus $g$ is analytic

> [!note]- Remark　把原稿中的 verify 展开
> 在任一内点附近取一个完全含于 $D$ 内的闭圆盘，它与 $[a,b]$ 的乘积是紧集，四个实偏导数在其上连续。于是可在积分号下对 $x,y$ 分别求导，得
>
> $$
> \begin{aligned}U_x&=\int_a^b u_x\,dt=\int_a^b v_y\,dt=V_y,\\U_y&=\int_a^b u_y\,dt=-\int_a^b v_x\,dt=-V_x.\end{aligned}
> $$
>
> 连续偏导保证 $g$ 实可微，上面两式保证这个实微分是复线性的。只写 C–R 方程而不核对实可微性，一般还不够。

**Step 3**

$$
\begin{aligned}&{g'}(z)=\frac{\partial U}{\partial x}+i\frac{\partial V}{\partial x}\\&\quad =\int_{a}^{b}(\frac{\partial u}{\partial x}+i\frac{\partial v}{\partial x})dt=\int_{a}^{b}\frac{\partial f}{\partial z}dt\end{aligned}
$$

> [!note]- Remark
> $g$ 已经全纯，沿实方向算出的差商极限就是复导数。这也解释了最后一行为什么只剩下 $x$ 偏导。

## 证明的直观思路

逐个参数求导并不自动允许把极限移入积分。这里要让同一个增量对整条积分路径都足够小，故应在路径与参数的一个紧邻域上检查差商误差。

实变量的[[变限积分与含参求导|Leibniz 法则]]可以分别处理对 $x$ 与 $y$ 的偏导数，关键在于确认两个方向拼出的是同一个复导数。将 $f$ 拆成实部与虚部 $u+iv$，利用 [[12 复线性与 Cauchy–Riemann 方程|C–R 方程]]联系两个方向的偏导；把偏导移进积分号后，原来的两条等式依然成立，最后沿实轴方向读出复导数即可。

## 复盘

**为什么要拆成实部和虚部？** 目标有两个，一是积分后仍全纯，二是算出导数。前者要处理所有复方向，后者只需一个方向。证明中先利用实变量的结果把函数的实微分算出来，再借两条线性等式一次性处理所有方向。

**这一步能用在哪里？** 把 $u_x-v_y=0,\ u_y+v_x=0$ 看作线性微分方程，只要微分和积分可以交换，积分仍满足同样的方程。例如若每个 $u_t$ 都满足 $\Delta u_t=0$，二阶偏导也能移进积分号，就有 $\Delta\int u_t\,dt=\int\Delta u_t\,dt=0$。见[[线性叠加原理]]。

## 补充

### 和下一条定理的关系

在[[33 Cauchy 高阶导数公式|Cauchy 高阶导数公式]]中，先把圆周固定，用 $t$ 表示圆周参数。被积函数关于 $z$ 的变化只来自 $(\zeta-z)^{-1}$，就可以反复用这个引理。求导的对象始终是显式的分母。

## 其它视角

### 另证所用的技术

若希望直接从复差商出发，难点在于 $h$ 可以从任何方向趋于 $0$。沿线段从 $z$ 走到 $z+h$，就能把复方向的差商改写成一个实参数积分。

> [!note]- Remark　另证 · 把差商写成导数的平均
> 取 $\overline B(z,\rho)\subset D$，$0<|h|<\rho$。对实变量 $s\mapsto f(t,z+sh)$ 用微积分基本定理，得
>
> $$
> \begin{aligned}&\frac{f(t,z+h)-f(t,z)}h-f_z(t,z)\\&\quad =\int_0^1\!\big(f_z(t,z+sh)-f_z(t,z)\big)\,ds.\end{aligned}
> $$
>
> 令 $\omega(\delta)=\sup_{t\in[a,b],\,|w-z|\le\delta}|f_z(t,w)-f_z(t,z)|$。由紧集上的一致连续性，$\omega(\delta)\to0$。所以
>
> $$
> \begin{aligned}&\left|\frac{g(z+h)-g(z)}h-\int_a^b f_z(t,z)\,dt\right|\\&\quad \le(b-a)\omega(|h|)\longrightarrow0.\end{aligned}
> $$
>
> 右端只依赖 $|h|$，同时控制所有方向。见[[差商的积分中值表示]]。

## 应用和例子

**练习**

把 $[a,b]$ 换成 $[0,\infty)$，只要求在每个有限区间上联合连续，还能沿用上面的论证吗？

> [!question]- 提示
> 检查 $\int_0^\infty e^{-tz}\,dt$ 在 $z=0$ 处的情形。

> [!tip]- 答案
> 不能。这个例子在 $\Re z>0$ 的积分为 $1/z$，在 $0$ 处却连积分都不存在。局部条件没有控制尾部。若在 $z$ 的某个小邻域内，函数和相应导数都受与 $z$ 无关的可积函数控制，则可结合差商平均和[[49 控制收敛定理|控制收敛定理]]处理。另见[[矩母函数与各阶矩的提取]]。

若已知联合连续和关于复参数全纯，尚未验证导数的联合连续性，可改用[[05 含参积分的全纯性与紧集一致控制|紧集一致的 Riemann 和]]。同一估计还处理无穷端点。

---
[[31 全纯函数的圆周平均值公式|上一页]]　·　[[复分析导读|复分析目录]]　·　[[33 Cauchy 高阶导数公式|下一页]]
