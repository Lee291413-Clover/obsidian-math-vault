---
tags:
- math
- 概率论
- 类型/定理
- 细讲
顺序: 14
来源: 补充推论与讲解
---

## 命题

设每个 $(S_i,\mathcal S_i)$ 都是标准 Borel 空间。假设对每个有限指标集 $J\subseteq I$，都给定了 $\prod_{i\in J}S_i$ 上的概率测度 $\mu_J$，并满足相容性条件：

$$
J\subseteq K\quad\Longrightarrow\quad(\pi^K_J)_*\mu_K=\mu_J,
$$

则乘积可测空间上存在唯一的概率测度 $\mu$，使其所有有限维边缘分布恰为这些 $\mu_J$。这里所谓标准 Borel 空间，是指与某个 Polish 空间的 Borel 子集可测同构的可测空间，例如实数轴、欧氏空间以及可数离散空间。

## 直观理解

### 相容与独立有什么区别

令所有坐标都取同一个均匀硬币的结果：对任意有限个坐标，测度仅在全 $0$ 与全 $1$ 两点上各放 $1/2$ 的质量。显然，舍去任意若干坐标后得到的边缘分布仍遵循同一规则，故这族有限维分布是相容的；然而任意两个坐标同为 $1$ 的概率是 $1/2$，并非独立情形下的 $1/4$。

## proof

**Step 1**　构造圆柱代数 $\mathcal{C}$ 上的集合函数 $p$ 并归约为递降空交检验。对有限指标集 $J\subseteq I$ 与可测底集 $B\subseteq\prod_{i\in J}S_i$，定义：

$$
p(\pi_J^{-1}B) := \mu_J(B).
$$

