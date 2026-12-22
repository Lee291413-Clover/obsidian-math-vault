---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
aliases:
  - Dynkin 类定理
  - π–λ 定理
顺序: 22
---

## theorem

设 $X$ 是一个集合，$\mathcal C,\mathcal D\subseteq\mathcal P(X)$。

- 若 $A,B\in\mathcal C$ 时总有 $A\cap B\in\mathcal C$，就称 $\mathcal C$ 为 **$\pi$ 系**。例如实直线上的左射线 $(-\infty,t]$ 构成一个 $\pi$ 系，因为 $(-\infty,s]\cap(-\infty,t]=(-\infty,\min\{s,t\}]$。
- 若 $X\in\mathcal D$，且 $\mathcal D$ 对取补和可数不交并封闭，就称 $\mathcal D$ 为 **$\lambda$ 系**，也称 **Dynkin 类**。例如两个概率测度取值相同的全体可测集就构成一个 $\lambda$ 系。

**Dynkin 的 $\pi$–$\lambda$ 定理**　若 $\mathcal C$ 是 $\pi$ 系，$\mathcal D$ 是 $\lambda$ 系，则

$$
\mathcal C\subseteq\mathcal D
\quad\Longrightarrow\quad
\sigma(\mathcal C)\subseteq\mathcal D.
$$

换言之，包含 $\mathcal C$ 的最小 $\lambda$ 系恰为 $\sigma(\mathcal C)$。

## 直观理解

两个概率测度 $\mu,\nu$ 在 $A,B$ 上分别相等，能否断定它们在 $A\cup B$ 上也相等？若 $A,B$ 不交，当然可以。若有重叠，问题就出在

$$
\mu(A\cup B)-\nu(A\cup B)
=-\bigl(\mu(A\cap B)-\nu(A\cap B)\bigr).
$$

知道两个集合各有多大，未必知道它们重叠了多少。定理说，如果最初选定的集合族对交封闭，那么从它出发，仅用取补与可数不交并这两种运算，就足以生成整个 $\sigma$ 代数。

## 证明

**Step 1**　取最小的 $\lambda$ 系

$$
\mathcal L=\bigcap_{\substack{\mathcal H\supseteq\mathcal C\\
\mathcal H\text{ 为 }\lambda\text{ 系}}}\mathcal H,
\qquad
\mathcal C\subseteq\mathcal L\subseteq\mathcal D\cap\sigma(\mathcal C).
$$

各项对取补、不交可数并封闭，故交集亦然。特别地，

$$
E,F\in\mathcal L,\ E\subseteq F
\ \Longrightarrow\ F\setminus E=(F^c\sqcup E)^c\in\mathcal L.
$$

**Step 2**　固定 $A\in\mathcal L$，令 $\mathcal L_A=\{B\in\mathcal L:A\cap B\in\mathcal L\}$。对 $B,B_n\in\mathcal L_A$，其中各 $B_n$ 两两不交，有

$$
\begin{aligned}
A\cap X&=A\in\mathcal L,\\
A\cap B^c&=A\setminus(A\cap B)\in\mathcal L,\\
A\cap\bigsqcup_n B_n&=\bigsqcup_n(A\cap B_n)\in\mathcal L.
\end{aligned}
$$

故 $\mathcal L_A$ 为 $\lambda$ 系。

> [!note]- Remark
> $A\cap B^c$ 是 $A\cap B$ 在 $A$ 中的相对补。若直接写成 $(A\cap B)^c$，就多出了整个 $A^c$。第一步的作差公式恰好适用于这里。

**Step 3**　由 $\mathcal C$ 对交封闭和 $\mathcal L$ 的最小性，

