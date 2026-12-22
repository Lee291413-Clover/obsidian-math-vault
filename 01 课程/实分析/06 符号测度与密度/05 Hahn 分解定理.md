---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 216
出处: 实分析.docx
原稿段: 1037–1049
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

The Hahn Decomposition Theorem:for signed measure $\nu$ , $\exists P\sqcup N=X={P'}\sqcup{N'}$

$P$ is positive, $N$ is negative. $\nu(P\Delta{P'})=\nu(N\Delta{N'})=0$

## 直观理解

任意符号测度 $\nu$ 都能将空间 $X$ 拆成可测的正集 $P$ 与负集 $N$（$X=P\sqcup N$），且任意两个分解至多相差一个 $\nu$-零集。在 $\nu(E)=\int_E f\,d\mu$ 的情形下，直接按 $f\ge 0$ 与 $f<0$ 划分即可；Hahn 分解定理表明，即便尚未有密度函数，依然能够构造出这样的正负分区。

### 最难的一步

即便已经构造出测度尽可能大的正集 $P$，我们也只能断言补集 $N=X\setminus P$ 中不再含有测度严格为正的**正集**；而要证明 $N$ 是负集，却要求其每个可测子集 $A\subseteq N$ 都满足 $\nu(A)\le 0$。一个总测度为正的集合内部仍可能夹杂着负测度子集，因此这两句话之间的鸿沟，恰好在于如何从这样的 $A$ 中“剥离”出一个真正的正集。

## proof

**Step 1**

假设 $\nu<+\infty$ (否则考虑 $-\nu$ ),令 $m=\sup\{\nu(E):E\subset \mathrm{positive}\,\mathrm{set}\}$

thus $\exists\nu(P_{j})\to m$ , $\{P_{j}\}$ are positive,let $P=\bigcup\limits_{1}^{\infty} P_{j}\Rightarrow$ $P$ is positive and $\nu(P)=m$

> [!note]- Remark
> 由[[04 符号测度正集的封闭性|符号测度正集的封闭性]]，$P$ 仍是正集。虽然符号测度一般不具单调性，但 $P\setminus P_j$ 是正集 $P$ 的可测子集，故 $\nu(P\setminus P_j)\ge 0$，从而 $\nu(P)\ge\nu(P_j)$，取极限即得 $\nu(P)=m$。又因已假设 $\nu$ 不取 $+\infty$，故必有 $m<\infty$。

**Step 2**

我们断言 $N=X-P$ ,反证法假设 $N$ is not negative

1\. $N$ 不包含非零测正子集,否则m不是上确界

2.if $A\subset N$ and $\nu(A)>0$ $\Rightarrow\exists B\subset A$ , $\nu(B)>\nu(A)$ ,since $A$ is not positive $\Rightarrow\exists C\subset A$

$\nu(C)<0\Rightarrow B=A-C$

> [!note]- Remark
> 若 $A\subseteq N$ 且 $\nu(A)>0$，则 $A$ 不可能是正集，否则 $P\sqcup A$ 将是测度严格大于 $m$ 的正集，与上确界矛盾。按正集定义的否定，必存在可测子集 $C\subseteq A$ 满足 $\nu(C)<0$，将其删去即得 $\nu(A\setminus C)=\nu(A)-\nu(C)>\nu(A)$。

**Step 3**

Thus if $N$ is not negative,we can choose $\{A_{j}\}$ , $A_{j}\subset N$ and正整数集 $\{n_{j}\}$

$\exists B\subset A_{j-1}$ so that $\nu(B)>\nu(A_{j-1})+n_{j}^{-1}$ ,让 $n_{j}$ 缩小直到当 $n_{j}=n$ 时 $\exists B$ 满足条件, $n_{j}=n-1$ 时不 $\exists B$ 满足条件,然后 $n_{j}$ 取 $n$ ,再取一个 $B$ 作为 $A_{j}$

> [!note]- Remark
> 从满足 $\nu(A_0)>0$ 的子集 $A_0\subseteq N$ 出发。在第 $j$ 步，原稿的选取规则可以精炼地写作
>
> $$
> n_j=\min\{n\ge1:\exists B\subset A_{j-1},\ \nu(B)>\nu(A_{j-1})+1/n\}.
> $$
>
> 再任取一个满足该条件的 $B$ 记作 $A_j$。例如，若某步最多能将测度提高 $0.27$（超过 $1/4$ 但达不到 $1/3$），则最小的正整数 $n_j$ 就是 $4$——分母越小，对提升幅度的要求越强。

**Step 4**

let $A=\bigcap\limits_{1}^{\infty} A_{j}$ ,then 

$$
\infty>\nu(A)-\nu(A_{1})=\lim\nu(A_{j})-\nu(A_{1})>\sum\limits_{1}^{\infty} n_{j}^{-1}\text{,}
$$

$j\to\infty$ 时 $n_{j}\to\infty$

> [!note]- Remark
> 由于 $A_j\downarrow A$ 且 $\nu$ 不取 $+\infty$（同时 $\nu(A_0)>0$，故 $\nu(A_0)$ 有限），由[[02 符号测度的上下连续性|符号测度的上下连续性]]可得 $\nu(A_j)\to\nu(A)$。从 $A_0$ 起逐项累加，有
>
> $$
> \begin{aligned}&\sum_{j=1}^m\frac1{n_j}<\nu(A_m)-\nu(A_0)\ \Longrightarrow\ \sum_{j\ge1}\frac1{n_j}\\&\quad \le\nu(A)-\nu(A_0)<\infty.\end{aligned}
> $$
>
> 由此推出 $n_j\to\infty$，同时单调递增的测度序列也保证了 $\nu(A)\ge\nu(A_0)>0$。

