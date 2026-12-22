---
tags:
- math
- 复分析
- 类型/定理
- 细讲
顺序: 123
出处: 复分析.docx
原稿段: 429–433
同一原稿另引: 413–415
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## theorem

Laurent Decomposition:analytic $f$ defined on $A:=\{z\in\mathbb{C}:0\le r<|z|<R\le\infty\}$

then $f(z)=g(z)+h(1/z)$ ,analytic $g:U_{R}(0)\to\mathbb{C}$ ,analytic $h:U_{1/r}(0)\to\mathbb{C}$

if $h(0)=0$ ,the decomposition is unique

## 直观理解

### 两个圆周上的积分与 Laurent 展开的两部分

在[[07 圆环上的 Cauchy 积分公式|圆环上的 Cauchy 积分公式]]中，内圈上 $|\zeta|=\rho<|z|$，外圈上 $|\zeta|=P>|z|$。为了把 Cauchy 核展开成收敛的几何级数，公比的模长必须小于 $1$，因此内外两圈需要分开处理。

## proof

**Step 1**

$$
\begin{aligned}&g(z):=\frac{1}{2\pi i}\oint_{|\zeta|=P}\frac{f(\zeta)}{\zeta-z}d\zeta\\&\quad =\frac{1}{2\pi i}\sum_{0}^{\infty}(\oint_{|\zeta|=\rho}\frac{f(\zeta)}{\zeta^{n+1}}d\zeta)z^{n}:=\sum_{0}^{\infty} a_{n}z^{n}\end{aligned}
$$

> [!note]- Remark
> 在 $|\zeta|=P$ 上将 Cauchy 核展开为 $\frac{1}{\zeta-z}=\sum_{n\ge0}z^n/\zeta^{n+1}$，由一致收敛性逐项积分，首先得到沿外圈 $|\zeta|=P$ 的系数积分。原稿中将其半径换为 $\rho$ 是合法的，因为被积函数 $f(\zeta)/\zeta^{n+1}$ 在两圆周所夹的闭环带上全纯，由 Cauchy 积分定理两圈积分值相等。

**Step 2**

$$
\frac{1}{z-\zeta}=\frac{1}{z}\cdot\frac{1}{1-\zeta/z}=\frac{1}{z}\sum_{0}^{\infty}\left(\frac{\zeta}{z}\right)^{n}=\sum_{0}^{\infty}\frac{\zeta^{n}}{z^{n+1}}
$$

$$
\begin{aligned}&h(1/z):=-\frac{1}{2\pi i}\oint_{|\zeta|=\rho}\frac{f(\zeta)}{\zeta-z}d\zeta\\&\quad =\frac{1}{2\pi i}\sum_{1}^{\infty}(\oint_{|\zeta|=\rho} f(\zeta)\zeta^{n-1}d\zeta)z^{-n}:=\sum_{1}^{\infty} b_{n}z^{-n}\end{aligned}
$$

> [!note]- Remark
> 将内圈积分前的负号并入分母，化为 $1/(z-\zeta)$ 后再按 $\zeta/z$ 展开。所得级数从 $z^{-1}$ 项起，不含常数项，因此 $h(0)=0$ 自动满足。

**Step 3**

def $a_{-n}:=b_{n}$ ,thus $a_{n}=\frac{1}{2\pi i}\oint_{|\zeta|=\rho}\frac{f(\zeta)}{\zeta^{n+1}}d\zeta$ , $n\in\mathbb{Z}$ , $f(z)=\sum_{-\infty}^{\infty} a_{n}z^{n}$

## 证明的直观思路

同一个几何级数不能同时适用于内外两条边界，因为 $|z/\zeta|$ 在两圈上分居 $1$ 的两侧。先选模长较小的比值作公比，正幂与负幂就分别出现了。

外圈按 $z/\zeta$ 展开，内圈按 $\zeta/z$ 展开。两者的公比模长均严格小于 $1$，但 $z$ 分别处在分子和分母，因此外圈产生非负次幂，内圈产生负次幂。

## 复盘

### 为什么得到的定义域能扩大到整个圆盘

外圈的几何级数在每个闭圆盘 $|z|\le s<P$ 上一致收敛，内圈的级数则在每个区域 $|z|\ge s>\rho$ 上一致收敛；而且系数积分与所选圆周半径无关。分别令 $P\uparrow R$ 与 $\rho\downarrow r$，便知 $g$ 在 $|z|<R$ 上全纯，$h$ 在 $|w|<1/r$ 上全纯，由此补全了[[09 圆环上的 Laurent 分解与唯一性|圆环上的 Laurent 分解与唯一性]]的存在性证明。

例如 $1/(z-1)$ 在 $|z|<1$ 中展开为 $-\sum_{n\ge0}z^n$，在 $|z|>1$ 中展开为 $\sum_{n\ge1}z^{-n}$：展开中心相同，所在圆环不同，Laurent 系数也完全不同。

---
[[07 圆环上的 Cauchy 积分公式|上一页]]　·　[[复分析导读|复分析目录]]　·　[[09 圆环上的 Laurent 分解与唯一性|下一页]]
