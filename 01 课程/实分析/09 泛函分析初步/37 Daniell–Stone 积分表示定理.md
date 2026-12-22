---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 391
---

## theorem

设 $V$ 是 $X$ 上实值函数的向量格，即对逐点最大值 $\vee$ 和最小值 $\wedge$ 封闭的实向量空间。假设
$$
f\in V\Longrightarrow f\wedge1\in V\qquad\text{（Stone 条件）}.
$$
称正线性泛函 $L:V\to\mathbb R$ 为初等积分，若
$$
f_n\in V,\quad f_n\downarrow0\text{ 逐点成立}
\Longrightarrow L(f_n)\downarrow0.
$$
设 $\mathcal F=\{\{f>b\}:f\in V,\ b>0\}$，$\mathcal R$ 为它生成的 $\sigma$ 环，即含空集且对差集和可数并封闭的最小集合族。则在 $\mathcal A=\sigma(\mathcal F)$ 上存在正测度 $\mu$，使
$$
L(f)=\int_X f\,d\mu\qquad(f\in V).
$$
表示测度在 $\mathcal R$ 上唯一。若 $X\in\mathcal R$，则在整个 $\mathcal A$ 上唯一。

## 直观理解

通常由测度定义积分。反过来若已知某些函数的积分，求 $\mu(A)$ 的第一反应是代入 $\chi_A$。可是在连续函数空间中，指示函数通常不连续，甚至常数一也未必属于原空间。函数图形下方的面积却可以直接赋值。

## 证明

**Step 1**　设 $0\le f\le\sum_j u_j$，$f,u_j\in V$ 且 $u_j\ge0$。则
$$
\begin{aligned}
v_n=f\wedge\sum_{j\le n}u_j
&\Longrightarrow f-v_n\downarrow0,\\
L(f)=\lim_nL(v_n)&\le\sum_jL(u_j).
\end{aligned}
$$
若 $f=\sum_j u_j$，则 $v_n=\sum_{j\le n}u_j$，上式取等。

**Step 2**　在 $X\times\mathbb R$ 中取条带
$$
I=[f,g)=\{(x,t):f(x)\le t<g(x)\},\qquad f,g\in V.
$$
由竖截面长度定义 $p(I)=L((g-f)^+)$。用 $f\wedge g$ 代替 $f$，可设 $f\le g$。对 $J=[u,v)$，$u\le v$，有
$$
\begin{aligned}
I\cap J&=\bigl[f\vee u,g\wedge v\bigr),\\
I\setminus J&=\bigl[f,g\wedge u\bigr)\sqcup\bigl[f\vee v,g\bigr).
\end{aligned}
$$
故条带构成[[11 半环和初等集合族|半环]]。对各截面的长度用第一步，
$$
I\subseteq\bigcup_j I_j\Longrightarrow p(I)\le\sum_jp(I_j),\qquad
I=\bigsqcup_j I_j\Longrightarrow p(I)=\sum_jp(I_j).
$$

> [!note]- Remark
> 两种端点写法若表示同一条带，每条竖截面的长度就相同，因而 $p$ 与写法无关。先把空截面的两个端点改成相等，还能保证差集公式右侧的两条余带互不相交。

**Step 3**　令 $\nu^*(E)=\inf_{E\subseteq\bigcup_j I_j}\sum_jp(I_j)$，无覆盖时取 $+\infty$。由第二步，$\nu^*(I)=p(I)$。将任一覆盖中的 $J_j$ 沿 $I$ 切开，
$$
\begin{aligned}
J_j&=(J_j\cap I)\sqcup J_j^-\sqcup J_j^+,\qquad J_j^-\sqcup J_j^+=J_j\setminus I,\\
\sum_jp(J_j)&=\sum_jp(J_j\cap I)+\sum_j[p(J_j^-)+p(J_j^+)]\\
&\ge\nu^*(E\cap I)+\nu^*(E\setminus I).
\end{aligned}
$$
取下确界，故每个 $I$ 都可测。令 $\nu=\nu^*|_{\sigma(\text{条带})}$。

