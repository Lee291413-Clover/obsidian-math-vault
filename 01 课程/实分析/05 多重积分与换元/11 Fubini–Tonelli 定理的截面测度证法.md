---
tags:
- math
- 实分析
- 类型/证明
- 细讲
顺序: 176
出处: 实分析.docx
原稿段: 937–943
同一原稿另引: 930–935
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

Fubini-Tonelli Theorem: $\sigma$ -finite $(X,\mathcal{M},\mu)$ and $(Y,\mathcal{N},\nu)$

1.(Tonelli) if $f\in L^{+}(X\times Y)$ ,then $g(x)=\int f_{x}d\nu\in L^{+}(X)$ and $h(y)=\int f^{y}d\mu\in L^{+}(Y)$

and 

$$
\begin{aligned}&\int fd(\mu\times\nu)=\int d\mu\int f(x,y)d\nu\\&\quad =\int d\nu\int f(x,y)d\mu\end{aligned}
$$

(*)

2.(Fubini) if $f\in L^{1}(\mu\times\nu)$ ,then $f_{x}\in L^{1}(\nu)$ a.e., $f^{y}\in L^{1}(\mu)$ a.e.

a.e.-defined $g(x)=\int f_{x}d\nu\in L^{1}(\mu)$ , $h(y)=\int f^{y}d\mu\in L^{1}(\nu)$ ,and(*)holds

原稿把[[09 Tonelli 定理|Tonelli 定理]]和[[10 Fubini 定理|Fubini 定理]]的证明写在一起。前半段解决非负情形，后半段说明如何在允许正负和复值时避免无穷减无穷。

## proof

**Step 1**

suppose $f=\chi_{E}$ , $E\in\mathcal{M}\otimes\mathcal{N}$ ,then $f_{x}(y)=\chi_{E_{x}}(y)$ ,thus $\int f_{x}d\nu=\nu(E_{x})$

use section measure theorem 

$$
\begin{aligned}&\int\chi_{E}d(\mu\times\nu)=\mu\times\nu(E)\\&\quad =\int\nu(E_{x})d\mu=\int d\mu\int f_{x}d\nu\end{aligned}
$$

> [!note]- Remark
> 这一行把[[07 截面测度定理|截面测度定理]]改写成积分语言，是后面所有换序的起点。

**Step 2**

for simple functions,Tonelli theorem holds.let simple $f_{n}\nearrow f$ ,then $f_{n}$ 可测 $\Rightarrow f$ 可测

$$
\begin{aligned}&\int gd\mu\mathop{=}\limits^{\mathrm{MCT}}\lim\int g_{n}d\mu\\&\quad =\lim\int f_{n}d(\mu\times\nu)\mathop{=}\limits^{\mathrm{MCT}}\int fd(\mu\times\nu)\end{aligned}
$$

> [!note]- Remark
> 取非负简单函数 $s_n\uparrow f$。逐个固定 $x$，用单调收敛得到 $g_n(x)=\int(s_n)_x\,d\nu\uparrow\int f_x\,d\nu=g(x)$。故 $g$ 可测。再在 $X$ 与乘积空间各用一次单调收敛，
>
> $$
> \begin{aligned}&\int_X g\,d\mu=\lim_n\int_Xg_n\,d\mu\\&\quad =\lim_n\int s_n\,d(\mu\times\nu)=\int f\,d(\mu\times\nu).\end{aligned}
> $$
>
> 交换 $X,Y$ 即得另一式。

**Step 3**

if $\int fd(\mu\times\nu)<\infty\Rightarrow g<\infty$ a.e. $\Rightarrow f_{x}\in L^{1}(\nu)$ a.e.

if 

$$
f\in L^{1}(\mu\times\nu)\Rightarrow f=\Re f^{+}-\Re f^{-}+\Im f^{+}-\Im f^{-}\text{,}
$$

use Tonelli´s results on every part.

