---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/方法
  - 细讲
顺序: 237
---

## proposition

设 $A\in M_n(\mathbb R)$，$B\subseteq\mathbb R^n$ 为 Lebesgue 可测集，$0\le V(0)=\operatorname{vol}_n(B)<\infty$。线性相流 $g^t=e^{tA}$ 在每个 $t\in\mathbb R$ 可逆且保持定向，并满足

$$
V(t)=\operatorname{vol}_n(g^tB)=e^{t\operatorname{tr}A}V(0),\qquad V'(t)=(\operatorname{tr}A)V(t).
$$

因此 $g^t$ 对所有实时间保持所有这类集合的体积，当且仅当 $\operatorname{tr}A=0$。

## 证明

**Step 1**　在行列式公式中以 $tA$ 代替 $A$，得 $\det(e^{tA})=e^{t\operatorname{tr}A}>0$。

> [!note]- Remark　线性流为什么不会翻转定向
> 从 $t=0$ 开始，$\det g^0=1$。群律给出逆 $g^{-t}$，所以 $\det g^t$ 从不为零。连续性已经保证它始终为正。迹公式进一步算出它的具体数值。

^r237-1

**Step 2**　线性换元公式给出 $V(t)=|\det(e^{tA})|V(0)$。求导即得 $V'=(\operatorname{tr}A)V$，包括零体积情形。取单位球这样一个正有限体积集即可从体积恒定反推出 $\operatorname{tr}A=0$。

## 证明的直观思路

整团初值的体积只关心沿各方向伸缩的总效果，瞬时相对变化率是一个常数，所以体积按指数律变化。

## 复盘

$\operatorname{tr}A$ 度量单位时间内的相对体积变化。$A$ 本身未必可逆，$e^{tA}$ 却始终可逆，正因为它表示可以用 $-t$ 撤销的有限时间演化。

## 补充

**体积不变与长度不变的判据**

对任意初值 $x_0$，沿 $\dot x=Ax$ 有

$$
\frac{d}{dt}\|x\|^2=x^{\mathsf T}(A^{\mathsf T}+A)x.
$$

所有轨道都保持长度，当且仅当 $A^{\mathsf T}+A=0$。充分性直接代入，必要性在 $t=0$ 对所有 $x_0$ 取值再用极化恒等式。保持体积只要求 $\operatorname{tr}A=0$，例如 $A=\operatorname{diag}(1,-1)$ 把一个方向拉长并把另一个方向等比例压短。

## 应用和例子

设摆满足 $\ddot q=-q+k\dot q$。此处摩擦系数是 $-k$，写 $v=\dot q$ 得

$$
A=\begin{pmatrix}0&1\\-1&k\end{pmatrix},\quad \operatorname{tr}A=k,\quad S(t)=e^{kt}S(0).
$$

![[Arnold-114.svg|755]]

**图 114**　$k<0$ 时耗能，相面积缩小。$k=0$ 时面积不变。$k>0$ 时速度项助推，面积增大。

> [!note]- 原图对照　图 114
> ![[原图-Arnold-114.png|820]]

当所有特征值实部为负，迹为负，体积趋于零。反向推断不成立。取 $A=\operatorname{diag}(1,-2)$，面积趋零，第一坐标轴却在伸长。

---
[[36 指数的行列式等于迹的指数|← 指数的行列式等于迹的指数]]　·　[[ode导读|课程导读]]　·　[[38 算子指数的特征值|算子指数的特征值 →]]
