---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 140
出处: 实分析.docx
原稿段: 783–788
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

Riesz theorem: $f_{n}\mathop{\to}\limits^{\mu}f\Rightarrow\exists f_{n_{k}}\rightrightarrows f$ a.u.

设 $f_n\to f$ 依测度收敛。则可以挑出一条子列 $f_{n_k}$，使它几乎一致收敛到 $f$，因而也几乎处处收敛。此结论不需要 $\mu(X)<\infty$。

## proof

**Step 1**

取强柯西列 $\{f_{n_{k}}\}$ : $\mu(E_{k})=\mu(|f_{n_{k}}-f|\ge\frac{1}{2^{k}})\le\frac{1}{2^{k}}$

> [!note]- Remark
> 在第 $k$ 步，$2^{-k}$ 是固定门槛，由依测度收敛总能挑出满足条件的 $n_k$（并保持严格递增）。由于极限 $f$ 已经给定，直接控制 $f_{n_k}$ 到 $f$ 的距离即可，省去了重新构造极限的步骤。

**Step 2**

$$
\mu(E)=\mu(\bigcup\limits_{k=m}^{\infty} E_{k})\le\sum\limits_{k=m}^{\infty}\mu(E_{k})=\sum\limits_{k=m}^{\infty}\frac{1}{2^{k}}<\varepsilon\to0
$$

> [!note]- Remark
> 测度之和与几何级数之间应为 $\le$。给定 $\varepsilon>0$，取 $m$ 使 $2^{1-m}<\varepsilon$。所选子列不依赖 $\varepsilon$。

**Step 3**

$\forall k\ge m$ , $x\in E^{C}\Rightarrow x\notin E_{k}\Rightarrow|f_{n_{k}}-f|<\frac{1}{2^{k}}<\delta$

choose $K=[\frac{1}{\delta\ln2}]+1$ ,then $\forall k>K$ , $|f_{n_{k}}-f|<\delta$ on $E^{C}$ $\Rightarrow f_{n_{k}}\rightrightarrows f$ on $E^{C}$

> [!note]- Remark
> 给定 $\delta>0$ 后要兼顾 $k\ge m$ 与 $2^{-k}<\delta$。可直接取 $K=\max(m,\lfloor\log_2(1/\delta)\rfloor+1)$，则 $k\ge K$ 都合格。

## 证明的直观思路

即使每个超标集的测度都趋于零，它们的尾并仍可能占满全空间。选择子列的自由恰好能让这些测度从趋零加强为可求和。

记第 $k$ 个选中项的超标集合为 $E_k$。要使保留区域上的每个点从某项起都一致满足误差要求，就必须删去尾并 $\bigcup_{k\ge m}E_k$，其测度至多为尾和 $\sum_{k\ge m}\mu(E_k)$。因此最自然的做法，是一开始就按可求和的节奏挑选子列，使各 $\mu(E_k)$ 之和收敛。

## 复盘

原稿里两处都用了 $2^{-k}$，实际上它们承担的角色不同，可以拆成误差阈值 $1/k$ 与测度上界 $2^{-k}$：前者只需趋于零，后者则必须依赖[[几何级数误差分配法]]来压低尾并的测度。与[[19 Egorov 定理|Egorov 定理]]相比，Egorov 定理保留整个序列，靠有限测度下的上连续性迫使尾并缩小；这里则是通过抽取稀疏子列直接实现尾和收敛，因而不需要总测度有限。

若目标仍是证明整列收敛，可以将本定理与[[子列反证法]]结合，例如[[51 依测度收敛版的控制收敛定理|依测度收敛版的控制收敛定理]]正是采用了这一策略。

## 可提炼出的技术和思想

把抽出的子列记作 $f_{n_k}$。若关注的是整列的积分极限，抽取时应先任取一条子列，再在其中做上述选择。依测度收敛和同一个可积控制函数都能传到子列，于是可用[[子列反证法]]排除所有偏离目标的子列。

---
[[16 几乎一致收敛推依测度收敛|上一页]]　·　[[实分析导读|实分析目录]]　·　[[18 依测度收敛的几乎处处收敛子列|下一页]]
