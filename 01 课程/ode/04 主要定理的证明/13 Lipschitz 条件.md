---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/定义
顺序: 374
---

## definition

设 $A:(M_1,\rho_1)\to(M_2,\rho_2)$。若存在常数 $L\ge0$ 使

$$
\forall x,y\in M_1,\qquad\rho_2(Ax,Ay)\le L\rho_1(x,y),
$$

称 $A$ 满足 Lipschitz 条件，记为 $A\in\operatorname{Lip}L$。若每个点都有一个满足该条件的邻域，称为局部 Lipschitz。

![[Arnold-218.svg|530]]

**图 218**　左边的线段在映射后最多被拉长到原来的 $L$ 倍。

> [!note]- 原图对照　图 218–219
> ![[原图-Arnold-218-219.png|820]]

## 直观理解

把每一对不同点的像距除以原距。若所有这些比值有一个共同上界，就能同时控制任意两点的距离变化。

[[14 六个映射的 Lipschitz 判别|六个映射的 Lipschitz 判别]]　差商无界可以否定统一的 Lipschitz 界，单点不可微却不足以否定它。

---
[[12 线性映射的算子范数与完备性|← 线性映射的算子范数与完备性]]　·　[[ode导读|课程导读]]　·　[[14 六个映射的 Lipschitz 判别|六个映射的 Lipschitz 判别 →]]
