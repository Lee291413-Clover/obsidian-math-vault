---
tags:
- math
- 实分析
- 类型/引理
- 细讲
顺序: 47
出处: 实分析.docx
原稿段: 325–329
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## 命题

**Lemma:** for any $E\in\mathcal{M}_{\mu}$ , $\mu(E)=\inf\{\sum\limits_{1}^{\infty}\mu((a_{j},b_{j})):E\subset\bigcup\limits_{1}^{\infty}(a_{j},b_{j})\}$

## 直观理解

取零点处的单位点质量 $\mu=\delta_0$：半开区间 $(-1,0]$ 的质量为 $1$，直接把右端点改开成 $(-1,0)$ 不仅质量归零，连原本要覆盖的零点都漏掉了；但若把右端稍微向右延展成 $(-1,\delta)$，只要 $\delta>0$ 就能重新包住零点。对于一般 Stieltjes 测度，零点右侧可能还有分布质量，需要借右连续性说明多出来的质量可以控制得任意小。

## proof

**Step 1**

each $(a_{j},b_{j})=\bigcup\limits_{k=1}^{\infty}(c_{j}^{k},c_{j}^{k+1}]=\bigcup\limits_{k=1}^{\infty} I_{j}^{k}$ , $\sum\limits_{1}^{\infty}\mu((a_{j},b_{j}))=\sum\limits_{j,k=1}^{\infty}\mu(I_{j}^{k})\ge\mu(E)$

> [!note]- Remark
> 取 $c_j^1=a_j$ 并令 $c_j^k$ 严格递增趋于 $b_j$ 即可得到该不交拆分。当 $\mu(E)=\infty$ 时，这一步已经直接确立等式。

**Step 2**

$\forall\varepsilon>0$ , $\exists\bigcup\limits_{1}^{\infty}(a_{j},b_{j}]\supset E$ and for $\forall j$ $\exists\delta_{j}>0$ such that $F(b+\delta_{j})-F(b)<\varepsilon2^{-j}$

thus 

$$
\begin{aligned}&\sum\limits_{1}^{\infty}\mu((a_{j},b_{j}+\delta_{j}))\\&\quad \le\sum\limits_{1}^{\infty}\mu((a_{j},b_{j}])+\varepsilon\le\mu(E)+2\varepsilon\end{aligned}
$$

> [!note]- Remark
> 先由[[05 半开区间覆盖与 Stieltjes 测度完备化|半开区间覆盖公式]]选出一套总测度小于 $\mu(E)+\varepsilon$ 的覆盖，原稿中第 $j$ 项的 $b$ 即 $b_j$；最后令 $\varepsilon\downarrow0$ 便得反向不等式。

## 证明的直观思路

对含有原子的测度，直接把 $(a,b]$ 换成 $(a,b)$ 可能丢失一整块质量。目标是比较两种覆盖的总代价，而非逐段等同开区间和半开区间。

正向把每个开区间精确拆成可数个互不相交的半开区间；反向则允许预留微小误差，将每段半开区间的右端向右略微拉长后改为开端点。两方向合起来即知两类覆盖的下确界相等。

## 复盘

Step 2 中的第一个不等号特意写成 $\le$ 而非等号：开区间 $(a_j,b_j+\delta_j)$ 可能不含新右端点处的点质量，因而只能用 $\mu((a_j,b_j+\delta_j])$ 从上方估计，而这个方向对证明下确界上界恰好够用。

这段证明中值得提炼的通用手法是：要验证两族覆盖集定义出相同的外测度，只需能把其中任一族的覆盖改造成另一族的覆盖，使其仍盖住原集合且总代价的增幅可以任意小。在此基础上，[[07 实线上测度的内正则性与外正则性|外正则性]]只需把覆盖中的所有开区间取并便水到渠成。

---
[[05 半开区间覆盖与 Stieltjes 测度完备化|上一页]]　·　[[实分析导读|实分析目录]]　·　[[07 实线上测度的内正则性与外正则性|下一页]]
