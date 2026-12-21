---
tags:
  - math
  - 矢量分析
  - 类型/定理
  - 细讲
顺序: 18
出处: 矢量分析.docx
原稿段: 141–146
原稿链接: "[矢量分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%9F%A2%E9%87%8F%E5%88%86%E6%9E%90.docx)"
原稿定位: ["原稿段 142"]
---

## 命题

**柱坐标系中的导数运算** $(x,y,z)\to(r,\phi,z)$：

$$
\nabla=\vec{e_{x}}\partial_{x}+\vec{e_{y}}\partial_{y}+\vec{e_{z}}\partial_{z}=\vec{e_{r}}\partial_{r}+r^{-1}\vec{e_{\phi}}\partial_{\phi}+\vec{e_{z}}\partial_{z},
$$

$$
\nabla^{2}=\partial_{xx}+\partial_{yy}+\partial_{zz}=r^{-1}\partial_{r}(r\partial_{r})+r^{-2}\partial_{\phi\phi}+\partial_{zz}.
$$

**球坐标系中的导数运算** $(x,y,z)\to(R,\theta,\phi)$：

$$
\nabla=\vec{e_{R}}\partial_{R}+R^{-1}\vec{e_{\theta}}\partial_{\theta}+(R\sin\theta)^{-1}\vec{e_{\phi}}\partial_{\phi},
$$

$$
\nabla^{2}=R^{-2}\partial_{R}(R^{2}\partial_{R})+(R^{2}\sin\theta)^{-1}\partial_{\theta}(\sin\theta\,\partial_{\theta})+(R\sin\theta)^{-2}\partial_{\phi\phi}.
$$

> [!note]- Remark　（基矢归一化约定与标量/矢量 Laplacian 警示）
> - 原稿此处将**单位正交基矢**简记为 $\vec{e_r},\vec{e_\phi},\vec{e_z}$ 与 $\vec{e_R},\vec{e_\theta},\vec{e_\phi}$（对应第二章[[02 柱坐标系与球坐标系的切基矢和单位正交基]]中的 $\hat{e_r},\hat{e_\theta},\hat{e_\varphi}$），并将球坐标径向记为 $R$、柱坐标方位角记为 $\phi$。
> - 以上 $\nabla^2$ 表达式专指作用于**标量场 $f$** 的 Laplace 算子 $\nabla^2 f=\nabla\cdot(\nabla f)$。当 $\nabla^2$ 作用于**矢量场** $\vec{A}=A_R\hat{e_R}+A_\theta\hat{e_\theta}+A_\phi\hat{e_\phi}$ 时，由于单位基矢本身随角度变化，**绝不能**把标量 $\nabla^2$ 分别作用于三个分量，而必须先按 $\nabla^2\vec{A}=\nabla(\nabla\cdot\vec{A})-\nabla\times(\nabla\times\vec{A})$ 计算（或对分量和基矢同步求导）。

## 直观理解

在任意正交曲线坐标系 $(u^1,u^2,u^3)$ 中，沿第 $i$ 坐标方向走过无穷小弧长 $ds_i = h_i\,du^i$（其中 $h_i$ 为 Lamé 系数，见[[01 坐标变换、Jacobi 矩阵与线元度规]]）。梯度衡量的是函数对**真实几何距离**的变化率，因此每个方向导数天然带有倒数尺度因子 $h_i^{-1}$：
- 柱坐标 $(h_r,h_\phi,h_z)=(1,r,1)\implies \nabla = \hat{e_r}\partial_r + \frac{1}{r}\hat{e_\phi}\partial_\phi + \hat{e_z}\partial_z$；
- 球坐标 $(h_R,h_\theta,h_\phi)=(1,R,R\sin\theta)\implies \nabla = \hat{e_R}\partial_R + \frac{1}{R}\hat{e_\theta}\partial_\theta + \frac{1}{R\sin\theta}\hat{e_\phi}\partial_\phi$。

而在计算 $\nabla^2 f=\nabla\cdot(\nabla f)$ 时，为什么径向和极角项会出现 $\frac{1}{r}\partial_r(r\partial_r)$、$\frac{1}{R^2}\partial_R(R^2\partial_R)$ 与 $\frac{1}{\sin\theta}\partial_\theta(\sin\theta\,\partial_\theta)$？几何原因很直观：向外移动 $dR$ 时，球面面积按 $R^2$ 扩大，同样大小的径向通量密度穿过更大球面时总通量放大了 $R^2$ 倍，所以散度必须先乘 $R^2$ 再求导，最后除以体积尺度因子 $R^2$；极角方向对应纬圆周长 $R\sin\theta$，同理多出因子 $\sin\theta$。

在一般三维正交曲线坐标系 $(u^1,u^2,u^3)$（Lamé 系数 $h_1,h_2,h_3$，体积元 $dV=h_1 h_2 h_3\,du^1 du^2 du^3$）下，梯度、散度与标量 Laplace 算子共享统一公式：

