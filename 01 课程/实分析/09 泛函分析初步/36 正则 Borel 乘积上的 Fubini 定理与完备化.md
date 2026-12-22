---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 390
---

## theorem

沿用[[35 局部紧空间上的正则 Borel 乘积测度|正则 Borel 乘积测度]] $\rho$ 的记号。设 Borel 函数 $f$ 在 $A\times B$ 外为零，其中 $A,B$ 分别是 $\mu,\nu$ 下的 $\sigma$ 有限 Borel 集。若 $f\ge0$ 或 $\int|f|\,d\rho<\infty$，则
$$
\int f\,d\rho=\int_X\int_Y f(x,y)\,d\nu(y)\,d\mu(x)
=\int_Y\int_X f(x,y)\,d\mu(x)\,d\nu(y).
$$
非负时允许无穷。可积时几乎所有截面可积，例外处的内积分可定义为零，两内积分均 Borel 可测。

若三个空间均改用[[32 正则外测度的局部可测性与 Lusin 逆定理|开集外测度的可测集族]]和相应完备测度 $\bar\mu,\bar\nu,\bar\rho$，则对任意 $\bar\rho$ 可积函数，无须矩形假设，等式仍成立，此时只断言几乎所有截面可测且可积。

## 证明

**Step 1**　取开矩形 $W=U\times V$，$\mu(U),\nu(V)<\infty$。对 Borel 集 $E$，截面为连续嵌入下的 Borel 原像。记
$$
a_E(x)=\nu((E\cap W)_x),\qquad b_E(y)=\mu((E\cap W)^y).
$$
令 $\mathcal D$ 为使 $a_E,b_E$ 均 Borel 可测且满足下式的 Borel 集族，
$$
\rho(E\cap W)=\int a_E\,d\mu=\int b_E\,d\nu.
$$
由开集换序公式，所有开集均属 $\mathcal D$。又因 $a_E\le\nu(V)$、$b_E\le\mu(U)$ 及 $\rho(W)<\infty$，
$$
\begin{aligned}
E\subseteq H&\Longrightarrow (a_{H\setminus E},b_{H\setminus E})=(a_H-a_E,b_H-b_E),\\
E_n\uparrow E&\Longrightarrow a_{E_n}\uparrow a_E,\qquad b_{E_n}\uparrow b_E.
\end{aligned}
$$
由单调收敛，$\mathcal D$ 为 $\lambda$ 系。由[[22 Dynkin 的 π–λ 定理与测度唯一性|π–λ 定理]]，$\mathcal D=\mathcal B(X\times Y)$。

> [!note]- Remark
> 这里用全体开集作 $\pi$ 系。任意空间的开集都对有限交封闭，而在没有可数基的乘积空间里，开集未必能写成开矩形的可数并。固定 $W$ 只为使两侧截面测度都有限。

**Step 2**　取有限测度 Borel 集 $A_n\uparrow A,\ B_n\uparrow B$，由外正则性取有限测度开外包 $U_n,V_n$。对 Borel 集 $E\subseteq A\times B$，
$$
E_n=E\cap(A_n\times B_n)\uparrow E,\qquad E_n\subseteq U_n\times V_n.
$$
由第一步及单调收敛，换序公式对 $\chi_E$ 成立。对非负 $f$ 取非负简单函数 $s_n\uparrow f$，则
$$
\int f\,d\rho=\lim_n\int s_n\,d\rho
=\int_X\int_Y f\,d\nu\,d\mu=\int_Y\int_X f\,d\mu\,d\nu.
$$
若 $\int|f|\,d\rho<\infty$，则
$$
\int |f_x|\,d\nu<\infty\quad\mu\text{ 几乎处处},\qquad
\int |f^y|\,d\mu<\infty\quad\nu\text{ 几乎处处}.
$$
再对实部、虚部的正负部分分别应用换序公式。

**Step 3**　若 $\rho^*(N)=0$，取开集 $G_n\supseteq N$，$\rho(G_n)<2^{-n}$。则
$$
\begin{aligned}
\int_X\sum_n\nu((G_n)_x)\,d\mu&=\sum_n\rho(G_n)<\infty,\\
\nu^*(N_x)&\le\inf_n\nu((G_n)_x)=0\quad\text{几乎处处}.
\end{aligned}
$$
同理 $\mu^*(N^y)=0$ 几乎处处。

