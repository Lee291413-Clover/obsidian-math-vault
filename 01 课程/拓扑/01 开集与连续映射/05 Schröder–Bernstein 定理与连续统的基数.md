---
tags:
  - math
  - 拓扑
  - 类型/定理
  - 细讲
顺序: 5
---

## theorem

若存在单射 $f:A\to B$ 与 $g:B\to A$，则 $A$ 与 $B$ 之间存在双射。

## 直观理解

试着在 $A$ 上尽量使用 $g^{-1}$。第一批困难是 $A\setminus g(B)$ 中的点没有原像，只能用 $f$。一旦把 $a$ 配给了 $f(a)$，原本想用 $g^{-1}$ 的 $g(f(a))$ 就得另找对象。这样便确定了下一批必须使用 $f$ 的点。

## 证明

**Step 1**

令
$$
A_0=A\setminus g(B),\qquad A_{n+1}=g(f(A_n)),\qquad D=\bigcup_{n\ge0}A_n.
$$
因 $D=A_0\sqcup g(f(D))$ 且 $A=A_0\sqcup g(B)$，由 $g$ 单射得
$$
A\setminus D=g(B)\setminus g(f(D))=g(B\setminus f(D)).
$$

**Step 2**

于是 $f|_D:D\to f(D)$ 与 $g^{-1}|_{A\setminus D}:A\setminus D\to B\setminus f(D)$ 均为双射。两者合并即得
$$
h(a)=\begin{cases}f(a),&a\in D,\\g^{-1}(a),&a\notin D.\end{cases}
$$

## 证明的直观思路

若直接把两个单射拼起来，同一个 $b$ 可能既是 $f(a)$，又是 $g^{-1}(a')$。两种选法冲突的条件恰是 $a'=g(f(a))$。从没有选择余地的点出发，反复执行这一操作，直到所有必须改动的点都已确定。

## 复盘

当两个集合各有一种方便的编码时，可以分开证明两个方向的单射。编码之间无需互逆。这里得到的双射只比较集合大小，并不保证连续性。

## 可提炼出的技术和思想

若还希望保持次序，两个方向的保序单射仍然不够。取 $A=\mathbb Q$，$B=\mathbb Q\cup\{+\infty\}$。包含映射保序，反向可用 $q\mapsto q/(1+|q|)$ 并令 $+\infty\mapsto1$。两边却只有一边有最大元。[[来回法与有限部分同构|来回法]]要额外检验，已配对的任意有限多个点能否同时约束下一次正向和反向选点。

## 应用和例子

记 $I=\{1,2,\ldots\}$，将 $\mathbb Q$ 枚举为 $(q_n)$。下列两式都是单射。
$$
\mathbb R\longrightarrow\{0,1\}^I,\quad x\longmapsto(\mathbf1_{\{q_n<x\}})_n,
\qquad
\{0,1\}^I\longrightarrow\mathbb R,\quad a\longmapsto \sum_{n\ge1}2a_n3^{-n}.
$$
前者由有理数稠密性成立。后者若首次在第 $k$ 位不同，差的绝对值至少是 $2\cdot3^{-k}-\sum_{n>k}2\cdot3^{-n}=3^{-k}$。所以 $\mathbb R$ 与[[04 可数并、有限支撑与 Cantor 对角线论证|自然数的幂集]]等势。

同样，$I^I$ 中每个函数都可用其图像编码为 $I\times I$ 的子集，反向则把二进制序列逐项加一。由 $I\times I$ 可数，得 $|I^I|=|\mathbb R|$。在选择公理下，为每个非空至多可数实数集选一条枚举，允许重复，再用 $I\times I$ 个二进制位编码。另加一位区分空集，反向用 $x\mapsto\{x\}$，可知所有至多可数实数集也只有连续统基数。

两边分别构造单射时，要先确认所用的对象都是集合。若容许一个集合包含所有集合，便会遇到[[04 可数并、有限支撑与 Cantor 对角线论证#Cantor 对角线论证与 Russell 悖论|Cantor 对角线论证与 Russell 悖论]]。

---
[[04 可数并、有限支撑与 Cantor 对角线论证|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[06 良序集上的超限归纳与递归|下一页]]
