---
tags:
- math
- 复分析
- 类型/定理
- 细讲
顺序: 45
出处: 复分析.docx
原稿段: 120–130
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## theorem

Cauchy Integral Theorem1:analytic $f:D\to\mathbb{C}$ , $D\subset\mathbb{C}$ open,then $\int_{\left\langle z_{1},z_{2},z_{3}\right\rangle} f=0$

> [!note]- Remark
> 假设包括整个闭三角形 $\Delta\subset D$。若只有边界在 $D$，取 $D=\mathbb C^*$、$f(z)=1/z$，让三角形围住原点，结论就不成立。

## 直观理解

只知道每一点能作一次线性近似，怎样控制一整圈的积分？原稿每次保留一块积分绝对值最大的三角形。反复缩小后，只需在一个确定的点使用可微性。

## proof

**Step 1**

$\int_{\alpha^{(n)}} f=\int_{\alpha_{1}^{(n)}} f+\int_{\alpha_{2}^{(n)}} f+\int_{\alpha_{3}^{(n)}} f+\int_{\alpha_{4}^{(n)}} f$ (内部三角形路径走两次抵消只剩最外层)

choose $\alpha^{(n+1)}:=\alpha_{1}^{(n)}or\alpha_{2}^{(n)}or\alpha_{3}^{(n)}or\alpha_{4}^{(n)}$ such that $|\int_{\alpha^{(n)}} f|\le4|\int_{\alpha^{(n+1)}} f|$

> [!note]- Remark
> 设 $I_n=\int_{\alpha^{(n)}}f$。由[[17 三角剖分与边界抵消|三角剖分与边界抵消]]和三角不等式，$|I_n|\le4\max_j|\int_{\alpha_j^{(n)}}f|$。必须选能控制住大三角形的那一块，随便挑一块得不到 $|I_0|\le4^n|I_n|$。

**Step 2**

$\Delta^{(0)}\supset\Delta^{(1)}\supset\Delta^{(2)}\supset\cdots$ , $\Delta^{(n)}$ is closed, $\exists z_{0}\in\bigcap_{0}^{\infty}\Delta^{(n)}$

> [!note]- Remark
> 各闭三角形都在最初的紧三角形里，且逐个嵌套。直径是 $2^{-n}d$，其中 $d$ 为最初的直径，故交点存在且唯一。

**Step 3**

