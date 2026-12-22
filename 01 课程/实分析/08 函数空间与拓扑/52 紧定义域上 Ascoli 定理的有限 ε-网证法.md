---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 345
出处: 实分析.docx
原稿段: 1515–1524
同一原稿另引: 1507–1509
aliases: 
  - "49 Ascoli1紧定义域 Ascoli 定理的有限 ε-网证法"
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

Arzela-Ascoli Theorem:def点态像集 $\forall a\in X$ , $F_{a}=\{f(a):f\in F\}$

Version1:上确界度量 $\rho$ +CH $X$ + $F\subset C(X)$ 等度连续+ $F_{a}$ 有界 $\Rightarrow$ $F$ totally bounded+

$\overline{F}$ is compact in $C(X)$

## 直观理解

要粗略记录一条曲线，只需记下它在有限个采样点上的近似高度。要把这个想法转化为全有界性的证明，需要回答三个问题：取多少采样点才够？每个高度要记多准？最终拿哪些连续函数作为 $\varepsilon$-网的中心？

## proof

**Step 1**

$\forall\varepsilon>0$ , $F$ 等度连续 $\Rightarrow$ $\forall x\in X$ $\forall f\in F$ $\exists$ open $U_{x}$ such that $|f(U_{x})-f(x)|<\frac{1}{4}\varepsilon$

$X$ 紧 $\Rightarrow$ let $\bigcup\limits_{1}^{n} U_{x_{j}}=X$ .

> [!note]- Remark
> $U_x$ 对所有 $f\in F$ 同时有效，故应先选 $U_x$，再让 $f$ 遍历全族。共同邻域使选出的取样点不依赖哪一条曲线。

**Step 2**

$F_{a}\subset\mathbb{C}$ 有界 $\Rightarrow$ $\{f(x_{j}):f\in F,1\le j\le n\}\subset\mathbb{C}$ 有界 $\Rightarrow$ $\exists$

$\{z_{1}\ldots z_{m}\}\subset\mathbb{C}$ that is $\frac{1}{4}\varepsilon$ -dense( $\forall f(x_{j})\exists z_{k}$ so that $d(f(x_{j}),z_{k})<\frac{1}{4}\varepsilon$ )

> [!note]- Remark
> 这里只需逐点有界，因为当前只涉及有限个采样点：各点的取值集各自有界，它们的有限并依然有界。在复平面中，只需将包住该有界集的大正方形细分成足够小的小方格，取各格中心作为 $z_k$ 即可。

**Step 3**

let $A=\{x_{1}\ldots x_{n}\}$ , $B=\{z_{1}\ldots z_{m}\}$ , $|B^{A}|=m^{n}$ $\Rightarrow$ $B^{A}$ is finite, $\forall\phi\in B^{A}$ let

$$
F_{\phi}=\{f\in F:|f-\phi|(x_{j})<\frac{1}{4}\varepsilon\,\mathrm{for}1\le j\le n\}
$$

$\Rightarrow$ $\bigcup\limits_{\phi\in B^{A}} F_{\phi}=F$

> [!note]- Remark
> 例如 $A=\{x_1,x_2\}$、$B=\{0,1\}$，可能的记录只有 $(0,0),(0,1),(1,0),(1,1)$ 四种。各 $F_\phi$ 可以重叠，也允许为空。只要每条曲线至少有一种记录就够了。

**Step 4**

suppose $f$ , $g$ $\in F_{\phi}$ ,then $\rho(f,g)\le\rho(f,\phi)+\rho(g,\phi)<\frac{1}{2}\varepsilon$ , $\forall x\in X$ we have $x\in U_{x_{j}}$

for some $j$ , 

$$
\begin{aligned}&|f(x)-g(x)|\le|f(x)-f(x_{j})|\\&\quad +|f(x_{j})-g(x_{j})|+|g(x)-g(x_{j})|<\varepsilon\end{aligned}
$$

