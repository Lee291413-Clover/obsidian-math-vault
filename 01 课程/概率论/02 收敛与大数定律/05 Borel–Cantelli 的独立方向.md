---
tags:
- math
- 概率论
- 类型/引理
- 细讲
顺序: 20
出处: 概率论.docx
原稿段: 53–58
原稿链接: "[概率论.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%A6%82%E7%8E%87%E8%AE%BA.docx)"
---

## 命题

Borel-Cantelli Lemma: $\sum\limits P(A_{n})<\infty\Rightarrow P(\limsup A_{n})=0$ ; if $A_{n}$ independent and

$$
\sum\limits P(A_{n})=+\infty\Rightarrow P(\limsup A_{n})=1
$$

## 直观理解

$\limsup_n A_n=\bigcap_{m=1}^\infty\bigcup_{n\ge m}A_n$ 表示无论从第几步开始往后看，总还会有事件再次发生，也就是“$A_n$ 发生无穷多次”。若概率级数收敛，则从第 $m$ 步起的尾并概率不超过趋于零的余项和；反之，若各事件相互独立且级数发散，则“从某一步起再也不发生”这一补事件的概率可以写成趋于零的乘积。

## proof

**Step 1**

$$
P(\limsup A_{n})\le P(\bigcup\limits_{n\ge m} A_{n})\le\sum\limits_{n\ge m} P(A_{n})\to0
$$

as $m\to\infty$

> [!note]- Remark
> 第一方向无需独立性，只用了可数次可加性；实分析中对应的一般测度版本见 [[25 Borel–Cantelli 引理|Borel–Cantelli 引理]]。

**Step 2**

$$
\begin{aligned}&P(\Omega\setminus\bigcup\limits_{n\ge m} A_{n})=\prod\limits_{n\ge m}(1-P(A_{n}))\\&\quad =0\Rightarrow\forall m,P(\bigcup\limits_{n\ge m} A_{n})=1\end{aligned}
$$

> [!note]- Remark
> 严格来说，应先对有限个补事件 $\bigcap_{n=m}^N A_n^c$ 应用独立性，再借助初等不等式 $1-u\le e^{-u}$ 得到
>
> $$
> \begin{aligned}&P\left(\bigcap_{n=m}^{N} A_n^c\right)=\prod_{n=m}^{N}(1-P(A_n))\\&\quad \le\exp\left(-\sum_{n=m}^{N}P(A_n)\right)\xrightarrow[N\to\infty]{}0.\end{aligned}
> $$
>
> 左端事件列随 $N$ 递减，由概率测度的上连续性取极限，才严格得到原稿中的无穷乘积等式。

**Step 3**

$$
P(\limsup A_{n})=P(\bigcap\limits_{m=1}^{\infty}\bigcup\limits_{n\ge m} A_{n})=P(\mathop{\lim}\limits_{m\to\infty}\bigcup\limits_{n\ge m} A_{n})
$$

> [!note]- Remark
> 每个尾并 $\bigcup_{n\ge m}A_n$ 的概率都为 $1$，而这列递减集合的可数交自然也具有概率 $1$；原稿末行因此可续写为 $\lim_{m\to\infty}P(\bigcup_{n\ge m}A_n)=1$。

## 证明的直观思路

第一方向直接用可数次可加性估计尾并的概率；第二方向转而估计尾并的补集，先利用独立性把有限交化为乘积并用 $1-u\le e^{-u}$ 压低，再令截断终点趋于无穷。

## 复盘

概率之和等于发生次数的期望。期望有限时，次数几乎必然有限。期望无限却允许每条样本轨道只出现有限次，所以反方向还需要排除事件过度重叠的情形。

## 注意

### 条件少了会怎样

如果去掉独立性，例如取所有 $A_n=A$ 且 $P(A)=1/2$，那么 $\sum_n P(A_n)=\infty$，但 $\limsup A_n=A$ 的概率只有 $1/2$。反复计数同一个事件，并不会带来新的独立机会。

> [!note]- Remark　推广 · 两两独立也够用
> 固定 $m$，记 $N_{m,n}=\sum_{j=m}^n\mathbf1_{A_j}$。两两独立足以使交叉协方差为零，从而 $\operatorname{var}(N_{m,n})=\sum_{j=m}^n P(A_j)(1-P(A_j))\le EN_{m,n}$，同时 $EN_{m,n}\to\infty$。由 Chebyshev 不等式，
>
> $$
> P(N_{m,n}=0)\le P(|N_{m,n}-EN_{m,n}|\ge EN_{m,n})\le\frac{\operatorname{var}(N_{m,n})}{(EN_{m,n})^2}\le\frac1{EN_{m,n}}\xrightarrow[n\to\infty]{}0.
> $$
>
> 这就推出每个尾并的概率为 $1$，整个论证只用到二阶矩与两两独立，不再需要多个事件同时拆成乘积。

---
[[04 独立同分布变量的弱大数定律|上一页]]　·　[[概率论导读|概率论目录]]　·　[[06 强大数定律|下一页]]
