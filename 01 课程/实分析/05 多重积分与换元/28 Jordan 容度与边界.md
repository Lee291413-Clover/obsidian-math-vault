---
tags:
- math
- 实分析
- 类型/判别
- 细讲
顺序: 193
出处: 实分析.docx
原稿段: 972–975
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Remark:** Lebesgue measure逼近方式:内部用紧集,外部用开集逼近 $E$ ,(正则性)

再用cubes的有限并来逼近紧集和开集

Jordan content逼近方式:直接用cubes的有限并逼近E

## 直观理解

### 由原稿比较得到的判据

有界集 $E\subset\mathbb R^n$ 的内外容度之差恰为边界的 Lebesgue 测度。因而 $E$ Jordan 可测当且仅当 $m(\partial E)=0$。

原稿对比了两种逼近策略：Lebesgue 正则性先在内部取紧集、外部取开集，再用有限个方块逼近这两类集合；Jordan 容度则直接以有限个方块从内外夹住原集合。两种策略的差异最集中地体现在边界上。

## proof

### 有界集合的判据

**Step 1**　**建立极限网格集与内部、闭包之间的包含链。** 设 $\mathcal Q_k$ 为第 $k$ 级二进立方体族，记各级内、外网格的极限集及全部网格边界之并：

$$
L:=\bigcup_{k=1}^{\infty} L_k(E),\qquad
U:=\bigcap_{k=1}^{\infty} U_k(E),\qquad
D:=\bigcup_{k=1}^{\infty}\bigcup_{Q\in\mathcal Q_k}\partial Q,
$$

其中 $D$ 是可数个 $(n-1)$ 维超平面之并，故 $m(D)=0$。由 $E^\circ\subseteq E\subseteq\overline E$（$E^\circ$ 开、$\overline E$ 紧）及[[26 开集的内网格与紧集的外网格|开集的内网格与紧集的外网格]]立得包含链：

$$
E^\circ=\bigcup_{k=1}^{\infty} L_k(E^\circ)\subseteq L\subseteq E\subseteq U\subseteq \bigcap_{k=1}^{\infty} U_k(\overline E)=\overline E.
$$

**Step 2**　**剔除零测网格边界 $D$ 后，证明 $L\setminus D=E^\circ\setminus D$ 且 $U\setminus D=\overline E\setminus D$。** 对任意 $x\notin D$，每级均有唯一立方体 $Q_k(x)\in\mathcal Q_k$ 使 $x\in Q_k(x)^\circ$，逐向推出：

$$
\begin{aligned}
x\in L\setminus D &\implies \exists\,k:\ x\in Q_k(x)^\circ\subseteq Q_k(x)\subseteq E \implies x\in E^\circ, \\
x\in \overline E\setminus D &\implies \forall\,k:\ Q_k(x)^\circ\cap E\ne\varnothing \implies \forall\,k:\ x\in Q_k(x)\subseteq U_k(E) \implies x\in U.
\end{aligned}
$$

**Step 3**　**取极限求内外容度之差。** 因 $E$ 有界故 $m(U_1(E))<\infty$，由测度的上下连续性与 $m(D)=0$ 得：

$$
\begin{aligned}
\underline\kappa(E) &= \lim_{k\to\infty} m\bigl(L_k(E)\bigr) = m(L) = m(E^\circ), \\
\overline\kappa(E) &= \lim_{k\to\infty} m\bigl(U_k(E)\bigr) = m(U) = m(\overline E), \\
\overline\kappa(E)-\underline\kappa(E) &= m(\overline E)-m(E^\circ) = m(\overline E\setminus E^\circ) = m(\partial E).
\end{aligned}
$$

从而 $E$ Jordan 可测（即 $\overline\kappa(E)=\underline\kappa(E)$）当且仅当 $m(\partial E)=0$。例如取 $E=\mathbb Q\cap[0,1]$，其 Lebesgue 测度为零，但边界是整个 $[0,1]$，内外容度分别为 $0$ 与 $1$。这一判据也可以通过对指示函数应用[[58 Riemann 可积的 Lebesgue 判据|Riemann 可积的 Lebesgue 判据]]得到。

## 证明的直观思路

当网格足够细时，内点总会被内网格覆盖，闭包之外的点总会被外网格排除。由于部分点可能恰好位于格线上，先将各级网格的全部边界一并剔除——它们只是可数个零测超平面的并，不影响测度。

## 复盘

同一套网格从内外逼近时，无法消除的差别只发生在边界附近。对有界集，内外容度之差等于 $m(\partial E)$。例如 $[0,1]\cap\mathbb Q$ 本身长度为零，边界却是整个 $[0,1]$，所以它不 Jordan 可测。

## 可提炼出的技术和思想

### 怎样选逼近方法

若只用 $\mathbf1_E$ 计算 Lebesgue 积分，矩形逼近仅要求对称差的测度小；而 Jordan 内外逼近要求在每一点处都维持上下界约束。前者允许在稠密零测集上改变全部点值，后者则会因此破坏可测性或可积性。

---
[[27 Whitney 立方体分解|上一页]]　·　[[实分析导读|实分析目录]]　·　[[29 Brunn–Minkowski 不等式|下一页]]