$$
\nabla f = \sum_{i=1}^{3}\frac{1}{h_i}\frac{\partial f}{\partial u^i}\hat{e_i},
\qquad
\nabla\cdot\vec{A} = \frac{1}{h_1 h_2 h_3}\left[\partial_1(h_2 h_3 A_1) + \partial_2(h_3 h_1 A_2) + \partial_3(h_1 h_2 A_3)\right],
$$

$$
\nabla^2 f = \frac{1}{h_1 h_2 h_3}\sum_{i=1}^{3}\frac{\partial}{\partial u^i}\left(\frac{h_1 h_2 h_3}{h_i^2}\frac{\partial f}{\partial u^i}\right).
$$

柱坐标与球坐标的算子只是代入 $(1,r,1)$ 与 $(1,R,R\sin\theta)$ 的两个特例。

## proof

### 由全微分与基矢偏导推导柱、球坐标 $\nabla$ 与 $\nabla^2$

**Step 1**　（由 $df=\nabla f\cdot d\vec{r}$ 导出正交曲线坐标梯度算符 $\nabla$）　在正交曲线坐标系 $(u^1,u^2,u^3)$ 中，位移微分按单位正交基展开为

$$
d\vec{r} = h_1\,du^1\,\hat{e_1} + h_2\,du^2\,\hat{e_2} + h_3\,du^3\,\hat{e_3}.
$$

设 $\nabla f = G_1\hat{e_1} + G_2\hat{e_2} + G_3\hat{e_3}$。由标量场全微分的坐标无关性 $df = \nabla f\cdot d\vec{r}$：

$$
\frac{\partial f}{\partial u^1}du^1 + \frac{\partial f}{\partial u^2}du^2 + \frac{\partial f}{\partial u^3}du^3
= df = \nabla f\cdot d\vec{r}
= G_1 h_1\,du^1 + G_2 h_2\,du^2 + G_3 h_3\,du^3.
$$

比较任意独立微分 $du^i$ 的系数，得 $G_i = h_i^{-1}\partial_{u^i} f$，即

$$
\nabla = \frac{1}{h_1}\hat{e_1}\partial_{u^1} + \frac{1}{h_2}\hat{e_2}\partial_{u^2} + \frac{1}{h_3}\hat{e_3}\partial_{u^3}.
$$

分别代入柱坐标 $(h_r,h_\phi,h_z)=(1,r,1)$ 与球坐标 $(h_R,h_\theta,h_\phi)=(1,R,R\sin\theta)$，即可得到两种坐标系下的 $\nabla$ 表达式。

**Step 2**　（柱坐标 $\nabla^2 f = \nabla\cdot(\nabla f)$）　由[[02 柱坐标系与球坐标系的切基矢和单位正交基]]，柱坐标单位基矢仅依赖 $\phi$，其全部非零偏导为：

$$
\partial_\phi\hat{e_r} = \hat{e_\phi}, \qquad \partial_\phi\hat{e_\phi} = -\hat{e_r}.
$$

计算 $\nabla\cdot(\nabla f) = \left(\hat{e_r}\partial_r + r^{-1}\hat{e_\phi}\partial_\phi + \hat{e_z}\partial_z\right)\cdot\left(\hat{e_r}\partial_r f + r^{-1}\hat{e_\phi}\partial_\phi f + \hat{e_z}\partial_z f\right)$：

$$
\begin{aligned}
\nabla^2 f
&= \hat{e_r}\cdot\bigl(\hat{e_r}\partial_{rr}f\bigr)
 + r^{-1}\hat{e_\phi}\cdot\bigl[(\partial_\phi\hat{e_r})\partial_r f + \hat{e_r}\partial_{\phi r}f + r^{-1}(\partial_\phi\hat{e_\phi})\partial_\phi f + r^{-1}\hat{e_\phi}\partial_{\phi\phi}f\bigr]
 + \hat{e_z}\cdot\bigl(\hat{e_z}\partial_{zz}f\bigr) \\
&= \partial_{rr}f + r^{-1}\partial_r f + r^{-2}\partial_{\phi\phi}f + \partial_{zz}f \\
&= r^{-1}\partial_r(r\partial_r f) + r^{-2}\partial_{\phi\phi}f + \partial_{zz}f.
\end{aligned}
$$

**Step 3**　（球坐标单位基矢的空间偏导）　对[[02 柱坐标系与球坐标系的切基矢和单位正交基]]中修正后的球坐标单位基矢 $\hat{e_R},\hat{e_\theta},\hat{e_\phi}$ 分别求关于 $R,\theta,\phi$ 的偏导（对 $R$ 全为零）：

$$
\begin{aligned}
\partial_\theta\hat{e_R} &= \hat{e_\theta}, &
\partial_\theta\hat{e_\theta} &= -\hat{e_R}, &
\partial_\theta\hat{e_\phi} &= \vec{0}, \\
\partial_\phi\hat{e_R} &= \sin\theta\,\hat{e_\phi}, &
\partial_\phi\hat{e_\theta} &= \cos\theta\,\hat{e_\phi}, &
\partial_\phi\hat{e_\phi} &= -\sin\theta\,\hat{e_R} - \cos\theta\,\hat{e_\theta}.
\end{aligned}
$$

