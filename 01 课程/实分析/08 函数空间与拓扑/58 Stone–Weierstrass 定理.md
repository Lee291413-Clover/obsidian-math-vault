---
tags:
- math
- 实分析
- 类型/定理
- 细讲
aliases:
- 斯通–魏尔斯特拉斯定理
顺序: 351
出处: 实分析.docx
原稿段: 1571–1577
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

The Stone-Weierstrass Theorem: $X$ is CH,a closed subalgebra $\mathcal{A}\subset C(X,\mathbb{R})$ separates points

then $\mathcal{A}$ is either 1 or 2

1\. $\mathcal{A}=C(X,\mathbb{R})$ (iff $\mathcal{A}$ contains the constant function)

eg.[a,b]上的多项式一致逼近所有连续函数

2\. $\mathcal{A}=\{f\in C(X,\mathbb{R}):f(x_{0})=0\}$ for some $x_{0}\in X$

eg. $X=[0,1]$ , $\mathcal{A}$ =所有 $f(0)=0$ 的多项式的一致闭包(如 $x,x^{2},x^{3}\ldots$ )

## 直观理解

在 $[0,1]$ 上若只允许使用 $x,x^2,\ldots$ 的有限线性组合，显然无法逼近在 $0$ 处取非零值的函数。原稿的第二种情形表明，除此之外不再有别的障碍；而分离点条件保证了公共零点至多只有一个。

分离点是一个只牵涉两个点的条件，结论却是同时控制整个 $X$ 上的误差。联系二者的是紧性，以及在闭子代数中取有限次最大值与最小值的能力。

## proof

### 有常数的情形

**Step 1**　**让代数对逐点最大、最小封闭。** 任取 $h\in\mathcal A$，设 $M=\|h\|_\infty$。由[[57 绝对值函数的多项式一致逼近|绝对值函数的多项式一致逼近]]，存在多项式列 $\{P_n\}$ 在 $[-M,M]$ 上一致逼近 $|t|$；因 $\mathcal A$ 含常数且对线性运算与乘法封闭，有 $P_n\circ h\in\mathcal A$，结合闭性即得 $|h|\in\mathcal A$，进而对任意 $u,v\in\mathcal A$ 有

$$
\begin{aligned}
\max(u,v)&=\frac{u+v+|u-v|}{2}\in\mathcal A,\\
\min(u,v)&=\frac{u+v-|u-v|}{2}\in\mathcal A.
\end{aligned}
$$

**Step 2**　**在任意两点上做插值。** 给定目标函数 $g\in C(X,\mathbb R)$。对 $x\ne y$，由分离点条件选 $h\in\mathcal A$ 使 $h(x)\ne h(y)$，构造仿射组合（当 $y=x$ 时直接取常数函数 $p_{xx}\equiv g(x)\in\mathcal A$）：

$$
p_{xy}(t)=g(x)+\bigl(g(y)-g(x)\bigr)\frac{h(t)-h(x)}{h(y)-h(x)}\in\mathcal A.
$$

直接代入可知该插值函数在两点精确匹配 $g$：

$$
p_{xy}(x)=g(x),\qquad p_{xy}(y)=g(y).
$$

**Step 3**　**固定 $x$，用有限最大值实现全局下界。** 任取 $\varepsilon>0$。对每个 $y\in X$，因 $p_{xy}-g$ 连续且在 $y$ 处为 $0$，集合

$$
U_y:=\{t\in X:p_{xy}(t)>g(t)-\varepsilon\}
$$

是包含 $y$ 的开集。族 $\{U_y\}_{y\in X}$ 覆盖紧空间 $X$，故存在有限子覆盖 $X=\bigcup_{j=1}^{m}U_{y_j}$。令

$$
q_x:=\max_{1\le j\le m}p_{xy_j}\in\mathcal A,
$$

则对每一点 $t\in X$（必落入某个 $U_{y_j}$）及点 $x$ 有

$$
q_x(t)\ge p_{xy_j}(t)>g(t)-\varepsilon\quad(\forall t\in X),\qquad q_x(x)=\max_{1\le j\le m}p_{xy_j}(x)=g(x).
$$

**Step 4**　**变动 $x$，用有限最小值同时实现全局上界。** 对每个 $x\in X$，因 $q_x(x)=g(x)$ 且 $q_x-g$ 连续，开集

$$
V_x:=\{t\in X:q_x(t)<g(t)+\varepsilon\}
$$

