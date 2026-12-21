---
tags:
- math
- 实分析
- 类型/定理
- 细讲
aliases:
- 托内利定理
顺序: 147
出处: 实分析.docx
原稿段: 930–933
同一原稿另引: 937–938、939–940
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

## 直观理解

等式三端允许同为 $+\infty$。非负性杜绝了正负抵消，因此可以先交换积分次序，再判断结果是否有限。

例如取 $Y=\mathbb N$ 赋予计数测度，Tonelli 定理就化为非负函数列上的 $\int\sum_j f_j=\sum_j\int f_j$；具体计算见[[30 Gamma 与 Riemann ζ 函数的积分联系|Gamma 与 Riemann ζ 函数的积分联系]]。

## proof

**Step 1**

suppose $f=\chi_{E}$ , $E\in\mathcal{M}\otimes\mathcal{N}$ ,then $f_{x}(y)=\chi_{E_{x}}(y)$ ,thus $\int f_{x}d\nu=\nu(E_{x})$

use section measure theorem 

$$
\begin{aligned}&\int\chi_{E}d(\mu\times\nu)=\mu\times\nu(E)\\&\quad =\int\nu(E_{x})d\mu=\int d\mu\int f_{x}d\nu\end{aligned}
$$

> [!note]- Remark
> [[07 截面测度定理|截面测度定理]]同时保证 $x\mapsto\nu(E_x)$ 可测，所以外层积分有意义。

**Step 2**

for simple functions,Tonelli theorem holds.let simple $f_{n}\nearrow f$ ,then $f_{n}$ 可测 $\Rightarrow f$ 可测

$$
\begin{aligned}&\int gd\mu\mathop{=}\limits^{\mathrm{MCT}}\lim\int g_{n}d\mu\\&\quad =\lim\int f_{n}d(\mu\times\nu)\mathop{=}\limits^{\mathrm{MCT}}\int fd(\mu\times\nu)\end{aligned}
$$

> [!note]- Remark
> 原稿省去了内层的单调收敛步骤：令 $g_n(x)=\int_Y f_n(x,y)\,d\nu(y)$，固定 $x$ 在 $Y$ 上用单调收敛定理得 $g_n(x)\uparrow g(x)$，从而确立 $g$ 的可测性；随后再分别在 $X$ 与 $X\times Y$ 上各用一次单调收敛定理即可。互换两个空间即得另一式。

## 证明的直观思路

非负函数的积分可能无穷大，不能靠估计两种积分之差来证明相等。应从两边都能直接计算的函数开始，再让近似值从同一个方向递增。

从指示函数 $\mathbf1_E$ 出发，其内层积分恰好就是截面测度；有限线性组合推广到非负简单函数，再用单调递增的简单函数列从下方逼近一般非负可测函数，于是内层与外层的极限都能用单调收敛定理处理。

## 复盘

### 与 Fubini 定理的分界

若 $f$ 兼取正负值，拆分后可能出现 $\infty-\infty$，因此套用[[09 Fubini 定理|Fubini 定理]]前务必先用 Tonelli 定理检验 $|f|$ 是否可积。完整合并证明见[[10 Fubini–Tonelli 定理的截面测度证法|Fubini–Tonelli 定理的截面测度证法]]。

---
[[07 截面测度定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[09 Fubini 定理|下一页]]
