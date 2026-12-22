---
tags:
- math
- 实分析
- 类型/定义
- 细讲
顺序: 250
出处: 实分析.docx
原稿段: 1168–1172
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## definition

Complex measure and NBV functions

**Definition:** Borel measure $\nu$ is regular

(i) $\nu(K)<\infty$ , $K$ is compact (ii) $\nu(E)=\inf\{\nu(U):E\subset Uopen\}$

signed/complex measure is regular:= $|\nu|$ is regular

原稿在这一节把正则性写为两条：正 Borel 测度 $\nu$ 在每个紧集上有限，且对任意 Borel 集 $E$ 满足

$$
\nu(E)=\inf\{\nu(U):E\subset U,\ U\text{ 开}\}.
$$

例如对 Dirac 测度 $\delta_a$，任取不含 $a$ 的集合都可外包开集 $\mathbb{R}^n\setminus\{a\}$，其测度为零。后续处理奇异测度时，经常需要把一个可能稠密的零集包进测度任意小的开集里，参见[[16 测度的局部比值与奇异部分|测度的局部比值与奇异部分]]。

## 直观理解

### 局部有限为什么足以推出正则性

对 $\mathbb{R}^n$ 上的正 Borel 测度，只要在每个紧集上有限，就自动满足原稿中的外正则性；对符号测度或复测度，则只需对全变差 $|\nu|$ 提出这一要求。

## proof

**Step 1**　**在紧闭球 $K=\overline{B(0,R)}$ 上定义内外可逼近族 $\Sigma$，验证含闭集且对补封闭。** 因 $\nu(K)<\infty$，令：

$$
\Sigma:=\bigl\{E\in\mathcal B_K:\forall\,\eta>0,\ \exists\,\text{相对闭集 }F\subseteq E,\ \text{相对开集 }U\supseteq E,\ \nu(U\setminus F)<\eta\bigr\}.
$$

对任意相对闭集 $F\subseteq K$，构造递减相对开邻域 $U_j$，由 $\nu(K)<\infty$ 与上连续性得 $F\in\Sigma$：

$$
U_j:=\left\{x\in K:d(x,F)<\frac{1}{j}\right\}\downarrow F \implies \nu(U_j\setminus F)\downarrow 0 \implies F\in\Sigma.
$$

对补集封闭性，取 $F\subseteq E\subseteq U$（$\nu(U\setminus F)<\eta$），内外角色互换而差集不变：

$$
\begin{aligned}
K\setminus U\ \text{相对闭},\quad K\setminus F\ \text{相对开}, &\qquad K\setminus U\subseteq K\setminus E\subseteq K\setminus F, \\
(K\setminus F)\setminus(K\setminus U)=U\setminus F &\implies \nu\bigl((K\setminus F)\setminus(K\setminus U)\bigr)=\nu(U\setminus F)<\eta \implies K\setminus E\in\Sigma.
\end{aligned}
$$

**Step 2**　**验证 $\Sigma$ 对可数并封闭，从而 $\Sigma=\mathcal B_K$。** 对 $\{E_i\}_{i=1}^\infty\subseteq\Sigma$ 与 $\eta>0$，逐项取 $F_i\subseteq E_i\subseteq U_i$ 使 $\nu(U_i\setminus F_i)<\eta\,2^{-i-1}$；令 $U:=\bigcup_{i=1}^\infty U_i$（相对开）与 $H:=\bigcup_{i=1}^\infty F_i$，再用有限并 $H_N:=\bigcup_{i=1}^N F_i\uparrow H$（相对闭）由下连续性截断使 $\nu(H\setminus H_N)<\eta/2$：

$$
\begin{aligned}
U\setminus H \subseteq \bigcup_{i=1}^{\infty}(U_i\setminus F_i) &\implies \nu(U\setminus H)\le\sum_{i=1}^{\infty}\nu(U_i\setminus F_i)<\frac{\eta}{2}, \\
F:=H_N\subseteq \bigcup_{i=1}^{\infty} E_i,\quad \nu(H\setminus F)<\frac{\eta}{2} &\implies \nu(U\setminus F)=\nu(U\setminus H)+\nu(H\setminus F)<\eta.
\end{aligned}
$$

故 $\bigcup_{i=1}^\infty E_i\in\Sigma$；于是 $\Sigma$ 是包含 $K$ 中一切闭集的 $\sigma$-代数，即 $\Sigma=\mathcal B_K$。

**Step 3**　**按有界球壳分解拼回全空间 $\mathbb R^n$。** 令 $S_1:=B(0,1)$、$S_j:=B(0,j)\setminus B(0,j-1)$（$j\ge 2$），记 $E_j:=E\cap S_j\subseteq B(0,j+1)\subseteq K_j:=\overline{B(0,j+1)}$。任给 $\varepsilon>0$，在 $K_j$ 上应用 Step 2 取相对开集 $W_j\supseteq E_j$ 使 $\nu(W_j\setminus E_j)<\varepsilon 2^{-j}$，并截为 $\mathbb R^n$ 中的开集 $U_j:=W_j\cap B(0,j+1)$，再令 $U:=\bigcup_{j=1}^\infty U_j$：

$$
\begin{aligned}
E=\bigcup_{j=1}^{\infty} E_j \subseteq \bigcup_{j=1}^{\infty} U_j = U, \\
\nu(U\setminus E) \le \sum_{j=1}^{\infty}\nu(U_j\setminus E_j) \le \sum_{j=1}^{\infty}\nu(W_j\setminus E_j) < \sum_{j=1}^{\infty}\varepsilon\,2^{-j} = \varepsilon.
\end{aligned}
$$

由 $\varepsilon>0$ 的任意性即得外正则性 $\nu(E)=\inf\{\nu(U):E\subseteq U,\ U\text{ 开}\}$。

## 证明的直观思路

先将测度限制到一个紧闭球 $K$ 上，使总测度有限，从而可以对补集作差。收集 $K$ 中所有既能从内部用闭集逼近、又能从外部用开集逼近的集合，验证它们构成包含全部闭集的 $\sigma$-代数（从而包含 $K$ 的一切 Borel 子集）。最后将整个 $\mathbb{R}^n$ 分解为有界球壳，逐块选取误差可求和的开集再取并。

## 复盘

在有限测度的紧块里，外侧开集逼近可以通过取补转为内侧闭集逼近。局部有限性保证每块都能做这个减法，欧氏空间的可数紧耗尽再把各块的结论推广到全空间。

---
[[14 零测集上发散的局部平均与无穷导数|上一页]]　·　[[实分析导读|实分析目录]]　·　[[16 测度的局部比值与奇异部分|下一页]]