> [!note]- Remark
> $\phi$ 只在 $A$ 上有定义，原稿这里的 $\rho(f,\phi)$ 和最初的 $\rho(f,g)$ 需限定到 $A$。回到 $X$ 后，四份误差依次为
>
> $$
> \begin{aligned}|f(x)-g(x)|&\le |f(x)-f(x_j)|+|f(x_j)-\phi(x_j)|\\&\quad+|\phi(x_j)-g(x_j)|+|g(x_j)-g(x)|\\&<4\cdot\varepsilon/4=\varepsilon.\end{aligned}
> $$

**Step 5**

thus $\forall F_{\phi}$ $\operatorname{diam}(F_{\phi})\le\varepsilon$ $\Rightarrow$ $F$ is totally bounded

$\overline{F}$ is totally bounded+ $C(X)$ is complete $\Rightarrow$ $\overline{F}$ is compact in $C(X)$

> [!note]- Remark
> 从每个非空 $F_\phi$ 中各选一个代表 $g_\phi$。任取 $f\in F_\phi$，连续函数 $|f-g_\phi|$ 在紧集 $X$ 上达到最大值，故 $\rho(f,g_\phi)<\varepsilon$（即使只用直径 $\le\varepsilon$ 的估计，将初始容许误差减半同样足够）。进一步，$\overline F$ 仍全有界（先对 $F$ 取 $\varepsilon/2$-网，再用三角不等式覆盖闭包点）；它又是[[04 有界连续函数空间的一致完备性|完备空间]]的闭子集，故由[[26 完备加全有界|完备加全有界]]立得 $\overline F$ 紧。

## 证明的直观思路

将目标 $|f(x)-g(x)|<\varepsilon$ 拆分：在 $x$ 附近取定一个采样点 $x_j$，把两条曲线的值各自平移到 $x_j$，再要求它们在 $x_j$ 处同时接近同一个网格值。全过程累计四项误差，因此原稿从 $\varepsilon/4$ 着手。

## 复盘

**为什么不直接拿 $\phi$ 当 $\varepsilon$-网的中心？** 因为 $\phi$ 只定义在有限集 $A$ 上，即便将它连续延拓到整个 $X$，也无法保证延拓后的函数属于 $F$。这里仅用 $\phi$ 给 $F$ 分组，再从每个非空组中任选一个成员作代表，彻底避开了延拓问题。

![[实分析08-49 有限记录怎样变成函数空间的 ε 网.svg]]

整个证明两次用到「有限性」：定义域紧保证了采样点集 $A$ 有限，复平面中有界集全有界保证了近似值集 $B$ 有限。对于一般度量空间值域，后一条未必成立，因此[[51 Arzelà–Ascoli 定理|Arzelà–Ascoli 定理]]的第三版改为直接要求每个点态像集的闭包 $\overline{F_a}$ 紧。

## 可提炼出的技术和思想

上述构造顺带得到了覆盖 $F$ 所需 $\varepsilon$-球个数的显式上界 $m^n$。例如对 $[0,1]$ 上取值于 $[0,1]$ 的 $1$-Lipschitz 函数族，以步长 $1/N<\varepsilon/4$ 同时网格化横轴与纵轴，至多只需 $(N+1)^{N+1}$ 种记录，从而把抽象的相对紧性转化为定量的覆盖数估计。

如果把相邻采样点间函数值的变化约束也纳入计数，这个上界还可大幅改进为 $(N+1)3^N$，详见[[有限 ε-网的选取策略]]（前面的 $m^n$ 适用于一般等度连续族，后者才用到 Lipschitz 条件）。

## 应用和例子

把标量取样值换成度量空间的点时，有界能否保证存在有限网，取决于[[41 Ascoli 定理的积空间证明#度量值函数族的紧性判据|度量值函数族的紧性判据]]中对值域的紧性假设。

---
[[51 Arzelà–Ascoli 定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[53 紧耗尽与局部一致收敛子列|下一页]]
