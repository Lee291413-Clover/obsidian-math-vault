---
tags:
- math
- 实分析
- 类型/定义
- 细讲
顺序: 51
出处: 实分析.docx
原稿段: 321–324
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## definition

Lebesgue-Stieltjes measure: Borel measure完备化

$\mu$ def on $\mathcal{M}_{\mu}$ ,for any $E\in\mathcal{M}_{\mu}$

$$
\begin{aligned}&\mu(E):=\inf\{\sum\limits_{1}^{\infty}\mu((a_{j},b_{j}]):E\subset\bigcup\limits_{1}^{\infty}(a_{j},b_{j}]\}\\&\quad =\inf\{\sum\limits_{1}^{\infty}[F(b_{j})-F(a_{j})]:E\subset\bigcup\limits_{1}^{\infty}(a_{j},b_{j}]\}\end{aligned}
$$

(下文默认 $\mu$ is a Lebesgue-Stieltjes measure,and $\mu\iff F$ )

## 直观理解

### 怎样理解这里的两步

测度扩张解决的是“如何把区间增量唯一延拓到复杂的 Borel 集”，完备化则进一步将所有 Borel 零测集的任意子集也收入可测族并赋予零测度。这两步合在一起后，最初容易计算的半开区间依然足以通过可数覆盖决定任一可测集的测度。

## proof

**Step 1**　**将完备化后的测度等同于代数覆盖诱导的外测度。** 设 $\mathcal A$ 为左开右闭区间生成的代数，$\mu_0$ 为其上的 Stieltjes 预测度；先验证 $\mu_0$ 的 $\sigma$-有限性：

$$
\mathbb R=\bigcup_{n=1}^{\infty}(-n,n],\qquad \mu_0\bigl((-n,n]\bigr)=F(n)-F(-n)<\infty.
$$

由[[44 σ 有限测度诱导的外测度与完备化|σ 有限测度诱导的外测度与完备化]]，完备化测度空间 $(\mathbb R,\mathcal M_\mu,\mu)$ 与外测度 $\mu^*$ 的 Carathéodory 可测族及其限制一致，即对任意 $E\in\mathcal M_\mu$ 有：

$$
\mu(E)=\mu^*(E)=\inf\left\{\sum_{i=1}^{\infty}\mu_0(A_i): A_i\in\mathcal A,\ E\subseteq\bigcup_{i=1}^{\infty}A_i\right\}.
$$

**Step 2**　**将代数元素覆盖等价替换为有界半开区间覆盖。** 记有界半开区间覆盖的下确界为：

$$
\nu(E):=\inf\left\{\sum_{j=1}^{\infty}\mu\bigl((a_j,b_j]\bigr): E\subseteq\bigcup_{j=1}^{\infty}(a_j,b_j],\ -\infty<a_j<b_j<\infty\right\}.
$$

因每个有界半开区间 $(a_j,b_j]\in\mathcal A$，允许覆盖族更小，立得 $\mu^*(E)\le\nu(E)$。反之，任取代数覆盖 $E\subseteq\bigcup_{i=1}^\infty A_i$（$A_i\in\mathcal A$），把每个 $A_i$ 拆成有限个不交半开区间，无界段再与 $\{(k,k+1]\}_{k\in\mathbb Z}$ 相交拆为至多可数个不交有界半开区间 $A_i=\bigsqcup_{r} I_{i,r}$；由 $\mu_0$ 的可数可加性得：

$$
E\subseteq\bigcup_{i=1}^{\infty}\bigcup_{r} I_{i,r},\qquad \nu(E)\le\sum_{i=1}^{\infty}\sum_{r}\mu(I_{i,r})=\sum_{i=1}^{\infty}\mu_0(A_i).
$$

对所有代数覆盖取下确界即得反向不等式，从而完成改写：

$$
\nu(E)\le\mu^*(E) \implies \mu(E)=\nu(E)=\inf\left\{\sum_{j=1}^{\infty}\bigl[F(b_j)-F(a_j)\bigr]: E\subseteq\bigcup_{j=1}^{\infty}(a_j,b_j]\right\}.
$$

## 证明的直观思路

外测度公式原本允许用代数 $\mathcal A$ 中的任意元素覆盖；只需验证把每个代数元素拆成有限个半开区间后，覆盖代价的下确界保持不变即可。

## 复盘

### 用公式时要分清的两件事

取 $F(x)=x$ 便得到通常的 Lebesgue 测度。对不可测集 $E$，右端下确界仍有定义，但它代表的是外测度，不能直接写作 $\mu(E)$。此外，一般的分布函数 $F$ 在端点处可能存在跳跃，单独改变某个区间的端点开闭会改变其测度；下一节[[06 Stieltjes 测度的开区间覆盖计算|引理]]则解释了为何把整族覆盖换成开区间后下确界却不受影响。

---
[[04 分布函数跳跃与单点测度|上一页]]　·　[[实分析导读|实分析目录]]　·　[[06 Stieltjes 测度的开区间覆盖计算|下一页]]
