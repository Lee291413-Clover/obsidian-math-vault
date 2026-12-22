---
tags:
- math
- 实分析
- 类型/定理
- 细讲
aliases:
- 卢津定理
- Luzin 定理
顺序: 145
出处: 实分析.docx
原稿段: 794–802
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

Lusin’s Theorem:L-measurable $f:[a,b]\to\mathbb{C}$ , $\varepsilon>0$ ,then $\exists$ compact $E\subset[a,b]$ such that

$\mu(E^{C})<\varepsilon$ , $f|_{E}$ is continuous

## 直观理解

这里的连续性是相对 $E$ 的子空间拓扑而言的，只比较 $E$ 内部彼此接近的点。例如 $\mathbf1_{\mathbb Q}$ 在整个区间上处处不连续，删去零测集 $\mathbb Q$ 后，其限制却恒为零；再从无理数中选取一个补集测度小于 $\varepsilon$ 的紧集 $E$ 即可。

### 为什么能有这么强的结论

在 $E$ 上一致逼近 $f$ 的连续函数列会把连续性直接传递给限制函数 $f|_E$。这说明可测性虽仅涉及原像所属的集合族，但结合实线测度的正则性，仍能恢复绝大部分点之间的连续变化。需要注意的是，紧集 $E$ 可以完全没有内部（如胖 Cantor 集），因而结论与 $f$ 在原区间上处处不连续并不矛盾。

## proof

**Step 1**

use approximation of measurable functions by continuous functions

$\exists$ continuous $\{f_{n}\}$ , $f_{n}\to f$ a.e.on $[a,b]$

> [!note]- Remark
> $f$ 不一定可积。先令 $u_n=f\mathbf1_{\{|f|\le n\}}$，用[[01 L1 中的稠密逼近|L1 中的稠密逼近]]选连续 $f_n$ 使 $\int|f_n-u_n|<2^{-n}$。于是
>
> $$
> \int\sum_n|f_n-u_n|<\infty\ \Longrightarrow\ f_n-u_n\to0\ \text{a.e.}
> $$
>
> 而 $u_n\to f$，故得到原稿所用的连续函数列。这里仅用了积分误差的逼近，避免和 Lusin 定理的加强形式互相依赖。

**Step 2**

$\mu([a,b])<\infty$ ,use Egoroff’s Theorem $\forall\varepsilon>0$ , $\exists$ measurable $A\subset[a,b]$ with

$\mu(A^{C})<\varepsilon/2$ such that $f_{n}|_{A}\rightrightarrows f|_{A}$ ,thus $f|_{A}$ is continuous

> [!note]- Remark
> [[19 Egorov 定理|Egorov 定理]]提供了一致收敛，再结合[[连续函数列一致极限的连续性|连续函数列一致极限的连续性]]，才得到 $f|_A$ 的连续性；但此时 $A$ 还未必是闭集。

**Step 3**

use inner regularity of L-measurable set, $\exists$ compact $E\subset A$ such that $\mu(A\setminus E)<\varepsilon/2$

thus $f|_{E}$ is continuous, $\mu(E^{c})=\mu(A^{c})+\mu(A\setminus E)<\frac{\varepsilon}{2}+\frac{\varepsilon}{2}=\varepsilon$

> [!note]- Remark
> 这里的补集 $E^c$ 是相对于 $[a,b]$ 而言的。[[08 实线上测度的内正则性与外正则性|内正则性]]正是在这一步用来把可测集 $A$ 收缩为紧集 $E$ 的。

## 证明的直观思路

先用连续函数列几乎处处逼近 $f$；由于逐点极限未必连续，再用 Egorov 定理删去一块小集合，将收敛提升为一致收敛，从而得到限制函数的连续性；最后借内正则性从余下的可测集中收缩出一个大紧集。

## 复盘

前后两次删点各司其职：第一次把逐点收敛提升为一致收敛，第二次则改善留存集合本身的拓扑性质（从可测变为紧）。将总容差平分为两个 $\varepsilon/2$ 只是方便写法，换成任意两个和为 $\varepsilon$ 的正数都行。

