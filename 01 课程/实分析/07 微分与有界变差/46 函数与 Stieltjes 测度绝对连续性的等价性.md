---
tags:
- math
- 实分析
- 类型/命题
- 细讲
顺序: 281
出处: 实分析.docx
原稿段: 1290–1297
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Proposition:**  $F\in \mathrm{NBV}\Rightarrow F$ is absolutely continuous iff $\mu_{F}\ll m$

## 直观理解

对 $F\in\mathrm{NBV}$，函数意义下的绝对连续与 Stieltjes 测度意义下的绝对连续 $\mu_F\ll m$ 完全等价。前者要求在总长度很小的有限个不交区间上函数增量的绝对值之和也很小，后者只约束 Lebesgue 零测集的 $\mu_F$-测度为零；将两者打通的关键正是测度的外正则性。

## proof

**Step 1**

if $\mu_{F}\ll m$ ,then it is obvious.

> [!note]- Remark
> 若 $\mu_F\ll m$，则全变差测度也满足 $|\mu_F|\ll m$。由[[12 测度的绝对连续与小集控制|测度的绝对连续与小集控制]]，对任意 $\varepsilon>0$ 存在 $\delta>0$，只要不交半开区间之并 $A=\bigsqcup_{j=1}^N(a_j,b_j]$ 的长度 $m(A)<\delta$，就有 $\sum_{j=1}^N|F(b_j)-F(a_j)|=\sum_{j=1}^N|\mu_F((a_j,b_j])|\le|\mu_F|(A)<\varepsilon$。

**Step 2**

Conversely suppose $F$ is absolute continuous, $E\in\mathcal{B}_{\mathbb{R}}$ and $m(E)=0$

if $\sum\limits_{1}^{N}(b_{j}-a_{j})<\delta\Rightarrow\sum\limits_{1}^{N}|F(b_{j})-F(a_{j})|<\varepsilon$ ,we can find $U_{1}\supset U_{2}\supset...\supset E$ such that

$m(U_{1})<\delta$ (thus $\mu(U_{j})<\delta$ for all j)and $\mu_{F}(U_{j})\to\mu_{F}(E)$ , $U_{j}=\sqcup_{k=1}^{n}(a_{j}^{k},b_{j}^{k})$

> [!note]- Remark
> 为使开集同时满足 Lebesgue 测度小和逼近 $\mu_F(E)$ 两个要求，可先取开集 $O\supset E$ 使 $m(O)<\delta$，再由有限正测度 $|\mu_F|$ 的外正则性取开集 $V_j\supset E$ 使 $|\mu_F|(V_j\setminus E)<1/j$，然后令
>
> $$
> U_j=O\cap V_1\cap\cdots\cap V_j.
> $$
>
> 这样便有 $m(U_j)<\delta$ 且 $|\mu_F(U_j)-\mu_F(E)|\le|\mu_F|(U_j\setminus E)<1/j$，从而 $\mu_F(U_j)\to\mu_F(E)$。此外，实线上的每个开集 $U_j$ 都可以唯一分解为至多可数个两两不交的开区间之并（原稿写有限个 $n$ 仅作记号简写，下文令 $N\to\infty$ 涵盖可数情形）。

**Step 3**

$$
\sum\limits_{k=1}^{N}|\mu_{F}((a_{j}^{k},b_{j}^{k}))|\le\sum\limits_{k=1}^{N}|F(b_{j}^{k})-F(a_{j}^{k})|<\varepsilon
$$

for all $N$ ,let $N\to\infty\Rightarrow|\mu_{F}(U_{j})|<\varepsilon$

and hence $|\mu_{F}(E)|\le\varepsilon\Rightarrow|\mu_{F}(E)|=0\Rightarrow\mu_{F}\ll m$

> [!note]- Remark
> 由于 $F$ 绝对连续从而连续，$\mu_F$ 没有单点质量，因此开区间上的测度也满足 $\mu_F((a,b))=F(b)-F(a)$。对有限前 $N$ 项求和得严格小于 $\varepsilon$ 后，令 $N\to\infty$ 应得 $|\mu_F(U_j)|\le\varepsilon$，再令 $j\to\infty$ 得 $|\mu_F(E)|\le\varepsilon$；由 $\varepsilon>0$ 的任意性即推出 $\mu_F(E)=0$。

## 证明的直观思路

把区间增量 $F(b)-F(a)$ 写成 $\mu_F((a,b])$。正向直接利用测度绝对连续的小集控制性质，即可由总长度小推出增量绝对值之和也小；反向则对任意零测集 $E$ 构造一列包含它且总长度小于 $\delta$ 的递减开集，把每个开集分解为至多可数个不交开区间，再借函数的绝对连续性估计测度。

## 复盘

构造逼近开集时必须用全变差 $|\mu_F|(U_j\setminus E)$ 来控制差集，而不能指望复测度直接保持包含单调性。

例如取 $\mu_F=\delta_1-\delta_2$，将单点 $\{1\}$ 扩大到 $\{1,2\}$ 后，测度的模反而从 $1$ 降到了 $0$。因此选取开集时真正要保证的是**多余部分 $U_j\setminus E$ 上携带的全变差足够小**，仅知道外层开集本身的测度模很小并不足以控制子集 $E$。

## 补充

### 绝对连续性传给总变差函数

设 $F$ 绝对连续且有界变差。对 $\varepsilon/2$ 取绝对连续性中的 $\delta$。若有限个不交开区间 $(s_i,t_i)$ 的长度之和小于 $\delta$，在每段内任意分割，则所有小段的长度总和不变，故
$$
\sum_i\sum_j|F(x_{i,j})-F(x_{i,j-1})|<\varepsilon/2.
$$
各段分割可以独立选取，逐段取上确界得
$$
\sum_i|T_F(t_i)-T_F(s_i)|=\sum_i V_{s_i}^{t_i}(F)\le\varepsilon/2<\varepsilon.
$$
于是实值情形下 $(T_F\pm F)/2$ 也都绝对连续。这样可以先把符号测度的绝对连续性问题分成两个单调函数的问题。

---
[[45 绝对连续函数必为有界变差|上一页]]　·　[[实分析导读|实分析目录]]　·　[[47 整条实线上绝对连续的 NBV 函数|下一页]]