若同一圆柱集同时写作 $\pi_J^{-1}B = \pi_{J'}^{-1}B'$，取 $K:=J\cup J'$，由相容条件 $(\pi^K_J)_*\mu_K=\mu_J$ 及 $(\pi^K_{J'})_*\mu_K=\mu_{J'}$ 可将两底集提升到同一有限集 $K$ 上比较：

$$
\mu_J(B) = \mu_K\bigl((\pi^K_J)^{-1}B\bigr) = \mu_K\bigl((\pi^K_{J'})^{-1}B'\bigr) = \mu_{J'}(B').
$$

故 $p$ 良定；同理有限个圆柱集可一并提升至公共有限指标集，从而 $p$ 有限可加。为证 $p$ 是预测度，只需排除反设：存在递降圆柱列 $C_n\downarrow\varnothing$ 使得

$$
p(C_n) \ge \delta > 0 \quad (\forall n\ge 1).
$$

**Step 2**　利用紧内正则性在每个底集内切出紧集，使累积误差不超过 $\delta/2$。将全体 $C_n$ 涉及的坐标排成可数列，可写 $C_n = \pi_{J_n}^{-1}(B_n)$，其中有限指标集 $J_1\subseteq J_2\subseteq\cdots$ 递增。把每个 $S_i$ 视为某 Polish 空间的 Borel 子集，由有限 Borel 测度在有限乘积 $\prod_{i\in J_n}S_i$ 上的紧内正则性，对每个 $n$ 选取紧集 $K_n\subseteq B_n$ 满足：

$$
\mu_{J_n}(B_n\setminus K_n) < \frac{\delta}{2^{n+1}}.
$$

记紧底圆柱集 $D_n := \pi_{J_n}^{-1}(K_n)\subseteq C_n$。由于 $C_n\subseteq C_j$（$1\le j\le n$），有包含关系 $C_n\setminus \bigcap_{j=1}^n D_j \subseteq \bigcup_{j=1}^n (C_j\setminus D_j)$，从而由有限次可加性得：

$$
\begin{aligned}
p\!\left(\bigcap_{j=1}^n D_j\right) &\ge p(C_n) - \sum_{j=1}^n p(C_j\setminus D_j) \\
&= p(C_n) - \sum_{j=1}^n \mu_{J_j}(B_j\setminus K_j) \\
&\ge \delta - \sum_{j=1}^n \frac{\delta}{2^{j+1}} > \frac{\delta}{2} > 0.
\end{aligned}
$$

特别地，对任意 $n\ge 1$ 均有 $\bigcap_{j=1}^n D_j \neq \varnothing$。

**Step 3**　在紧乘积空间中应用有限交性质导出矛盾。记所有涉及坐标之并 $I_0:=\bigcup_{n\ge 1}J_n$；对每个 $i\in I_0$，取它首次出现的 $J_{n(i)}$，令 $L_i := \pi^{J_{n(i)}}_{\{i\}}(K_{n(i)})\subseteq S_i$ 为该紧集在第 $i$ 坐标上的连续像，则每个 $L_i$ 紧致，由 Tychonoff 定理知乘积空间 $L := \prod_{i\in I_0} L_i$ 紧致。对每个 $n$ 令

$$
F_n := \{x\in L : \pi_{J_n}(x)\in K_n\} = L \cap \pi_{J_n}^{-1}(K_n).
$$

每个 $F_n$ 都是 $L$ 中的闭集；由 Step 2 知对任意 $n$ 存在满足前 $n$ 个约束 $\pi_{J_j}(x)\in K_j$（$1\le j\le n$）的点（其已出现坐标自然落在对应 $L_i$ 内，其余尚未出现的坐标可在相应非空 $L_i$ 中任取），因此 $\bigcap_{j=1}^n F_j \neq \varnothing$。由[[00 紧性与有限交性质|紧性与有限交性质]]可得：

$$
\bigcap_{n=1}^\infty F_n \neq \varnothing \implies \exists x\in L,\ \forall n\ge 1,\ \pi_{J_n}(x)\in K_n\subseteq B_n \implies x\in \bigcap_{n=1}^\infty C_n.
$$

这与 $C_n\downarrow\varnothing$ 矛盾，故 $p$ 是圆柱代数上的预测度。最后由[[34 预测度的扩张与唯一性|预测度的扩张与唯一性]]即得乘积 $\sigma$ 代数上唯一的概率测度 $\mu$。

## 证明的直观思路

相容性先保证圆柱代数上的赋值良定且有限可加。要证明可数可加（即排除递降空交圆柱列有正下界），关键在于利用紧内正则性将每个圆柱的有限维底集从内部替换为紧集，同时使总概率损失可求和且任意小。于是，若原递降列的概率始终有正下界，所有有限批紧集约束的交便依然非空，最后借乘积空间的紧性就能找到同时满足全部约束的点，从而导出矛盾。

## 复盘

有限维相容性确保从不同坐标表示计算同一柱集时结果一致。把这一赋值延拓到整个乘积 $\sigma$ 代数，需要额外的极限论证。标准 Borel 假设的作用集中在存在性，唯一性只依赖生成族。

## 注意

### 证明中用到的额外条件

Step 2 依赖 Polish 空间上有限 Borel 测度的紧内正则性：

$$
\mu(B) = \sup\bigl\{\mu(K) : K\subseteq B,\ K \text{ 紧致}\bigr\}.
$$

当 $S_i=\mathbb{R}$ 时，这即欧氏空间上经典的 Borel 测度紧内正则性；对一般标准 Borel 空间 $(S_i,\mathcal{S}_i)$，先借可测同构 $\varphi_i: S_i\to E_i\subseteq P_i$（$P_i$ 为 Polish 空间，$E_i\in\mathcal{B}(P_i)$）令 $\Phi_{J_n}:=\prod_{i\in J_n}\varphi_i$，将测度推前至 Polish 乘积空间内取紧集再拉回：

$$
\widetilde{K}_n \subseteq \Phi_{J_n}(B_n)\text{ 紧致}, \qquad \bigl((\Phi_{J_n})_*\mu_{J_n}\bigr)\bigl(\Phi_{J_n}(B_n)\setminus \widetilde{K}_n\bigr) < \frac{\delta}{2^{n+1}},
$$

$$
K_n := \Phi_{J_n}^{-1}(\widetilde{K}_n) \subseteq B_n \implies \mu_{J_n}(B_n\setminus K_n) < \frac{\delta}{2^{n+1}}.
$$

作为对比，[[13 无穷乘积与相容的有限维分布|独立乘积]]另有逐个选取正截面的证明，不需要对因子空间施加任何拓扑假设。

---
[[13 无穷乘积与相容的有限维分布|上一页]]　·　[[概率论导读|概率论目录]]　·　[[15 逐步生成与概率核|下一页]]
