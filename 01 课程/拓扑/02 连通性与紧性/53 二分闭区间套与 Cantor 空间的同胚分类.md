---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 118
---

## proposition

从有限个非空互不相交的闭有界区间出发，每级每段中恰留两段互不相交的非空闭区间。若各级最大直径趋于零，则极限集与二点离散空间的可数积 $\{0,1\}^{\mathbb N}$ 同胚，因而与[[16 三分 Cantor 集|三分 Cantor 集]]同胚。假定初始段数 $m\ge1$。

## 证明

**Step 1**

先设 $m=1$，左、右分别记作 $0,1$。对 $s\in\{0,1\}^{\mathbb N}$，由[[52 闭区间紧致性推序完备性|闭区间套与序完备性]]，
$$
\{\Phi(s)\}=\bigcap_{n\ge1}I_{s_1\ldots s_n}.
$$
异支在首个分歧处已分离，每个极限点又唯一确定各级所属区间，故 $\Phi$ 双射。

**Step 2**

同一长度 $n$ 的前缀内，像的直径至多为第 $n$ 级最大直径，故 $\Phi$ 连续。定义域由[[48 Tychonoff 乘积定理|乘积紧性]]为紧，值域 Hausdorff，由[[38 紧致 Hausdorff 空间连续双射的同胚性|紧空间的连续双射判据]]得同胚。

**Step 3**

令 $\Sigma=\{0,1\}^{\mathbb N}$，用 $[s]$ 表示具有前缀 $s$ 的柱集。从 $[\varnothing]=\Sigma$ 起，每次将一个柱集分成两个，
$$
[s]=[s0]\sqcup[s1],\qquad [s]\longrightarrow\Sigma,\quad s\alpha\longmapsto\alpha .
$$
删去前缀及其逆都将基本柱集对应到基本柱集，故为同胚。分裂 $m-1$ 次得 $\Sigma=\bigsqcup_{j=1}^m[s_j]$。记 $\Phi_j$ 为第 $j$ 个初始区间按前两步所得的同胚，则
$$
s_j\alpha\longmapsto\Phi_j(\alpha)\qquad(1\le j\le m)
$$
在各开闭片上连续且为双射，由紧性即为同胚。

> [!note]- Remark
> $m$ 不必是二的幂。例如 $m=3$ 时取 $[0],[10],[11]$，前缀长度可以不同。若坚持所有前缀等长，便只能得到 $2^k$ 个柱集。

## 证明的直观思路

逐点比较两种删段法很难匹配不同的空隙长度。沿每一层只记选了左边还是右边，直径趋零保证一串选择能确定一点，而连续性只需固定有限次选择。

## 复盘

有限前缀就能分开两条不同序列，所以极限集完全不连通。改变任意远的一位仍可得到另一点，所以没有孤立点。三分法的特殊性只在坐标公式 $\Phi(s)=\sum_{n\ge1}2s_n3^{-n}$。

## 其它视角

记 $C=\{0,1\}^{\mathbb N}$。把奇数位和偶数位分开，
$$
C\longrightarrow C\times C,\qquad
(s_1,s_2,\ldots)\longmapsto
\bigl((s_1,s_3,\ldots),(s_2,s_4,\ldots)\bigr).
$$
逆映射只需逐位交错。两边任意有限个位的条件都只涉及对方有限个位，故这是同胚。

若再把两列分别当作二进制小数，就有连续满射 $C\to[0,1]^2$，但 $0.0111\ldots=0.1000\ldots$ 破坏了单射性。[[19 Cantor 集编码与 Peano 空间填充曲线|Cantor 集编码与 Peano 空间填充曲线]]正是先得到这个满射，再把它从三分 Cantor 集延拓到整个区间。

## 可提炼出的技术和思想

[[二分闭集套与 Cantor 空间编码|二分闭集套]]中，直径趋零决定一串选择只能指向一个点，子段不交则决定一个点只能有一串选择。若改成闭区间二等分，公共端点会让第二件事失败，第一件事仍然成立。

## 应用和例子

### 受前缀约束的十进制完全集

设 $0<\lambda<9$。对 $x\in[0,1)$ 取不以无穷多个连续的 $9$ 结尾的十进展开 $0.a_1a_2\ldots$。则
$$
K_\lambda=\left\{x:\sum_{j=1}^n a_j\le\lambda n\ \text{对所有 } n\ge1\right\}
$$
紧、无孤立点且无处稠密。

**Step 1**

设 $\Sigma=\{0,\ldots,9\}^{\mathbb N}$，记 $S_n(a)=\sum_{j=1}^na_j$。各 $S_n$ 只依赖有限个坐标，故
$$
D=\bigcap_{n\ge1}\{a\in\Sigma:S_n(a)\le\lambda n\}
$$
在紧空间 $\Sigma$ 中闭。令 $\pi(a)=\sum_{j\ge1}a_j10^{-j}$，则
$$
a|_n=b|_n\ \Longrightarrow\ 
|\pi(a)-\pi(b)|\le9\sum_{j>n}10^{-j}=10^{-n}.
$$
故 $\pi$ 连续。若尾部恒为 $9$，则 $S_n/n\to9>\lambda$，所以 $D$ 中不含这样的序列。编码唯一，$K_\lambda=\pi(D)$ 紧。

**Step 2**

给定 $x\in K_\lambda$，固定它的前缀 $a_1,\ldots,a_n$，取 $m>n$ 使 $\lambda m\ge S_n+1$。续以全零，或只让第 $m$ 位为一，两种延续均满足
$$
S_k=S_n\le\lambda k\quad(n<k<m),\qquad
S_k\le S_n+1\le\lambda k\quad(k\ge m).
$$
两编码相差 $10^{-m}>0$，又都与 $x$ 相差至多 $10^{-n}$。令 $n\to\infty$，可知没有孤立点。

**Step 3**

任一 $(0,1)$ 中非退化区间的内部都含某个十进制基本区间。固定其长度为 $n$ 的前缀，追加 $k$ 个 $9$ 再续零。因
$$
S_{n+k}-\lambda(n+k)=S_n-\lambda n+(9-\lambda)k>0
\qquad\left(k>\frac{\lambda n-S_n}{9-\lambda}\right),
$$
所得点不属于 $K_\lambda$。故 $K_\lambda$ 内部为空，由闭性知它无处稠密。

> [!note]- Remark
> 端点 $\lambda=0$ 时，全部数字只能为零，$K_0=\{0\}$。若 $\lambda=9$，则约束消失，所得 $[0,1)$ 不再紧。

---
[[52 闭区间紧致性推序完备性|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[54 极限点紧致性|下一页]]
