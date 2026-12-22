---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 353
出处: 实分析.docx
原稿段: 1581–1584
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

The complex Stone-Weierstrass Theorem: $X$ is CH,a closed subalgebra $\mathcal{A}\subset C(X,\mathbb{C})$ separates

points,and $f\in\mathcal{A}\Rightarrow\overline{f}\in\mathcal{A}$

then either $\mathcal{A}=C(X,\mathbb{C})$ or $\mathcal{A}=\{f\in C(X,\mathbb{C}):f(x_{0})=0\}$ for some $x_{0}\in X$

## 直观理解

实函数版本的证明依赖实数的大小次序（取最大值与最小值），复数域上没有这样的序结构；但如果能把每个复函数拆成仍留在代数内的实部与虚部，就能直接化归到实版本——共轭封闭恰好保证了这一点。

## proof

**Step 1**　定义实值子集 $\mathcal A_{\mathbb R}:=\mathcal A\cap C(X,\mathbb R)$。由于 $\mathcal A$ 与 $C(X,\mathbb R)$ 均是一致闭的实子代数，其交 $\mathcal A_{\mathbb R}$ 亦为 $C(X,\mathbb R)$ 的闭实子代数。对任意 $h\in\mathcal A$，利用共轭封闭性 $\bar h\in\mathcal A$，有

$$
\Re h=\frac{h+\bar h}{2}\in\mathcal A_{\mathbb R},\qquad \Im h=\frac{h-\bar h}{2i}\in\mathcal A_{\mathbb R}.
$$

进而对任意 $x\ne y$，取 $h\in\mathcal A$ 使 $h(x)\ne h(y)$，由 $h=\Re h+i\,\Im h$ 可知

$$
h(x)\ne h(y)\Longrightarrow \Re h(x)\ne\Re h(y)\;\text{ 或 }\;\Im h(x)\ne\Im h(y),
$$

故 $\mathcal A_{\mathbb R}$ 分离点。

**Step 2**　对 $\mathcal A_{\mathbb R}$ 应用[[58 Stone–Weierstrass 定理|Stone–Weierstrass 定理]]，得两种可能：

$$
\mathcal A_{\mathbb R}=C(X,\mathbb R)\qquad\text{或}\qquad \mathcal A_{\mathbb R}=\{u\in C(X,\mathbb R):u(x_0)=0\}\quad(\exists x_0\in X).
$$

又因 $\mathcal A$ 是复线性空间且对每个 $h\in\mathcal A$ 均有 $\Re h,\Im h\in\mathcal A_{\mathbb R}$，故有分解

$$
\mathcal A=\mathcal A_{\mathbb R}+i\mathcal A_{\mathbb R}=\{u+iv:u,v\in\mathcal A_{\mathbb R}\}.
$$

将上一步的两种情形分别代入即得：

$$
\mathcal A=
\begin{cases}
C(X,\mathbb R)+iC(X,\mathbb R)=C(X,\mathbb C), \\[4pt]
\{u+iv\in C(X,\mathbb C):u(x_0)=v(x_0)=0\}=\{f\in C(X,\mathbb C):f(x_0)=0\}.
\end{cases}
$$

## 证明的直观思路

考察实值子代数 $\mathcal A_{\mathbb R}=\mathcal A\cap C(X,\mathbb R)$，先验证它依然分离点，再用实版本对其分类，最后由实部与虚部还原出整个复代数。

## 复盘

复代数的线性运算并不自动允许取实部。只有能同时使用 $f$ 和 $\bar f$，才有 $\Re f=(f+\bar f)/2$ 和 $\Im f=(f-\bar f)/(2i)$。这样才能将复值逼近归约为两个实值逼近问题。

## 补充

### 少了共轭封闭会怎样

为什么必须要求共轭封闭？在单位圆周上，关于 $z$ 的复多项式分离点且含常数，但无法一致逼近 $\bar z$：每个多项式沿正向单位圆周的积分均为 $0$，而 $\int_{|z|=1}\bar z\,dz=\int_{|z|=1}dz/z=2\pi i$；由[[07 复线积分与 ML 估计|复线积分与 ML 估计]]，一致收敛会保持积分值，故产生矛盾。

取这些多项式的一致闭包，便得到一个闭的、分离点且含常数 $1$ 的真子代数，它既非全空间，也不属于第二种情形。

## 高阶/现代视角

### 圆周上的 Fourier 系数与测度唯一性

单位圆周 $\mathbb T=\{z:|z|=1\}$ 上，$\overline z=z^{-1}$。因此把关于 $z$ 的多项式补到对共轭封闭，恰好会引入所有负幂。所得代数为
$$
\mathcal A=\left\{\sum_{k=-N}^N c_k z^k:N\ge0\right\}.
$$
它含有常数，能分离点，故其一致闭包是 $C(\mathbb T)$。写 $z=e^{i\theta}$，这就是三角多项式的一致稠密性。

若两个有限正 Borel 测度在每个 $z^k$ 上的积分相同，$k\in\mathbb Z$，则在每个三角多项式上的积分相同。一致逼近后即知它们在全部连续函数上的积分相同，由[[24 正线性泛函的 Riesz 表示定理|Riesz 表示的唯一性]]，两个测度相等。

特别地，若连续函数 $f$ 的全部 Fourier 系数都为零，取三角多项式 $p_j\to\bar f$ 一致，就有 $\int_0^{2\pi}f(e^{i\theta})p_j(e^{i\theta})\,d\theta=0$，故 $\int_0^{2\pi}|f(e^{i\theta})|^2\,d\theta=0$，于是 $f\equiv0$。这里使用的是**存在**一致逼近的三角多项式，整个论证没有要求 $f$ 自己的 Fourier 部分和一致收敛。

---
[[59 分离点实函数代数的稠密性分类|上一页]]　·　[[实分析导读|实分析目录]]　·　[[61 非紧空间上的 Stone–Weierstrass 定理|下一页]]
