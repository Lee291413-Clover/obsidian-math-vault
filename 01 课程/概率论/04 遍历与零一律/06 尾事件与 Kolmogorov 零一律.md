---
tags:
- math
- 概率论
- 类型/定理
- 细讲
aliases:
- 柯尔莫哥洛夫零一律
顺序: 41
出处: 概率论.docx
原稿段: 146–149
原稿链接: "[概率论.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%A6%82%E7%8E%87%E8%AE%BA.docx)"
---

## 命题

Kolmogorov 0-1 law: for any product probability $Q$ and $A\in\mathcal{B}^{(\infty)}$ , $Q(A)=0or1$

## 直观理解

尾事件与任意有限段观测所决定的事件都独立。而整个乘积 $\sigma$ 代数正是由全体有限段观测事件生成的，因此独立性会延拓到所有可测事件上——包括尾事件自己。一个事件与自身独立，概率便只能是 $0$ 或 $1$。

## proof

**Step 1**

1.尾事件和前n个变量独立 $\Rightarrow$

> [!note]- Remark
> $A\in\mathcal B^{(n)}$ 仅依赖下标 $j>n$ 的坐标，与 $|j|\le n$ 的坐标互不相交；由乘积概率的独立性，$Q(A\cap B)=Q(A)Q(B)$ 对每个 $B\in\mathcal B_n$ 成立。

**Step 2**

2.尾事件和自己独立 $\Rightarrow$

> [!note]- Remark　补上这一步
> 固定 $A$，记 $\mathcal D=\{B\in\mathcal A:Q(A\cap B)=Q(A)Q(B)\}$。由概率测度对递增并与递减交的连续性，$\mathcal D$ 构成一个单调类；它包含递增代数族的并 $\bigcup_n\mathcal B_n$，而后者仍是代数且生成整个 $\mathcal A$。由[[06 单调类引理|单调类引理]]立得 $\mathcal D=\mathcal A$，特别地 $A\in\mathcal D$。

**Step 3**

3\. $P(A)=P(A\cap A)=P(A)P(A)$

> [!note]- Remark
> 这里的 $P$ 即前文的乘积概率 $Q$；方程 $p=p^2$ 在 $[0,1]$ 上仅有 $0$ 与 $1$ 两个解。

> [!note]- Remark
> $$
> A\in\mathcal D\quad\Longrightarrow\quad Q(A)=Q(A\cap A)=Q(A)^2\quad\Longrightarrow\quad Q(A)\in\{0,1\}.
> $$

## 证明的直观思路

尾事件与任意有限段独立，但它自身未必属于某个有限段。要证明它与自身独立，困难在于如何把对每个有限坐标事件都成立的乘法等式，推广到它们生成的整个 $\sigma$ 代数。

## 复盘

原稿第一步看似只是把坐标分成有限前段与无穷尾部，但实际细节在于：尾事件 $A$ 通常并不属于任何一个 $\mathcal B_n$，因此不能在第一步里直接取 $B=A$。先固定 $A$、只让另一侧的事件 $B$ 变动，便能顺畅地用单调类引理完成向整个 $\mathcal A$ 的过渡。

## 补充

### 零一律能否决定是哪一个

“出现无穷多次正面”属于尾事件，但 Kolmogorov 零一律只断言其概率非 $0$ 即 $1$，并不指明具体取哪一个。若各次试验相互独立且第 $j$ 次出现正面的概率为 $p_j$（不必同分布），则需要依靠[[05 Borel–Cantelli 的独立方向|Borel–Cantelli 的独立方向]]来判定：$\sum_j p_j<\infty$ 时概率为 $0$，$\sum_j p_j=\infty$ 时概率为 $1$。

---
[[05 尾事件与尾 σ 代数|上一页]]　·　[[概率论导读|概率论目录]]　·　[[07 Bernoulli 移位与乘积概率|下一页]]