**Step 5**

again $\exists B\subset A$ , $\nu(B)>\nu(A)+n^{-1}$ ,这时 $n$ 是一个固定的数,当 $j$ 充分大时 $n<n_{j}\to\infty$ ,然而这与我们的构造过程相矛盾,所以 $N$ is negative

> [!note]- Remark
> 此处不必拿 $B\subset A$ 去和 $\nu(A_{j-1})$ 做近似比较，更直接的做法是令 $C=A\setminus B$，则 $\nu(C)=\nu(A)-\nu(B)<-1/n$。由于 $C\subset A\subset A_{j-1}$ 对每个 $j$ 成立，集合 $A_{j-1}\setminus C$ 在第 $j$ 步就能带来超过 $1/n$ 的测度提升；由 $n_j$ 的最小性立得 $n_j\le n$，与 $n_j\to\infty$ 矛盾。

### 唯一性

**Step 1**　设另有 Hahn 分解 $X=P'\sqcup N'$。考察差集 $P\setminus P'=P\cap N'$：对任意可测子集 $E\subseteq P\cap N'$，它既是正集 $P$ 的子集，又是负集 $N'$ 的子集，故

$$
E\subseteq P\implies \nu(E)\ge 0,\qquad E\subseteq N'\implies \nu(E)\le 0
\implies \nu(E)=0.
$$

因此 $P\setminus P'$ 是 $\nu$-零集。

**Step 2**　交换 $(P,N)$ 与 $(P',N')$ 的角色，同理得 $P'\setminus P=P'\cap N$ 也是 $\nu$-零集。利用对称差恒等式，合并即得

$$
P\triangle P'=(P\setminus P')\sqcup(P'\setminus P)=N\triangle N',
$$

且对任意可测子集 $A\subseteq P\triangle P'$ 均有

$$
\nu(A)=\nu\big(A\cap(P\setminus P')\big)+\nu\big(A\cap(P'\setminus P)\big)=0+0=0,
$$

故 $P\triangle P'=N\triangle N'$ 为 $\nu$-零集。

## 证明的直观思路

把所有正集直接取并，既可能不可测，也无法使用可数可加性。改为逼近它们的测度上确界，便只需挑选可数多个正集。

先将一列测度逼近上确界的正集合并成一个极大正集 $P$。若余集 $N$ 中仍存在总测度为正的集合，就反复从中剔除负测度子集：每剔除一次，剩余集合的测度都会严格上升，但受限于总测度有限，不可能无止境地增加固定幅度。为了防止最后取交后仍漏下负测度子集，每一步都按“尽量选出提升幅度最大”的贪心原则来取。

## 复盘

每步选取最小的 $n_j$，用意在于确保任何固定幅度的改进都不会被漏掉；如果每次只随意删去一点负值，步长虽趋于零，交集里却仍可能残留大块可以继续改进的负测度部分。

这也解释了为何不直接寻找“最大改进幅度”：上确界未必能取到，而对正整数取最小值只需用到自然数的良序性——任何严格为正的增量都必超过某个 $1/n$，离散化之后依然足以捕捉到它。

## 其它视角

### 逐次剔除正测度子集

**Step 1**　换号后设 $\nu$ 不取 $-\infty$。若 $\nu(A)<0$，置 $R_0=A$，依次令
$$
s_n=\sup_{E\subseteq R_{n-1},\,E\in\mathcal M}\nu(E),\qquad
E_n\subseteq R_{n-1},\quad
\nu(E_n)\ge\min(s_n/2,1),\qquad R_n=R_{n-1}\setminus E_n.
$$
取 $s_n=0$ 时可选空集。因 $A$ 的测度有限，所有可测子集的测度均有限，故
$$
\sum_n\nu(E_n)=\nu\left(\bigcup_n E_n\right)<\infty
\quad\Longrightarrow\quad s_n\to0.
$$
于是 $B=\bigcap_n R_n$ 的每个可测子集的测度至多为 $\inf_n s_n=0$，且 $\nu(B)\le\nu(A)$。

**Step 2**　取负集 $N_n$ 使 $\nu(N_n)$ 趋于全体负集测度的下确界 $b$。负集的可数并 $N$ 仍为负集，故
$$
b\le\nu(N)\le\nu(N_n),\qquad b=\nu(N)>-\infty.
$$
若 $N^c$ 中仍有测度为负的集合，第一步从中选出的负集与 $N$ 合并将使测度小于 $b$。故 $N^c$ 是正集。

> [!note]- Remark
> 起初只知道每个可测子集的测度有限，还没有证明它们有共同上界。因此先用 $\min(s_n/2,1)$。分解完成后，若正集为 $P$，则 $s_n=\nu(P\cap R_{n-1})$，自然有限。这里若提前使用分解就会形成循环论证。

## 可提炼出的技术和思想

### 和下一条定理的联系

Hahn 分解切分的是底空间，[[07 Jordan 分解定理|Jordan 分解定理]]切分的则是测度本身。空间的切分在零集上存在自由度，但将测度限制到正负集上时不受零集变动的影响，因而 Jordan 分解具有严格的唯一性。

取正集的可数并，相当于将一列指示函数逐点取上确界。[[极值列的单调化]]真正依靠的是这样的合并仍然可行。在正集上，每个可测子集的测度都非负，因而新加入的部分不会抵消原先的贡献。若只要求集合的总测度为正，在三个点上分别赋予 $3,-2,-2$ 的质量，前一个点分别与后两个点配对所得的集合测度都为 $1$，并集的测度却为 $-1$。

---
[[04 符号测度正集的封闭性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[06 测度的相互奇异性|下一页]]
