---
tags:
- math
- 复分析
- 类型/定理
- 细讲
aliases:
- 柯西高阶导数公式
- 柯西积分公式的高阶导数形式
顺序: 60
出处: 复分析.docx
原稿段: 192–197
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## theorem

Theorem(Cauchy Integral Formula):

analytic $f:D\to\mathbb{C}$ , $D\subset\mathbb{C}$ open, $U_{r}(z_{0}):=\{z\in\mathbb{C}:|z-z_{0}|<r\}$ , $\overline{U}_{r}(z_{0})\subset D$

then $f$ is complex differentiable arbitrarily many times, $f^{(n)}$ is still analytic

$\forall z\in U_{r}(z_{0})$ , $\alpha(t)=z_{0}+re^{it}$ , $f^{(n)}(z)=\frac{n!}{2\pi i}\oint_{\alpha}\frac{f(\zeta)}{(\zeta-z)^{n+1}}d\zeta$

约定 $f^{(0)}=f$，$0\le t\le2\pi$，圆周逆时针走一圈。

## 直观理解

实函数 $x|x|$ 在 $0$ 一次可微，导函数 $2|x|$ 在 $0$ 却不可微。复情形中，一个开集上处处复可微的函数自动拥有任意阶导数。高阶导数的值甚至已由周围任意一个小圆周上的函数值决定。

## proof

**Step 1**

归纳法,assume $f^{(k)}(z)=\frac{k!}{2\pi i}\oint_{\alpha}\frac{f(\zeta)}{(\zeta-z)^{k+1}}d\zeta$

> [!note]- Remark
> 归纳起点 $k=0$ 是[[30 Cauchy 积分公式|Cauchy 积分公式]]。先把等式右边写成 $\frac{k!}{2\pi i}\int_0^{2\pi}F_k(t,z)\,dt$，其中
>
> $$
> F_k(t,z)=\frac{f(\alpha(t))\alpha'(t)}{(\alpha(t)-z)^{k+1}}.
> $$

**Step 2**

$$
\begin{aligned}&f^{(k+1)}(z)=\frac{k!}{2\pi i}\frac{d}{dz}\oint_{\alpha}\frac{f(\zeta)}{(\zeta-z)^{k+1}}d\zeta\\&\quad =\frac{k!}{2\pi i}\oint_{\alpha}\frac{\partial}{\partial z}\frac{f(\zeta)}{(\zeta-z)^{k+1}}d\zeta\\&\quad =\frac{(k+1)!}{2\pi i}\oint_{\alpha}\frac{f(\zeta)}{(\zeta-z)^{k+2}}d\zeta\end{aligned}
$$

> [!note]- Remark　为什么可以把导数移进积分号
> 我们验证[[32 复参数积分求导的 Leibniz 引理|复参数积分求导的 Leibniz 引理]]的条件。任取半径 $\rho\in(0,r)$，对任意 $t\in[0,2\pi]$ 与 $|w-z_0|\le\rho$ 都有 $|\alpha(t)-w|\ge r-\rho>0$。因此 $F_k(t,w)$ 及其对 $w$ 的复导数在 $[0,2\pi]\times \overline U_\rho(z_0)$ 上连续，且对每个固定 $t$，$F_k(t,\cdot)$ 在 $U_\rho(z_0)$ 上全纯。由该引理，$f^{(k)}$ 在 $U_\rho(z_0)$ 内全纯且可在积分号下对 $z$ 求导。
>
> 对 $z$ 求导时，负指数产生的负号与分母中 $-z$ 的链式法则负号相消，得到
>
> $$
> \partial_z(\zeta-z)^{-k-1}=(k+1)(\zeta-z)^{-k-2},
> $$
>
> 从而系数变为 $k!(k+1)=(k+1)!$。由于 $\rho<r$ 任意，公式对一切 $z\in U_r(z_0)$ 成立；又因 $D$ 中每一点都包含在这样的闭圆盘内，故 $f$ 在整个 $D$ 上无限次复可微。

## 证明的直观思路

直接从 $f'(z)$ 出发，我们还不知道它是否可微。先用[[00 Cauchy 积分公式与平均值|Cauchy 积分公式与平均值]]表示 $f(z)$。沿圆周积分时，$\zeta$ 是跑动的点，$z$ 是圆内要求值的点。**把圆周固定，移动 $z$，分子 $f(\zeta)$ 完全不变。** 只需反复求 $(\zeta-z)^{-1}$ 的导数。

例如 $z_0=0,r=2,|z|\le1$ 时，圆周上 $|\zeta-z|\ge1$。任意一个内点也能这样处理，只需在它和圆周之间留一点距离。

## 复盘

归纳时先证明右端积分是全纯函数，才写 $f^{(k+1)}$。这保证推理中没有预先假定 $f^{(k)}$ 还能求导。一般地，只要能用一个足够光滑的核表示目标函数，就能把目标函数的正则性问题转到核上。见[[微分转移至积分核]]。

## 应用和例子

### 一个反过来用的例子

计算 $\oint_{|\zeta|=2}e^\zeta(\zeta-1)^{-3}\,d\zeta$。极点在 $1$，幂次 $3$ 对应二阶导数。于是积分等于 $2\pi i(e^z)''|_{z=1}/2!=\pi i e$。圆心无需等于求导点。

若只知道圆周上 $|f|$ 的大小，接着看[[34 Cauchy 估计|Cauchy 估计]]。

在[[35 Legendre 多项式的 Laplace 积分表示|Legendre 多项式的积分表示]]中，选半径 $\sqrt{|z^2-1|}$ 能使被积式中的正、负一次角频率合成余弦，把高阶导数化为一次平均。

---
[[32 复参数积分求导的 Leibniz 引理|上一页]]　·　[[复分析导读|复分析目录]]　·　[[34 Cauchy 估计|下一页]]
