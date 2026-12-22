---
tags:
- math
- 实分析
- 类型/命题
- 细讲
顺序: 15
出处: 实分析.docx
原稿段: 57–59
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Proposition:** let $X=\prod\limits_{j=1}^{n} X_{j}$ 装备积度量then $\otimes_{1}^{n}\mathcal{B}_{X_{j}}\subset\mathcal{B}_{X}$ ;if $X_{j}$ 可分then $\otimes_{1}^{n}\mathcal{B}_{X_{j}}=\mathcal{B}_{X}$

## 直观理解

给有限个度量空间 $X_1,\ldots,X_n$ 的乘积 $X$ 赋予积拓扑后，对比“先各自取 Borel $\sigma$ 代数再作乘积”与“先作拓扑积再取 Borel $\sigma$ 代数”，通常需要分别检验两个方向的包含关系。

两者的症结在于：积拓扑允许任意多个开矩形作并，而 $\sigma$ 代数只对可数并封闭。在度量空间中，可分性等价于存在可数拓扑基，这使得每个原本写成任意并的开集都能改写为可数个开矩形之并，从而弥合了这一差距。

## proof

**Step 1**

$X_{j}$ 可分度量空间 $\iff$ 有可数基 $\mathcal{E}_{j}$ , $\mathcal{B}_{X_{j}}=\sigma(\mathcal{E}_{j})$ , $\otimes_{1}^{n}\mathcal{B}_{X_{j}}$ = $\otimes_{1}^{n}\sigma(\mathcal{E}_{j})$ = $\sigma(\otimes_{1}^{n}\mathcal{E}_{j})$

> [!note]- Remark
> 各坐标投影连续，故开集的原像皆为开集，由[[14 乘积 σ-代数的坐标生成族|乘积 σ-代数的坐标生成族]]即得左侧包含于右侧。反向讨论时可往每个可数基中添入全集，这既不破坏可数性，也不改变生成的 $\sigma$ 代数。

**Step 2**

$\mathop{===}\limits^{\otimes_{1}^{n}\mathcal{E}_{j}\text{可数}}$ $\sigma(\tau_{X})$ = $\mathcal{B}_{X}$ ,if $X_{j}$ 不可分则 $\otimes_{1}^{n}\mathcal{E}_{j}$ 不可数 $\Rightarrow$ $\sigma(\otimes_{1}^{n}\mathcal{E}_{j})\subset\sigma(\tau_{X})$ ,因为 $\tau$ 取任意交并而 $\sigma$ 只能取可数交并

> [!note]- Remark
> 拓扑对任意并和有限交封闭（而非任意交并）。当矩形基 $\mathcal R$ 可数时，任意开集 $U=\bigcup_{R\in\mathcal R,\,R\subseteq U}R$ 自然是可数并。

> [!note]- Remark
> $$
> U=\bigcup_{\substack{B\in\mathcal B\\B\subseteq U}} B\in\bigotimes_{j=1}^n\mathcal B_{X_j}\qquad(\mathcal B\text{ 为可数开矩形基}).
> $$

## 证明的直观思路

正向包含只需利用各坐标投影的连续性；反向包含则要把 $X$ 中的任意开集表示为可数个可测开矩形的并，这正是可数基发挥作用的地方。

## 复盘

这里用到了[[00 可分、Lindelöf 与第二可数|可分、Lindelöf 与第二可数]]。可数多个第二可数空间的积依然具有可数基（只需对有限个坐标取基元，其余坐标取全集），因此同样的证明也适用于可数乘积。

## 注意

> [!note]- Remark　不可分时究竟能推出什么
> 拓扑允许的是任意并和有限交。缺少可数基时，上述证明只是失去依据，并不能由此直接断言严格包含（例如任意空间与单点空间作积时等号仍然成立）。不过确实存在严格包含的反例：取基数大于 $2^{\aleph_0}$ 的离散空间 $S$，则 $S^2$ 的对角线是开集，却不属于乘积 $\sigma$ 代数。否则它将由可数个可测矩形生成，第一坐标按是否落入这些矩形的左侧因子至多有 $2^{\aleph_0}$ 种区分模式；由鸽巢原理，必有两个不同点 $x,y\in S$ 的模式完全相同，从而乘积 $\sigma$ 代数无法区分 $(x,x)$ 与 $(y,x)$，矛盾。

---
[[14 乘积 σ-代数的坐标生成族|上一页]]　·　[[实分析导读|实分析目录]]　·　[[16 欧氏空间 Borel σ-代数的矩形生成|下一页]]
