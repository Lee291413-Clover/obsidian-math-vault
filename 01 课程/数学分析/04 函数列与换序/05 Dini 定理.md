---
tags:
- math
- 数学分析
- 类型/定理
- 细讲
aliases:
- 狄尼定理
- 迪尼定理
顺序: 64
出处: 数分.docx
原稿段: 281–282
---

Dini定理(Ascoli特例): $f_{n}$ 和 $f$ 连续, $f_{n}\to f$ , $\{f_{n}(x_{0})\}$ 关于 $n$ 单调, $\Rightarrow f_{n}\rightrightarrows f$

> [!note] Remark
> 定理隐含定义域 $K$ 为紧空间，$f_n,f$ 为实值连续函数，且单调性对每个固定的 $x_0\in K$ 成立。若按原稿提示直接套用紧 Hausdorff 版本的 Ascoli 定理，需设 $K$ 紧 Hausdorff；不过文末给出的有限覆盖证明对任意紧空间均适用。

## 直观理解

在 $[0,0.9]$ 上，$x^n\to 0$ 的最大误差始终取在右端点，因此一眼便知误差不超过 $0.9^n$。但对一般的函数列，最大误差的位置可能随 $n$ 四处跳动；Dini 定理回答的正是：在不需要追踪最大误差位置的前提下，如何仍能找到一个全空间通用的起始下标？

## 原稿中的「Ascoli 特例」怎样理解

原稿在标题旁注明了「Ascoli 特例」。若顺着这条思路调用[[48 Arzelà–Ascoli 定理|Arzelà–Ascoli 定理]]，需要检验两项条件：逐点有界可由逐点收敛直接推出，真正的难点在于如何利用单调性让无穷多个函数在同一点共用一个连续性邻域。

## 证明思路

先转而考察非负误差 $g_n=|f_n-f|$：无论不同点处 $f_n(x)$ 是递增还是递减，$g_n(x)$ 总是单调递减趋于 $0$。于是只要在一点 $x$ 找到使 $g_N(x)<\varepsilon$ 的下标 $N$，连续性就能把「小于 $\varepsilon$」延展到 $x$ 的一个小邻域，单调性则进一步把这一界自动传递给所有 $n\ge N$ 的尾项；这样便能在套用 Ascoli 之前先独立证出等度连续性。

## 补证 · 沿原稿的 Ascoli 思路

**Step 1**　记非负误差列 $g_n:=|f_n-f|$，则逐点有 $g_n\downarrow 0$。固定 $x\in K$ 与 $\varepsilon>0$，先取下标 $N$，再由 $g_N$ 的连续性选取 $x$ 的邻域 $U$：

$$
\exists N\in\mathbb{N}:\ g_N(x)<\varepsilon \implies \exists\text{邻域 } U\ni x,\ \forall y\in U:\ g_N(y)<\varepsilon.
$$

**Step 2**　利用单调性将第 $N$ 项的界自动传递到全部尾项 $n\ge N$：

$$
\forall n\ge N,\ \forall y\in U:\quad 0\le g_n(x)\le g_N(x)<\varepsilon,\quad 0\le g_n(y)\le g_N(y)<\varepsilon \implies |g_n(x)-g_n(y)|<\varepsilon.
$$

对前有限项 $g_k$（$1\le k<N$），由各自连续性取 $x$ 的邻域 $U_k$ 使 $|g_k(y)-g_k(x)|<\varepsilon$，再取有限交：

$$
V := U \cap \bigcap_{k=1}^{N-1} U_k \implies \forall n\ge 1,\ \forall y\in V:\ |g_n(y)-g_n(x)|<\varepsilon.
$$

由此 $\{g_n\}$ 在每一点 $x\in K$ 处等度连续（单调性把「只检验第 $N$ 项」一次性放大为「控制全部尾项」）。

**Step 3**　由逐点收敛知 $\{g_n\}$ 逐点有界，结合等度连续性与 Ascoli 定理的有限覆盖证明，得 $\{g_n\}$ 在 $(C(K),\|\cdot\|_\infty)$ 中相对紧：

