---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/定理
顺序: 88
---

## theorem

设 $U\subset\mathbb R^n$ 开，$\lambda U=U$ 对每个 $\lambda>0$ 成立，$f\in C^1(U,\mathbb R)$，$r\in\mathbb R$。则

$$
\begin{gathered}
\big(\forall x\in U,\ \forall\lambda>0,\ f(\lambda x)=\lambda^r f(x)\big) \\[3pt]
\iff\bigg(\forall x\in U,\ \sum_{i=1}^n x_i\partial_i f(x)=r f(x)\bigg).
\end{gathered}
$$

## 证明

**Step 1**　对 $f(\lambda x)=\lambda^rf(x)$ 关于 $\lambda$ 求导，置 $\lambda=1$。

**Step 2**　反过来，

$$
\frac d{d\lambda}\big(\lambda^{-r} f(\lambda x)\big)=\lambda^{-r-1}\left(\sum_i\lambda x_i\partial_i f(\lambda x)-rf(\lambda x)\right)=0.
$$

在 $\lambda=1$ 取值即得原式。

> [!note]- Remark　为什么在整条射线上用微分方程
> 反向论证用的是每个 $\lambda x$ 处的恒等式。只知道一点处的径向导数，无法推断整条射线上的取值。正伸缩不变性还保证从 $\lambda=1$ 一直到目标倍数都在定义域内。

^r88-1

## 证明的直观思路

把预期的幂次先除掉。剩下的函数沿射线为常数，恰好可以用一个导数检验。

## 复盘

径向微分方程只控制沿射线的变化，不限制不同射线上的初始值。

---
[[87 齐次函数和多项式的次数|← 齐次函数和多项式的次数]]　·　[[ode导读|课程导读]]　·　[[89 方向吹起与 σ 过程|方向吹起与 σ 过程 →]]
