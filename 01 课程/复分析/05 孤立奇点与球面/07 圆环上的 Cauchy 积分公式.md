---
tags:
- math
- 复分析
- 类型/引理
- 细讲
顺序: 122
出处: 复分析.docx
原稿段: 422–428
同一原稿另引: 413–415
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## lemma

Laurent Decomposition:analytic $f$ defined on $A:=\{z\in\mathbb{C}:0\le r<|z|<R\le\infty\}$

then $f(z)=g(z)+h(1/z)$ ,analytic $g:U_{R}(0)\to\mathbb{C}$ ,analytic $h:U_{1/r}(0)\to\mathbb{C}$

if $h(0)=0$ ,the decomposition is unique

## 直观理解

### 圆环上的积分表示

设 $f$ 在 $r<|\zeta|<R$ 全纯，选 $r<\rho<|z|<P<R$。两条积分圆周都按逆时针方向，则

$$
f(z)=\frac1{2\pi i}\oint_{|\zeta|=P}\frac{f(\zeta)}{\zeta-z}\,d\zeta-\frac1{2\pi i}\oint_{|\zeta|=\rho}\frac{f(\zeta)}{\zeta-z}\,d\zeta.
$$

## proof

**Step 1**

existence:choose $\rho$ , $P$ with $r<\rho<P<R$

$\forall z\in A$ ,def 

$$
G(\zeta):=\left\{\begin{aligned}&\frac{f(\zeta)-f(z)}{\zeta-z},\zeta\ne z\\&{f'}(\zeta),\zeta=z\end{aligned}\right.\text{,}
$$

$G$ is analytic on $A$ , $\oint_{|\zeta|=\rho} G=\oint_{|\zeta|=P} G$ since

> [!note]- Remark
> 不能直接对 $f(\zeta)/(\zeta-z)$ 套用环带上的积分不变性，因为 $\zeta=z$ 在环带内部构成极点。原稿改取差商 $G(\zeta)=(f(\zeta)-f(z))/(\zeta-z)$，并在 $\zeta=z$ 处补为 $f'(z)$（原稿此处误写为 $f'(\zeta)$）。由 $f$ 在 $z$ 处的 Taylor 展开，$G$ 在整个环带 $A$ 上全纯。

**Step 2**

![[圆环两条积分路径与六块剖分.svg]]

$$
\oint_{|\zeta|=P} G-\oint_{|\zeta|=\rho} G=\sum_{1}^{n}\oint_{\overline{\alpha}_{i}} G=\sum_{1}^{n}0=0
$$

for any analytic $G$

> [!note]- Remark
> **先看图中的两圈剖分。** 对环带上全纯的 $G$，可用有限个含于 $A$ 的开圆盘覆盖紧闭环带 $\rho\le|\zeta|\le P$，再按 Lebesgue 数将径向与角向足够细地剖分成小块，使每块都落在某个全纯圆盘中，从而每块边界上的积分都为零。求和时相邻小块的公共边沿相反方向各走一次而相互抵消，最终只留逆时针的外圈与顺时针的内圈，于是两个同向圆周上的积分相等。

**Step 3**

$$
\begin{aligned}&\oint_{|\zeta|=\rho}\frac{f(\zeta)}{\zeta-z}d\zeta-f(z)\oint_{|\zeta|=\rho}\frac{1}{\zeta-z}d\zeta\\&\quad =\oint_{|\zeta|=P}\frac{f(\zeta)}{\zeta-z}d\zeta-f(z)\oint_{|\zeta|=P}\frac{1}{\zeta-z}d\zeta\end{aligned}
$$

**Step 4**

fix $z\in A$ ,let $\rho<|z|<P$ ,then $\oint_{|\zeta|=\rho}\frac{1}{\zeta-z}d\zeta=0$ , $\oint_{|\zeta|=P}\frac{1}{\zeta-z}d\zeta=2\pi i$

$$
\begin{aligned}&f(z)=\frac{1}{2\pi i}\oint_{|\zeta|=P}\frac{f(\zeta)}{\zeta-z}d\zeta-\frac{1}{2\pi i}\oint_{|\zeta|=\rho}\frac{f(\zeta)}{\zeta-z}d\zeta:\\&\quad =g(z)+h(1/z)\end{aligned}
$$

> [!note]- Remark
> 点 $z$ 位于内圈之外、外圈之内。因此 $1/(\zeta-z)$ 在内圈及其内部全纯，积分为零；对外圈则由[[29 偏心圆上单极点的积分|偏心圆上单极点的积分]]得 $2\pi i$。

## 证明的直观思路

圆盘只有一条外边界，而圆环还有一条内边界。先用差商减去 $f(z)$，使被积函数在环带内处处全纯；再把两圈之间的闭环带剖分成足够细的小块，每块边界上的积分皆为零，拼合后内部边两两抵消，仅剩外圈与内圈；最后还原减去的 $f(z)$ 一项。

## 复盘

### 为什么内圈要减去

内圈前的负号源于[[三角剖分的内部边界抵消|边界定向]]：使环带位于边界左侧时，外圈逆时针而内圈须顺时针；若内圈本身改按顺时针参数化，则两项直接相加。

下一页[[08 圆环上的 Laurent 分解|圆环上的 Laurent 分解]]将进一步说明，这两个积分何以分别对应可向内和向外延拓的两部分。

## 其它视角

![[07 数学插图/复分析专题/内外圆周的相反方向与圆环核展开.png|600]]

图中 $C,D$ 单独看都逆时针，作为环域的边界却是 $C-D$，因为行进时环域必须在左边。取圆心为原点，$Z\in C$，$W\in D$。若 $|W|<|z|<|Z|$，则

$$
\frac1{Z-z}=\frac1Z\frac1{1-z/Z},\qquad
-\frac1{W-z}=\frac1z\frac1{1-W/z}.
$$

两个比值的模都小于一。在固定的两条圆周上展开几何级数并逐项积分，外圆与内圆的贡献分别是

$$
\begin{aligned}
\frac1{2\pi i}\oint_C\frac{f(Z)}{Z-z}\,dZ
&=\sum_{n\ge0}z^n\frac1{2\pi i}\oint_C\frac{f(Z)}{Z^{n+1}}\,dZ,\\
-\frac1{2\pi i}\oint_D\frac{f(W)}{W-z}\,dW
&=\sum_{n\ge0}z^{-n-1}\frac1{2\pi i}\oint_D W^nf(W)\,dW .
\end{aligned}
$$

前一项产生正则部分，后一项产生负幂。内圆以内的问号无需填上，两个积分只依赖圆环中的值。

---
[[06 极点的模极限刻画|上一页]]　·　[[复分析导读|复分析目录]]　·　[[08 圆环上的 Laurent 分解|下一页]]