$$
\forall\text{子列 }\{g_{n_k}\},\ \exists\text{子子列 }\{g_{n_{k_j}}\}\text{ 与 } g\in C(K):\quad \|g_{n_{k_j}}-g\|_\infty\to 0.
$$

由逐点收敛 $g_n\to 0$ 唯一确定 $g\equiv 0$；再由[[子列反证法]]推出整列一致收敛：

$$
\|f_n - f\|_\infty = \|g_n\|_\infty \xrightarrow{n\to\infty} 0 \iff f_n \rightrightarrows f.
$$

> [!note] Remark
> 一般情况下，只抽出一条收敛子列并不能推出整列收敛。这里有两条等价的收尾途径：一是像上面那样对任意子列套用相对紧性；二是直接利用单调性——对 $n\ge n_k$ 恒有 $0\le g_n\le g_{n_k}$，因此只要找到一条一致趋于 $0$ 的子列 $\{g_{n_k}\}$，整列的上确界范数就必然随之趋于 $0$。

## 回看证明

**紧性究竟用在哪里？** 证出等度连续性的前两步完全是局部论证；直到 Ascoli 把逐点共同邻域转化为有限取样时，紧性才真正派上用场。事实上，既然 Step 1 已经得到了局部的 $U_x$ 与 $N_x$，直接取有限覆盖比绕道 Ascoli 还要简洁一步。

## 另证 · 有限覆盖已经足够

回到 Step 1：对每个 $x\in K$，均存在邻域 $U_x$ 与下标 $N_x$，使一切 $y\in U_x$ 与 $n\ge N_x$ 满足 $g_n(y)<\varepsilon$。由 $K$ 的紧性，从 $\{U_x\}_{x\in K}$ 中选出有限子覆盖 $U_{x_1},\dots,U_{x_m}$，令 $N=\max_{1\le j\le m} N_{x_j}$。由于 $K$ 中每一点都属于某个 $U_{x_j}$，对所有 $n\ge N$ 便有全空间一致成立的 $g_n<\varepsilon$。

> [!note]- 复习时只需记住这一步
> 闭集列 $E_n=\{x\in K:g_n(x)\ge\varepsilon\}$ 单调递减且交为空集。若所有 $E_n$ 均非空，由[[00 紧性与有限交性质|紧性与有限交性质]]必存在一点落入全部 $E_n$，与 $g_n\downarrow 0$ 矛盾；因此必有某个 $E_N=\varnothing$。

> [!warning] 哪些条件真的有用
> - 在 $[0,1]$ 上，$x^n$ 的逐点极限在 $1$ 处不连续，误差无法从 $1$ 扩散到其邻域；
> - 改到 $[0,1)$ 上，极限连续，但定义域不紧；
> - 若去掉单调性，$nx(1-x)^n$ 在 $[0,1]$ 上逐点趋于 $0$，但取 $x=1/n$ 时函数值趋于 $e^{-1}$，并不一致收敛。

如果想直接对 $f_n$ 而非误差 $g_n$ 检验等度连续性，可见[[单调连续函数列的等度连续性]]；这套递减集合的论证迁移到测度论中会导出什么结论，见[[有限覆盖与测度连续性的一致化机制]]与[[Egorov 定理与 c0 空间视角]]。

## 更一般的结论

在紧空间上，只要函数族等度连续且逐点收敛，借助有限邻域覆盖就能直接推出一致收敛。Dini 定理中的单调性本质上只是验证等度连续的一种充分手段，它并非一致收敛的必要条件——例如常值函数列 $f_n(x)=(-1)^n/n$ 一致趋于 $0$，却在每一点上都正负振荡。

---
[[04 函数项级数的一致 Abel–Dirichlet 判别法|上一页]]　·　[[数学分析导读|数学分析目录]]　·　[[06 连续函数列一致极限的连续性|下一页]]　·　[数分.docx](file:///C:/Users/djh/Desktop/%E6%95%B0%E5%88%86.docx)