包含 $x$。由 $X$ 的紧性选取有限子覆盖 $X=\bigcup_{i=1}^{k}V_{x_i}$，并令

$$
q:=\min_{1\le i\le k}q_{x_i}\in\mathcal A.
$$

每项 $q_{x_i}$ 均满足共同下界，且对任意 $t\in X$ 至少有一项满足上界（取含 $t$ 的 $V_{x_i}$），因而逐点满足

$$
\forall t\in X:\quad g(t)-\varepsilon<\min_{1\le i\le k}q_{x_i}(t)=q(t)\le q_{x_i}(t)<g(t)+\varepsilon.
$$

由于 $X$ 紧且 $|q-g|$ 连续，它在 $X$ 上达到最大值，于是

$$
\|q-g\|_\infty=\max_{t\in X}|q(t)-g(t)|<\varepsilon.
$$

由 $\varepsilon>0$ 的任意性及 $\mathcal A$ 的闭性即得 $g\in\mathcal A$，从而 $\mathcal A=C(X,\mathbb R)$。

> [!note]- Remark
> 取最大值是为了确保每一点处至少有一个候选函数高于 $g-\varepsilon$，从而得到处处成立的下界；随后取最小值则是为了在每一点处至少有一个候选低于 $g+\varepsilon$，而由于此时所有候选函数 $q_{x_i}$ 均已满足共同下界，取最小值不会破坏下界。

![[实分析08-55 两次有限覆盖怎样把函数夹进误差带.svg]]

### 没有常数时究竟少了什么

**Step 1**　**若无公共零点，则 $1\in\mathcal A$，产生矛盾。** 假设 $\mathcal A$ 不含非零常数，且不存在所有 $h\in\mathcal A$ 的公共零点，则开集族 $\{h\ne0\}_{h\in\mathcal A}$ 覆盖紧空间 $X$。取有限子覆盖 $X=\bigcup_{i=1}^{r}\{h_i\ne0\}$，构造正函数

$$
s:=\sum_{i=1}^{r}h_i^2\in\mathcal A.
$$

因 $s$ 在紧空间 $X$ 上连续且处处严格为正，必存在常数 $0<m\le M<\infty$ 使 $m\le s(x)\le M$。考虑不含常数项的代数元素序列

$$
u_n:=1-\left(1-\frac{s}{M}\right)^n=\sum_{k=1}^{n}\binom{n}{k}(-1)^{k-1}\left(\frac{s}{M}\right)^k\in\mathcal A.
$$

由于在 $X$ 上 $0\le 1-s/M\le 1-m/M<1$，有

$$
\|u_n-1\|_\infty=\left\|\left(1-\frac{s}{M}\right)^n\right\|_\infty\le\left(1-\frac{m}{M}\right)^n\longrightarrow 0\quad(n\to\infty).
$$

由 $\mathcal A$ 的闭性得 $1\in\mathcal A$，矛盾。故必存在公共零点 $x_0\in X$；又因 $\mathcal A$ 分离点，若 $x_1\ne x_0$，则存在 $h\in\mathcal A$ 使 $h(x_1)\ne h(x_0)=0$，故公共零点 $x_0$ 唯一。

> [!note]- Remark
> 在 $[m,M]$ 上有 $0\le(1-s/M)^n\le(1-m/M)^n$。原式看上去用了常数 $1$，但展开时两个常数项抵消，确实只用到了 $s,s^2,\ldots,s^n$。

**Step 2**　**添入常数并归约到情形 1。** 显然 $\mathcal A\subset\{f\in C(X,\mathbb R):f(x_0)=0\}$。反之，设 $g\in C(X,\mathbb R)$ 满足 $g(x_0)=0$，考虑添入常数后的闭子代数

$$
\widetilde{\mathcal A}:=\overline{\mathcal A+\mathbb R\cdot 1}.
$$

$\widetilde{\mathcal A}$ 含常数 $1$ 且仍分离点，由情形 1 知 $\widetilde{\mathcal A}=C(X,\mathbb R)$，故存在 $a_n\in\mathcal A$ 与 $c_n\in\mathbb R$ 使 $\|a_n+c_n-g\|_\infty\to0$。在 $x_0$ 处求值并利用 $a_n(x_0)=g(x_0)=0$，得到常数项收敛于 $0$：