$f(z)-f(z_{0})={f'}(z_{0})(z-z_{0})+r(z)$ , $\mathop{\lim}\limits_{z\to z_{0}}\frac{r(z)}{|z-z_{0}|}=0$

$$
\begin{aligned}&\int_{\alpha^{(n)}} f(z)-r(z)dz\\&\quad =\int_{\alpha^{(n)}} f(z_{0})+{f'}(z_{0})(z-z_{0})dz=0\end{aligned}
$$

> [!note]- Remark
> 常数项与一次项的原函数是 $f(z_0)z+\frac12 f'(z_0)(z-z_0)^2$。它们绕闭路的积分都为零。原式的被积函数按 $f(z)-r(z)$ 整体理解。

**Step 4**

let $|z-z_{0}|<\delta$ , 

$$
\begin{aligned}&|\int_{\alpha^{(0)}} f|\le4^{n}|\int_{\alpha^{(n)}} f|=4^{n}|\int_{\alpha^{(n)}} r|\\&\quad \le4^{n}\int_{\alpha^{(n)}}|r|\le4^{n}\varepsilon\int_{\alpha^{(n)}}|z-z_{0}|\end{aligned}
$$

$|z-z_{0}|<l(\alpha^{(n)})=2^{-n}l(\alpha^{(0)})$ for $z\in\Delta^{(n)}$

> [!note]- Remark
> 给定 $\varepsilon>0$，先由 $f$ 在 $z_0$ 处的复可微性选取 $\delta>0$，使 $|z-z_0|<\delta$ 时有 $|r(z)|\le\varepsilon|z-z_0|$；再取足够大的 $n$，使整个三角形 $\Delta^{(n)}$ 落在开圆盘 $B(z_0,\delta)$ 内。对绝对值积分估计时，右端两项积分均按弧长微元 $|dz|$ 理解。

**Step 5**

$$
|\int_{\alpha^{(0)}} f|<4^{n}\varepsilon2^{-n}l(\alpha^{(0)})l(\alpha^{(n)})=\varepsilon l(\alpha^{(0)})^{2}\to0
$$

thus $|\int_{\alpha^{(0)}} f|=0$

> [!note]- Remark
> 先选 $\varepsilon$ 再选 $n$。右端是 $\varepsilon L^2$，因此最后一步令 $\varepsilon\downarrow0$。

## 证明的直观思路

在一个三角形上只知道逐点复可微，无法把某一点的一阶近似用于整个三角形。必须逐步缩小区域，同时确保原积分若非零，就不会在细分时全部抵消。

把大三角形反复四等分，每步保留边界积分的模最大的那一块。如果原积分不为零，第 $n$ 层小三角形的积分模至少仍有原积分的 $4^{-n}$ 倍。另一方面，在这一串嵌套三角形收敛到的唯一点处作一阶线性近似后，常数项与一次项绕闭路的积分为零，能贡献积分的只剩高阶无穷小余项；该余项的界与小三角形周长各提供一个 $2^{-n}$ 因子，乘积正好抵消 $4^n$，从而迫使原积分为零。

## 复盘

**四等分为什么恰好合适？** 记原周长为 $L$。用[[07 复线积分与 ML 估计|复线积分与 ML 估计]]把末步写开，

$$
|I_0|\le4^n\cdot\underbrace{\varepsilon\,2^{-n}d}_{\text{余项上界}}\cdot\underbrace{2^{-n}L}_{\text{周长}}=\varepsilon dL.
$$

两个 $2^{-n}$ 的来源不同。一个来自点到 $z_0$ 的距离，一个来自边界全长。它们的积正好抵消 $4^n$。

**只在一点使用可微性有什么好处？** 若对所有小三角形分别估计，每一点对应的 $\delta$ 可能各不相同。原稿先确定一串嵌套的三角形，随后只用一个点的余项估计，完全不必预先知道导数连续。

若只有 $r=O(|z-z_0|)$，上式只能得到一个与 $n$ 无关的固定常数界；真正使原积分被迫为零的，是复可微性提供的任意小系数 $\varepsilon$。

## 推广

### 允许一个内点例外

设 $T$ 是闭三角形，$w\in T^\circ$，$f$ 在 $T$ 的一个开邻域去掉 $w$ 后全纯。若 $f$ 在 $w$ 附近有界，则不必定义 $f(w)$ 就能断言 $\oint_{\partial T}f\,dz=0$。实际上，只要

$$
|z-w|\,|f(z)|\longrightarrow0\qquad(z\to w)
$$

便足够。令 $T_r=w+r(T-w)$，$0<r<1$。将两层边界之间的三个梯形各剖成两个三角形。六个闭三角形都避开 $w$，逐片用原定理，公共边的积分抵消。两条边界都取逆时针方向，令 $d=\min_{\zeta\in\partial T}|\zeta-w|>0$，则

$$
\begin{aligned}
\left|\oint_{\partial T}f\,dz\right|
&=\left|\oint_{\partial T_r}f\,dz\right|
\le r\ell(\partial T)\max_{\partial T_r}|f|\\
&\le \frac{\ell(\partial T)}{d}
\max_{z\in\partial T_r}|(z-w)f(z)|\longrightarrow0 .
\end{aligned}
$$

若只要求 $|z-w|\,|f(z)|$ 有界，$f(z)=1/(z-w)$ 就是反例。沿正向边界一周，模的对数回到原值，辐角增加 $2\pi$，故积分为 $2\pi i$。

## 其它视角

> [!tip]- 另一种证明 · 已知实偏导连续时
> 若 $f=u+iv$ 为 $C^1$，可直接用 Green 公式，
>
> $$
> \oint_{\partial\Delta} f\,dz=\iint_\Delta(-v_x-u_y+i(u_x-v_y))\,dx\,dy=0.
> $$
>
> 两项都由 C–R 方程消去。Goursat 的证明不需先假设 $f'$ 连续，所以能用来建立后面的 [[30 Cauchy 积分公式|Cauchy 积分公式]]，再从该公式推出高阶可微性。

用[[08 复形式的 Green 公式与小方格积分|复形式的 Green 公式]]看，两组实偏导合起来就是 $2i\,\partial_{\bar z}f$。

## 应用和例子

矩形也能四等分，[[14 全纯函数的局部光滑性与矩形积分|局部光滑性的直接证明]]正好利用周长与直径同时减半。三角形的三条边还多出一个几何结论。把每条有向边的积分除以相应边向量，所得的[[23 全纯函数的三边积分平均与相似三角形|三个平均值构成相似三角形或重合于一点]]。

---
[[17 三角剖分与边界抵消|上一页]]　·　[[复分析导读|复分析目录]]　·　[[19 星形域|下一页]]
