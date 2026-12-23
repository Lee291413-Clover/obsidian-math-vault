---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/方法
  - 细讲
顺序: 383
---

## proposition

设 $v$ 在闭柱 $Z$ 上连续，$|v|\le C$，关于空间变量的 Lipschitz 常数为 $L$。取 $b'+Ca'\le b$、$a'\le a$、$La'<1$。固定 $|x-x_0|\le b'$，在 $[t_0,t_0+a']$ 上由左端点速度构造步长至多 $\Delta$ 的 Euler 折线 $g_\Delta$，则它一致趋于精确解 $g$，估计对这些初值一致。

![[Arnold-224.svg|559]]

**图 224**　在小区间 $[t_k,t_{k+1})$ 内，折线斜率始终取左端点 $s(t)=t_k$ 处的速度。

> [!note]- 原图对照　图 224
> ![[原图-Arnold-224.png|820]]

## 证明

**Step 1**　逐段置 $g_\Delta(t_0)=x$，$g_\Delta(t)=g_\Delta(t_k)+(t-t_k)v(t_k,g_\Delta(t_k))$。归纳得 $|g_\Delta(t)-x|\le C(t-t_0)$，故 $h_\Delta=g_\Delta-x$ 属于位移空间。

**Step 2**　对 $h=g-x$ 使用不动点残差估计，

$$
\|g_\Delta-g\|_\infty\le\frac{\|Ah_\Delta-h_\Delta\|_\infty}{1-La'}.
$$

记 $\omega$ 为 $v$ 在 $Z$ 上对距离 $|t-s|+|u-w|$ 的连续模。每个小区间内，

$$
|t-s(t)|+|g_\Delta(t)-g_\Delta(s(t))|\le(1+C)\Delta .
$$

**Step 3**　将两种速度积分相减，

$$
\begin{aligned}(Ah_\Delta-h_\Delta)(t)&=\int_{t_0}^t \big[v(\tau,g_\Delta(\tau))\\&\qquad -v(s(\tau),g_\Delta(s(\tau)))\big]\,d\tau,\\ \|g_\Delta-g\|_\infty&\le\frac{a'\omega((1+C)\Delta)}{1-La'}\to0.\end{aligned}
$$

> [!note]- Remark　网格节点处没有导数怎么办
> 折线逐段可微，各小段的积分拼接后中间端点相消。有限个节点对积分没有影响。向过去计算时从 $t_0$ 反向分段，取靠近 $t_0$ 的端点读速度。

^r383-1

## 证明的直观思路

先让折线试着满足精确的积分方程。它的缺陷只来自冻结速度，再由压缩估计把缺陷变成解的误差。

## 复盘

一致连续性已经足以说明收敛。若再有时间方向的 Lipschitz 界 $H$，速度差至多为 $(H+LC)\Delta$，立刻得到一阶误差。

## 补充

**指数函数上 Euler 折线的首项误差**

取 $\dot x=x$、$x(0)=1$，网格终点 $T=m\Delta$。由 $m\log(1+T/m)=T-T^2/(2m)+O(m^{-2})$，

$$
e^T-(1+\Delta)^m=e^T\,\frac{T\Delta}{2}+O(\Delta^2).
$$

固定 $T>0$ 时，这个例子说明一阶误差通常无法再降。

[[30 Euler 折线|Euler 折线]]　逐段冻结速度产生积分残差，压缩性把残差变成折线误差。

[[06 逐次逼近的误差与残差|逐次逼近的误差与残差]]　折线满足的积分方程残差可以直接估计。

---
[[21 用压缩映射构造局部逆|← 用压缩映射构造局部逆]]　·　[[ode导读|课程导读]]　·　[[23 双曲不动点的局部稳定流形与不稳定流形|双曲不动点的局部稳定流形与不稳定流形 →]]
