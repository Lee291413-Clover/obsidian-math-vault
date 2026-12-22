---
tags:
- math
- 拓扑
- 类型/命题
- 细讲
顺序: 234
出处: 拓扑.docx
原稿段: 219–220
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## proposition

Proposition:

连续闭映射 $f$ :仿紧集→仿紧集

设 $p:X\to Y$ 为连续闭满射，$X$ 是仿紧 Hausdorff 空间，$Y$ 是 Hausdorff 空间，则 $Y$ 也是仿紧空间。原稿在局部紧之后转向仿紧性的保持性质，相关定义见[[48 仿紧性与环形覆盖|仿紧性与环形覆盖]]，这里采用 Hausdorff 空间下的常用版本。

## proof

**Step 1**　**构造保并闭的闭覆盖（任意子族之并皆闭）。** 将 $Y$ 的给定开覆盖良序排列为 $\{U_i\}_{i\in I}$。拉回 $X$ 得开覆盖 $\{p^{-1}(U_i)\}_{i\in I}$；由[[53 正则空间中仿紧性的四个等价条件|正则空间中仿紧性的四个等价条件]]与[[50 仿紧 Hausdorff 空间的正规性|仿紧 Hausdorff 空间的正规性]]，存在其局部有限闭加细 $\mathcal B$。为每个 $B\in\mathcal B$ 择一满足 $B\subseteq p^{-1}(U_i)$ 的下标 $i(B)\in I$，按相同下标归并再映回 $Y$：

$$
E_i := \bigcup_{\substack{B\in\mathcal B \\ i(B)=i}} B \subseteq p^{-1}(U_i), \qquad F_i := p(E_i) \subseteq U_i.
$$

由[[41 局部有限族的闭包与并|局部有限族的闭包与并]]，局部有限闭族 $\mathcal B$ 的任意子族之并均闭；结合 $p$ 为闭映射，对任意子指标集 $J\subseteq I$ 都有

$$
\bigcup_{i\in J} F_i = p\!\left(\bigcup_{i\in J} E_i\right)\quad\text{在 } Y\text{ 中闭}, \qquad \bigcup_{i\in I} F_i = Y.
$$

这一构造对任何带同样良序指标集 $I$ 的 $Y$ 的开覆盖均适用。

**Step 2**　**借良序将闭覆盖拆为可数个离散闭族层。** 先对 $\{U_i\}$ 应用 Step 1 得保并闭覆盖 $\{F_i^1\}$（$F_i^1\subseteq U_i$）。递归定义第 $n+1$ 层：由保并闭性，对每个 $i\in I$，$\bigcup_{j<i} F_j^n$ 闭，故

$$
U_i^{n+1} := U_i \setminus \bigcup_{j<i} F_j^n
$$

是开集。对任意 $x\in Y$，取覆盖它的最小下标 $i_n(x):=\min\{i\in I:x\in F_i^n\}$，则 $x\in F_{i_n(x)}^n\subseteq U_{i_n(x)}$ 且对一切 $j<i_n(x)$ 有 $x\notin F_j^n$，因而 $x\in U_{i_n(x)}^{n+1}$；这表明 $\{U_i^{n+1}\}_{i\in I}$ 仍是 $Y$ 的开覆盖。对其应用 Step 1 得保并闭覆盖 $\{F_i^{n+1}\}$ 满足

$$
F_i^{n+1} \subseteq U_i^{n+1} = U_i \setminus \bigcup_{j<i} F_j^n.
$$

由最小下标定义，对任意 $x\in Y$ 均有 $x\notin\bigcup_{j<i_n(x)} F_j^n$ 且 $F_k^{n+1}\cap F_{i_n(x)}^n=\varnothing$（对 $k>i_n(x)$），因此必有 $i_{n+1}(x)\le i_n(x)$。良序集 $I$ 中不存在无限严格下降链，故存在 $n$ 使 $i_{n+1}(x)=i_n(x)=:i$，从而 $x\in F_i^n\cap F_i^{n+1}$。令

$$
H_i^n := F_i^n \cap F_i^{n+1} \subseteq U_i \qquad(n\in\mathbb N,\ i\in I),
$$

则 $\bigcup_{n\in\mathbb N}\bigcup_{i\in I} H_i^n = Y$。固定 $n$，对任意 $j<i$ 有 $F_i^{n+1}\cap F_j^n=\varnothing$，故 $\{H_i^n\}_{i\in I}$ 两两不相交；进一步，对任意 $x\in Y$，利用保并闭性构造开邻域

$$
N_x := \Bigl(Y\setminus\bigcup_{i:\,x\notin F_i^n} F_i^n\Bigr) \cap \Bigl(Y\setminus\bigcup_{i:\,x\notin F_i^{n+1}} F_i^{n+1}\Bigr) \ni x.
$$

若 $N_x\cap H_k^n\neq\varnothing$，则必有 $x\in F_k^n$ 且 $x\in F_k^{n+1}$，即 $x\in H_k^n$；因 $\{H_i^n\}$ 两两不交，这样的 $k$ 至多有一个。故每层 $\{H_i^n\}_{i\in I}$ 都是 $Y$ 中的离散闭族。

**Step 3**　**先在 $X$ 内将每层闭集扩大为两两不交开邻域。** 固定一层并省略上标 $n$，记 $A_i:=p^{-1}(H_i)$，则 $\{A_i\}_{i\in I}$ 是 $X$ 中的离散闭族（故任意子族之并皆闭）。构造 $X$ 的开覆盖：