$$
|c_n|=|a_n(x_0)+c_n-g(x_0)|\le\|a_n+c_n-g\|_\infty\longrightarrow 0,
$$

再用三角不等式便得

$$
\|a_n-g\|_\infty\le\|a_n+c_n-g\|_\infty+|c_n|\longrightarrow 0.
$$

由 $\mathcal A$ 的闭性即得 $g\in\mathcal A$，于是 $\mathcal A=\{f\in C(X,\mathbb R):f(x_0)=0\}$。

## 证明的直观思路

先假设代数含有常数 $1$。利用分离点条件对任意两点做一次仿射变换，便能构造出在这两处与目标函数完全相等的代数元素；随后先固定一点取有限个函数的最大值以获得全局下界，再取有限个函数的最小值以获得全局上界。若不含常数，则先检验是否必有公共零点，再临时添入常数归约到前一种情形。

## 复盘

### 回看例子

原稿的两例都定义在闭区间上：全部多项式的一致闭包是全体连续函数，而只用 $x,x^2,\ldots$ 的线性组合时，所缺的恰好是在 $0$ 处取非零值的函数，见[[59 分离点实函数代数的稠密性分类|分离点实函数代数的稠密性分类]]。

若目标函数 $g$ 满足 $g(0)\ne0$，则它到第二类闭代数的距离恰好为 $|g(0)|$：考察函数在 $0$ 处的取值即得该下界，而 $g-g(0)$ 属于该代数，误差刚好取到这个下界。

## 其它视角

### 紧区间上的矩如何确定测度

设 $\mu,\nu$ 是 $[a,b]$ 上的有限正 Borel 测度。若所有非负整数阶矩都相同，
$$
\int_a^b x^k\,d\mu=\int_a^b x^k\,d\nu\qquad(k=0,1,2,\ldots),
$$
那么二者相等。这里 $k=0$ 比较的是总质量。

由线性性，所有多项式的积分相同。给定连续实函数 $f$，用本页定理取多项式 $p_n$ 一致逼近 $f$。于是
$$
\left|\int f\,d\mu-\int f\,d\nu\right|
\le\bigl(\mu([a,b])+\nu([a,b])\bigr)\|f-p_n\|_\infty\longrightarrow0.
$$
再用[[24 正线性泛函的 Riesz 表示定理|正线性泛函表示的唯一性]]，或者从下方逼近开集的指示函数，就有 $\mu=\nu$。

紧区间在此承担了实质工作。在整条实线上，即使一个连续函数有界，也未必能被多项式一致逼近。例如任何非常数多项式与 $e^{-x^2}$ 的一致距离都是无穷。因而要把矩问题推广到无界区间，必须另行研究尾部。

## 可提炼出的技术和思想

[[上下包络与单侧逼近]]在这里能用有限次最大、最小运算完成。固定 $x$ 后，让每个候选在 $x$ 处都等于 $f(x)$，取最大值就能同时满足各处的下界。再让 $x$ 变化，取最小值以补足各处的上界。两次都用紧性选出有限多个函数，因而只需代数对有限的格运算封闭。

只保留逐点最大和最小运算，就能抽出[[14 连续函数格的两点逼近判据与距离坐标|连续函数格的两点逼近判据与距离坐标]]中不依赖乘法的部分。

## 应用和例子

### 紧度量空间上连续函数空间的可分性

取紧度量空间 $K$，令 $x_n$ 为可数稠密点列。函数 $u_n(x)=d(x,x_n)$ 分离点，因为沿 $x_{n_j}\to x$ 有
$$
u_{n_j}(x)\to0,\qquad u_{n_j}(y)\to d(y,x)>0\quad(y\ne x).
$$
由定理，有限多个 $u_n$ 的实系数多项式连同常数在 $C(K,\mathbb R)$ 中稠密。每个单项式在 $K$ 上有界，逐个系数改用有理数逼近，便得到可数稠密族。复值情形分别处理实部和虚部即可。

反过来，若紧 Hausdorff 空间的 $C(K,\mathbb R)$ 有可数稠密族，利用连续函数分离点，该族也分离点。先将各函数除以 $1+\|f_n\|_\infty$，再用[[47 局部紧空间的可数基与度量化|可数个坐标构造度量]]，即知 $K$ 可度量化。

---
[[57 绝对值函数的多项式一致逼近|上一页]]　·　[[实分析导读|实分析目录]]　·　[[59 分离点实函数代数的稠密性分类|下一页]]