**Step 4**　对 $0\le f\in V$，$b,c>0$，记 $F_b=\{f>b\}$。由 Stone 条件，
$$
\begin{aligned}
u_n&=1\wedge n(f-f\wedge b)\in V,\qquad u_n\le f/b,\\
u_n\uparrow\chi_{F_b}&\Longrightarrow
\bigl[0,cu_n\bigr)\uparrow F_b\times[0,c).
\end{aligned}
$$
因 $\{f>b\}=\{f^+>b\}$，且 $A\mapsto A\times[0,c)$ 保持差集、可数并，故
$$
\begin{aligned}
A\in\mathcal R&\Longrightarrow A\times[0,c)\in\operatorname{dom}\nu,\\
\mu(A)&:=\nu(A\times[0,1)),\\
\nu(F_b\times[0,c))&=c\lim_nL(u_n)=c\mu(F_b)\le(c/b)L(f).
\end{aligned}
$$

> [!note]- Remark
> 常数函数 $1$ 未必属于 $V$，所以不能直接假设单位高度的柱体可测。先用 $f\wedge b=b((f/b)\wedge1)$ 取得高度 $b$ 以上的部分，再将它乘以 $n$ 并截到 $1$。每个满足 $f(x)>b$ 的点最终都有 $u_n(x)=1$。

**Step 5**　令 $\mathcal S=\mathcal R\cup\{B^c:B\in\mathcal R\}$。若 $B,C\in\mathcal R$，则
$$
B\cap C=B\setminus(B\setminus C)\in\mathcal R,\qquad
B\cap C^c=B\setminus C\in\mathcal R.
$$
对 $A_n\in\mathcal S$，
$$
\begin{aligned}
\forall n,\ A_n\in\mathcal R&\Longrightarrow\bigcup_n A_n\in\mathcal R,\\
A_j^c\in\mathcal R&\Longrightarrow
\left(\bigcup_n A_n\right)^c=A_j^c\setminus\bigcup_n(A_j^c\cap A_n)\in\mathcal R.
\end{aligned}
$$
又 $\mathcal S$ 对取补封闭，故 $\mathcal A=\sigma(\mathcal F)\subseteq\mathcal S\subseteq\mathcal A$。令 $\mu=+\infty$ 于 $\mathcal A\setminus\mathcal R$。对 $A=\bigsqcup_n A_n$，$A_n\in\mathcal A$，由 $A_n=A\cap A_n$，
$$
\begin{aligned}
A\in\mathcal R&\iff \forall n,\ A_n\in\mathcal R,\\
\mu(A)&=\begin{cases}
\sum_n\nu(A_n\times[0,1)),&A\in\mathcal R,\\
+\infty,&A\notin\mathcal R
\end{cases}
=\sum_n\mu(A_n).
\end{aligned}
$$

> [!note]- Remark
> 环内集合的可数并仍在环内。因此一旦不交并在环外，至少有一项也在环外。将环外的测度统一取为无穷，就能保证等式两边同为无穷。这只是一种延拓，唯一性还需另证。

**Step 6**　对 $0\le f\in V$，取 $d=2^{-n}$。令
$$
E_{ni}=F_{id}\setminus F_{(i+1)d},\qquad
s_n=\sum_{i=1}^{n2^n-1}id\,\chi_{E_{ni}}\uparrow f.
$$
由第四步对两个有限量作差，再用单调收敛，
$$
\begin{aligned}
\nu([0,s_n))&=\sum_i id\,\mu(E_{ni})=\int s_n\,d\mu,\\
L(f)&=\nu([0,f))=\lim_n\nu([0,s_n))=\int f\,d\mu.
\end{aligned}
$$
一般 $f=f^+-f^-$，两部分均属 $V$ 且正水平集均属 $\mathcal A$，故
$$
\int|f|\,d\mu=L(f^+)+L(f^-)<\infty,\qquad
\int f\,d\mu=L(f^+)-L(f^-)=L(f).
$$