$$
\begin{aligned}
A\in\mathcal C
&\ \Longrightarrow\ \mathcal C\subseteq\mathcal L_A
\ \Longrightarrow\ \mathcal L_A=\mathcal L,\\
B\in\mathcal L
&\ \Longrightarrow\ (\forall A\in\mathcal C)\ B\cap A\in\mathcal L\\
&\ \Longrightarrow\ \mathcal C\subseteq\mathcal L_B
\ \Longrightarrow\ \mathcal L_B=\mathcal L.
\end{aligned}
$$

> [!note]- Remark
> 第一次固定的集合必须来自 $\mathcal C$，因为起初只知道两个生成元的交仍在其中。第二次能固定任意 $B\in\mathcal L$，正是因为第一次已经允许另一个变量遍历 $\mathcal L$。

**Step 4**　由有限交与取补，$\mathcal L$ 对有限并封闭。任取 $E_n\in\mathcal L$，

$$
\begin{aligned}
\bigcup_{n\ge1}E_n
&=E_1\sqcup\bigsqcup_{n\ge2}
\left(E_n\cap\left(\bigcup_{k<n}E_k\right)^c\right)\in\mathcal L.
\end{aligned}
$$

故 $\mathcal L$ 为 $\sigma$ 代数，$\sigma(\mathcal C)=\mathcal L\subseteq\mathcal D$。$\square$

## 证明的直观思路

直接去证 $\mathcal D$ 对交封闭，会遇到一个比原命题更强、甚至可能是错的要求。$\mathcal D$ 里也许还有许多与生成族无关的集合，我们只需考虑从 $\mathcal C$ 出发生成的最小 $\lambda$ 系 $\mathcal L$。

即使这样，若一开始就任取 $A,B\in\mathcal L$，仍然无从判断 $A\cap B$。唯一知道能取交的地方是 $\mathcal C$ 内部。于是先让 $A$ 留在 $\mathcal C$ 中，问另一个集合 $B$ 可以变化到什么范围。只要这个范围是包含 $\mathcal C$ 的 $\lambda$ 系，它就包含整个 $\mathcal L$。此时再固定已经能任取的 $B$，原来的问题便可对 $A$ 重做一次。

## 复盘

最小性在证明中用了两次。每次只放宽一个变量的范围，第二次所需的起点恰好是第一次的结论。

$$
\mathcal C\times\mathcal C
\ \longrightarrow\ \mathcal C\times\mathcal L
\ \longrightarrow\ \mathcal L\times\mathcal L.
$$

这也是[[生成族扩张法]]用在两个变量上的一种方式。遇到只在简单对象之间验证过的关系，可以先问，固定其中一个对象后，另一个对象的哪些运算会保持这个关系？

## 其它视角

### 有限维分布为什么能确定过程的分布

设 $X=(X_t)_{t\in T}$ 和 $Y=(Y_t)_{t\in T}$ 是两个实值随机过程，指标集 $T$ 可以不可数。只知道它们在每个单独时刻同分布，还看不出两个时刻之间的关系。例如 $Z$ 等概率取 $\pm1$，$(Z,Z)$ 与 $(Z,-Z)$ 的两个边缘分布完全相同，坐标相等的概率却分别为 $1$ 和 $0$。

现在假定任取有限多个时刻，两组观测的**联合分布**都相同。把一次这样的观测写成柱集
$$
C=\{x\in\mathbb R^T:(x_{t_1},\ldots,x_{t_k})\in B\},
\qquad B\in\mathcal B(\mathbb R^k).
$$
两个柱集的交只须同时观察两组时刻，仍是柱集。过程的两个分布是概率测度，在这个 $\pi$ 系上一致，因此在整个[[13 乘积 σ 代数的坐标生成族|乘积 σ 代数]]上一致。这里解决的是唯一性。若手里只有一族有限维分布，构造过程还须处理[[13 无穷乘积与相容的有限维分布|相容性与存在性]]。

## 可提炼出的技术和思想

