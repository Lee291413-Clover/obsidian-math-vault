---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 86
---

## theorem

在所有实值函数 $f:\mathbb R\to\mathbb R$ 中，**Borel 可测函数全体**是满足下列条件的最小实向量空间 $\mathcal V$。

1. $\mathcal V$ 包含所有连续实函数。
2. 若 $f_n\in\mathcal V$ 且 $0\le f_n\uparrow f$，并且 $f$ 在每一点都取有限值，则 $f\in\mathcal V$。

换言之，只要一个函数族包含连续函数，允许作有限线性组合，也允许对非负递增列取处处有限的逐点极限，它就一定包含所有实值 Borel 函数。

## 直观理解

连续函数不可能在 $a$ 处突然从 $1$ 降到 $0$。但如果允许过渡区间越来越短，就可以用一列连续函数逼近阶跃函数

$$
u_n(x)=\min\{1,n(a-x)^+\}\uparrow\mathbf1_{(-\infty,a)}(x),
\qquad t^+=\max\{t,0\}.
$$

这里每个 $x<a$ 到 $a$ 都有一段正距离，所以只要 $n$ 足够大，就有 $u_n(x)=1$。而在 $x=a$ 处，所有 $u_n(a)$ 都等于零。端点属于哪一侧，也由这个逼近过程确定了。

真正的问题在于，怎样从半直线一直推到任意 Borel 集，而不额外假定 $\mathcal V$ 对乘法封闭？

## 证明

**Step 1**　Borel 可测性对有限线性组合和逐点有限极限封闭，故全体实值 Borel 函数满足两条件。任取满足条件的 $\mathcal V$，令

$$
\mathcal D=\{E\subseteq\mathbb R:\mathbf1_E\in\mathcal V\}.
$$

由 $1\in\mathcal V$，对 $E\in\mathcal D$ 及两两不交的 $E_k\in\mathcal D$ 有

$$
\mathbf1_{\mathbb R}=1,\qquad
\mathbf1_{E^c}=1-\mathbf1_E,\qquad
0\le\sum_{k=1}^n\mathbf1_{E_k}
\uparrow\mathbf1_{\bigsqcup_k E_k}\le1.
$$

故 $\mathcal D$ 为 $\lambda$ 系。

**Step 2**　令 $\mathcal C=\{(-\infty,a):a\in\mathbb R\}$。由

$$
u_n\in C(\mathbb R),\qquad u_n(x)=\min\{1,n(a-x)^+\}
\uparrow\mathbf1_{(-\infty,a)}(x)
$$

得 $\mathcal C\subseteq\mathcal D$。$\mathcal C$ 是 $\pi$ 系，由[[22 Dynkin 的 π–λ 定理与测度唯一性|Dynkin 的 π–λ 定理]]，

$$
\mathcal B_{\mathbb R}=\sigma(\mathcal C)\subseteq\mathcal D.
$$

> [!note]- Remark
> 开左射线已经足够。由 $(-\infty,a]=\bigcap_{n\ge1}(-\infty,a+1/n)$ 可得 $(a,b)=(-\infty,b)\setminus(-\infty,a]$，再用开集的可数区间分解即可。若改从两个指示函数的积出发，就额外假设了 $\mathcal V$ 对乘法封闭。

**Step 3**　每个实值 Borel 简单函数都是 $\mathcal V$ 中指示函数的有限线性组合。对实值 Borel 函数 $f$，取[[21 简单函数的单调逼近|非负简单函数逼近]]，

$$
\begin{aligned}
0\le\varphi_n\uparrow f^+,\quad 0\le\psi_n\uparrow f^-,
\quad \varphi_n,\psi_n\in\mathcal V
&\ \Longrightarrow\ f^+,f^-\in\mathcal V\\
&\ \Longrightarrow\ f=f^+-f^-\in\mathcal V.
\end{aligned}
$$

两极限均处处有限。$\square$

## 证明的直观思路

若直接从连续函数逼近 $f$，一开始便要回答一列怎样的连续函数能逐点收敛到它。即使只考虑指示函数，问题也不简单。

换个问法，哪些集合的指示函数已经能构造出来？对两个有重叠的集合，求并集的指示函数时得扣除重叠部分，而 $\mathbf1_{A\cap B}=\mathbf1_A\mathbf1_B$ 恰好需要尚未获准的乘法。若只考虑不交并，部分和天然递增，正合题设。于是只需先找到一个对交封闭的生成族，半直线正好又有简单的连续逼近。

## 复盘

整段证明用了两次单调极限。第一次，有限个不交集合的指示函数之和趋于可数并的指示函数，解决集合运算的问题。第二次，简单函数从下方逼近任意非负 Borel 函数，解决取值种类不再有限的问题。正负部分解放在最后，所以始终只用到了非负递增列的封闭性。

## 其它视角

### 两个分布的连续函数积分何时足够

给定实线上的两个概率测度 $\mu,\nu$，假设对所有有界连续函数 $g$ 都有 $\int g\,d\mu=\int g\,d\nu$。能否直接把本页定理用于“积分相等”的函数族？

若容许任意无界函数，两边的积分可能都没有定义。可以先固定一个目标集合，只使用取值在 $[0,1]$ 中的函数。对开集 $U\ne\mathbb R$，令
$$
g_n(x)=\min\{1,n\,d(x,U^c)\}.
$$
由于 $g_n\uparrow\chi_U$，单调收敛定理推出 $\mu(U)=\nu(U)$。全集的测度也相同。开集对有限交封闭，由[[22 Dynkin 的 π–λ 定理与测度唯一性|π–λ 定理]]知 $\mu=\nu$。

这个论证还解释了[[01 实线上 Borel 测度与分布函数的对应|弱收敛]]中一个容易混淆的问题。两个固定测度在连续函数上取值相同，可以推出它们在每个 Borel 集上相同。若把“相同”换成“一列积分趋于另一积分”，则逼近指示函数和令测度下标趋于无穷涉及两重极限，不能直接交换。

## 可提炼出的技术和思想

若已知一个函数族对某些运算封闭，先考察 $\mathcal D=\{E:\chi_E\in\mathcal V\}$。检验 $\mathcal D$ 是 $\lambda$ 系只要会作补与不交并，因此不必预先假设 $\mathcal V$ 对乘法封闭。[[生成族扩张法]]解决允许哪些指标集，[[单调逼近与序连续性]]再解决从有限多个取值过渡到一般函数的问题。

---
[[21 简单函数的单调逼近|上一页]]　·　[[实分析导读|实分析目录]]　·　[[23 非负简单函数的积分|下一页]]
