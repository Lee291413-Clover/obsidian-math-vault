---
tags:
- math
- 复分析
- 类型/定理
- 细讲
aliases:
- 儒歇定理
- Rouche 定理
顺序: 171
出处: 复分析.docx
原稿段: 562–565
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## theorem

Rouche’s Theorem:analytic $f$ , $g$ ,elementary domain $D$ , $\forall z\in \operatorname{int}(\alpha)$ , $\chi(\alpha;z)=1$ $f$ , $f+g$

have finitely many zeros in $D$ ,assume $|g(\zeta)|\le|f(\zeta)|$ for $\zeta\in \operatorname{Image}\alpha$

then $f$ , $f+g$ have no zeros in $\operatorname{Image}\alpha$ , $N_{f}(0)=N_{f+g}(0)$ in $\operatorname{int}(\alpha)$

> [!note]- Remark　原稿中的非严格不等式需要补条件
> 仅有 $|g|\le|f|$ 并不能推出边界无零点：在单位圆周上取 $f(z)=z$、$g(z)=-1$，两者模长相等，而 $f+g$ 在 $z=1$ 处为零。下面先就严格不等式 $|g|<|f|$ 证明；若额外已知 $f$ 与 $f+g$ 在边界上均无零点，非严格形式同样成立。

## 直观理解

例如在 $|z|=1$ 上，$|z^5+1|\le 2<3=|3z|$，因此 $z^5+3z+1$ 与 $3z$ 在单位圆盘内同有 $1$ 个零点。选取主项取决于指定圆周上的模长大小，最高次项未必占优。

## proof

**Step 1**　构造线性同伦 $F_t(z):=f(z)+t\,g(z)$（$t\in[0,1]$）。在边界 $\operatorname{Image}\alpha$ 上由反三角不等式与严格假设 $|g|<|f|$ 得：

$$
|F_t(\zeta)| = |f(\zeta)+t\,g(\zeta)| \ge |f(\zeta)| - t|g(\zeta)| \ge |f(\zeta)| - |g(\zeta)| > 0 \qquad (\zeta\in\operatorname{Image}\alpha).
$$

因此对一切 $t\in[0,1]$，$F_t$ 在边界 $\operatorname{Image}\alpha$ 上均无零点。

**Step 2**　用积分计数内部零点并应用连通性。由[[24 辐角原理|辐角原理]]，$F_t$ 在 $\operatorname{int}(\alpha)$ 内按重数计的零点总数为：

