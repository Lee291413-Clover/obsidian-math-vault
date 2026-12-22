---
tags:
- math
- 实分析
- 类型/定理
- 细讲
aliases:
- 叶戈罗夫定理
- Egoroff 定理
顺序: 142
出处: 实分析.docx
原稿段: 768–774
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

Egoroff theorem:

Suppose $\mu(X)<\infty$ , $f_{1},f_{2}\cdots f$ are measurable such that $f_{n}\mathop{\to}\limits^{\mathrm{point}}f$ a.e.

then $\forall\varepsilon>0$ , $\exists E\subset X$ ,such that $\mu(E)<\varepsilon$ and $f_{n}\rightrightarrows f$ on $E^{C}$

## 直观理解

例如在 $[0,1]$ 上，$x^n$ 逐点趋于 $\mathbf1_{\{1\}}$，靠近 $1$ 的点收敛得越来越慢。若删去小区间 $(0.99,1)$，则在余下集合上误差处处不超过 $0.99^n$（点 $1$ 本身的误差始终为零）。此后即便把精度要求从 $0.1$ 提高到 $10^{-6}$，也只需增大下标 $n$，已经删去的例外集不必再扩大。

### 一致性多要求了什么

逐点收敛允许起始下标 $N(x,\eta)$ 依赖于点 $x$，而一致收敛要求用同一个 $N(\eta)$ 同时控制余下的所有点。Egorov 定理表明，只要事先容许删去一个测度小于 $\varepsilon$ 的例外集 $E$，那么此后无论精度 $\eta$ 如何收紧，都能在同一个 $E^c$ 上获得一致收敛——这正是[[00 依测度收敛与几乎一致收敛|几乎一致收敛]]。

## proof

**Step 1**

suppose $f_{n}\mathop{\to}\limits^{\mathrm{point}}f$ on $X\setminus N$ , $E_{n}(k)=\bigcup\limits_{m=n}^{\infty}\{x\in X\setminus N:|f_{m}-f|\ge\frac{1}{k}\}$

> [!note]- Remark
> 只要 $x\in(X\setminus N)\setminus E_n(k)$，此后的**每一项**（一切 $m\ge n$）误差都小于 $1/k$。若只考察第 $n$ 项单个集合，后续项仍可能在别处超标；取尾并正是为了把整段尾部一并控制住。

**Step 2**

fixed $k$ , $E_{n}(k)\downarrow$ ,and $\bigcap\limits_{n=1}^{\infty} E_{n}(k)=\varnothing$ , $\mu(X)<\infty\Rightarrow\mathop{\lim}\limits_{n\to\infty}\mu(E_{n}(k))=0$ .given $\varepsilon>0$ , $k\in\mathbb{N}$

> [!note]- Remark
> 上面使用[[19 测度的上下连续性与集合极限|测度的上连续性]]。只有这一步需要有限性。实线上取 $f_m=\mathbf1_{[m,m+1)}$，固定 $k=2$，$E_n(2)=[n,\infty)$ 递减到空集，测度却始终无穷。

**Step 3**

choose $n_{k}$ so large that $\mu(E_{n_{k}}(k))<\varepsilon2^{-k}$ then $\mu(\bigcup\limits_{k=1}^{\infty} E_{n_{k}}(k))<\varepsilon$ .def $E=\bigcup\limits_{k=1}^{\infty} E_{n_{k}}(k)\cup N$

> [!note]- Remark
> $n_k$ 可以随 $k$ 变化。取并以后删去的 $E$ 已经一次固定，所有精度共同使用它。

**Step 4**

$\Rightarrow\mu(E)<\varepsilon+0$ .as $n>n_{k}$ , $x\in E^{C}$ we have $|f_{n}-f|<\frac{1}{k}$ ,thus $f_{n}\rightrightarrows f$ on $E^{C}$

> [!note]- Remark
> 给定精度 $\eta>0$，取 $1/k<\eta$。此时 $n_k$ 就是整个 $E^c$ 上通用的起点。

> [!note]- Remark
> $$
> E_n(k)\downarrow\varnothing,\quad\mu(E_1(k))<\infty\quad\Longrightarrow\quad \exists n_k:\ \mu(E_{n_k}(k))<\varepsilon 2^{-k},\qquad\mu\!\left(\bigcup_{k\ge1}E_{n_k}(k)\right)<\varepsilon.
> $$

