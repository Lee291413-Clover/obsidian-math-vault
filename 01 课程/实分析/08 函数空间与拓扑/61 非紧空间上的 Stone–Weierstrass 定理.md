---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 354
出处: 实分析.docx
原稿段: 1585–1587
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

**Theorem:**  $X$ (非紧)is LCH,a closed subalgebra $\mathcal{A}\subset C_{0}(X,\mathbb{R})$ separates points,then either

$\mathcal{A}=C_{0}(X,\mathbb{R})$ or $\mathcal{A}=\{f\in C_{0}(X,\mathbb{R}):f(x_{0})=0\}$ for some $x_{0}\in X$

## 直观理解

把 $X$ 补成紧空间后，每个 $C_0$ 函数都会在新添的无穷远点 $\infty$ 处取零；如果代数原本在 $X$ 中就有一个公共零点 $x_0$，单点紧化反而多出了一对任何函数都无法区分的点 $(x_0,\infty)$。

## proof

在单点紧化 $X^*=X\cup\{\infty\}$ 上，对每个 $f\in\mathcal A$ 定义延拓 $\tilde f:X^*\to\mathbb R$ 为

$$
\tilde f(x)=\begin{cases} f(x), & x\in X, \\ 0, & x=\infty, \end{cases}
\qquad \widetilde{\mathcal A}:=\{\tilde f:f\in\mathcal A\}.
$$

由[[16 紧支撑与无穷远消失|紧支撑与无穷远消失]]，映射 $f\mapsto\tilde f$ 是从 $C_0(X,\mathbb R)$ 到 $\{h\in C(X^*,\mathbb R):h(\infty)=0\}$ 的等距代数同构（$\|\tilde f\|_\infty=\|f\|_\infty$），故 $\widetilde{\mathcal A}$ 是 $C(X^*,\mathbb R)$ 中的闭子代数。

**Step 1**　**情形一：$\mathcal A$ 在 $X$ 内无公共零点。** 对任意 $x\in X$，存在 $f\in\mathcal A$ 使 $f(x)\ne0$，于是

$$
\tilde f(x)=f(x)\ne 0=\tilde f(\infty),
$$

即每个 $x\in X$ 均可与 $\infty$ 分离；结合 $\mathcal A$ 在 $X$ 上分离点，可知 $\widetilde{\mathcal A}$ 在紧 Hausdorff 空间 $X^*$ 上分离点，且唯一的公共零点为 $\infty$。应用紧空间版 [[58 Stone–Weierstrass 定理|Stone–Weierstrass 定理]]即得

$$
\widetilde{\mathcal A}=\{h\in C(X^*,\mathbb R):h(\infty)=0\}\Longrightarrow \mathcal A=C_0(X,\mathbb R).
$$

**Step 2**　**情形二：$\mathcal A$ 在 $X$ 内有公共零点 $x_0$。** 此时对一切 $f\in\mathcal A$ 均有 $\tilde f(x_0)=0=\tilde f(\infty)$，而分离点保证了 $x_0$ 是 $X$ 内唯一的公共零点。在 $X^*$ 上令等价关系仅黏合 $x_0\sim\infty$，记商空间与商映射为

$$
Z:=X^*/\{x_0,\infty\},\qquad q:X^*\longrightarrow Z,\qquad z_0:=q(x_0)=q(\infty).
$$

$Z$ 作为紧空间的连续像仍是紧空间。为验证 Hausdorff 性：若 $z\in Z\setminus\{z_0\}$ 对应原像 $x\in X\setminus\{x_0\}$，则 $\{x\}$ 与闭集 $\{x_0,\infty\}$ 在紧 Hausdorff 空间 $X^*$（从而正规）中可被不相交开集 $U,V$ 分离，且 $U,V$ 均为 $q$-饱和开集，故 $q(U),q(V)$ 分离 $z$ 与 $z_0$；对任意不同的 $z_1,z_2\in Z\setminus\{z_0\}$，在开集 $X^*\setminus\{x_0,\infty\}$ 中取不相交开邻域即可分离。从而 $Z$ 是紧 Hausdorff 空间。

**Step 3**　**沿商映射下降并拉回。** 因每个 $\tilde f\in\widetilde{\mathcal A}$ 在等价类 $\{x_0,\infty\}$ 上取常值 $0$，由[[商空间泛性质（良定义性）]]存在唯一的连续函数 $\bar f\in C(Z,\mathbb R)$ 满足 $\tilde f=\bar f\circ q$，且保上确界范数：

$$
\|\bar f\|_\infty=\sup_{z\in Z}|\bar f(z)|=\sup_{x\in X^*}|\tilde f(x)|=\|f\|_\infty.
$$

记 $\overline{\mathcal A}:=\{\bar f:f\in\mathcal A\}\subset C(Z,\mathbb R)$，则 $\overline{\mathcal A}$ 是闭子代数、在 $Z$ 上分离点且以 $z_0$ 为公共零点。由紧空间版定理得

$$
\overline{\mathcal A}=\{\phi\in C(Z,\mathbb R):\phi(z_0)=0\}.
$$

对任意 $g\in C_0(X,\mathbb R)$ 且 $g(x_0)=0$，其延拓 $\tilde g$ 满足 $\tilde g(x_0)=\tilde g(\infty)=0$，故下降为 $\bar g\in\overline{\mathcal A}$，拉回即得 $g\in\mathcal A$，于是

$$
\mathcal A=\{f\in C_0(X,\mathbb R):f(x_0)=0\}.
$$

## 证明的直观思路

先作[[76 单点紧化|单点紧化]]：若代数在 $X$ 内没有公共零点，则可直接套用紧空间版本；若有公共零点 $x_0$，则把 $x_0$ 与 $\infty$ 黏合为同一点，恰好消去唯一无法分离的点对。

## 复盘

### 为什么恰好合并这两个点

记商映射为 $q:X^*\to Z$。沿 $q$ 拉回的连续函数，恰好就是 $X^*$ 上满足 $h(x_0)=h(\infty)$ 的连续函数；在合并点处再施加取零条件，便恰好同时等价于 $h(x_0)=0$ 与在无穷远处消失，没有引入任何多余限制。这一商空间化归思路同样适用于其他逼近问题：先找出候选函数族无法区分的等价类，再考察在商空间上是否分离点。

![[实分析08-58 把公共零点与无穷远点粘合.svg]]

---
[[60 复函数代数的 Stone–Weierstrass 定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[01 半范数、范数与 Banach 空间|下一页]]