用生成族判断两个测度是否相同时，先试着把“测度相等”写成对补集封闭的条件。若这一步出现 $\infty-\infty$，就改为比较
$$
E\longmapsto\mu(E\cap C_n),\qquad E\longmapsto\nu(E\cap C_n).
$$
[[局部化与穷竭]]在这里还要与交封闭性配合。选 $C_n$ 时除了两边测度有限，还要让每个生成元与 $C_n$ 的交仍能比较。随意选取的有限测度集未必满足后一条。

## 应用和例子

### 有限测度的唯一性

设 $\mathcal M=\sigma(\mathcal C)$，$\mu,\nu$ 是其上的有限测度，且 $\mu(X)=\nu(X)$。若二者在 $\pi$ 系 $\mathcal C$ 上相等，令

$$
\mathcal D=\{E\in\mathcal M:\mu(E)=\nu(E)\}.
$$

总量相等意味着 $X\in\mathcal D$。对 $E\in\mathcal D$，由有限性可以作减法，

$$
\mu(E^c)=\mu(X)-\mu(E)=\nu(X)-\nu(E)=\nu(E^c).
$$

可数可加性又保证 $\mathcal D$ 对可数不交并封闭。由定理，$\mathcal M\subseteq\mathcal D$，故 $\mu=\nu$。

### 只在生成族上相等，为什么还不够

在 $X=\{1,2,3,4\}$ 上，令 $\mu$ 把质量平分给 $1,4$，$\nu$ 把质量平分给 $2,3$。取 $A=\{1,2\}$，$B=\{1,3\}$。$A\cap B,A\cap B^c,A^c\cap B,A^c\cap B^c$ 恰为四个单点集，故 $\sigma(\{A,B\})=\mathcal P(X)$。然而

$$
\begin{aligned}
\mu(A)=\nu(A)&=\mu(B)=\nu(B)=\tfrac12,\\
\mu(A\cap B)&=\tfrac12,\qquad \nu(A\cap B)=0.
\end{aligned}
$$

这里 $\{A,B\}$ 缺少的恰是交集 $\{1\}$。这个例子也说明，两个概率测度取值相同的集合全体虽构成 $\lambda$ 系，却未必构成 $\sigma$ 代数。

### 总测度无穷时，在哪些集合上作截断

在 $\mathbb Z$ 上令 $\mu$ 为计数测度，$\nu=2\mu$。左射线 $C_n=\{k\in\mathbb Z:k\le n\}$（$n\in\mathbb Z$）构成 $\pi$ 系，且 $C_n\setminus C_{n-1}=\{n\}$，故它们生成所有子集。两个测度都 $\sigma$ 有限，却有

$$
\mu(C_n)=\nu(C_n)=\infty,\qquad
\mu(\{n\})=1\ne 2=\nu(\{n\}).
$$

回到一般情形。设 $\mu,\nu$ 在生成 $\mathcal M$ 的 $\pi$ 系 $\mathcal C$ 上相等。若能从 $\mathcal C$ 中选出 $F_n\uparrow X$，且 $\mu(F_n)=\nu(F_n)<\infty$，仍能证明 $\mu=\nu$。对每个 $n$ 定义

$$
\mu_n(E)=\mu(E\cap F_n),\qquad
\nu_n(E)=\nu(E\cap F_n).
$$

当 $E\in\mathcal C$ 时，$E\cap F_n$ 仍在 $\mathcal C$ 中，因而 $\mu_n,\nu_n$ 在 $\mathcal C$ 上相等。由有限情形知 $\mu_n=\nu_n$。再用[[19 测度的上下连续性与集合极限|测度的下连续性]]，对每个 $E\in\sigma(\mathcal C)$ 都有

$$
\mu(E)=\lim_{n\to\infty}\mu_n(E)
=\lim_{n\to\infty}\nu_n(E)=\nu(E).
$$

截断集取自生成族，才可以直接用已知的等式比较截断后的两个测度。

---
[[21 有限可加性与对称差|上一页]]　·　[[实分析导读|实分析目录]]　·　[[23 集合列的上极限与下极限|下一页]]
