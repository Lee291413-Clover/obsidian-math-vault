---
tags:
- math
- 复分析
- 类型/定理
- 细讲
顺序: 63
出处: 复分析.docx
原稿段: 198–204
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## theorem

Morera’s Theorem: $D\subset\mathbb{C}$ open,continuous $f:D\to\mathbb{C}$ , $\forall\left\langle z_{1},z_{2},z_{3}\right\rangle\subset D$

$\int_{\left\langle z_{1},z_{2},z_{3}\right\rangle} f=0$ then $f$ is analytic

三角形条件指闭三角形整体含于 $D$。结合[[18 Goursat 三角形定理|Goursat 三角形定理]]，这提供了一个只涉及连续性与曲线积分的全纯判据。

## proof

**Step 1**

$\forall z_{0}\in D$ , $\exists$ open $U_{\varepsilon}(z_{0})\subset D$ , $\int_{\left\langle z_{1},z_{2},z_{3}\right\rangle} f=0\Rightarrow\int f$ 路径无关

let $F(z):=\int_{\sigma(z_{0},z)} f(\zeta)d\zeta$ , $\sigma(z_{0},z)$ is the line segment

> [!note]- Remark
> 这里的路径无关只需在小圆盘 $U_\varepsilon(z_0)$ 内使用。对盘内任意两点 $z$ 与 $z+h$，由于圆盘是凸集，整个闭三角形 $\langle z_0,z,z+h\rangle$ 都含于盘内；由题设积分为零，直接得到
>
> $$
> F(z+h)-F(z)=\int_{[z,z+h]}f(\zeta)\,d\zeta.
> $$
>
> 后续求导只需用到这一等式。

**Step 2**

$$
\begin{aligned}&|\frac{F(z+h)-F(z)}{h}-f(z)|\\&\quad =|\frac{1}{h}\int_{\sigma(z,z+h)}(f(\zeta)-f(z))d\zeta|<\frac{1}{|h|}\cdot\varepsilon\cdot|h|\to0\end{aligned}
$$

> [!note]- Remark
> 由[[07 复线积分与 ML 估计|复线积分与 ML 估计]]，
>
> $$
> \begin{aligned}&\left|\frac{F(z+h)-F(z)}h-f(z)\right|\\&\quad \le\sup_{\zeta\in[z,z+h]}|f(\zeta)-f(z)|\longrightarrow0.\end{aligned}
> $$
>
> 右端趋零只用了 $f$ 的连续性。

**Step 3**

${F'}=f$ ,since $z_{0}$ is arbitrary, $F$ analytic in $D$ $\Rightarrow f$ analytic in $D$

> [!note]- Remark
> 由[[33 Cauchy 高阶导数公式|Cauchy 高阶导数公式]]，$F$ 的导数 $f$ 在这个圆盘上全纯。任取 $z_0$ 都能这样做，故 $f$ 在 $D$ 全纯。各圆盘上构造的 $F$ 可以不同。

## 证明的直观思路

沿每条三角形边界积分为零，乍看没有提供点态差商的信息。积分却直接涉及原函数的增量，适合先向上求一次原函数。

不直接计算 $f$ 的差商，而是先在小圆盘上沿线段积分构造候选原函数 $F$；利用三角形积分为零证明 $F'=f$，再由全纯函数的导数仍全纯推出 $f$ 全纯。

## 复盘

原稿的路径无关只需在小圆盘内成立。比如 $\mathbb C^*$ 上的 $1/z$ 满足本定理的三角形条件，沿单位圆积分却不为零。局部原函数无须拼成一个全域原函数。

**为什么常用它证明极限全纯？** 对积分取极限只需控制曲线上的误差，直接对差商取极限还要处理一个趋零的分母。见[[04 全纯函数列的局部一致极限|全纯函数列的局部一致极限]]。

## 应用和例子

若上下两侧分别全纯，在实轴上连续相接，即使边界导数未知，也能把三角形平移到一侧再取极限。[[06 Schwarz 反射原理与全纯函数的拼接|Schwarz 反射原理]]正是先构造连续的另一半，再用这个判据拼接。

[[07 固定形状围道的 Morera 定理|固定形状的 Morera 定理]]说明只用圆周或等边三角形也足够。其关键是 $\bar z$ 沿一周的积分能检出非零的有向面积。

---
[[35 Legendre 多项式的 Laplace 积分表示|上一页]]　·　[[复分析导读|复分析目录]]　·　[[37 整函数|下一页]]
