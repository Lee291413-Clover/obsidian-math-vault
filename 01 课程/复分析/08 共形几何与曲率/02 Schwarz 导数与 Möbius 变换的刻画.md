---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 194
---

## theorem

设全纯函数 $f$ 在域内满足 $f'\ne0$，记

$$
P_f=\frac{f''}{f'},\qquad
\mathcal S f=P_f'-\frac12P_f^2
=\frac{f'''}{f'}-\frac32\left(\frac{f''}{f'}\right)^2.
$$

则 $\mathcal S(g\circ f)=((\mathcal Sg)\circ f)(f')^2+\mathcal Sf$。并且 $\mathcal Sf\equiv0$ 当且仅当 $f$ 是一个 Möbius 变换的限制。

## 直观理解

沿实轴考察 $w=f(t)$。由[[01 共形映射下的有向曲率|有向曲率公式]]，$\kappa(t)=\Im P_f(t)/|f'(t)|$。因 $(\log|f'|)'=\Re P_f$，便有

$$
\frac{d\kappa}{dt}
=\frac{\Im P_f'-\Im P_f\Re P_f}{|f'|}
=\frac{\Im\mathcal S f}{|f'|}.
$$

所以三阶量测的是弯曲如何变化。直线和圆的曲率都恒定，分式变换把直线变成这两种曲线之一。

## 证明

**Step 1**　设 $g$ 在 $f$ 的像域上全纯且 $g'\ne0$。令 $Q=P_g\circ f$，对复合导数取对数导数，

$$
\begin{aligned}
P_{g\circ f}&=Qf'+P_f,\\
\mathcal S(g\circ f)
&=(P_g'\circ f)(f')^2+Qf''+P_f'
-\tfrac12Q^2(f')^2-Qf'P_f-\tfrac12P_f^2\\
&=((\mathcal Sg)\circ f)(f')^2+\mathcal Sf .
\end{aligned}
$$

> [!note]- Remark
> 若试用 $P'-cP^2$，混合项为 $(1-2c)Qf''$。要使它对所有复合都消失，只能取 $c=1/2$。

**Step 2**　对[[07 Möbius 变换与齐次坐标|分式变换]] $M(z)=(az+b)/(cz+d)$，

$$
P_M=-\frac{2c}{cz+d},\qquad
P_M'=\frac{2c^2}{(cz+d)^2}=\tfrac12P_M^2,
\qquad \mathcal S M=0 .
$$

**Step 3**　若 $\mathcal Sf=0$，局部取 $u=(f')^{-1/2}$，则

$$
\frac{u'}u=-\frac12P_f,\quad
\frac{u''}u=-\tfrac12\mathcal Sf=0,\quad u=az+b.
$$

因此

$$
f'=(az+b)^{-2}\Longrightarrow
f(z)=\begin{cases}
C+z/b^2,&a=0,\\
C-1/[a(az+b)],&a\ne0 .
\end{cases}
$$

乘回分母，用[[04 恒等定理与解析延拓|恒等定理]]推广到全域。若 $az+b=0$ 在域内有解，则 $(az+b)(f-C)=-1/a$ 在该点矛盾。

## 证明的直观思路

从 $P_f'=P_f^2/2$ 出发，直接除以 $P_f^2$ 会漏掉仿射映射，还要担心 $P_f$ 的零点。寻找一个函数，使它的二阶导数恰好包含这一差。对 $u=(f')^\alpha$ 有 $u''/u=\alpha P_f'+\alpha^2P_f^2$，所需系数便逼出 $\alpha=-1/2$。

## 复盘

后复合分式变换时 Schwarz 导数不变。前复合时则须乘坐标导数的平方。如 $f=e^z$ 有 $\mathcal Sf=-1/2$，对 $e^{2z}$ 则是 $-2$。不能仅凭一条直线的像曲率恒定就断言是分式变换，实指数沿实轴也画直线。

## 推广

若一族平行方向为 $e^{i\theta}$ 的直线都映为广义圆，则沿每一条有 $\Im(e^{2i\theta}\mathcal S f)=0$。只要再有一个与原方向成 $\pi/4$ 的这样的直线族，便连实部也为零。因此保持所有广义圆的局部双全纯映射必为 Möbius 变换的限制。

## 高阶/现代视角

令 $q=\tfrac12\mathcal Sf$。上面的 $u=(f')^{-1/2}$ 与 $v=fu$ 同时满足一个二阶线性方程，

$$
u''+qu=0,\qquad
v''+qv=f''u+2f'u'=0,\qquad
uv'-u'v=f'u^2=1.
$$

反过来，若 $u,v$ 是 $y''+qy=0$ 的两个解且 $uv'-u'v=C\ne0$，则在 $u\ne0$ 处，$f=v/u$ 满足 $f'=C/u^2$，故 $\mathcal Sf=-2u''/u=2q$。换一组解的基底便把 $f$ 换成它的分式变换。这从解空间的角度解释了 $\mathcal S(M\circ f)=\mathcal Sf$。

---
[[01 共形映射下的有向曲率|上一页]]　·　[[复分析导读|复分析目录]]　·　[[03 实解析弧的 Schwarz 函数与反射|下一页]]
