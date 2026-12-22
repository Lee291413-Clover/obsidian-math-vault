---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 39
出处: 实分析.docx
原稿段: 204–208、211–215
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

Caratheodory’s Approximation Theorem: algebra $\mathcal{A}\subset\mathcal{P}(X)$ ,def $\mathcal{A}_{\sigma}=\{\bigcup_{1}^{\infty} E_{i}:E_{i}\in\mathcal{A}\}$

$\mathcal{A}_{\sigma\delta}=\{\bigcap_{1}^{\infty} S_{i}:S_{i}\in\mathcal{A}_{\sigma}\}$ , $\mu_{0}$ is a premeasure on $\mathcal{A}$ , $\mu^{*}$ is the induced outer measure

a) $\forall E\subset X$ , $\forall\varepsilon>0$ , $\exists A\in\mathcal{A}_{\sigma}$ with $E\subset A$ , $\mu^{*}(A)\le\mu^{*}(E)+\varepsilon$

(remark: 

$$
\begin{aligned}&\mu^{*}:=\inf\{\mu^{*}(A):E\subset A\in\mathcal{A}_{\sigma}\}\\&\quad =\inf\{\sum_{1}^{\infty}\mu_{0}(A_{i}):A_{i}\in\mathcal{A},E\subset\bigcup_{1}^{\infty} A_{i}\}\end{aligned}
$$

)

$\exists B\in\mathcal{A}_{\sigma\delta}$ with $E\subset B$ , $\mu^{*}(B)=\mu^{*}(E)$

**(b)** 若 $\mu^*(E)<\infty$ 或 $\mu_0$ 是 σ 有限的，则 $E$ 可测当且仅当存在 $B\in\mathcal A_{\sigma\delta}$ 满足 $E\subseteq B$ 且 $\mu^*(B\setminus E)=0$。这一点的证明见[[40 可测集与零误差外逼近|可测集与零误差外逼近]]。

## 直观理解

用开区间覆盖单点 $\{0\}$ 时，任何单个覆盖的总长度都严格大于零，但取一列区间 $(-1/n,1/n)$ 再求交，就能得到长度恰为零的集合。从可数并（$\mathcal A_\sigma$）再向前一步到可数交（$\mathcal A_{\sigma\delta}$），获得的正是把一列越来越紧的逼近同时收拢下来的能力。

### 两部分在区分什么

结论 (a) 只要求外包集合与 $E$ 具有相同的外测度，这一点哪怕 $E$ 不可测也总能做到；结论 (b) 则进一步要求外面多出的差集 $B\setminus E$ 本身是零测集。若 $E$ 不可测，贸然写下 $\mu^*(B\setminus E)=\mu^*(B)-\mu^*(E)$ 就会把两件不同的事混为一谈。

## proof

**Step 1**

a) $\mu^{*}(E)=\inf\sum\limits_{1}^{\infty}\mu_{0}(A_{i})$ ,so $\exists\{A_{i}\}_{1}^{\infty}$ , $\sum\limits_{1}^{\infty}\mu_{0}(A_{i})\le\mu^{*}(E)+\varepsilon$

thus $\mu^{*}(\bigcup_{1}^{\infty} A_{i})\le\sum\limits_{1}^{\infty}\mu_{0}(A_{i})\le\mu^{*}(E)+\varepsilon$ , $\bigcup_{1}^{\infty} A_{i}:=A\in\mathcal{A}_{\sigma}$

> [!note]- Remark
> 由 $E\subseteq A$ 可得反向估计 $\mu^*(E)\le\mu^*(A)$，两相结合即知第 207 段中的两个下确界相等。

**Step 2**

let $\mu^{*}(B_{n})\le\mu^{*}(E)+\frac{1}{n}$ , $\bigcap_{1}^{\infty} B_{n}:=B\in\mathcal{A}_{\sigma\delta}$

$\mu^{*}(E)\le\mu^{*}(B)\le\mu^{*}(B_{n})\le\mu^{*}(E)+\frac{1}{n}$ ,let $n\to\infty$ , $\mu^{*}(E)=\mu^{*}(B)$

> [!note]- Remark
> 若 $\mu^*(E)=\infty$，直接取 $A=B=X$ 即可。

> [!note]- Remark
> 对 $\mu^*(E)<\infty$，取 $B_n\in\mathcal A_\sigma$ 为第 $n$ 组近似最优覆盖的并。这里用单调性即可，无须假定外测度有上连续性。
>
> $$
> E\subseteq B=\bigcap_{n\ge1}B_n\subseteq B_n,\qquad \mu^*(E)\le\mu^*(B)\le\mu^*(B_n)\le\mu^*(E)+2^{-n}.
> $$

## 证明的直观思路

先把每套近似最优的覆盖并成一个 $\mathcal A_\sigma$ 中的集合，随后依次允许误差 $1/n$，将选出的可数个集合取交。所得交集既不会漏掉 $E$，外测度又不会超过其中任何一项，令 $n\to\infty$ 即得等式。

## 复盘

整个证明既没有要求集合列递减，也没有交换外测度与极限的顺序。关键在于通过取交构造出**同一个**集合 $B$，使其同时满足所有上界估计。选出一系列近似最优的对象后，若取交既能保持包含关系又能压紧目标值，这种手法往往能直接凑出精确极值。

## 补充

### 可测包络在什么意义下最小

若 $\mu^*(E)<\infty$，对任意包含 $E$ 的可测集 $C$，都有 $E\subseteq B\cap C\subseteq B$，从而 $\mu^*(B\cap C)=\mu^*(B)$。由于 $B$ 与 $B\cap C$ 均可测且测度有限，作差立得 $\mu^*(B\setminus C)=0$。也就是说，在相差一个零测集的意义下，$B$ 包含于每一个包住 $E$ 的可测集之中；特别地，任意两个可测包络的对称差都是零测集。

## 可提炼出的技术和思想

对照[[极值列的单调化]]，这里甚至可以直接取选出的可数个候选外包集的交。原因是选出的这列外包集的交仍属允许的集合族，而且包含目标集。若改求最小的**开**外包集，这一步就会失效，例如 $\bigcap_n(-1/n,1/n)=\{0\}$ 已经不开。

---
[[38 预测度的扩张与唯一性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[40 可测集与零误差外逼近|下一页]]
