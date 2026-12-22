---
tags:
- math
- 实分析
- 类型/反例
- 细讲
顺序: 1
出处: 实分析.docx
原稿段: 1–15
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

Measures

Introduction:

$$
\mu(E)\ge0,\mu(E_{1}\sqcup E_{2}\sqcup...)=\mu(E_{1})+\mu(E_{2})+...
$$

If $E$ is congruent(平移,旋转,反射) to $F$ (:= E $\cong$ F),then $\mu(E)=\mu(F)$

If $Q=\prod\limits_{i=1}^{n}[0,1)_{i}\subset\mathbb{R}^{n}$ then $\mu(Q)=1$

这3个条件有时不能同时实现

non-measurable set: Vitali set

在选择公理下，甚至 $n=1$ 且只要求平移不变时也做不到。导致这一矛盾的集合称为 **Vitali 集**。

## 直观理解

把一根长为 $1$ 的线段首尾相接成圆周。如果它能恰好拆成可数无穷份，且每份都能经旋转重合到另一份，那么每份该有多长？若是正数，加无穷次就会发散到无穷；若是零，加无穷次又还是零。真正困难之处在于构造出这样一份子集，使它的可数个副本既不重叠、又无遗漏。

## proof

**Step 1**

def equivalence on $[0,1)$ : $x\sim y$ iff $x-y\in\mathbb{Q}$

use axiom of choice to construct N={从每个等价类中选一个数字放在一起}

> [!note]- Remark
> $1/3\sim5/6$，因为两者之差为有理数；$\sqrt2/2$ 与 $1/3$ 则不同类。$N$ 的元素即是从每个等价类中选出的实数代表。

**Step 2**

let $R=\mathbb{Q}\cap[0,1)$ , $\forall r\in R$ , 

$$
\begin{aligned}&N_{r}\\&\quad =\{x+r:x\in N\cap[0,1-r)\}\cup\{x+r-1:x\in N\cap[1-r,1)\}\end{aligned}
$$

$N_{r}=(N+r)\operatorname{mod}1$ : $N$ 右平移 $r$ ,超过1的部分平移补到左边,容易验证 $N_{r_{i}}\cap N_{r_{j}}=\varnothing$

> [!note]- Remark
> $(x+r)\bmod1$ 表示 $x+r$ 的小数部分。若 $a+r\equiv b+s\pmod1$ 且 $a,b\in N$，则 $a-b\in\mathbb Q$，故 $a,b$ 同类从而 $a=b$；再由 $r,s\in[0,1)$ 即得 $r=s$，因此各 $N_r$ 两两不交。

**Step 3**

遍历所有 $r$ 有 $\bigcup\limits_{r\in R} N_{r}=[0,1)$ thus $\mu(\bigcup\limits_{r\in R} N_{r})=\sum\limits_{r\in R}\mu(E_{r})=\mu([0,1))=1$ 且 $\mu(E)=\mu(E_{r})$

if $\mu(E)=0$ then $\mu(\bigcup\limits_{r\in R} N_{r})=0\ne1$ ,if $\mu(E)>0$ then $\mu(\bigcup\limits_{r\in R} N_{r})=+\infty\ne1$

Thus no such $\mu:E\to\mathbb{R}$ exists

> [!note]- Remark
> 任取 $x\in[0,1)$，它必有同类代表 $a\in N$，取 $r=(x-a)\bmod1$ 即有 $x\in N_r$，故并集覆盖整个 $[0,1)$。原稿此处的 $E,E_r$ 分别指 $N,N_r$；而模 $1$ 平移不变性由两次普通平移拼出：
>
> $$
> \begin{aligned}&\mu(N_r)=\mu(N\cap[0,1-r))+\mu(N\cap[1-r,1))\\&\quad =\mu(N).\end{aligned}
> $$

![[B-image27.png]]

图中同色表示同一类，中间一行的 $A$ 对应这里的 $N$。

## 证明的直观思路

禁止所有子集都能赋予长度，需要把同一未知长度同时限制在两种不相容的范围内。若只摆有限多个副本，长度再小一些就可能满足上界。可数多个等长副本则只有总长为零和无穷大两种可能。

只允许旋转有理数倍的周长，这样得到的副本才是可数的。把能互相转到的点归为同一等价类：为保证副本不重叠，每类至多选一个代表；为保证并集无遗漏，每类又至少选一个代表。这两条要求合起来，恰好决定了代表集 $N$ 的取法。

## 复盘

值得注意的是，这里连“模 $1$ 平移不变”本身都需要证明：圆周上的一次转动，回到直线 $[0,1)$ 上其实要拆成左右两段不同的平移。第三步先将其还原为题设允许的普通平移，才有权断定所有副本等长。

构造中特意以有理数之差定义等价类，为的是让平移副本保持**可数**。如果把每个点单独拆开，虽然也能把区间分块，但可数可加性无法处理不可数个单点的长度之和。走出这一困境的常规路线，是限制[[00 集合代数与生成族|允许测量的集合族]]，或先为所有子集赋予一个[[28 外测度与覆盖代价|外测度]]。

若只要求有限可加，最后一步的级数矛盾便不再适用；然而[[02 Banach–Tarski 分解与有限可加性|Banach–Tarski 分解与有限可加性]]表明，在三维及更高维空间中，即便退到有限可加，依然存在只用有限块就能构造出的矛盾。

---
[[实分析导读|实分析目录]]　·　[[02 Banach–Tarski 分解与有限可加性|下一页]]
