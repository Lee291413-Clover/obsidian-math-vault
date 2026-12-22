---
tags:
- math
- 实分析
- 类型/定理
- 细讲
aliases:
- 维塔利收敛定理
顺序: 161
出处: 实分析.docx
原稿段: 805–808
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

Vitali收敛定理: $p\in[1,\infty)$ , $f_{n}\in L^{p}$ , $f_{n}\to f$ a.e.(or $f_{n}\mathop{\to}\limits^{\mu}f$ ),then $\lim||f_{n}-f||_{p}=0$ iff

i): $\{|f_{n}|^{p}\}$ 一致可积: $\forall\varepsilon>0\exists\delta>0$ such that $\mu(E)<\delta\Rightarrow$ $\forall n$ , $\int_{E}|f_{n}|^{p}<\varepsilon$

ii): $\{|f_{n}|^{p}\}$ is tight: $\forall\varepsilon>0\exists\mu(A)<\infty$ such that $\forall n$ , $\int_{X\setminus A}|f_{n}|^{p}<\varepsilon$

( $\mu(X)<\infty\Rightarrow$ $\{|f_{n}|^{p}\}$ is tight,since $\int_{X\setminus X}|f_{n}|^{p}=0<\varepsilon$ )

## 直观理解

取 $p=1$。在 $(0,1)$ 上，$n\mathbf1_{(0,1/n)}$ 将面积 $1$ 挤压到越来越窄的区间里，违反 (i) 而满足 (ii)；在实线上，$\mathbf1_{(n,n+1)}$ 的高度从不超过 $1$，因而满足 (i)，但对任何有限测度集 $A$ 都有 $m(A\cap(n,n+1))\to0$，面积几乎全部逃逸到 $A$ 之外，违反 (ii)。这两列函数都逐点趋于零，但积分均不趋于零。

两条条件正好分别排除[[34 逐点极限下积分损失的典型反例|尖峰集中与质量逃向无穷远]]。另外，有些教材把一致可积定义为截断尾部积分 $\sup_n\int_{\{|f_n|>M\}}|f_n|^p\to 0$，引用时需注意约定差异。

### 它比控制收敛多了什么

存在共同的 $L^p$ 控制函数可以直接推出 (i) 和 (ii)，但反过来，同时满足 (i) 与 (ii) 却未必能找到共同的 $L^p$ 上界。在[[53 L1 收敛无共同控制函数的反例|L1 收敛无共同控制函数的反例]]中，各段区间互不相交、单项积分趋于零，而任何共同上界的积分都至少为调和级数之和发散。Vitali 定理精准刻画了这类情形为何仍能 $L^p$ 收敛。

## proof

### 充分性与积分区域的分割

**Step 1**　**把一致控制传递给极限函数 $f$。** 记 $C_p:=2^{p-1}$，由凸性有 $|u-v|^p\le C_p(|u|^p+|v|^p)$。先设 $f_n\to f$ 几乎处处；对任意可测集 $B$ 应用[[33 Fatou 引理|Fatou 引理]]：

$$
\int_B|f|^p\,d\mu \le \liminf_{n\to\infty}\int_B|f_n|^p\,d\mu,
$$

因此 $f$ 自动继承与 $\{f_n\}$ 相同的小集控制 (i) 与尾部紧性 (ii) 上界。

**Step 2**　**依次截断尾部、定小集门槛并用 Egorov 分离一致收敛区。** 任给 $\eta>0$，由 (ii) 取有限测度集 $A$，由 (i) 取门槛 $\delta>0$，再在有限测度集 $A$ 上应用[[19 Egorov 定理|Egorov 定理]]挖去小例外集 $E\subseteq A$：

$$
\begin{aligned}
\mu(A)<\infty,\qquad \sup_n\int_{A^c}|f_n|^p\,d\mu &< \eta, \\
\mu(B)<\delta \implies \sup_n\int_B|f_n|^p\,d\mu &< \eta, \\
E\subseteq A,\quad \mu(E)<\delta,\qquad \sup_{A\setminus E}|f_n-f| &\xrightarrow{n\to\infty} 0.
\end{aligned}
$$

**Step 3**　**三块拆分并令 $\eta\downarrow 0$。** 将 $\int_X|f_n-f|^p\,d\mu$ 拆为 $A^c$、$E$ 与 $A\setminus E$ 三块，前两块用 $|f_n-f|^p\le C_p(|f_n|^p+|f|^p)$ 与 Step 1 的传递上界估计：

