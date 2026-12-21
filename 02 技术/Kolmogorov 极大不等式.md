---
tags:
- math
- 类型/技术
- tool_idea
- 细讲
---

## 命题

设 $Z_1,\ldots,Z_n$ 相互独立、均值为零且方差有限，记部分和 $S_k=\sum_{j=1}^k Z_j$。Kolmogorov 极大不等式断言：对任意 $t>0$，

$$
P\left(\max_{1\le k\le n}|S_k|\ge t\right)\le t^{-2}\sum_{j=1}^n EZ_j^2.
$$

如果只用 Chebyshev 不等式估计终点 $S_n$，就会漏掉中途越过门槛、后来又回落的样本；而若对每个 $S_k$ 分别估计再把概率相加，前面几步的方差又会被反复累加。

## proof

**Step 1**　按首次越界时刻将极大值事件拆为两两不交的并，定义首达事件 $A_k$ 与剩余部分和 $R_k$：

$$
A_k := \bigl\{|S_1|<t,\ \ldots,\ |S_{k-1}|<t,\ |S_k|\ge t\bigr\}, \qquad R_k := S_n - S_k = \sum_{j=k+1}^n Z_j.
$$

由首达定义，各 $A_k$ 两两不交且恰好拼出极大值事件；同时 $\mathbf{1}_{A_k}$ 与 $S_k$ 仅依赖 $Z_1,\ldots,Z_k$，故与仅依赖 $Z_{k+1},\ldots,Z_n$ 的 $R_k$ 相互独立：

$$
\bigsqcup_{k=1}^n A_k = \left\{\max_{1\le k\le n}|S_k|\ge t\right\}, \qquad (\mathbf{1}_{A_k}, S_k) \perp\!\!\!\perp R_k, \qquad ER_k = 0.
$$

**Step 2**　在每个 $A_k$ 上展开 $S_n^2=(S_k+R_k)^2$ 并取期望，利用独立性与 $ER_k=0$ 消去交叉项，再结合 $A_k$ 上 $|S_k|\ge t$ 与 $R_k^2\ge 0$ 估计下界：

$$
\begin{aligned}
E(\mathbf{1}_{A_k}S_n^2) &= E\bigl(\mathbf{1}_{A_k}(S_k+R_k)^2\bigr) \\
&= E(\mathbf{1}_{A_k}S_k^2) + 2E(\mathbf{1}_{A_k}S_k)ER_k + E(\mathbf{1}_{A_k}R_k^2) \\
&= E(\mathbf{1}_{A_k}S_k^2) + E(\mathbf{1}_{A_k}R_k^2) \\
&\ge t^2 P(A_k).
\end{aligned}
$$

**Step 3**　对 $k=1,\ldots,n$ 求和，利用 $\sum_{k=1}^n \mathbf{1}_{A_k}\le 1$ 及[[07 随机变量和的方差展开|随机变量和的方差展开]]得 $ES_n^2=\sum_{j=1}^n EZ_j^2$：

$$
t^2 P\!\left(\max_{1\le k\le n}|S_k|\ge t\right) = t^2\sum_{k=1}^n P(A_k) \le \sum_{k=1}^n E(\mathbf{1}_{A_k}S_n^2) \le ES_n^2 = \sum_{j=1}^n EZ_j^2.
$$

两边同除以 $t^2$ 即得

$$
P\!\left(\max_{1\le k\le n}|S_k|\ge t\right) \le t^{-2}\sum_{j=1}^n EZ_j^2.
$$

## 证明的直观思路

将「曾经越过门槛」按**首次**越界的时刻拆成两两互斥的事件。既然「恰好在第 $k$ 步首次越界」完全由前 $k$ 项决定，它就与之后的增量 $S_n-S_k$ 相互独立；又因后续增量的均值为零，展开终点位置平方的期望时交叉项恰好消去。

## 复盘

### 为什么必须按「第一次」分组

如果改按「最后一次」越界来划分事件，判断某时刻是否为最后一次就必须窥探未来的增量，此时剩余部分和 $R_k$ 与分组事件不再独立，交叉项也就无从消去。这正是证明中必须采用停时（「第一次」）的原因。

## 应用和例子

### 从极大不等式走向几乎必然收敛

当 $\sum_jEZ_j^2<\infty$ 时，对第 $m$ 项之后的增量列应用上述不等式并令 $n\to\infty$。若尾部某两个部分和之差大于 $2t$，则二者之中至少有一个与 $S_{m-1}$ 的距离大于 $t$，因此

$$
P\left(\sup_{r,s\ge m}|S_r-S_s|>2t\right)\le t^{-2}\sum_{j\ge m}EZ_j^2\longrightarrow0.
$$

由[[08 几乎必然收敛的 Cauchy 判据与不可度量性|几乎必然收敛的 Cauchy 判据与不可度量性]]，级数 $\sum Z_j$ 几乎必然收敛。代入 $Z_j=(Y_j-EY_j)/j$，正是[[06 强大数定律|强大数定律]]中从加权方差级数收敛过渡到轨道收敛的关键一步。
