---
tags:
  - math
  - 实分析
  - 类型/命题
  - 细讲
顺序: 394
---

## proposition

设 $J$ 为[[38 Daniell 上下积分与可和函数|Daniell 上下积分的共同值]]。若对所有可和的 $g\le0\le h$，截断
$$
P_{g,h}f=(g\vee f)\wedge h
$$
都可和，称 $f$ 为 **$J$ 可测函数**。令
$$
\mathcal M_J=\{A:\chi_A\text{ 是 }J\text{ 可测函数}\},\qquad
\mu_J(A)=
\begin{cases}
J(\chi_A),&\chi_A\text{ 可和},\\
+\infty,&\text{其余情形}.
\end{cases}
$$
则 $\mathcal M_J$ 为 $\sigma$ 代数，$\mu_J$ 为其上的完备测度。$J$ 可测等价于关于 $\mathcal M_J$ 可测，且
$$
f\text{ 可和}\iff f\text{ 关于 }\mathcal M_J\text{ 可测且 }\int |f|\,d\mu_J<\infty,\qquad
J(f)=\int f\,d\mu_J.
$$

## 证明

**Step 1**　记可和函数族为 $\mathcal S$，$J$ 可测函数族为 $\mathcal J$。由格运算及 Stone 条件，
$$
\mathcal S\subseteq\mathcal J,\qquad P_{g,h}1=1\wedge h\in\mathcal S.
$$
由 $P_{g,h}f=(f^+\wedge h)-(f^-\wedge(-g))$，分别取 $g=0$ 或 $h=0$，得
$$
f\in\mathcal J\iff f^\pm\wedge u\in\mathcal S\quad(0\le u\in\mathcal S).
$$
故 $\mathcal J$ 对取负和正负部分封闭。截断与有限极值可交换。若 $f_n\in\mathcal J$ 且 $f_n\to f$ 几乎处处，由[[39 Daniell 积分的收敛定理与可忽略集|支配收敛定理]]，
$$
P_{g,h}f_n\to P_{g,h}f,\qquad |P_{g,h}f_n|\le h-g
\Longrightarrow P_{g,h}f\in\mathcal S.
$$

**Step 2**　设 $u,v\in\mathcal J$ 实值，$a\in\mathbb R$。令 $H=h-g$，$u_n=P_{-nH,nH}u$，$v_n=P_{-nH,nH}v$。则
$$
\begin{aligned}
P_{g,h}(au_n+v_n)&\xrightarrow{n\to\infty}P_{g,h}(au+v),\\
|P_{g,h}(au_n+v_n)|&\le H\in\mathcal S.
\end{aligned}
$$
由支配收敛，$au+v\in\mathcal J$。因
$$
\chi_X=1,\qquad\chi_{A^c}=1-\chi_A,\qquad
\chi_{\bigcup_jA_j}=\lim_n\bigvee_{j\le n}\chi_{A_j},
$$
$\mathcal M_J$ 是 $\sigma$ 代数。

> [!note]- Remark
> 在 $H(x)>0$ 处，$nH(x)$ 终将超过 $|u(x)|$ 和 $|v(x)|$。在 $H(x)=0$ 处，$g(x)=h(x)=0$，外层截断的结果恒为零。证明只需截断后的极限成立，未要求常数函数 $1$ 可和。

**Step 3**　若 $0\le f\in\mathcal J$，$a\ge0$，则
$$
1\wedge n\big[(f\wedge(a+1))-(f\wedge a)\big]\uparrow\chi_{\{f>a\}}.
$$
括号内两项实值且属于 $\mathcal J$，故 $\{f>a\}\in\mathcal M_J$。反之，若 $0\le f$ 关于 $\mathcal M_J$ 可测，则
$$
s_n=\sum_j c_{nj}\chi_{A_{nj}}\uparrow f,\quad A_{nj}\in\mathcal M_J
\Longrightarrow s_n\in\mathcal J\Longrightarrow f\in\mathcal J.
$$
再由第一步分别检验 $f^\pm$，即得一般情形。
进一步，若 $0\le f\in\mathcal S$ 且 $a>0$，则
$$
\chi_{\{f>a\}}=P_{0,f/a}\chi_{\{f>a\}}\in\mathcal S,\qquad
aJ(\chi_{\{f>a\}})\le J(f).
$$

