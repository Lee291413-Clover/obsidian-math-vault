---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 218
出处: 实分析.docx
原稿段: 1052–1054
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

The Jordan Decomposition Theorem:signed measure $\nu=\nu^{+}-\nu^{-}$ , $\nu^{+}\perp\nu^{-}$ (unique and positive)

## 直观理解

若不要求两项互相奇异，把两边同时加上任意一个有限非负测度，差值仍然不变；例如 $\delta_1-\delta_2=2\delta_1-(\delta_1+\delta_2)$，后一种拆法就在点 $1$ 上引入了多余的正负抵消。

## proof

**Step 1**

Hahn分解 $X=P\sqcup N$ for $\nu$ ,def $\nu^{+}(E)=\nu(E\cap P)$ and $\nu^{-}(E)=\nu(E\cap N)$

> [!note]- Remark
> $$
> \nu^+(E)=\nu(E\cap P),\qquad \nu^-(E)=-\nu(E\cap N).
> $$
>
> 原稿在第二式漏写了负号。由于 $\nu$ 在负集 $N$ 上取值非正，取负号后才得到非负测度。这样定义的 $\nu^+$ 与 $\nu^-$ 各自可数可加，分别集中在不交的 $P$ 与 $N$ 上，因而 $\nu^+\perp\nu^-$，且作差恰好还原 $\nu$。

### 唯一性

**Step 1**　**由奇异分割诱导一个 Hahn 分解。** 设另有分解 $\nu=\alpha-\beta$（$\alpha,\beta\ge 0$ 且 $\alpha\perp\beta$），取可测分割 $X=P'\sqcup N'$ 使 $\beta(P')=0$、$\alpha(N')=0$，检验子集符号：

$$
\begin{aligned}
A\subseteq P' &\implies \beta(A)=0 \implies \nu(A)=\alpha(A)-\beta(A)=\alpha(A)\ge 0, \\
B\subseteq N' &\implies \alpha(B)=0 \implies \nu(B)=\alpha(B)-\beta(B)=-\beta(B)\le 0.
\end{aligned}
$$

故 $P'$ 是正集、$N'$ 是负集，$X=P'\sqcup N'$ 也是 $\nu$ 的一个 Hahn 分解。

**Step 2**　**利用 Hahn 分解的唯一性推出 $\alpha=\nu^+$、$\beta=\nu^-$。** 由 Hahn 分解唯一性，$P\triangle P'=N\triangle N'$ 为 $\nu$-零集，故对任意可测集 $E$ 有 $\nu(E\cap P')=\nu(E\cap P)$、$\nu(E\cap N')=\nu(E\cap N)$；结合 $\alpha(N')=0$ 与 $\beta(P')=0$ 逐项改写：

$$
\begin{aligned}
\alpha(E) &= \alpha(E\cap P')+\alpha(E\cap N') = \alpha(E\cap P') = \nu(E\cap P') = \nu(E\cap P) = \nu^+(E), \\
\beta(E) &= \beta(E\cap P')+\beta(E\cap N') = \beta(E\cap N') = -\nu(E\cap N') = -\nu(E\cap N) = \nu^-(E).
\end{aligned}
$$

从而 $\alpha=\nu^+$ 且 $\beta=\nu^-$，Jordan 分解唯一。

## 证明的直观思路

[[05 Hahn 分解定理|Hahn 分解定理]]已经把空间拆成了正集 $P$ 与负集 $N$。将 $\nu$ 分别限制在这两块上，并把负集上的符号翻正，就自然得到两份互不重叠、彼此奇异的非负测度。

## 复盘

Hahn 分解确定正负区域，Jordan 分解确定正负测度。分界上的零集可以有不同归属，却不影响任意可测集上的积分值。这就是分割只在零集意义下唯一、两部分测度却逐集唯一的原因。

## 补充

### 推论

对每个可测集 $E$，都有 $\nu^+(E)=\sup\{\nu(A): A\subseteq E\text{ 可测}\}$：事实上，对任意可测 $A\subseteq E$ 均有 $\nu(A)=\nu^+(A)-\nu^-(A)\le\nu^+(E)$，而取 $A=E\cap P$ 时恰取等号。由此立得，对任意非负测度分解 $\nu=\alpha-\beta$（即使不要求 $\alpha\perp\beta$），都有 $\nu(A)=\alpha(A)-\beta(A)\le\alpha(E)$，取上确界即得 $\nu^+\le\alpha$，同理 $\nu^-\le\beta$。这说明 Jordan 分解是所有正负测度拆法中“最小”的一种，恰好剔除了所有可互相抵消的部分。

## 其它视角

### 正负部分的最小性

若不要求两部分互相奇异，写成两个正测度之差有许多办法。例如同加一个有限正测度 $\rho$，仍有 $\nu=(\nu^++\rho)-(\nu^-+\rho)$。那么 Jordan 分解在所有写法里有什么特殊之处？

设 $\nu$ 是有限符号测度，$P,N$ 为 Hahn 分解中的正集和负集。对任意可测集 $E$ 及可测的 $A\subseteq E$，
$$
\nu(A)\le \nu(A\cap P)\le\nu(E\cap P)=\nu^+(E).
$$
取 $A=E\cap P$ 就能达到上界。对 $-\nu$ 同理，所以
$$
\nu^+(E)=\sup_{A\subseteq E}\nu(A),\qquad
\nu^-(E)=-\inf_{A\subseteq E}\nu(A),
$$
其中只考虑可测子集。若另有 $\nu=\alpha-\beta$，$\alpha,\beta$ 是有限正测度，则 $\nu(A)\le\alpha(E)$，$-\nu(A)\le\beta(E)$。因此 $\alpha\ge\nu^+$，$\beta\ge\nu^-$，并且
$$
\alpha-\nu^+=\beta-\nu^-\ge0.
$$
任何另一种分解，正负两边多出的恰是同一份测度。相互奇异的要求正好排除了这部分可以同时消去的质量。

---
[[06 测度的相互奇异性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[08 Jordan 分解与全变差|下一页]]
