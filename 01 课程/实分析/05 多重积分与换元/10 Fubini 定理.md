---
tags:
- math
- 实分析
- 类型/定理
- 细讲
aliases:
- 富比尼定理
顺序: 175
出处: 实分析.docx
原稿段: 934–936
同一原稿另引: 941、942
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

2.(Fubini) if $f\in L^{1}(\mu\times\nu)$ ,then $f_{x}\in L^{1}(\nu)$ a.e., $f^{y}\in L^{1}(\mu)$ a.e.

a.e.-defined $g(x)=\int f_{x}d\nu\in L^{1}(\mu)$ , $h(y)=\int f^{y}d\mu\in L^{1}(\nu)$ ,and(*)holds

若两个因子测度均 σ 有限，乘积可测实值或复值函数 $f$ 满足 $\int|f|\,d(\mu\times\nu)<\infty$，则几乎每个 $x$ 对应的截面 $f_x$ 可积，几乎每个 $y$ 对应的 $f^y$ 也可积。将例外集上的内层积分补零后，两种得到的函数都可积，并且

$$
\begin{aligned}&\int f\,d(\mu\times\nu)=\int_X\!\int_Y f(x,y)\,d\nu\,d\mu\\&\quad =\int_Y\!\int_X f(x,y)\,d\mu\,d\nu.\end{aligned}
$$

## 直观理解

在 $[0,1]\times\mathbb R$ 上取 $f(x,y)=\mathbf1_{\{0\}}(x)$，其绝对值的二重积分为零，但在 $x=0$ 处截面函数 $f_0(y)\equiv1$ 却在 $\mathbb R$ 上不可积。这说明结论中必然要允许存在零测度的例外截面。

## proof

**Step 1**

if $\int fd(\mu\times\nu)<\infty\Rightarrow g<\infty$ a.e. $\Rightarrow f_{x}\in L^{1}(\nu)$ a.e.

> [!note]- Remark
> 这一步沿用前面的非负函数结论。对一般 $f$ 先用在 $|f|$ 上，得
>
> $$
> \int_X\left(\int_Y|f(x,y)|\,d\nu\right)d\mu=\int_{X\times Y}|f|\,d(\mu\times\nu)<\infty.
> $$

**Step 2**

if 

$$
f\in L^{1}(\mu\times\nu)\Rightarrow f=\Re f^{+}-\Re f^{-}+\Im f^{+}-\Im f^{-}\text{,}
$$

use Tonelli´s results on every part.

> [!note]- Remark
> 设 $f=u+iv$，原稿虚部前漏写了虚数单位 $i$，完整分解应为 $f=u^+-u^-+i(v^+-v^-)$。每一项都不超过 $|f|$，故均在 $L^1$ 中，且四部分各自的例外集取并仍是零测集。

## 证明的直观思路

分别计算两个累次积分，有时二者都存在却不相等。要保证正负部分能分别换序再相减，首先需要排除无穷量相减。

先对 $|f|$ 应用[[09 Tonelli 定理|Tonelli 定理]]：内层绝对积分的外层总积分有限，因而几乎每条截面函数都绝对可积。随后将 $f$ 按实部与虚部的正负部分拆为四个非负可积函数，分别换序后再作线性组合。

## 复盘

完整证明见[[11 Fubini–Tonelli 定理的截面测度证法|Fubini–Tonelli 定理的截面测度证法]]。实际检验绝对可积性时，可先对 $|f|$ 套用[[09 Tonelli 定理|Tonelli 定理]]，任选便于计算的一种积分次序来判断是否有限。

## 其它视角

### 先对一个坐标取平均的几何意义

设 $(X,\mu),(Y,\nu)$ 都是概率空间，$f\in L^2(\mu\times\nu)$。如果只允许用 $x$ 预测 $f(x,y)$，怎样选 $g(x)$ 才能使均方误差最小？

