---
tags:
- math
- 拓扑
- 类型/定理
- 细讲
顺序: 173
出处: 拓扑.docx
原稿段: 276–277
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## theorem

定理 X可度量化,then 第二可数 $\iff$ Lindelof $\iff$ 可分

## proof

**Step 1**　（Lindelöf $\implies$ 可分）　对每个 $n\in\mathbb N$，用半径 $1/n$ 的全体开球覆盖 $X$，由 Lindelöf 性取可数子覆盖并收集其球心集 $D_n$，合并得至多可数集 $D$：

$$
X = \bigcup_{a\in D_n} B\!\left(a,\tfrac{1}{n}\right) \quad (|D_n|\le\aleph_0), \qquad D := \bigcup_{n=1}^\infty D_n \quad (|D|\le\aleph_0).
$$

对任一点 $x\in X$ 及 $\varepsilon>0$，取 $n$ 满足 $1/n<\varepsilon$，则 $x$ 落入某个球 $B(a,1/n)$（$a\in D_n\subseteq D$），即得：

$$
d(x,a) < \frac{1}{n} < \varepsilon \implies a\in B(x,\varepsilon)\cap D\neq\varnothing,
$$

故 $D$ 在 $X$ 中稠密。

**Step 2**　（可分 $\implies$ 第二可数）　设 $D\subseteq X$ 可数稠密，取以 $D$ 为球心、正有理数为半径的可数开球族 $\mathcal B=\{B(a,q):a\in D,\ q\in\mathbb Q_{>0}\}$。对任一开集 $U$ 及 $x\in U$，取 $\varepsilon>0$ 使 $B(x,\varepsilon)\subseteq U$，再按 $D$ 的稠密性与 $\mathbb Q$ 的稠密性选取 $a\in D$ 和 $q\in\mathbb Q_{>0}$：

$$
d(x,a)<\frac{\varepsilon}{3}, \qquad d(x,a)<q<\frac{2\varepsilon}{3}.
$$

由前式知 $x\in B(a,q)$；对任意 $y\in B(a,q)$，由三角不等式有：

$$
d(y,x)\le d(y,a)+d(a,x) < q + \frac{\varepsilon}{3} < \frac{2\varepsilon}{3}+\frac{\varepsilon}{3}=\varepsilon,
$$

从而 $x\in B(a,q)\subseteq B(x,\varepsilon)\subseteq U$，故 $\mathcal B$ 是 $X$ 的可数基。

## 证明的直观思路

由[[28 第二可数推可分与 Lindelöf 性|第二可数推可分与 Lindelöf 性]]，只需证明「Lindelöf $\Rightarrow$ 可分」与「可分 $\Rightarrow$ 第二可数」。度量使我们能在所有点处统一取半径为 $1/n$ 的开球：先由这些小球的可数子覆盖收集球心构成稠密子集，再反过来将任意小球的球心近似到该稠密子集中。

## 复盘

核心不等式是 $d(x,a)<q<\varepsilon-d(x,a)$：左半边保证平移球心后的新球仍包含 $x$，右半边保证新球仍完全含于原球 $B(x,\varepsilon)$ 之内。只要 $d(x,a)<\varepsilon/2$ 就有选取 $q$ 的余地，取 $\varepsilon/3$ 只是为了书写方便。

把 Step 1 中的「可数子覆盖」换成「有限子覆盖」，便得到[[14 全有界与有限近似|全有界与有限近似]]中每个精度下的有限 $\varepsilon$-网。

## 应用和例子

度量球的平移作用可由单位元邻域代替，得到[[33 第一可数拓扑群中的可分性与 Lindelöf 性|第一可数拓扑群中的可分性与 Lindelöf 性]]。

---
[[30 从通常开集中删去可数集所得的拓扑|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[32 可分实函数空间与乘积指标集的基数|下一页]]
