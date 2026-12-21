---
tags:
- math
- 实分析
- 类型/定理
- 细讲
aliases:
- 富比尼定理
顺序: 148
出处: 实分析.docx
原稿段: 934–936
同一原稿另引: 941、942
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## 命题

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

先对 $|f|$ 应用[[08 Tonelli 定理|Tonelli 定理]]：内层绝对积分的外层总积分有限，因而几乎每条截面函数都绝对可积。随后将 $f$ 按实部与虚部的正负部分拆为四个非负可积函数，分别换序后再作线性组合。

## 复盘

完整证明见[[10 Fubini–Tonelli 定理的截面测度证法|Fubini–Tonelli 定理的截面测度证法]]。实际检验绝对可积性时，可先对 $|f|$ 套用[[08 Tonelli 定理|Tonelli 定理]]，任选便于计算的一种积分次序来判断是否有限。

## 注意

> [!note]- Remark　只知道两个累次积分都存在仍不够
> 在 $\mathbb N_+\times\mathbb N_+$ 上取计数测度，令 $a_{ij}=\mathbf1_{\{j=i\}}-\mathbf1_{\{j=i+1\}}$。先按行求和，每行皆为零，总和为 $0$；先按列求和，第一列为 $1$ 而其余各列皆为零，总和为 $1$。由于绝对值总和发散，不能交换求和次序，详见[[二重级数的矩形和与累次和|二重级数的矩形和与累次和]]。

---
[[08 Tonelli 定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[10 Fubini–Tonelli 定理的截面测度证法|下一页]]
