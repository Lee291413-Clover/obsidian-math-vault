---
tags:
- math
- 拓扑
- 类型/定理
- 细讲
顺序: 223
出处: 拓扑.docx
原稿段: 366–367
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## theorem

Nagata-Smirnov度量化定理 空间X是可度量化的当且仅当X是正则的并且有一个可数局部有限基

空间 $X$ 可度量化，当且仅当 $X$ 是正则的 $T_1$ 空间且具有 $\sigma$ 局部有限基（这里的「正则」按 $T_3$ 理解）。与 [[31 Urysohn 度量化与嵌入|Urysohn 度量化与嵌入]] 相比，它不再要求整组基可数。

## proof

### 从度量构造基

**Step 1**　（按半径 $1/m$ 逐层取 $\sigma$ 局部有限开加细）　设 $X$ 赋有度量 $\rho$。对每个 $m\ge 1$，取半径 $1/m$ 开球覆盖 $\mathcal U_m$，由[[45 度量空间开覆盖的可数局部有限加细|度量空间开覆盖的可数局部有限加细]]得 $\sigma$ 局部有限开加细 $\mathcal V_m$，合并为总族 $\mathcal V$：

$$
\begin{aligned}
\mathcal U_m &:= \{B_\rho(z,\tfrac{1}{m}) : z\in X\} \xrightarrow{\text{加细}} \mathcal V_m\text{（}\sigma\text{ 局部有限开加细）}, \\
\mathcal V &:= \bigcup_{m=1}^\infty \mathcal V_m \qquad (\text{可数个 }\sigma\text{ 局部有限族之并仍 }\sigma\text{ 局部有限}).
\end{aligned}
$$

**Step 2**　（验证 $\mathcal V$ 是拓扑基且 $X$ 为 $T_3$）　任取开集 $U\subseteq X$ 与 $x\in U$，选 $\varepsilon>0$ 使 $B_\rho(x,\varepsilon)\subseteq U$ 并取 $m\ge 1$ 使 $2/m<\varepsilon$，再取含 $x$ 的 $V\in\mathcal V_m$：

$$
\begin{aligned}
\exists\,z\in X:\ x\in V\subseteq B_\rho(z,\tfrac{1}{m}) &\implies \operatorname{diam}(V)\le\frac{2}{m}<\varepsilon \implies x\in V\subseteq B_\rho(x,\varepsilon)\subseteq U, \\
\forall\,r>0:\quad \overline{B_\rho(x,\tfrac{r}{2})}\subseteq B_\rho(x,r), &\qquad \{x\}\text{ 闭}\implies X\text{ 为 }T_3.
\end{aligned}
$$

故 $\mathcal V$ 为 $X$ 的 $\sigma$ 局部有限基，且 $X$ 为正则 $T_1$ 空间。

### 从分层的基构造度量

**Step 3**　（层内取上确界、层间几何加权构造度量 $d$）　写 $\mathcal B=\bigcup_{n=1}^\infty\mathcal B_n$，每层 $\mathcal B_n$ 局部有限。由[[46 可数局部有限基推正规性与闭 Gδ 性|可数局部有限基推正规性与闭 Gδ 性]]与[[25 零点集与闭 Gδ 集|零点集与闭 Gδ 集]]，对每个 $B\in\mathcal B$ 存在连续函数 $f_B:X\to[0,1]$ 满足 $f_B(x)>0\iff x\in B$。定义（空层约定 $d_n\equiv 0$）：

$$
d_n(x,y) := \sup_{B\in\mathcal B_n}\bigl|f_B(x)-f_B(y)\bigr|, \qquad d(x,y) := \sum_{n=1}^\infty 2^{-n} d_n(x,y).
$$

各 $d_n\in[0,1]$ 满足对称性与三角不等式，故 $d$ 亦然；若 $x\neq y$，由 $T_1$ 性与基的性质存在 $B\in\mathcal B_n$ 使 $x\in B,\ y\notin B$，于是：

$$
|f_B(x)-f_B(y)| = f_B(x) > 0 \implies d(x,y) \ge 2^{-n}f_B(x) > 0,
$$