上述证明对实线上任意有限测度可测集及完备化的 Lebesgue–Stieltjes 测度同样成立，第一步只需把截断函数在集合外补零。若进一步希望构造定义在整个实线上、且在绝大多数点上与 $f$ 完全一致的连续函数，见[[03 L1 连续逼近与改值集测度的联合控制|L1 连续逼近与改值集测度的联合控制]]。

## 推广

### 有限测度的欧氏可测集

设 $E\subseteq\mathbb R^d$ 可测且 $m(E)<\infty$，$f:E\to\mathbb C$ 可测。先把 $f$ 在 $E$ 外延为零。由[[20 矩形阶梯函数对可测函数的几乎处处逼近|连续逼近]]，可取 $g_n\in C_c(\mathbb R^d)$ 使 $g_n\to f$ 几乎处处。由[[19 Egorov 定理|紧子集上的一致收敛]]，取紧集 $K\subseteq E$ 使 $m(E\setminus K)<\varepsilon$，且 $g_n|_K$ 一致收敛到 $f|_K$。故 $f|_K$ 连续。此证不要求 $E$ 有界，也不要求 $f$ 可积。

## 其它视角

### 由可数个开集同时恢复连续性

还可以绕过函数列的逼近，直接从连续性的原像定义出发。取复平面的一组可数开基 $\{V_j\}_{j\ge1}$，令 $A_j=f^{-1}(V_j)$。若想让 $f|_K$ 连续，只须使每个 $A_j\cap K$ 在 $K$ 中相对开。

由[[08 实线上测度的内正则性与外正则性|实线上的内外正则性]]，可取相对开集 $U_j\supseteq A_j$，使
$$
m(U_j\setminus A_j)<\varepsilon\,2^{-j-1}.
$$
令 $N=\bigcup_j(U_j\setminus A_j)$，则 $m(N)\le\varepsilon/2$。再在 $[a,b]\setminus N$ 内取紧集 $K$，使这一步舍去的测度小于 $\varepsilon/2$。于是
$$
(f|_K)^{-1}(V_j)=A_j\cap K=U_j\cap K
\quad\text{对每个 }j\text{ 成立}.
$$
每个开集都是基开集的并，所以 $f|_K$ 连续。这里必须把可数性用在**值域的开基**上。若对所有开集分别选取近似，便无法保证把例外集合并后仍然很小。

## 可提炼出的技术和思想

若目标进一步要求一个在整条实线上连续的函数，先保持大紧集上的原值作连续延拓，再用[[连续截断法]]限制支集。若还要控制 $L^1$ 误差，须分别估计删去部分上原函数的积分和延拓函数的积分。只知道改值集合很小，无法限制一个任意延拓的高度。

## 注意

### 限制函数连续与连续代表

$\chi_{[0,1]}$ 不可能在实线上几乎处处等于连续函数。否则该连续函数在 $(0,1)$ 上必恒为 $1$，在 $(-\infty,0)$ 上必恒为 $0$，在原点矛盾。

更强的例子来自[[17 两种广义 Cantor 集的测度|每个区间内均占正测度的两部分]]。取 $A\subseteq[0,1]$ 使每个非退化子区间都与 $A$ 及其补集交于正测度集。无论怎样在零集上修改 $\chi_A$，每个相对开邻域内仍能同时找到取值 $0$ 和 $1$ 的点。故每个代表都处处不连续，而在去掉任意小的正测度例外集后，却能得到连续的限制函数。

若希望构造整个空间上的连续函数，只允许它在小测度集上与原函数不同，则须进一步控制延拓后非零的区域。具体做法见[[15 局部紧空间上 Lusin 定理的连续延拓形式|局部紧空间上 Lusin 定理的连续延拓形式]]。

---
[[21 可积控制下的 Egorov 推广|上一页]]　·　[[实分析导读|实分析目录]]　·　[[23 Vitali–Carathéodory 定理|下一页]]