**Step 7**　若 $\mu_1,\mu_2$ 都表示 $L$，对非空指标集上的有限交 $A=\bigcap_i\{f_i>b_i\}$，由第四步及单调收敛，
$$
\bigwedge_i u_{i,n}\uparrow\chi_A,\qquad
\mu_1(A)=\lim_n L\left(\bigwedge_i u_{i,n}\right)=\mu_2(A).
$$
对 $F\in\mathcal F$，$\mu_1(F)=\mu_2(F)<\infty$。由[[22 Dynkin 的 π–λ 定理与测度唯一性|有限测度唯一性]]，两者在 $\mathcal A|_F$ 上相同。可由可数个 $F$ 覆盖的集合构成含 $\mathcal F$ 的 $\sigma$ 环，故
$$
\begin{aligned}
A\in\mathcal R&\Longrightarrow A\subseteq\bigcup_j F_j,\qquad F_j\in\mathcal F,\\
D_j&=(A\cap F_j)\setminus\bigcup_{i<j}F_i,\\
\mu_1(A)&=\sum_j\mu_1(D_j)=\sum_j\mu_2(D_j)=\mu_2(A).
\end{aligned}
$$
若 $X\in\mathcal R$，则 $\mathcal A=\mathcal R$。

## 证明的直观思路

若直接用一列连续函数靠近指示函数，需要先判断两列不同的逼近是否产生同一个数。将积分看成图形的面积，条带的切割就变成两个端点取最大值、最小值。这恰好解释向量格假设。到从面积恢复底面测度时才需要 Stone 条件，截断可以把超过某个高度的部分逐渐拉成单位高。

## 复盘

逐点递减到零的连续性负责可数可加性。Stone 条件使正水平集的单位柱体可测。唯一性只涉及这些柱体能检验的区域，原空间中的函数共同为零的地方未必能确定质量。

## 其它视角

[[38 Daniell 上下积分与可和函数|上下积分构造]]完全从函数的有序逼近出发，可以先得到收敛定理，最后再从指示函数恢复测度。

## 应用和例子

- 对紧空间上的连续函数，$f_n\downarrow0$ 时开集 $\{f_n<\varepsilon\}$ 递增覆盖全空间，紧性使某一项就覆盖全空间。这是 [[Dini 定理]] 的有限覆盖论证。若 $X$ 局部紧且 Hausdorff，对 $C_c(X)$ 上的正泛函，只须在 $K=\operatorname{supp} f_1$ 上用它，再取 $h\in C_c$ 满足 $h\ge\chi_K$，即有 $0\le L(f_n)\le\|f_n\|_\infty L(h)\to0$。
- 在 $[-1,1]$ 上，含 $x\mapsto x$ 的最小向量格是 $\{a x^++b x^-:a,b\in\mathbb R\}$。它在两个半轴上分别线性，$(2x)\wedge1$ 却在 $1/2$ 改变斜率。可微函数空间甚至不是向量格，因为 $x\vee(-x)=|x|$。
- 在 $C([0,\infty))$ 中取所有在无穷远处有有限极限的函数。在此子空间上，$L(f)=\lim_{x\to\infty}f(x)$ 为正。但 $f_n(x)=1\wedge(x-n)^+\downarrow0$ 而 $L(f_n)=1$，故不能表示为该半轴上的积分。
- 若 $V=C_c((0,\infty))$ 在 $\mathbb R$ 上补零，$L$ 为通常积分，则 $\mathcal R$ 恰为正半轴的 Borel 子集族。每个相对开集由可数个支集在其中的帐篷函数的正水平集覆盖，反向由连续性成立。$\mathcal A$ 中的集合与非正半轴的交只能是空集或整个非正半轴。因此在 $\mathcal A$ 上取 $m|_{(0,\infty)}$ 或再加 $\delta_0$，两者都表示 $L$。

---
[[36 正则 Borel 乘积上的 Fubini 定理与完备化|上一页]]　·　[[实分析导读|实分析目录]]　·　[[38 Daniell 上下积分与可和函数|下一页]]