令 $u(x)=\int_Y f(x,y)\,d\nu(y)$。由 Cauchy–Schwarz 不等式，$|u(x)|^2\le\int_Y|f(x,y)|^2\,d\nu(y)$，所以 $u\in L^2(\mu)$。任取 $g\in L^2(\mu)$，交叉项由 Fubini 定理可写成
$$
\iint (f-u)\overline{(u-g)}\,d(\mu\times\nu)
=\int_X\overline{u(x)-g(x)}
\left(\int_Y(f(x,y)-u(x))\,d\nu(y)\right)d\mu(x)=0.
$$
左端绝对可积，因为两个因子都平方可积。于是
$$
\iint |f-g|^2\,d(\mu\times\nu)
=\iint |f-u|^2\,d(\mu\times\nu)+\int_X|u-g|^2\,d\mu.
$$
最优的 $g$ 就是 $u$，在几乎处处相等的意义下唯一。这里的截面积分相当于向只依赖 $x$ 的函数子空间作正交投影，与[[03 子空间正交投影矩阵与误差分解|最小二乘法]]中的误差分解完全同形。若原测度不是乘积测度，就不能直接用一个与 $x$ 无关的边缘分布来平均。

## 可提炼出的技术和思想

验证[[截面法与积分换序]]的条件时，可以先看较难的因子会在哪一个方向上消失。例如 $F(x,t)=\chi_{\{0<x<t<1\}}f(t)/t$，直接估计 $t\to0$ 处的奇性似乎要多加一个可积条件。固定 $t$ 后可知截面长度恰为 $t$，所以 $\iint |F|=\int_0^1|f(t)|\,dt$。

## 注意

> [!note]- Remark　只知道两个累次积分都存在仍不够
> 在 $\mathbb N_+\times\mathbb N_+$ 上取计数测度，令 $a_{ij}=\mathbf1_{\{j=i\}}-\mathbf1_{\{j=i+1\}}$。先按行求和，每行皆为零，总和为 $0$；先按列求和，第一列为 $1$ 而其余各列皆为零，总和为 $1$。由于绝对值总和发散，不能交换求和次序，详见[[二重级数的矩形和与累次和|二重级数的矩形和与累次和]]。

### 两种累次积分都存在，数值仍可不同

设 $I_n=[n,n+1)$（$n\ge0$）。在 $I_n\times I_n$ 上令 $f=1$，在 $I_n\times I_{n+1}$ 上令 $f=-1$，其余地方取 $0$。每行恰有一正一负两块，每列除第一列外也互相抵消。于是
$$
\int_{\mathbb R}\left(\int_{\mathbb R} f(x,y)\,dy\right)dx=0,\qquad
\int_{\mathbb R}\left(\int_{\mathbb R} f(x,y)\,dx\right)dy=1.
$$
由 $\iint|f|=2\sum_{n\ge0}1=\infty$ 可知不能应用 Fubini 定理。若把每行的 $1,-1$ 换成 $a_n,-a_n$，其中 $a_n\uparrow s$ 且 $a_0>0$，则第二次计算依次出现 $a_0,a_1-a_0,\ldots$，结果恰为 $s$。

### 沿两条斜带积分

令 $f(x,y)=\chi_{[0,\infty)}(x)(\chi_{[0,1)}(y-x)-\chi_{[1,2)}(y-x))$。每条竖截面的积分都为零，但横截面上的两段会被 $x=0$ 截短，故
$$
\int f(x,y)\,dx=
\begin{cases}
y,&0\le y<1,\\
2-y,&1\le y<2,\\
0,&\text{其余}.
\end{cases}
$$
这座三角形的面积为 $1$，而 $\int_0^\infty\int|f(x,y)|\,dy\,dx=\infty$。改变积分次序留下的恰是边界处未抵消的部分。

## 应用和例子

### 积分中的奇性与截面长度

取 $f\in L^1(0,b)$，$g(x)=\int_x^b f(t)/t\,dt$。表面上 $t=0$ 处的因子 $1/t$ 不可积，但固定 $t$ 时允许的 $x$ 恰好构成长为 $t$ 的区间，
$$
\int_0^b\int_x^b\frac{|f(t)|}t\,dt\,dx
=\int_0^b\frac{|f(t)|}t\int_0^t dx\,dt
=\int_0^b|f(t)|\,dt.
$$
绝对可积性成立后按相同次序换序，便得 $\int_0^b g=\int_0^b f$。

### 从二元积分选出一个可用截面

若 $f$ 是 $[0,1]$ 上实值可测函数，且 $\iint |f(x)-f(y)|\,dx\,dy<\infty$，可取一个 $y_0$ 使 $\int|f(x)-f(y_0)|\,dx<\infty$。于是 $\int|f(x)|\,dx\le\int|f(x)-f(y_0)|\,dx+|f(y_0)|<\infty$。这里只需要一条好的截面，完全不要求先算出所有截面。

---
[[09 Tonelli 定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[11 Fubini–Tonelli 定理的截面测度证法|下一页]]
