---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 274
---

## proposition

取 $\nu>-1/2,\ x>0$。第一类 Bessel 函数满足

$$
\begin{aligned}
J_\nu(x)&=\left(\frac x2\right)^\nu\sum_{m=0}^\infty
\frac{(-x^2/4)^m}{m!\Gamma(m+\nu+1)}\\
&=\frac{(x/2)^\nu}{\sqrt\pi\,\Gamma(\nu+1/2)}
\int_{-1}^1 e^{ixt}(1-t^2)^{\nu-1/2}\,dt,\\
0&=x^2J_\nu''+xJ_\nu'+(x^2-\nu^2)J_\nu.
\end{aligned}
$$

## 证明

**Step 1**　指数级数在 $|t|\le1$ 一致绝对收敛，权重可积，奇次矩为零。令 $u=t^2$，由[[Beta 与 Gamma 积分|Beta 积分]]与[[01 Gamma 函数的亚纯延拓与反射公式|Gamma 递推]]，

$$
\begin{aligned}
\int_{-1}^1 t^{2m}(1-t^2)^{\nu-1/2}dt
&=B(m+1/2,\nu+1/2),\\
\frac{\Gamma(m+1/2)}{(2m)!\sqrt\pi}&=\frac1{4^m m!}.
\end{aligned}
$$

逐项相乘，得所列级数。

**Step 2**　写 $J_\nu=\sum c_m x^{2m+\nu}$，$D=x\,d/dx$。除去 $x^\nu$ 后由比值判别得无穷收敛半径，故在正半轴可逐项求导。

$$
(D^2-\nu^2)x^{2m+\nu}=4m(m+\nu)x^{2m+\nu},\qquad
4m(m+\nu)c_m=-c_{m-1}\quad(m\ge1).
$$

零次项被消去，故 $(D^2-\nu^2)J_\nu=-x^2J_\nu$。

## 证明的直观思路

直接对积分连求两次导数会产生不同次数的 $t$，要建立关系还需处理端点。先求每个偶次矩，Beta 递推自然会把相邻次数联系起来。再选按幂次作乘法的 $D$，系数递推就成了微分方程。

## 复盘

$\nu>-1/2$ 保证积分端点可积。$\nu=1/2$ 时权重恒为一，立即得到 $J_{1/2}(x)=\sqrt{2/(\pi x)}\sin x$。与[[05 Gauss 超几何函数与 Euler 积分表示|超几何级数]]相同，相邻项的比值决定了相应的微分算子。

## 应用和例子

设 $\Delta u+\kappa^2u=0$，$\kappa>0$。在极坐标下 $u=R(r)e^{im\theta}$，$m\in\mathbb Z$。用 $\Delta=\partial_{rr}+r^{-1}\partial_r+r^{-2}\partial_{\theta\theta}$，则

$$
r^2R''+rR'+(\kappa^2r^2-m^2)R=0,\qquad
R(r)=J_{|m|}(\kappa r)
$$

是一组在原点附近有界的径向解。尤其 $J_0(x)=\frac1{2\pi}\int_0^{2\pi}e^{ix\cos\theta}d\theta$，即所有传播方向上平面波的平均，换元 $t=\cos\theta$ 即得。

对固定阶数，[[07 Bessel 函数的端点贡献与振荡渐近|两个端点的相位]]相加得到 $s^{-1/2}$ 量级的振荡。在 $\nu=\pm1/3$ 时再令自变量与 $x^{3/2}$ 成正比，两支解的特定线性组合就是[[09 Airy 函数的幂级数、Bessel 表示与增长阶|负实轴上的 Airy 函数]]。

---
[[05 Gauss 超几何函数与 Euler 积分表示|上一页]]　·　[[复分析导读|复分析目录]]　·　[[07 Bessel 函数的端点贡献与振荡渐近|下一页]]
