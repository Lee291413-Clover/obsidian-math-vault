---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 35
---

## theorem

设 $D$ 为有界平面域，边界由有限条分段光滑简单闭曲线组成，区域在行进方向左侧。若 $f$ 在 $\bar D$ 的邻域内为实意义下的 $C^1$ 函数，则

$$
\int_{\partial D} f(z)\,dz=2i\iint_D f_{\bar z}\,dx\,dy,\qquad
f_{\bar z}=\tfrac12(f_x+if_y).
$$

## 直观理解

![[07 数学插图/复分析专题/方格内部公共边抵消与全纯像网.png|600]]

正方形边长为 $\epsilon$，它的一条边长是一阶量，一圈的积分却从二阶开始。若要让大约 $\epsilon^{-2}$ 个方格的总贡献消失，光知道每圈积分很小还不够，必须看清二阶项。

## 证明

**Step 1**　记 $dA=dx\,dy$。对实虚部分别用[[Green 公式|平面 Green 公式]]，

$$
\int_{\partial D}f\,dz
=\int_{\partial D} f\,dx+if\,dy
=\iint_D(if_x-f_y)\,dA=2i\iint_D f_{\bar z}\,dA.
$$

**Step 2**　在中心为 $a$、边长为 $\epsilon$ 的小方格 $Q$ 上，以下、右、上、左四边中点的函数值为 $A,B,C,D_0$。记 $L(z)=f(a)+df_a(z-a)$。由实可微性和[[07 复线积分与 ML 估计|ML 估计]]，

$$
\sup_Q|f-L|=o(\epsilon),\qquad
\left|\int_{\partial Q}(f-L)\,dz\right|\le4\epsilon\sup_Q|f-L|=o(\epsilon^2).
$$

![[07 数学插图/复分析专题/同向相似小方格的两对边相消.png|600]]

$L$ 在每条边上用中点公式精确。中点和的替换误差亦不超过 $4\epsilon\sup_Q|f-L|$，故

$$
\begin{aligned}
\int_{\partial Q}f\,dz
&=\epsilon\big[(A-C)+i(B-D_0)\big]+o(\epsilon^2)\\
&=\epsilon^2(-f_y+if_x)(a)+o(\epsilon^2).
\end{aligned}
$$

> [!note]- Remark
> 导数在紧集上一致连续，余项可一致估计。若只用逐点的小量就对越来越多的方格求和，还缺少这一步。

![[07 数学插图/复分析专题/一般实微分的平行四边形与积分余量.png|600]]

![[07 数学插图/复分析专题/共轭映射反转方格方向.png|600]]

**Step 3**　对满足[[12 复线性与 Cauchy–Riemann 方程|Cauchy–Riemann 方程]]的微分，$f_y=if_x$，二阶项消失。反之 $f=\bar z$ 时

$$
A-C=i\epsilon,\qquad B-D_0=\epsilon,\qquad
\int_{\partial Q}\bar z\,dz=2i\epsilon^2.
$$

> [!note]- Remark
> 共轭映射也把小方格变成正方形，但方向反转，两对边的贡献正好同号。

## 证明的直观思路

按周长估计每条边，几千条小边的误差会一起累积。先把相对两边配对，常数项完全消失，剩下的 $x,y$ 方向变化只差一个四分之一转角。这个差恰好是微分里乘 $\overline{dz}$ 的那部分。

## 复盘

内接方格并集 $K_\epsilon$ 的边界很曲折，长度不必趋于真实周长。若边界长为 $L$，把它按弧长分成至多 $1+L/\epsilon$ 段，每段至多碰到固定个数的网格。遗漏区域在边界的 $\sqrt2\epsilon$ 邻域内，故其面积为 $O(L\epsilon+\epsilon^2)$，多条分量只改变常数。由已证公式可得

$$
\left|\int_{\partial D}f\,dz-\int_{\partial K_\epsilon}f\,dz\right|
\le2\|f_{\bar z}\|_\infty\,\operatorname{area}(D\setminus K_\epsilon)\longrightarrow0.
$$

这避免了假设边界碎片的形状都规则。若只假设复可微，不先用导数连续性，另有[[18 Goursat 三角形定理|Goursat 三角形二分再二分的证明]]。

## 应用和例子

若将被积函数的共轭看成平面场，$2i f_{\bar z}$ 的实部和虚部分别是[[07 Pólya 向量场、环量与通量|局部旋度与散度]]。把小正方形改为顺着流线的曲边矩形，还能分辨[[08 流线曲率、速度梯度与局部形变|流速变化与流管变宽]]各占多少。

---
[[07 复线积分与 ML 估计|上一页]]　·　[[复分析导读|复分析目录]]　·　[[09 共轭积分、有向面积与外摆线|下一页]]