**Step 4**　（球坐标 $\nabla^2 f = \nabla\cdot(\nabla f)$）　把 $\nabla = \hat{e_R}\partial_R + R^{-1}\hat{e_\theta}\partial_\theta + (R\sin\theta)^{-1}\hat{e_\phi}\partial_\phi$ 逐项点乘作用在 $\nabla f = \hat{e_R}\partial_R f + R^{-1}\hat{e_\theta}\partial_\theta f + (R\sin\theta)^{-1}\hat{e_\phi}\partial_\phi f$ 上，只保留与左端基矢内积非零的项：
1. $\hat{e_R}\partial_R$ 项（基矢不依赖 $R$）：
   $$
   \hat{e_R}\cdot\partial_R(\nabla f) = \partial_{RR}f.
   $$
2. $R^{-1}\hat{e_\theta}\partial_\theta$ 项（用到 $\hat{e_\theta}\cdot\partial_\theta\hat{e_R}=1$）：
   $$
   R^{-1}\hat{e_\theta}\cdot\partial_\theta(\nabla f)
   = R^{-1}\bigl(\partial_R f + R^{-1}\partial_{\theta\theta}f\bigr)
   = R^{-1}\partial_R f + R^{-2}\partial_{\theta\theta}f.
   $$
3. $(R\sin\theta)^{-1}\hat{e_\phi}\partial_\phi$ 项（用到 $\hat{e_\phi}\cdot\partial_\phi\hat{e_R}=\sin\theta$ 与 $\hat{e_\phi}\cdot\partial_\phi\hat{e_\theta}=\cos\theta$）：
   $$
   (R\sin\theta)^{-1}\hat{e_\phi}\cdot\partial_\phi(\nabla f)
   = (R\sin\theta)^{-1}\Bigl(\sin\theta\,\partial_R f + R^{-1}\cos\theta\,\partial_\theta f + (R\sin\theta)^{-1}\partial_{\phi\phi}f\Bigr)
   = R^{-1}\partial_R f + R^{-2}\cot\theta\,\partial_\theta f + (R\sin\theta)^{-2}\partial_{\phi\phi}f.
   $$

将三部分相加，并归并径向与极角导数：

$$
\begin{aligned}
\nabla^2 f
&= \bigl(\partial_{RR}f + 2R^{-1}\partial_R f\bigr)
 + R^{-2}\bigl(\partial_{\theta\theta}f + \cot\theta\,\partial_\theta f\bigr)
 + (R\sin\theta)^{-2}\partial_{\phi\phi}f \\
&= R^{-2}\partial_R\bigl(R^2\partial_R f\bigr)
 + (R^2\sin\theta)^{-1}\partial_\theta\bigl(\sin\theta\,\partial_\theta f\bigr)
 + (R\sin\theta)^{-2}\partial_{\phi\phi}f.
\end{aligned}
$$

## 证明的直观思路

推导分为两步：先由全微分坐标无关性 $df=\nabla f\cdot d\vec{r}$ 直接读出正交曲线坐标系下的梯度算符 $\nabla$；再把 $\nabla f$ 代入 $\nabla^2 f = \nabla\cdot(\nabla f)$，利用第二章已算出的单位正交基空间偏导数（注意 $\nabla$ 不仅对系数求导，也对随坐标旋转的基矢求导），逐项缩并即严格推出柱坐标与球坐标的 $\nabla^2$。

## 复盘

这一步把全书前后彻底打通：第二章计算加速度时辛辛苦苦求出的基矢偏导，在第五章末尾再一次发挥威力，一举推出球坐标与柱坐标的 Laplace 算子。更深一层看，由散度的通量体密度定义直接在曲线小体元 $h_1 du^1 \times h_2 du^2 \times h_3 du^3$ 上算六面净通量，同样能一眼写出散度与 $\nabla^2$ 的统一公式 $\frac{1}{h_1 h_2 h_3}\sum_i\partial_i(\frac{h_1 h_2 h_3}{h_i^2}\partial_i f)$，这也是数学物理方程中分离变量求解圆柱与球对称边值问题的直接起点。

## 应用和例子

**练习**

设标量函数仅依赖于球半径 $R$（球对称场 $f=f(R)$），用球坐标 Laplace 算子求解 Laplace 方程 $\nabla^2 f(R)=0$（$R>0$）的通解，并与[[03 三维 Dirac δ 函数与点源散度]]联系起来。

> [!question]- 提示
> $\partial_\theta f = \partial_\phi f = 0$，方程直接简化为常微分方程 $\frac{d}{dR}(R^2 f'(R))=0$。

> [!tip]- 答案
> 由 $R^{-2}\frac{d}{dR}(R^2 f'(R))=0$，积分一次得 $R^2 f'(R)=C_1$，再积分得通解
> $$
> f(R) = -\frac{C_1}{R} + C_2.
> $$
> 这说明三维空间中除去原点外，唯一非平凡的球对称调和函数就是 $1/R$（点源库仑势）。

---
[[03 平面波场中的 ∇ 算符运算|上一页]]　·　[[矢量分析导读|矢量分析目录]]