故 $d$ 确为 $X$ 上的度量。

**Step 4**　（验证 $d$ 诱导的拓扑与原拓扑 $\mathcal T$ 重合）　分两个方向检验：

1. **度量开球在原拓扑中开（$\mathcal T_d\subseteq\mathcal T$）**：任取 $(x,y)\in X\times X$。因 $\mathcal B_n$ 局部有限，存在 $x,y$ 的开邻域 $U_x,U_y$，二者合起来只与有限子族 $\mathcal F_n\subseteq\mathcal B_n$ 相交，从而在 $U_x\times U_y$ 上：

$$
d_n(u,v) = \max_{B\in\mathcal F_n}\bigl|f_B(u)-f_B(v)\bigr| \quad (\text{有限个连续函数的最大值} \implies d_n\text{ 连续}).
$$

又级数尾和满足 $\sum_{n>N}2^{-n}d_n\le 2^{-N}$，由一致收敛性知 $d:X\times X\to\mathbb R$ 连续，从而每个度量开球 $B_d(x,r)$ 在原拓扑中开。

![[拓扑04-33 局部有限性如何使上确界连续.svg]]

2. **原开集包含度量开球（$\mathcal T\subseteq\mathcal T_d$）**：对任意 $x\in B\in\mathcal B_n$，取半径 $r=2^{-n}f_B(x)>0$，则：

$$
d(x,y)<2^{-n}f_B(x) \implies |f_B(x)-f_B(y)| \le 2^n d(x,y) < f_B(x) \implies f_B(y)>0 \implies y\in B.
$$

因此 $B_d\bigl(x,2^{-n}f_B(x)\bigr)\subseteq B$，两种拓扑完全一致。

![[拓扑04-33b 一个坐标怎样把度量球留在基成员内.svg]]

## 证明的直观思路

从度量出发构造基时，按球半径把精度分为可数层，再逐层作可数局部有限开加细。反向从基构造度量时，仍以每个基成员对应的连续函数作为坐标；但单层中的基成员可能不可数，不能直接排成级数，因此先在每层内取坐标差的上确界，再按几何级数将各层加权求和。

## 复盘

单个坐标函数只负责辨认一个基成员。局部有限性保证了每层取上确界后仍保持连续性，层数可数则保证了加权求和时能一致控制尾部。

例如在不可数离散空间上，以全体单点集作为唯一一层，并取 $f_{\{a\}}=\mathbf1_{\{a\}}$。任意两点只要不同，就至少在一个坐标上相差 $1$，因此 $d_1$ 正是离散度量；该空间没有可数基，[[31 Urysohn 度量化与嵌入|Urysohn 度量化定理]]无法直接适用。

## 推广

### Bing 度量化定理

空间可度量当且仅当它正则、满足 $T_1$ 并有 $\sigma$ 离散基。这里一族集合称为离散的，是指每一点都有至多与其中一个成员相交的邻域。

**Step 1**

若 $\mathcal B=\bigcup_{n\ge1}\mathcal B_n$ 是基，且每个 $\mathcal B_n$ 离散，则每层都局部有限。由本页定理，正则 $T_1$ 空间具有这样的基就可度量。

**Step 2**

反过来，度量空间正则且满足 $T_1$。对每个 $m\ge1$，由[[45 度量空间开覆盖的可数局部有限加细|度量开覆盖的离散分层构造]]，取半径 $1/m$ 的全体开球的开加细 $\bigcup_{n\ge1}\mathcal E_{mn}$，每层离散。给定球 $B(x,r)$，取 $2/m<r$，选本次加细中含 $x$ 的成员 $E$，则存在 $y$ 使
$$
x\in E\subseteq B(y,1/m)
\subseteq B(x,2/m)\subseteq B(x,r).
$$
因此 $\bigcup_{m,n\ge1}\mathcal E_{mn}$ 是基。指标对 $(m,n)$ 至多可数，故此基为 $\sigma$ 离散基。

---
[[46 可数局部有限基推正规性与闭 Gδ 性|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[48 仿紧性与环形覆盖|下一页]]