$$
\mathcal G := \Bigl\{X\setminus\bigcup_{i\in I} A_i\Bigr\} \cup \Bigl\{p^{-1}(U_i)\setminus\bigcup_{j\neq i} A_j : i\in I\Bigr\}.
$$

因 $X$ 正则且仿紧，存在 $\mathcal G$ 的局部有限开加细 $\mathcal W$，使每个 $W\in\mathcal W$ 的闭包 $\overline W$ 均含于 $\mathcal G$ 的某个成员内。令

$$
W_i := \bigcup\{\,W\in\mathcal W : W\cap A_i\neq\varnothing\,\}.
$$

任何与 $A_i$ 相交的 $W\in\mathcal W$ 既不能含于 $X\setminus\bigcup_k A_k$，也不能含于 $p^{-1}(U_j)\setminus\bigcup_{k\neq j}A_k$（$j\neq i$），因此必有 $\overline W\subseteq p^{-1}(U_i)\setminus\bigcup_{j\neq i}A_j$。再由 $\mathcal W$ 局部有限知 $\overline{W_i}=\bigcup\{\overline W:W\cap A_i\neq\varnothing\}$，于是

$$
A_i \subseteq W_i \subseteq \overline{W_i} \subseteq p^{-1}(U_i)\setminus\bigcup_{j\neq i} A_j,
$$

且族 $\{\overline{W_i}\}_{i\in I}$ 仍局部有限。因此 $\bigcup_{j\neq i}\overline{W_j}$ 闭且避开 $A_i$，定义

$$
O_i := W_i \setminus \bigcup_{j\neq i}\overline{W_j}
$$

即得 $A_i$ 的两两不相交开邻域，满足 $A_i\subseteq O_i\subseteq p^{-1}(U_i)$。

**Step 4**　**用闭映射公式回到 $Y$ 完成 $\sigma$-局部有限开加细。** 对每个 $i\in I$ 定义

$$
V_i := Y\setminus p(X\setminus O_i) = \bigl\{y\in Y : p^{-1}(\{y\})\subseteq O_i\bigr\}.
$$

由 $p$ 为闭满射，各 $V_i$ 是 $Y$ 中两两不相交的开集，且满足 $H_i\subseteq V_i\subseteq U_i$。再证 $Y$ 正规：对 $Y$ 中任意不交闭集 $C_1,C_2$，在正规空间 $X$ 中取不交开集 $G_1\supseteq p^{-1}(C_1),\ G_2\supseteq p^{-1}(C_2)$，则 $Y\setminus p(X\setminus G_1)$ 与 $Y\setminus p(X\setminus G_2)$ 即为 $Y$ 中分离 $C_1,C_2$ 的不交开集。因 $\bigcup_i H_i$ 闭（离散闭族之并）且含于开集 $\bigcup_i V_i$，由 $Y$ 的正规性存在开集 $V$ 满足

$$
\bigcup_{i\in I} H_i \subseteq V \subseteq \overline V \subseteq \bigcup_{i\in I} V_i.
$$

验证开集族 $\{V\cap V_i\}_{i\in I}$ 局部有限：

$$
\begin{cases}
y\notin\overline V \implies \text{开邻域 } Y\setminus\overline V \text{ 不与任何 } V\cap V_i \text{ 相交}, \\[4pt]
y\in\overline V \implies \exists!\,i\in I\text{ 使 } y\in V_i,\ \text{而 } V_i \text{ 至多与 } V\cap V_i \text{ 相交}.
\end{cases}
$$

由于 $H_i\subseteq V\cap V_i\subseteq U_i$，将各层 $n\in\mathbb N$ 所得局部有限开族合并即得 $\{U_i\}$ 的 $\sigma$-局部有限开加细。又 $Y$ 已证正规（从而正则），由[[53 正则空间中仿紧性的四个等价条件|正则空间中仿紧性的四个等价条件]]即知 $Y$ 仿紧。

## 证明的直观思路

**难点。** 把 $Y$ 的开覆盖拉回 $X$ 后，仿紧性可以提供局部有限的开加细；但直接把这些开集映回 $Y$，像集未必是开集，局部有限性也可能因某条纤维过大而被破坏。闭映射真正能保持的性质是「任意一族闭集的并若闭，其像的并也闭」。因此证明先设法保留这一封闭性质，再逐步恢复局部有限性与开集条件。

梳理证明脉络时，可以抓住三个阶段：先构造一个任意子族之并都闭的闭覆盖；再将其拆成可数多层，使每层构成离散闭族（在局部至多碰到该层的一个成员）；最后把每层适度扩大为局部有限的开集族。下文用 $p$ 记原稿中的映射 $f$，良序与极大化均在通常的选择公理下进行。

## 复盘

### 闭映射如何构造开邻域

第四步用到了闭映射的一个常用技巧：若 $p:X\to Y$ 为闭满射，$O\subseteq X$ 为开集，则

$$
V=Y\setminus p(X\setminus O)=\{y\in Y:p^{-1}(\{y\})\subseteq O\}
$$

必为 $Y$ 中的开集。与直接取像 $p(O)$ 相比，$p(O)$ 只要求纤维中至少有一点落在 $O$ 内，而 $V$ 要求整条纤维都落在 $O$ 内，正是这一更强的条件使得闭映射的假设得以发挥作用。

## 应用和例子

若每条纤维紧，除了连续闭像的结论，还能反向传递仿紧性，见[[56 仿紧性的完美原像与紧因子乘积|仿紧性的完美原像与紧因子乘积]]。

---
[[57 正则 Lindelöf 空间的仿紧性|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[59 仿紧性对乘积不封闭的反例|下一页]]