**Step 4**　设 $f\in L^1(\bar\rho)$。由[[26 局部紧空间上 Borel 测度的内外正则性#在 σ 有限子集上的逼近与完备化|有限测度集的紧逼近]]，
$$
\begin{aligned}
E_n&=\{|f|>1/n\},\qquad\bar\rho(E_n)\le n\|f\|_1,\\
K_{nj}&\subseteq E_n\ \text{紧},\qquad
\bar\rho\left(E_n\setminus\bigcup_jK_{nj}\right)=0.
\end{aligned}
$$
紧集的投影紧，故下列 $A,B$ 均为 $\sigma$ 有限 Borel 集，
$$
A=\bigcup_{n,j}\pi_X K_{nj},\quad B=\bigcup_{n,j}\pi_Y K_{nj},\qquad
\bar\rho(\{f\ne0\}\setminus(A\times B))=0.
$$
取 $f$ 的[[32 正则外测度的局部可测性与 Lusin 逆定理#有限指数下的 Borel 代表元|Borel 代表元]] $g_0$，令 $g=g_0\chi_{A\times B}$。由第三步，
$$
\bar\rho\{f\ne g\}=0
\Longrightarrow
\begin{cases}
f_x=g_x\quad\bar\nu\text{ 几乎处处},&\bar\mu\text{ 几乎所有 }x,\\
f^y=g^y\quad\bar\mu\text{ 几乎处处},&\bar\nu\text{ 几乎所有 }y.
\end{cases}
$$
对 $g$ 用第二步，再由完备性即得结论。

> [!note]- Remark
> 这里投影的是紧集 $K_{nj}$。若直接投影 $E_n$，即使它具有有限测度，投影也未必有有限测度。紧逼近损失的那部分由第三步处理。

## 证明的直观思路

若先把 Borel 集写成矩形生成族的极限，可能从一开始就漏掉一些开集。先在有限测度的开矩形中用开集本身作生成族，才可以在做差时避免无穷减无穷。对一般可积函数，可先舍掉一个乘积零集，再从紧集的投影找到所需的矩形。关键在于舍掉的零集必须在几乎所有截面上仍是零集。

## 复盘

乘积零集的截面结论依靠开外包，本身不需要矩形假设。它使换代表元这一步成为合法操作。若仅知原函数非负，可对有 $\sigma$ 有限非零集的情形按第四步选择紧集，再以有限测度分块上的截断函数递增逼近，得到同样的完备测度换序公式。

## 可提炼出的技术和思想

在[[局部化与穷竭]]中，先看分块后还需要对哪几个变量积分。若乘积空间里的集合 $K$ 紧，就有
$$
K\subseteq\pi_X(K)\times\pi_Y(K),\qquad
\mu(\pi_XK)<\infty,\quad \nu(\pi_YK)<\infty.
$$
所以先取紧集、再取投影，能同时找到两侧的有限测度范围。直接投影一般的有限测度集，连投影的可测性都要另证。

另一个问题是[[模零等价与代表元的选择]]。若换代表元时改动的集合为 $N$，必须先证 $\bar\nu(N_x)=0$ 对几乎所有 $x$ 成立，才能替换内积分。平面上的一条竖直线测度为零，却可以改变整条指定的截面。

## 注意

### 闭集的截面测度也可能不可测

令 $X=\mathbb R$ 取通常拓扑，$Y=\mathbb R$ 取离散拓扑并配计数测度 $\nu$。对任意 $D\subseteq\mathbb R$，
$$
E_D=\{(t,t):t\in D\}
$$
是闭集，因为每个开片 $X\times\{y\}$ 上的截面是单点或空集。但 $\nu((E_D)_x)=\chi_D(x)$。若 $D$ 非 Borel，此函数不可 Borel 测。即使取 $\mu=\delta_a$ 也一样，此时开外包
$$
((X\setminus\{a\})\times Y)\ \cup\ (X\times\{a\})
$$
的 $\rho$ 测度仅为 $1$，故 $\rho(E_D)<\infty$。这说明将 Borel 版本的矩形假设减弱为乘积测度有限仍然不够。

若 $D=[0,1]$，$\mu$ 是 Lebesgue 测度在 Borel 集上的限制，则两个截面测度函数均可测，却有
$$
\int_X\nu((E_D)_x)\,d\mu=1,\qquad
\int_Y\mu((E_D)^y)\,d\nu=0.
$$
此时每个开外包在不可数多个开片上都有正长度，故 $\rho(E_D)=\infty$。

---
[[35 局部紧空间上的正则 Borel 乘积测度|上一页]]　·　[[实分析导读|实分析目录]]　·　[[37 Daniell–Stone 积分表示定理|下一页]]