**Step 4**　设 $A=\bigsqcup_j A_j$，$A_j\in\mathcal M_J$。若 $\sum_j\mu_J(A_j)<\infty$，由[[39 Daniell 积分的收敛定理与可忽略集|单调收敛定理]]，
$$
\sum_{j\le n}\chi_{A_j}\uparrow\chi_A
\quad\Longrightarrow\quad
\chi_A\in\mathcal S,\qquad \mu_J(A)=\sum_j\mu_J(A_j).
$$
反之，
$$
\begin{aligned}
\mu_J(A)<\infty
&\Longrightarrow\chi_{A_j}=P_{0,\chi_A}\chi_{A_j}\in\mathcal S\\
&\Longrightarrow\sum_{j\le n}\mu_J(A_j)\le\mu_J(A).
\end{aligned}
$$
故一侧无穷时另一侧也无穷。又 $\mu_J(\varnothing)=0$，且
$$
B\subseteq N,\ \mu_J(N)=0
\Longrightarrow \chi_B=0\quad J\text{ 几乎处处}
\Longrightarrow B\in\mathcal M_J,\quad\mu_J(B)=0.
$$

**Step 5**　对非负 $\mathcal M_J$ 可测函数 $f$，令
$$
s_n=2^{-n}\sum_{i=1}^{n2^n}\chi_{\{f>i2^{-n}\}}\uparrow f.
$$
由第三步及积分的单调性，对 $a>0$，
$$
\begin{aligned}
f\in\mathcal S&\Longrightarrow a\mu_J\{f>a\}\le J(f),\\
\int f\,d\mu_J<\infty&\Longrightarrow a\mu_J\{f>a\}\le\int f\,d\mu_J.
\end{aligned}
$$
任一条件下，各项指示函数均可和，故
$$
J(s_n)=\int s_n\,d\mu_J,\qquad \sup_n J(s_n)<\infty.
$$
两侧分别用单调收敛，得 $f\in\mathcal S$ 且 $J(f)=\int f\,d\mu_J<\infty$。一般情形分解 $f=f^+-f^-$。

> [!note]- Remark
> 阶梯函数从第一层 $2^{-n}$ 开始。若改用 $\chi_{\{f>0\}}$ 作第一层，$f$ 即使可积，非零集也可能有无穷测度。例如 $f(x)=e^{-x}$ 在 $(0,\infty)$ 上可积，非零集却是整个半轴。

## 证明的直观思路

直接要求 $\chi_A$ 可和会漏掉测度无穷的集合，甚至连全集都可能漏掉。改为用每个可和函数去截断它，就只要求在能积分的范围内表现正常。这样先得到可测集族，再把指示函数可和解释为集合具有有限测度。

## 复盘

局部截断只检验可测性，整体的有限积分还要用正水平集恢复。截断高度取正值特别重要，$aJ(\chi_{\{f>a\}})\le J(f)$ 在 $a=0$ 时无法保证非零集有有限测度。

## 应用和例子

### 从连续函数的 Riemann 积分出发

在 $[a,b]$ 上取 $V=C[a,b]$，或在 $Y=(0,\infty)$ 上取 $V=C_c(Y)$，初等积分均取通常的 Riemann 积分。可和函数恰为相应区间上 Lebesgue 可测且可积的函数。

一方面，连续函数生成区间的 Borel 族，开集可用可数个紧支帐篷函数的正水平集覆盖。由[[37 Daniell–Stone 积分表示定理|表示测度的唯一性]]，$\mu_J$ 在 Borel 集上等于长度测度。$\mu_J$ 完备，故所有 Lebesgue 可积函数均可和。

另一方面，若 $f$ 可和，选 $g_n\in V^\downarrow,h_n\in V^\uparrow$ 使
$$
g_n\le f\le h_n,\qquad
\int(h_n-g_n)\,dm=L^\uparrow(h_n-g_n)<2^{-n}.
$$
上式由递增连续逼近减去首项后用单调收敛得到。于是 $\sum_n(h_n-g_n)<\infty$ 几乎处处，$f$ 几乎处处为 Borel 函数列 $g_n$ 的极限，故 Lebesgue 可测。由 $g_1,h_1$ 的有限积分知 $f$ 可积。

若将 $C_c((0,\infty))$ 的所有函数在 $\mathbb R$ 上补零，可和函数还必须在 $(-\infty,0]$ 上**逐点为零**，因为上下逼近在那里都为零。反向把正半轴的逼近列全部补零即可。在此情形下，只知道几乎处处为零还不足以代替逐点条件。

---
[[39 Daniell 积分的收敛定理与可忽略集|上一页]]　·　[[实分析导读|实分析目录]]