$$
\begin{aligned}
\int_X|f_n-f|^p\,d\mu &= \int_{A^c}|f_n-f|^p\,d\mu + \int_E|f_n-f|^p\,d\mu + \int_{A\setminus E}|f_n-f|^p\,d\mu \\
&\le C_p\!\left(\int_{A^c}|f_n|^p+\int_{A^c}|f|^p\right) + C_p\!\left(\int_E|f_n|^p+\int_E|f|^p\right) + \mu(A)\sup_{A\setminus E}|f_n-f|^p \\
&\le 4C_p\eta + \mu(A)\sup_{A\setminus E}|f_n-f|^p.
\end{aligned}
$$

令 $n\to\infty$ 取上极限即得：

$$
\limsup_{n\to\infty}\int_X|f_n-f|^p\,d\mu \le 4C_p\eta.
$$

取某个足够大的 $n$ 可知 $f_n-f\in L^p$，从而 $f=f_n-(f_n-f)\in L^p$；再令 $\eta\downarrow 0$ 即得 $\|f_n-f\|_p\to 0$。若前提为依测度收敛，按原稿的思路转用[[39 依测度版 Vitali 收敛定理|依测度版 Vitali 收敛定理]]。

### 必要性

**Step 1**

若 $\|f_n-f\|_p\to0$，对任意可测集 $B$ 都有

$$
\int_B|f_n|^p\le C_p\left(\|f_n-f\|_p^p+\int_B|f|^p\right).
$$

先令下标充分大以使第一项一致地小；再对 $|f|^p$ 以及前面有限多个 $|f_j|^p$，分别应用[[12 测度的绝对连续与小集控制|积分的绝对连续性]]与[[44 可积函数的有限测度集积分逼近|可积函数的有限测度集积分逼近]]。取各小集门槛的最小值、各有限测度集的有限并，即可同时控制整个函数列。

判别这两条条件的常用方法分别见[[40 一致可积性的高阶范数（Lr）判别法|一致可积性的高阶范数（Lr）判别法]]与[[41 紧性的控制函数判别法|紧性的控制函数判别法]]。

## 证明的直观思路

从目标 $\int_X|f_n-f|^p\to0$ 倒推：先用尾部紧性 (ii) 把积分截断到有限测度集 $A$ 内；在 $A$ 上用 Egorov 定理删去收敛不够整齐的小集合 $E$，并用一致可积性 (i) 控制 $E$ 上的积分；余下的 $A\setminus E$ 同时兼具测度有限与一致收敛，积分自然趋于零。反方向则利用三角不等式把 $f_n$ 拆成极限 $f$ 与小误差 $f_n-f$ 来估计。

## 复盘

小测度集上的一致积分控制排除高而窄的尖峰，尾部紧性排除积分质量向远处移动。在剩下的有限测度区域内，函数值误差才可以直接转化为积分误差。两类控制分别对应[[34 逐点极限下积分损失的典型反例|两种积分损失]]。

## 补充

### 若已知依测度收敛，可以少走一步

也可以不走子列反证：先抽一条几乎处处收敛的子列，借 Fatou 引理使 $f$ 同样满足 (i) 和 (ii) 的上界，再直接回到**原序列**。任取 $t>0$，记 $E_n=A\cap\{|f_n-f|\ge t\}$。由依测度收敛，当 $n$ 充分大时有 $\mu(E_n)<\delta$，于是

$$
\int_X|f_n-f|^p\le 4C_p\eta+t^p\mu(A).
$$

先固定 $\eta$ 与对应的 $A$，令 $t\downarrow0$ 压低上极限，最后令 $\eta\downarrow0$ 即可。这一步允许每一项使用各自的例外集 $E_n$，因为一致可积性 (i) 对**任何**测度小于 $\delta$ 的可测集一致生效。

### 有限测度下的高值尾积分判据

设 $\mu(X)<\infty$，$\mathcal F\subset L^1$ 非空。按这里的小集条件理解一致可积，则
$$
\begin{aligned}
&\mathcal F\text{ 一致可积且 }C:=\sup_{f\in\mathcal F}\|f\|_1<\infty\\
&\qquad\iff R(M):=\sup_{f\in\mathcal F}\int_{\{|f|>M\}}|f|\,d\mu\longrightarrow0
\quad(M\to\infty).
\end{aligned}
$$

