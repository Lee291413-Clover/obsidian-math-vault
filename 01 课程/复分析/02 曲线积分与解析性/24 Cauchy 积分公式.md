---
tags:
- math
- 复分析
- 类型/定理
- 细讲
aliases:
- 柯西积分公式
顺序: 39
出处: 复分析.docx
原稿段: 174–180
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## 命题

**Theorem:** analytic $f:D\to\mathbb{C}$ , $D\subset\mathbb{C}$ open, $U_{r}(z_{0}):=\{z\in\mathbb{C}:|z-z_{0}|<r\}$ , $\overline{U}_{r}(z_{0})\subset D$

$\forall z\in U_{r}(z_{0})$ , $f(z)=\frac{1}{2\pi i}\oint_{\alpha}\frac{f(\zeta)}{\zeta-z}d\zeta$ where $\alpha(t)=z_{0}+re^{it}$

## 直观理解

如果知道一个全纯函数沿圆周的所有取值，能否算出它在圆内任意一点的值？对圆心只需取算术平均；对偏离圆心的点，边界上各位置的贡献则需按复权重 $1/(\zeta-z)$ 加权。

代入 $f(\zeta)=\zeta^2$、$z=i$，并取 $\alpha$ 为正向圆周 $|\zeta|=2$，右端积分恰好等于 $f(i)=-1$；反过来，由此即可立刻算出 $\oint_{|\zeta|=2}\frac{\zeta^2}{\zeta-i}\,d\zeta=-2\pi i$。

## proof

**Step 1**

compact $\overline{U}_{r}(z_{0})\Rightarrow\exists R>r$ such that $D\supset U_{R}(z_{0})\supset U_{r}(z_{0})$

then we can assume $D$ is a disk

> [!note]- Remark
> 闭圆盘 $\overline U_r(z_0)$ 是紧集，与开集 $D$ 的闭补集有正距离，因而可以把半径略微扩大到某个 $R>r$ 使 $U_R(z_0)\subset D$（若 $D=\mathbb C$，任取 $R>r$ 即可）。这样就能在开圆盘 $U_R(z_0)$ 内处理整个闭圆盘。

**Step 2**

$$
g(\omega):=\left\{\begin{aligned}&\frac{f(\omega)-f(z)}{\omega-z},\omega\ne z\\&{f'}(z),\omega=z\end{aligned}\right.
$$

is continuous, $\frac{f(\omega)-f(z)}{\omega-z}$ is analytic

> [!note]- Remark
> 在 $\omega=z$ 处，差商极限为 $f'(z)$。这里只得到 $g$ 连续，还没有证明它在该点全纯。若现在求 $g'(z)$，反而牵涉到我们随后才要证明的高阶可微性。

**Step 3**

$$
\begin{aligned}&\oint\frac{f(\zeta)-f(z)}{\zeta-z}d\zeta=0\Rightarrow\oint\frac{f(\zeta)}{\zeta-z}d\zeta\\&\quad =f(z)\oint\frac{1}{\zeta-z}d\zeta=f(z)\cdot2\pi i\end{aligned}
$$

> [!note]- Remark
> 以 $z$ 为星形中心。上一步的圆盘是凸集，$g$ 在其中连续，除 $z$ 外全纯。由[[17 带单点例外的星形域原函数存在性|带单点例外的星形域原函数存在性]]，$\oint_\alpha g\,d\zeta=0$。剩下的积分就是[[23 偏心圆上单极点的积分|偏心圆上单极点的积分]]。

## 证明的直观思路

将 $f(\zeta)/(\zeta-z)$ 当作全纯函数直接应用闭路积分定理，会忽略被圈住的奇点。只有分子在 $z$ 处的常数项会留下这个问题。

$\zeta=z$ 时分母为零。若从分子中减去该点处的函数值 $f(z)$，商便化为熟悉的差商，只需 $f$ 在 $z$ 处复可微即可保证其连续延拓；被减去的常数项则可直接用[[23 偏心圆上单极点的积分|偏心圆上单极点的积分]]算出。

## 复盘

核心在于分离分母零点处的奇性：将分子拆成常数项 $f(z)$ 与在 $z$ 处为零的余项，

$$
\frac{f(\zeta)}{\zeta-z}=\frac{f(z)}{\zeta-z}+\frac{f(\zeta)-f(z)}{\zeta-z}.
$$

第二项的积分为零，第一项则把 $f(z)$ 提取出来。以后分母换成 $(\zeta-z)^{n+1}$ 时，对应的做法是减去 Taylor 多项式，使余项在 $z$ 处具有足够高阶的零点。

令 $z$ 取圆心即得[[25 全纯函数的圆周平均值公式|全纯函数的圆周平均值公式]]；保持 $\alpha$ 不变而让 $z$ 在圆内变动，便可进一步推出[[27 Cauchy 高阶导数公式|Cauchy 高阶导数公式]]。参见[[00 Cauchy 估计与高阶导数|Cauchy 估计与高阶导数]]里的证明顺序。

---
[[23 偏心圆上单极点的积分|上一页]]　·　[[复分析导读|复分析目录]]　·　[[25 全纯函数的圆周平均值公式|下一页]]