## 证明的直观思路

对单项 $f_n$ 估计坏集大小，只说明在第 $n$ 步有多少点还没达到精度。要让从此以后的每一步都满足要求，就要一次记录所有未来的失败。

固定精度 $1/k$，考察尾并 $E_n(k)$：「从第 $n$ 项起，哪些点至少还会超标一次？」这一列集合随 $n$ 单调递减；逐点收敛保证每个点迟早退出，有限测度则借上连续性保证它们的测度趋于零。随后为各档精度 $1/k$ 分配可求和的测度配额 $\varepsilon 2^{-k}$，将对应的坏集取并即得最终的例外集。

## 复盘

[[尾并集与上极限构造]]把「每个点迟早都稳定下来」改写为递减至空集的一列集合，再用[[几何级数误差分配法]]兼顾所有精度档位。另见[[21 可积控制下的 Egorov 推广|可积控制下的 Egorov 推广]]，把第二步所需的有限测度条件进一步放宽。

换一个视角，每个点都对应一条趋于零的误差数列；若能把这些误差数列限制在一个紧集内，便能由 Dini 定理推出一致收敛，详见[[Egorov 定理与 c0 空间视角]]。至于能否只删去一个零测集就得到一致收敛，见[[Egorov 例外集为何不能合为零测集]]。

## 补充

### 一致收敛的紧子集

在 $\mathbb R^d$ 的有限测度可测集 $E$ 上，先用定理选可测集 $A\subseteq E$，使 $m(E\setminus A)<\varepsilon/2$ 且收敛在 $A$ 上一致。再由[[16 欧氏空间的正则性与矩形逼近|内正则性]]选紧集 $K\subseteq A$ 使 $m(A\setminus K)<\varepsilon/2$，则
$$
m(E\setminus K)<\varepsilon,\qquad
\sup_{x\in K}|f_n(x)-f(x)|\to0.
$$
当 $K$ 为空时一致收敛自然成立。把这一步用于连续函数的几乎处处逼近，就能同时得到[[22 Lusin 定理|大紧集上的连续性]]。这两次删去小集的作用可对照[[Littlewood 三原则]]。

在[[Littlewood 三原则]]中，一致收敛与限制函数的连续性都可以在紧集上得到。这里先选一致收敛的集合，随后才用内正则性将它缩为紧集。

## 其它视角

### 另一种读法

令 $R_n(x)=\sup_{m\ge n}|f_m(x)-f(x)|$。逐点收敛即 $R_n(x)\downarrow 0$，一致收敛即 $\sup_x R_n(x)\downarrow 0$。若 $R_n$ 是紧空间上的连续函数，[[Dini 定理|Dini 定理]]直接解决这一问题；此处一般不具备连续性，原稿便以删去小测度例外集为代价，换取同样的一致控制。

## 可提炼出的技术和思想

在有限测度空间上，将允许的例外测度记为 $\delta$，函数值精度记为 $1/k$。对每个 $k$ 选起始项 $N_k$ 后，在同一个保留集 $F$ 上有
$$
\sup_{n\ge N_k}\sup_{x\in F}|f_n(x)-f(x)|\le 1/k.
$$
[[交换两个极限]]中若需要对另一变量作一致估计，可先在 $F$ 上使用这条界。要取回全空间的积分，还须另证在 $F^c$ 上的积分一致小，仅有 $\mu(F^c)<\delta$ 不够。

## 应用和例子

**练习**

原稿为什么要把各档精度对应的坏集取并？如果改成取交，还能得出同样的结论吗？

> [!question]- 提示
> 在 $E^c$ 上，需要对每一档精度都存在共同的起始下标。把这个要求写成各档好集的集合运算，再套用 De Morgan 律。

> [!tip]- 答案
> 对固定 $k$，好集是 $E_{n_k}(k)^c$。要对所有 $k$ 同时达标，点必须属于所有好集的交集，其补集正是各坏集的并集。若改为删去坏集的交集，余下的集合只是好集的并集，只能保证每个点在至少一档精度上达标。

---
[[18 依测度收敛的几乎处处收敛子列|上一页]]　·　[[实分析导读|实分析目录]]　·　[[20 连续参数族的 Egorov 定理|下一页]]
