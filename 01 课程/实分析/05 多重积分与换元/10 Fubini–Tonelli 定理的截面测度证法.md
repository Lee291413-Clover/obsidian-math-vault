---
tags:
- math
- 实分析
- 类型/证明
- 细讲
顺序: 149
出处: 实分析.docx
原稿段: 937–943
同一原稿另引: 930–935
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## 命题

Fubini-Tonelli Theorem: $\sigma$ -finite $(X,\mathcal{M},\mu)$ and $(Y,\mathcal{N},\nu)$

1.(Tonelli) if $f\in L^{+}(X\times Y)$ ,then $g(x)=\int f_{x}d\nu\in L^{+}(X)$ and $h(y)=\int f^{y}d\mu\in L^{+}(Y)$

and 

$$
\begin{aligned}&\int fd(\mu\times\nu)=\int d\mu\int f(x,y)d\nu\\&\quad =\int d\nu\int f(x,y)d\mu\end{aligned}
$$

(*)

2.(Fubini) if $f\in L^{1}(\mu\times\nu)$ ,then $f_{x}\in L^{1}(\nu)$ a.e., $f^{y}\in L^{1}(\mu)$ a.e.

a.e.-defined $g(x)=\int f_{x}d\nu\in L^{1}(\mu)$ , $h(y)=\int f^{y}d\mu\in L^{1}(\nu)$ ,and(*)holds

原稿把[[08 Tonelli 定理|Tonelli 定理]]和[[09 Fubini 定理|Fubini 定理]]的证明写在一起。前半段解决非负情形，后半段说明如何在允许正负和复值时避免无穷减无穷。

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

---
[[09 Fubini 定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[11 完备乘积与欧氏空间的截面|下一页]]
