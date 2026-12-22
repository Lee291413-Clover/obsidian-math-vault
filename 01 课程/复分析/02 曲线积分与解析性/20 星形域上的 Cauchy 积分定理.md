---
tags:
- math
- 复分析
- 类型/定理
- 细讲
aliases:
- 星形域上的柯西积分定理
顺序: 47
出处: 复分析.docx
原稿段: 133–140
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## theorem

Cauchy Integral Theorem2:analytic $f:D\to\mathbb{C}$ ,star domain $D\subset\mathbb{C}$

then $\oint f=0$ or equivalently $\exists{F'}=f$

## 直观理解

[[19 星形域|星形域]]保证从同一个中心到任意点都能走直线。可以先指定这条路径来定义 $F(z)$，不用预先证明所有路径积分都相等。

## proof

**Step 1**

$\exists z_{*}\in D$ ,def $F:=\int_{z_{*}}^{z} f$ , $\forall z_{0}\in D$ $\exists B(\delta,z_{0})\subset D$ , $\forall z\in B(\delta,z_{*})$ , $\int_{\left\langle z_{0},z_{*},z\right\rangle} f=0$

> [!note]- Remark
> 原稿中 $z$ 应取在 $B(\delta,z_0)$ 内（而非 $B(\delta,z_*)$）。这样线段 $[z_0,z]$ 含于小圆盘 $B(\delta,z_0)\subset D$，而从星形中心 $z_*$ 连到 $[z_0,z]$ 上每一点的线段也都在 $D$ 中，从而保证了**整个**闭三角形含于 $D$，满足[[18 Goursat 三角形定理|Goursat 三角形定理]]的条件。

**Step 2**

$$
\begin{aligned}&\int_{z_{*}}^{z_{0}} f+\int_{z_{0}}^{z} f+\int_{z}^{z_{*}} f=0\\&\quad \Rightarrow F(z_{0})+\int_{z_{0}}^{z} f-F(z)=0\end{aligned}
$$

> [!note]- Remark
> 这一步采用 $z_*\to z_0\to z\to z_*$ 的方向，与前一行的顶点顺序相反。因为积分为零，两种方向都可以。

**Step 3**

$$
z\in B(\delta,z_{0})\Rightarrow|f(z)-f(z_{0})|<\varepsilon
$$

$$
\begin{aligned}&|\frac{F(z)-F(z_{0})}{z-z_{0}}-f(z_{0})|=|\frac{1}{z-z_{0}}\int_{z_{0}}^{z} f(\zeta)-f(z_{0})d\zeta|\\&\quad <\frac{1}{|z-z_{0}|}\cdot\varepsilon\cdot|z-z_{0}|=\varepsilon\to0\end{aligned}
$$

thus ${F'}=f$

> [!note]- Remark
> 减去的常数 $f(z_0)$ 与 $f(\zeta)$ 同在积分号内。严写为
>
> $$
> \begin{aligned}&\left|\frac{F(z)-F(z_0)}{z-z_0}-f(z_0)\right|\\&\quad \le\sup_{\zeta\in[z_0,z]}|f(\zeta)-f(z_0)|\longrightarrow0.\end{aligned}
> $$

## 证明的直观思路

从一个基点沿任意路径积分，需要先证路径无关。星形域中每个点都有一条指定的直线路径，因此只需比较邻近两条线段上的积分。

从星形中心向邻近的两点 $z_0,z$ 连两条线段，再用短边 $[z_0,z]$ 将它们补成三角形。由 Goursat 定理知该三角形的边界积分为零，从而把两条长边积分之差 $F(z)-F(z_0)$ 转化为短边 $[z_0,z]$ 上的积分；最后只需用 $f$ 在 $z_0$ 处的连续性即可求出导数 $F'(z_0)=f(z_0)$。

## 复盘

### 为什么只需证明三角形的积分为零

一般的闭路可能弯曲甚至自交，直接逐个验证积分为零相当困难。只需考察一族以星形中心为顶点的三角形，便构造出了全局原函数 $F$；随后由[[15 原函数与闭路积分|原函数与闭路积分]]立得所有分段光滑闭路的积分皆为零，从而一举绕开了对一般闭路几何形状的讨论。

## 应用和例子

### 圆盘内的折线路径

![[07 数学插图/复分析专题/圆盘中先水平后竖直的积分路径.png|364]]

以圆心为零，对 $z=x+iy$ 沿 $0\to x\to z$ 定义 $F(z)$。两段都在盘内。$h$ 充分小时记 $b=\Re(z+h)$，$q=b+iy$，则 $x,b,q,z$ 围成的矩形和 $z,q,z+h$ 围成的三角形也在盘内。

![[07 数学插图/复分析专题/两条直角折线相减后只余局部斜边.png|600]]

由矩形与三角形的边界积分均为零，

$$
F(z+h)-F(z)=\int_z^q f(w)\,dw+\int_q^{z+h} f(w)\,dw
=\int_z^{z+h}f(w)\,dw .
$$

因而 $|(F(z+h)-F(z))/h-f(z)|\le\sup_{|w-z|\le |h|}|f(w)-f(z)|\to0$。折线本身不随 $z$ 全纯变化，抵消后仍可求复导数。

---
[[19 星形域|上一页]]　·　[[复分析导读|复分析目录]]　·　[[21 带单点例外的星形域原函数存在性|下一页]]
