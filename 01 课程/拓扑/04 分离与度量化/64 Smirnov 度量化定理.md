---
tags:
- math
- 拓扑
- 类型/定理
- 细讲
顺序: 240
出处: 拓扑.docx
原稿段: 405–408
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## theorem

Smirnov度量化定理： 空间X可度量化iffX是仿紧Hausdorff空间并且局部可度量化

## proof

**Step 1**　（必要性）　度量空间自然是 Hausdorff 且局部可度量化的；结合[[45 度量空间开覆盖的可数局部有限加细|度量空间开覆盖的可数局部有限加细]]与[[53 正则空间中仿紧性的四个等价条件|正则空间中仿紧性的四个等价条件]]：

$$
X\text{ 可度量化} \implies \text{任意开覆盖有 }\sigma\text{ 局部有限开加细} \xrightarrow{\text{正则}} X\text{ 仿紧}.
$$

**Step 2**　（充分性：缩小覆盖并取局部有限开加细）　由[[50 仿紧 Hausdorff 空间的正规性|仿紧 Hausdorff 空间的正规性]]知 $X$ 正则（$T_3$）。取可度量化开覆盖 $\{O_i\}_{i\in I}$；对每个 $x\in X$ 借正则性取开邻域 $G_x$ 使 $x\in G_x\subseteq\overline{G_x}\subseteq O_{i_x}$，再对 $\{G_x\}$ 取局部有限开加细 $\{V_j\}_{j\in J}$，于是：

$$
\forall\,j\in J,\ \exists\,i(j)\in I:\qquad \overline{V_j}\subseteq O_{i(j)}.
$$

**Step 3**　（截断并按层合并局部基，验证全局局部有限性）　每个可度量化开子空间 $O_{i(j)}$ 均具 $\sigma$ 局部有限基 $\bigcup_{n=1}^\infty\mathcal B_{j,n}$。固定 $n\ge 1$，将各 $j$ 的第 $n$ 层截到 $V_j$ 上合并：

$$
\mathcal C_n := \bigl\{B\cap V_j : j\in J,\ B\in\mathcal B_{j,n}\bigr\}.
$$

任取 $x\in X$，先取只与有限子集 $F\subseteq J$ 中的 $V_j$ 相交的开邻域 $W_0$，再对每个 $j\in F$ 分类选取开邻域 $W_j\ni x$ 并取有限交：

$$
\begin{aligned}
W_j &:= \begin{cases} X\setminus\overline{V_j}, & x\notin\overline{V_j}\ \text{（从而 }W_j\cap V_j=\varnothing\text{）}, \\ \text{只与有限个 }\mathcal B_{j,n}\text{ 成员相交的开邻域}\subseteq O_{i(j)}, & x\in\overline{V_j}\subseteq O_{i(j)}, \end{cases} \\
W &:= W_0\cap\bigcap_{j\in F} W_j.
\end{aligned}
$$

因 $W\subseteq W_0$ 只与 $j\in F$ 的 $V_j$ 相交，且对每个 $j\in F$，要么 $W\cap V_j=\varnothing$，要么 $W\subseteq W_j$ 只与有限个 $B\in\mathcal B_{j,n}$ 相交，故 $W$ 仅与有限个 $\mathcal C_n$ 成员相交，即 $\mathcal C_n$ 在 $X$ 中局部有限。

**Step 4**　（套用 Nagata–Smirnov 度量化定理）　因每个 $V_j$ 在 $X$ 中开且 $\{V_j\}_{j\in J}$ 覆盖 $X$，对任一开集 $U\subseteq X$ 及 $x\in U$：

$$
\exists\,j\in J:\ x\in U\cap V_j \implies \exists\,n\ge 1,\ B\in\mathcal B_{j,n}:\ x\in B\cap V_j\subseteq U\cap V_j\subseteq U.
$$

故 $\mathcal C=\bigcup_{n=1}^\infty\mathcal C_n$ 是 $X$ 的 $\sigma$ 局部有限基；结合 $X$ 正则且 $T_1$，由 [[47 Nagata–Smirnov 度量化定理|Nagata–Smirnov 度量化定理]] 即得 $X$ 可度量化。

## 证明的直观思路

各局部度量在交叠处未必一致，直接拼接距离会产生歧义。不妨改用每个局部度量所诱导的可数局部有限基：只要能在全空间中逐层保持局部有限性，便可直接套用 Nagata–Smirnov 定理得到全局度量。

## 复盘

第二步为何要特意保证 $\overline V_j\subseteq O_{i(j)}$？如果 $x$ 恰好是 $V_j$ 的边界点，仅靠 $V_j$ 内部的局部有限性无法控制那些向边界聚集的基成员；第二步的缩小正是为第三步处理边界点预留缓冲。

例如区间族 $\{(1/(n+1),1/n)\}$ 在 $(0,1)$ 中局部有限，但放到 $\mathbb R$ 中在边界点 $0$ 附近就失效了。前面先在更大的 $O_{i(j)}$ 里取局部有限基，再截到 $V_j$ 上，正是为了保证 $V_j$ 的每个边界点依然落在 $O_{i(j)}$ 内部，从而能直接调用 $O_{i(j)}$ 中的局部有限性。

![[拓扑04-42 局部基为什么要在更大的开集里选.svg]]

## 应用和例子

局部欧氏空间已具局部度量。全局还差哪些条件，可比较[[65 局部欧氏空间与拓扑流形的可度量性|局部欧氏空间与拓扑流形的可度量性]]。

---
[[63 局部可度量化|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[65 局部欧氏空间与拓扑流形的可度量性|下一页]]
