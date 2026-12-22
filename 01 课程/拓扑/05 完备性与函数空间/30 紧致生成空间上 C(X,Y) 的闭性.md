---
tags:
- math
- 拓扑
- 类型/定理
顺序: 273
出处: 拓扑.docx
原稿段: '467'
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## theorem

定理 X是一个紧致生成的空间, (Y, d)是一个度量空间,则 $\mathcal{C}(X,Y)$ 关于紧致收敛拓扑是 $Y^{X}$ 的一个闭集 [推论:在这种情况下如果 $f_{n}\in\mathcal{C}(X,Y)$ 在紧致拓扑下收敛于f,则f连续]

## proof

**Step 1**　（在固定紧集 $C$ 上按精度 $1/n$ 抽取连续逼近列）　任取闭包点 $f\in\overline{\mathcal C(X,Y)}$。对任意紧子空间 $C\subseteq X$ 与每个 $n\ge 1$，基本邻域 $B_C(f,1/n)$ 必与 $\mathcal C(X,Y)$ 相交：

$$
\forall\,n\ge 1,\ \exists\,g_{C,n}\in\mathcal C(X,Y)\cap B_C\bigl(f,\tfrac{1}{n}\bigr) \implies \sup_{x\in C} d\bigl(g_{C,n}(x),f(x)\bigr) < \frac{1}{n}.
$$

**Step 2**　（由紧致生成性拼回整体连续性）　固定 $C$ 令 $n\to\infty$，借助一致收敛保持连续性与[[29 紧致生成空间上的连续性检验|紧致生成空间上的连续性检验]]：

$$
\begin{aligned}
g_{C,n}|_C \xrightarrow{\text{一致}} f|_C &\implies f|_C\in\mathcal C(C,Y)\quad(\forall\,C\subseteq X\text{ 紧致}) \\
&\implies f\in\mathcal C(X,Y).
\end{aligned}
$$

从而 $\overline{\mathcal C(X,Y)}=\mathcal C(X,Y)$，即 $\mathcal C(X,Y)$ 为闭子空间；原稿中的序列推论随即成立。

## 证明的直观思路

定理断言 $\mathcal C(X,Y)$ 是闭集，而一般的函数空间未必第一可数，仅验证序列极限并不够。因此直接从闭包中任取函数 $f$，对每个固定的紧子集 $C$ 分别按精度 $1/n$ 抽取连续函数逼近 $f|_C$（不同的紧集允许使用不同的逼近列），再借助紧致生成性拼回整体连续性。

## 复盘

从任意闭包点出发、只在单个紧集 $C$ 上按可数精度 $1/n$ 取序列，巧妙地绕开了整个函数空间是否满足第一可数性的问题。关于同一结论的另一处讨论，见[[41 C(X,Y) 在紧致收敛拓扑下的闭性|C(X,Y) 在紧致收敛拓扑下的闭性]]。

---
[[29 紧致生成空间上的连续性检验|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[31 一致、紧致与点态拓扑的包含关系|下一页]]
