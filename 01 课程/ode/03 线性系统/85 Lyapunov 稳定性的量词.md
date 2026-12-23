---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/定义
顺序: 285
---

## definition

设 $U\subseteq\mathbb R^n$ 开，$0\in U$，$v\in C^1(U,\mathbb R^n)$ 且 $v(0)=0$。记初值为 $\varphi(0;x_0)=x_0$ 的最大解区间为 $I(x_0)$。称原点为 **Lyapunov 稳定**的平衡点，若

$$
\begin{gathered}
\forall\epsilon>0,\ \exists\delta>0,\ \forall x_0\in U, \\[3pt]
\|x_0\|<\delta\ \Longrightarrow\ [0,\infty)\subseteq I(x_0) \\[3pt]
\text{且}\quad\|\varphi(t;x_0)\|<\epsilon\quad(\forall t\ge0).
\end{gathered}
$$

$\delta$ 可以依赖 $\epsilon$ 和系统，必须同时适用于球内所有初值和所有未来时刻。

## 直观理解

把平衡点移至 $0$。已知恰好从零出发时物体静止，但实际摆放总有微小误差。能否预先规定容许误差，使它以后始终不走出指定范围？

![[Arnold-164.svg|445]]

**图 164**　先给定不许离开的区域，再问能否把初值限制得足够靠近平衡点。

> [!note]- 原图对照　图 164–165
> ![[原图-Arnold-164-165.png|820]]

![[Arnold-165.svg|496]]

**图 165**　在扩充相空间里，稳定要求整条未来积分曲线始终留在给定管道中。

等价地，每个原点邻域都含有更小的原点邻域，使从后者出发的全部正向轨道始终留在前者内。这个表述说明稳定性与坐标无关。

## 补充

**把稳定性定义取否定**

固定平衡点 $0$，在足够小的 $\varepsilon$ 下令闭球 $\overline B_\varepsilon\subset U$。若正向解永远留在此闭球内，延拓定理已保证它能走到任意正时刻。因此不稳定可以用一列离开的轨道来证明，

$$
\exists\varepsilon_0>0,\quad x_j\to0,\quad t_j\ge0,\quad \|\varphi(t_j;x_j)\|\ge\varepsilon_0,
$$

其中 $t_j$ 落在对应解的存在区间内。对 $\dot x=x$，取 $x_j=e^{-j}$，$t_j=j$ 即可。逐个固定 $t$ 时仍有 $e^tx_j\to0$，区别恰在于稳定性要求一个 $\delta$ 同时管住全部未来时刻。

## 应用和例子

$\dot x=0$ 的每点稳定，$\dot x=x$ 的原点不稳定。小振动保半径，故稳定。鞍点有一条向外的特征轴，故不稳定。数学摆的下平衡是势能严格极小点，用小能量闭曲线即可限制运动。上平衡附近存在离去的分界轨道。

---
[[84 拓扑分类定理的证明|← 拓扑分类定理的证明]]　·　[[ode导读|课程导读]]　·　[[86 软摆的稳定性与无界放大倍数|软摆的稳定性与无界放大倍数 →]]