> [!note]- Remark
> 对 $f\in L^1$，先对 $|f|$ 应用已证的 Tonelli 定理，知 $x\mapsto\int_Y|f_x|\,d\nu$ 在 $X$ 上可积，因而几乎处处有限（即 $f_x\in L^1(\nu)$ a.e.），且内层积分的模受其控制。再将 $f$ 分解为 $u^+-u^-+i(v^+-v^-)$ 并对四项分别应用 Tonelli 定理，因四项积分均有限，可放心作线性组合；另一方向同理。

## 证明的直观思路

先将指示函数的累次积分化为集合的截面测度，直接援引截面测度定理；再经由非负简单函数推广到一般非负可测函数（Tonelli）；最后借绝对可积性确保实部与虚部的正负部分积分皆有限，从而可以相减（Fubini）。

## 复盘

### 为什么要用三次单调收敛

三次单调收敛作用在三个不同的空间上：先在 $Y$ 上固定 $x$，由 $(s_n)_x\uparrow f_x$ 推出内层积分 $g_n(x)\uparrow g(x)$（同时确立 $g$ 的可测性）；再在 $X$ 上将 $g_n\uparrow g$ 的极限移出积分号；最后在 $X\times Y$ 上将 $\int s_n\,d(\mu\times\nu)$ 还原为 $\int f\,d(\mu\times\nu)$。若漏掉第一次，第二步所需的 $g_n\uparrow g$ 便失去依据。

## 其它视角

### 从欧氏开集的分解证明截面公式

在 $\mathbb R^p\times\mathbb R^q$ 上，也可以直接追踪一个集合的体积如何随截面变化。先考察有界集合。要证明的是几乎每个 $E_x$ 可测，其测度作为 $x$ 的函数有可测版本，且
$$
m_{p+q}(E)=\int_{\mathbb R^p}m_q(E_x)\,dx.
$$

**Step 1**　对矩形 $A\times B$，截面测度就是 $m_q(B)\chi_A(x)$。有限个矩形可沿所有分点共同加细成不交的半开格子和低维面。沿 $x$ 方向的分割面只影响零测集上的截面，沿 $y$ 方向的面在每个截面中都为零测集。因此有限并也满足公式。有界开集是递增的有限矩形并的极限，先对每个截面用测度的下连续性，再对截面测度函数用单调收敛定理，即得开集情形。

**Step 2**　若 $G=\bigcap_n U_n$，其中 $U_n$ 是递减的有界开集，则 $(U_n)_x\downarrow G_x$。各截面都包含在一个固定有界盒子里，故
$$
m_q((U_n)_x)\downarrow m_q(G_x),\qquad
\int m_q((U_n)_x)\,dx=m_{p+q}(U_n)\downarrow m_{p+q}(G).
$$
左边的积分可用递减收敛定理取极限，因为首项积分有限。因此公式对有界 $G_\delta$ 集成立。

**Step 3**　对有界零测集 $N$，选零测的 $G_\delta$ 集 $Z\supseteq N$，必要时与有界开盒子相交。由上一步，
$$
0=\int m_q(Z_x)\,dx\quad\Longrightarrow\quad
m_q(Z_x)=0\quad\text{几乎处处}.
$$
在这些 $x$ 上，$N_x\subseteq Z_x$，故由完备性，$N_x$ 可测且测度为零。这里不能预先假设 $N_x$ 可测，先包在 $Z_x$ 内正是为了避开这个困难。

**Step 4**　对任意有界可测集 $E$，取有界 $G_\delta$ 集 $G\supseteq E$ 使 $G\setminus E$ 为零测集。于是几乎处处有 $m_q(E_x)=m_q(G_x)$，得到所求等式。无界情形只需取 $E\cap[-n,n]^{p+q}$，先合并可数个例外集，再令 $n\uparrow\infty$。从集合到函数的过程与上面的证明相同。

---
[[10 Fubini 定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[12 完备乘积与欧氏空间的截面|下一页]]
