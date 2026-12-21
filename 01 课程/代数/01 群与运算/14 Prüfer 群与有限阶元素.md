---
tags:
- math
- 代数
- 类型/命题
- 细讲
顺序: 14
出处: algebra.docx
原稿段: 25–30
原稿链接: "[algebra.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/algebra.docx)"
---

## 命题

**Proposition:** prime $p$ ,def 

$$
Z(p^{\infty}):=\{\overline{a/b}\in\mathbb{Q}/\mathbb{Z}:a,b\in\mathbb{Z},b=p^{i}(i\ge0)\}
$$

这里要证明 $Z(p^\infty)$ 在 $\mathbb Q/\mathbb Z$ 的加法下构成一个无限群。记号 $\overline r=r+\mathbb Z$ 表示商群中的等价类，即相差一个整数的两个有理数视为同一元素。

## 直观理解

取 $p=2$，将 $[0,1)$ 的首尾粘合成圆周。先后把圆周等分成两份、四份、八份……各层的分点在模 $1$ 加法下都封闭，且前一层总包含在后一层之中。

## proof

**Step 1**

$\overline{0}=\overline{0/p^{0}}\in Z(p^{\infty})$ , $\{\overline{1/p^{k}}\}_{1}^{\infty}\subset Z(p^{\infty})$

> [!note]- Remark
> $\overline{1/p},\overline{1/p^2},\ldots$ 两两不同：这些代表元都落在开区间 $(0,1)$ 内，任意两者之差不可能是非零整数，因此 $Z(p^\infty)$ 是无限集。

**Step 2**

$\overline{a/p^{i}}+\overline{b/p^{j}}=\overline{(ap^{j-i}+b)/p^{j}}\in Z(p^{\infty})$ if $i\le j$

> [!note]- Remark
> 当 $i\le j$ 时有 $p^i\mid p^j$，不必将两分母相乘，直接通分到较大的分母 $p^j$ 即可——更细的那一层已经同时包含这两个元素。

**Step 3**

$\overline{a/p^{i}}-\overline{a/p^{i}}=0\Rightarrow\overline{-a/p^{i}}\in Z(p^{\infty})$ is the inverse element

thus $Z(p^{\infty})\subset\mathbb{Q}/\mathbb{Z}$ is an infinite group

> [!note]- Remark
> 结合律与交换律直接由母群 $\mathbb Q/\mathbb Z$ 承袭；取负号只改变分子而不影响分母，因此逆元同样留在 $Z(p^\infty)$ 内。

> [!note]- Remark
> $$
> \overline{a/p^j}-\overline{b/p^k}=\overline{(ap^{N-j}-bp^{N-k})/p^N},\qquad N=\max(j,k).
> $$

## 证明的直观思路

先验证零元在集合内，并构造一列两两不同的元素以说明其无限性；再将任意两元素的分母通分到较大的 $p$ 次幂，验证加法封闭；最后说明取相反数不改变分母，从而逆元仍在其中。

## 复盘

不能从“每个元素都在某个有限群里”推出“全体元素都在同一个有限群里”。这里的分母指数随元素而变。有限多个元素总能同时归入分母为 $p^N$ 的那一层，因而每个有限生成子群都是有限群。

## 补充

### 无限群也可以没有无限阶元素

对任意 $x=\overline{a/p^i}$，都有 $p^ix=\overline a=\overline0$，可见每个元素的阶都是有限的；而对 $\overline{1/p^i}$ 而言，$m\,\overline{1/p^i}=\overline0\iff p^i\mid m$，因此它的[[02 元素的阶与周期|阶]]恰为 $p^i$。

记 $H_i=\langle\overline{1/p^i}\rangle$，则

$$
H_i\subsetneq H_{i+1},\qquad |H_i|=p^i,\qquad Z(p^\infty)=\bigcup_{i\ge0}H_i.
$$

任取有限多个元素，以它们分母中最大的 $p$ 次幂 $p^i$ 为界，这些元素便都落入同一个子群 $H_i$ 中；无论怎样相加或取负，结果都不会跳出 $H_i$，自然得不到 $\overline{1/p^{i+1}}$。因此 $Z(p^\infty)$ 不能由有限个元素生成。

## 应用和例子

**练习**

两个子群的并总是子群吗？这里的并为什么没有问题？

> [!question]- 提示
> 在 $\mathbb Z$ 中试试 $2\mathbb Z$ 与 $3\mathbb Z$。

> [!tip]- 答案
> 一般不是。例如在 $\mathbb Z$ 中，$2$ 和 $3$ 都属于 $2\mathbb Z\cup 3\mathbb Z$，但它们的和 $5$ 却不在其中。这里之所以可行，是因为子群列 $H_i$ 按包含关系排成一条递增链：任取并集中的两个元素，总能选到足够大的一层同时容纳它们，从而它们的差仍留在该层（进而留在并集）内。

---
[[13 群值函数的逐点群结构|上一页]]　·　[[代数导读|代数目录]]　·　[[15 同余关系与商运算|下一页]]
