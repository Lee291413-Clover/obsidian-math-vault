---
tags:
- math
- 概率论
- 类型/命题
- 细讲
顺序: 53
出处: 概率论.docx
原稿段: 188–190
原稿链接: "[概率论.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%A6%82%E7%8E%87%E8%AE%BA.docx)"
---

## 命题

a.e.收敛不可度量化,但可以通过测度描述它的Cauchy准则

这里的不可度量性指一般概率空间中不能总找到一种距离，把几乎必然收敛恰好刻画成距离收敛。事实上在 $(0,1)$ 的 Lebesgue 概率空间上，甚至没有任何拓扑能使所有序列的收敛恰好等于几乎必然收敛。

## proof

**Step 1**　验证任意拓扑空间的序列收敛都满足子列判据。设 $(x_n)$ 不收敛于 $x$，则存在 $x$ 的邻域 $U$ 及严格递增下标列 $(n_k)$ 使 $x_{n_k}\notin U$ 对一切 $k$ 成立；于是该子列 $(x_{n_k})$ 的任何进一步子列都不可能收敛于 $x$。取逆否命题即得：

$$
\bigl(\forall \text{子列 }(x_{n_k}),\ \exists \text{子子列 }x_{n_{k_j}}\to x\bigr) \implies x_n \to x.
$$

**Step 2**　构造反例排除几乎必然收敛的可拓扑化（从而排除可度量化）。在 $(0,1)$ 上取[[01 依概率收敛与误差事件|依概率收敛与误差事件]]中分轮排列的二进小区间示性函数列 $(X_n)$，则它满足：

$$
\begin{cases}
X_n \xrightarrow{P} 0 \implies \text{每条子列都能抽出几乎必然收敛于 }0\text{ 的子子列}, \\
\forall \omega\in(0,1),\ \limsup_{n\to\infty} X_n(\omega) = 1 \neq 0 = \liminf_{n\to\infty} X_n(\omega).
\end{cases}
$$

可见 $(X_n)$ 处处不收敛，却满足 Step 1 的子列条件，故不存在任何拓扑能使序列收敛恰好等价于几乎必然收敛。

**Step 3**　建立几乎必然收敛的测度型 Cauchy 判据。设 $X_n$ 取值于完备可分度量空间 $(S,d)$，定义尾部直径 $D_N:=\sup_{m,n\ge N}d(X_m,X_n)$（作为可数个可测函数的上确界，$D_N$ 可测，且随 $N$ 单调递减）。以下证明 $(X_n)$ 几乎必然收敛当且仅当：

$$
\forall k\ge 1,\qquad \lim_{N\to\infty} P\bigl(D_N > 1/k\bigr) = 0.
$$

因 $S$ 完备，$(X_n(\omega))$ 收敛当且仅当它是 Cauchy 列，即 $\lim_{N\to\infty}D_N(\omega)=0$。将该事件改写为可数交并，并利用事件列 $\{D_N>1/k\}$ 随 $N$ 单调递减与概率测度的上连续性：

$$
\begin{aligned}
\Bigl\{\lim_{N\to\infty} D_N > 0\Bigr\} &= \bigcup_{k=1}^\infty \bigcap_{N=1}^\infty \bigl\{D_N > 1/k\bigr\}, \\
P\!\left(\bigcap_{N=1}^\infty \bigl\{D_N > 1/k\bigr\}\right) &= \lim_{N\to\infty} P\bigl(D_N > 1/k\bigr).
\end{aligned}
$$

由此立得双向等价：

$$
P\!\left(\lim_{N\to\infty} D_N = 0\right) = 1 \iff \forall k\ge 1,\ P\!\left(\bigcap_{N=1}^\infty \bigl\{D_N > 1/k\bigr\}\right) = 0 \iff \forall k\ge 1,\ \lim_{N\to\infty} P\bigl(D_N > 1/k\bigr) = 0.
$$

充分性中，去掉零测例外集 $\{\lim_{N\to\infty}D_N>0\}$ 后，其余样本点上由 $S$ 的完备性存在逐点极限，最后在例外集上赋一常值即得可测极限。

## 证明的直观思路

任何拓扑诱导的序列收敛都必然满足子列判据：“若每条子列都能再抽出收敛于同一点的子列，则整列收敛于该点。”只需构造一列对几乎必然收敛违反该判据的随机变量，即可一举排除可拓扑化（更不用说可度量化）。至于几乎必然收敛的 Cauchy 判据，则把“从某项起任意两项接近”写成尾部直径 $D_N=\sup_{m,n\ge N}d(X_m,X_n)$，再借助概率测度的上连续性转化为测度极限。

## 复盘

依概率 Cauchy 只要求每一对充分靠后的下标 $(m,n)$ 单独对应的超标概率很小；而几乎必然 Cauchy 要求先把所有 $m,n\ge N$ 的超标事件取并，再整体要求该并集的概率趋零。即便单个事件极少发生，无穷多个小事件的并集概率依然可能很大——这正是[[逐项收敛与尾部一致收敛的差距]]反复强调的根本差异。

---
[[07 Lp 拓扑与依概率收敛拓扑的比较|上一页]]　·　[[概率论导读|概率论目录]]