**Step 1**　从左向右，$\mu\{|f|>M\}\le C/M$。先用一致可积性确定 $\delta$，取 $M>C/\delta$，即得 $R(M)\le\varepsilon$。

**Step 2**　反过来，对任意可测集 $E$，
$$
\sup_{f\in\mathcal F}\int_E|f|\,d\mu\le M\mu(E)+R(M).
$$
先固定 $R(M)<1$ 并取 $E=X$，得 $C<\infty$。再按 $\varepsilon$ 选 $R(M)<\varepsilon/2$，令 $\mu(E)<\varepsilon/(2M)$ 即可。

在单点概率空间上，$f_n=n$ 满足小集条件，因为测度小于 $1$ 的集合只有空集，却有 $\|f_n\|_1=n$。若已知 $f_n$ 依测度趋于有限值函数，情况便不同。先选 $\delta$ 使小集上的积分都小于 $1$，再选 $M$ 使 $\mu\{|f|>M\}<\delta/2$。当 $n$ 充分大时，
$$
\mu\{|f_n|>M+1\}\le\mu\{|f|>M\}+\mu\{|f_n-f|>1\}<\delta.
$$
故 $\|f_n\|_1\le(M+1)\mu(X)+1$，前面有限项各自有界。这说明正文在已有收敛假设时为何不必另列范数界。

若 $|f|\le g\in L^1$ 对全族成立，则 $R(M)\le\int_{\{g>M\}}g\,d\mu\to0$。有限族可取 $g=\sum_{f\in\mathcal F}|f|$。反过来，[[53 L1 收敛无共同控制函数的反例|不交区间上的尖峰列]]在 $L^1$ 中趋零，所以满足两项条件，却没有可积的共同上界。有限测度下，几乎处处收敛又蕴含依测度收敛，故共同控制这一特例可直接由 Vitali 定理推出控制收敛。

## 其它视角

### 用统一截断逼近有界函数

以 $p=1$ 为例，令
$$
T_M(z)=
\begin{cases}
z,& |z|\le M,\\
Mz/|z|,& |z|>M.
\end{cases}
$$
假设 $f_n\to f$ 几乎处处。若能让所有 $f_n$ 同时在一个有限测度集 $A$ 外变小，又能在 $A$ 内同时截去很高的部分，那么剩下的函数都以 $M\chi_A$ 为共同上界，[[49 控制收敛定理|控制收敛定理]]便可使用。怎样从正文的条件选出同一个 $M$？

先取 $A$ 使 $\sup_n\int_{A^c}|f_n|<\varepsilon$。在 $A$ 内，由于 $f_n$ 几乎处处收敛于有限值，$G=\sup_n|f_n|$ 几乎处处有限。因此
$$
m_M:=\mu(A\cap\{G>M\})\downarrow0.
$$
由小集上的一致积分控制，取 $M$ 使 $\sup_n\int_{A\cap\{G>M\}}|f_n|<\varepsilon$。这样
$$
\sup_n\|f_n-\chi_A T_M(f_n)\|_1\le2\varepsilon.
$$
由 Fatou 引理，$f$ 的相同误差也不超过 $2\varepsilon$。截断后的函数列在 $L^1$ 中收敛，所以 $\limsup_n\|f_n-f\|_1\le4\varepsilon$。即使原列没有共同的可积上界，也能把整列同时逼近到一列有共同上界的函数。

## 可提炼出的技术和思想

把[[局部化与穷竭]]和[[分段估计]]结合起来，还能直接用依测度收敛。记 $h_n=|f_n-f|^p$，先取有限测度的 $A$，再令 $B_n=A\cap\{h_n>\eta\}$，则
$$
\int_X h_n\le\int_{X\setminus A}h_n+\int_{B_n}h_n+\eta\mu(A).
$$
先由尾部紧性使第一项一致小，再按 $\mu(A)$ 选 $\eta$，最后用 $\mu(B_n)\to0$ 和一致可积性处理第二项。这里 $h_n$ 的两类控制均可由 $h_n\le2^{p-1}(|f_n|^p+|f|^p)$ 转来。

---
[[37 可数生成与 Lp 空间的可分性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[39 依测度版 Vitali 收敛定理|下一页]]