$$
N(t) = \frac{1}{2\pi i}\oint_\alpha \frac{F_t'(\zeta)}{F_t(\zeta)}\,d\zeta = \frac{1}{2\pi i}\oint_\alpha \frac{f'(\zeta)+t\,g'(\zeta)}{f(\zeta)+t\,g(\zeta)}\,d\zeta \in \mathbb{Z}_{\ge 0}.
$$

由于 $|F_t(\zeta)|$ 在紧集 $[0,1]\times\operatorname{Image}\alpha$ 上连续且恒正，存在统一的正下界，故被积函数关于 $(t,\zeta)$ 联合连续，从而 $N(t)$ 在 $[0,1]$ 上连续；又因 $N(t)$ 仅取整数值，必为常数：

$$
N:[0,1]\to\mathbb{Z}\text{ 连续} \implies N(t)\equiv\text{常数} \implies N_f(0)=N(0)=N(1)=N_{f+g}(0).
$$

参见[[连通性下的离散不变量]]。

## 证明的直观思路

用线性同伦 $F_t=f+tg$（$t\in[0,1]$）将扰动 $g$ 连续地加到 $f$ 上。边界不等式阻止零点在形变过程中穿过边界；内部零点虽可能合并或分裂，按重数计的总数却是一个随 $t$ 连续变化的整数，因而必为常数。

## 复盘

边界估计的职责是保证整个变形过程中零点都不能穿过边界。曲线内部的零点可以移动、合并或分裂，所以守恒的是按重数计算的总数，单个根的位置并不固定。

## 补充

### 回到非严格形式

若仅有 $|g|\le|f|$，但额外已知 $f$ 与 $f+g$ 在边界上均非零，则当 $0\le t<1$ 时有 $|F_t|\ge(1-t)|f|>0$，而 $t=1$ 的情形由额外假设保证。此后仍可在紧集 $[0,1]\times\operatorname{Image}\alpha$ 上沿用同样的连续性论证；前面的反例恰好就在 $t=1$ 处失效。

## 其它视角

### 右半平面中的商函数

若 $|g|\le|f|$ 且 $f+g$ 在边界无零点，则 $f$ 在边界也无零点。因

$$
f+g=f\left(1+\frac gf\right),\qquad \left|\left(1+\frac gf\right)-1\right|\le1,
$$

商 $(f+g)/f$ 的值属于以 $1$ 为心、半径为 $1$ 的闭圆盘。这个盘与虚轴只交于原点，而商不会取零，故其实部严格为正。它能连续选取 $(-\pi/2,\pi/2)$ 内的辐角，绕数为零。由[[02 穿孔平面上闭路的同伦分类|乘积绕数相加]]可知 $f+g$ 与 $f$ 的边界绕数相同，再由辐角原理得二者的内部零点数相同。这个条件并非必要，$g=2f$ 时两函数的零点完全相同。

## 应用和例子

### 在不同圆周换主项

令 $P=2z^5+8z-1$，用 $N(r)$ 记 $|z|<r$ 中的根数。取不同的主项，

$$
\begin{aligned}
|z|=1&\Longrightarrow |8z-1|\ge7>2=|2z^5|\Longrightarrow N(1)=1,\\
|z|=2&\Longrightarrow |2z^5|=64>17\ge |8z-1|\Longrightarrow N(2)=5 .
\end{aligned}
$$

因此开环域内有 $4$ 个根。对 $e^az^n=e^z$，$a>1$，在单位圆周上 $e^{\Re z}\le e<e^a$，所以盘内恰有 $n$ 个根。
若 $P=z^n+\sum_{j<n}a_jz^j$，取 $R=1+\sum|a_j|$，则 $|z|=R$ 上余项模至多 $(R-1)R^{n-1}<R^n$。故全部 $n$ 个根均在此圆内，这也从边界转角证明了[[39 代数基本定理|代数基本定理]]。

### 扰动下简单零点的轨迹

设 $f,g$ 在闭单位盘附近全纯，$f$ 在闭盘上仅有一个简单零点 $0$。若 $|\epsilon|\max_{\partial E}|g|<\min_{\partial E}|f|$，则 $f_\epsilon=f+\epsilon g$ 在盘内恰有一个简单零点 $z_\epsilon$。由[[29 带权辐角原理与根的幂和|带权辐角原理]]，

$$
z_\epsilon=\frac1{2\pi i}\oint_{\partial E}z\frac{f_\epsilon'(z)}{f_\epsilon(z)}\,dz.
$$

分母在参数小闭盘与圆周的乘积上远离零，由[[32 复参数积分求导的 Leibniz 引理|积分内求导]]知 $z_\epsilon$ 全纯。对 $f(z_\epsilon)+\epsilon g(z_\epsilon)=0$ 求导，得 $z'_0=-g(0)/f'(0)$。

### 一整片值的覆盖

设 $f$ 在闭单位盘的邻域全纯。若 $|f|\ge1$ 于 $\partial E$，且 $|f(z_0)|<1$ 于某个内点，则对每个 $|w|<1$，$f-w$ 和 $f$ 的零点数相同。先取 $w=f(z_0)$ 即知此数为正，故 $E\subset f(E)$。若 $|f|=1$ 于整条圆周且 $f$ 非常数，最大模原理自动保证内点条件。一般地，若 $f$ 在闭圆盘 $\overline{B(a,r)}$ 的邻域全纯，取 $w_0=f(a)$，令 $m=\min_{|z-a|=r}|f(z)-w_0|>0$，相同论证得到 $B(w_0,m)\subset f(B(a,r))$，这也是[[08 开映射定理与局部幂映射|开映射定理]]的计数证明。

---
[[29 带权辐角原理与根的幂和|上一页]]　·　[[复分析导读|复分析目录]]　·　[[31 Hurwitz 定理|下一页]]
