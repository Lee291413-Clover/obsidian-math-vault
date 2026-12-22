---
tags:
  - math
  - 数学分析
  - 类型/判别
  - 细讲
知识大类: "渐近分析与求和"
大类序号: 9
专题: "有理逼近与模一等分布"
专题序号: 11
专题内顺序: 3
专题内总数: 3
顺序: 428
---

## theorem

若对每个固定正整数 $h$，数列 $a_{n+h}-a_n$ 模一等分布，则 $a_n$ 也模一等分布。特别地，首项系数为无理数的非常数实多项式 $P$ 满足 $\{P(n)\}$ 等分布。

## 证明

**Step 1**　固定非零整数 $k$，令 $z_n=e^{2\pi i k a_n}$，$S_N=N^{-1}\sum_{n=1}^N z_n$。对固定的正整数 $H$，移动每个和的上下限，至多更换 $2H$ 项，故
$$
S_N=\frac1N\sum_{n=1}^N\left(\frac1H\sum_{j=1}^H z_{n+j}\right)+O(H/N).
$$
由 Cauchy 不等式，右端平均值的模平方不超过
$$
\frac1N\sum_{n=1}^N\left|\frac1H\sum_{j=1}^H z_{n+j}\right|^2
=\frac1H+\frac2{H^2}\operatorname{Re}
\sum_{1\le j<\ell\le H}\frac1N\sum_{n=1}^N z_{n+\ell}\overline{z_{n+j}} .
$$

**Step 2**　每个非对角项都是步长 $\ell-j$ 的差分指数平均，平移有限项不影响极限。由[[Weyl 等分布判别法与无理旋转|Weyl 判别法]]，这些平均均趋零。于是
$$
\limsup_N|S_N|^2\le 1/H .
$$
再令 $H\to\infty$，并对 $a_n$ 应用同一判别法。

> [!note]- Remark
> 固定 $H$ 后只需处理 $\binom H2$ 个非对角项。若令 $H$ 跟 $N$ 一起增大，题设并未保证所有步长 $h\le H$ 的平均能同时变小。

**Step 3**　设 $P(x)=\alpha x+\beta$，$\alpha\notin\mathbb Q$。对 $k\in\mathbb Z\setminus\{0\}$，令 $q=e^{2\pi i k\alpha}\ne1$，则
$$
\left|\frac1N\sum_{n=1}^N e^{2\pi i kP(n)}\right|
=\frac{|1-q^N|}{N|1-q|}\longrightarrow0 .
$$
若 $P$ 次数为 $d\ge2$，首项系数为 $\alpha$，则
$$
P(x+h)-P(x)=dh\alpha x^{d-1}+O(x^{d-2}).
$$
对每个固定正整数 $h$，$dh\alpha$ 仍无理。由归纳假设与前两步得证。

## 证明的直观思路

直接对二次相位求几何和会失败，相邻两项的比值随位置变化。把平移后的和与原和共轭相乘，指数里的相位便相减，次数降了一次。只平移一次时平方展开中仍有常数项，平均许多次后它才小到可以忽略。

## 复盘

先固定 $H$，只涉及有限个步长，因此无需证明关于 $h$ 的一致收敛。只看步长一却不够。例如 $a_{2j}=0,\ a_{2j+1}=j\alpha$，$\alpha$ 无理，奇偶两列相邻差各自模一等分布，原列却有一半项恒为零。

## 补充

[[幂次相位振荡级数的收敛分界|幂次相位的收敛分界]]把相位增量的倒数保留到分部求和的最后一步，给出等分布本身没有提供的误差阶。

## 推广

令 $\Delta a_n=a_{n+1}-a_n$。若对某个 $r\ge1$，$\Delta^r a_n$ 最终单调趋零且 $n|\Delta^r a_n|\to\infty$，则 $a_n$ 模一等分布。

先看 $r=1$。沿用 $z_n$，令 $u_n=k\Delta a_n$。充分大的 $n$ 使 $0<|u_n|<1/2$ 且符号固定。写
$$
z_n=b_n(z_{n+1}-z_n),\qquad
b_n=(e^{2\pi i u_n}-1)^{-1}=-\tfrac12-\tfrac i2\cot(\pi u_n).
$$
虚部单调，故从固定的 $M$ 起，分部求和得
$$
\begin{aligned}
&\left|\sum_{n=M}^N z_n\right|
\le |b_N|+|b_M|+\sum_{n=M}^{N-1}|b_{n+1}-b_n|\\
&\le2(|b_N|+|b_M|)=O(1/|u_N|)=o(N).
\end{aligned}
$$
若 $r>1$，则
$$
\Delta^{r-1}(a_{n+h}-a_n)=\sum_{j=0}^{h-1}\Delta^r a_{n+j}
$$
仍满足同样两项条件。对阶数归纳，再用本页判据即可。若 $a_n=f(n)$ 且 $f\in C^r$，则
$$
\Delta^r f(n)=\int_{[0,1]^r} f^{(r)}(n+t_1+\cdots+t_r)\,dt_1\cdots dt_r
$$
由微积分基本定理反复应用而得。因此 $f^{(r)}$ 满足相应的单调性和增长条件也足够。

## 其它视角

### 只需发散时，用短段差分

由 $|\sin(u-v)|\le|\sin u|+|\sin v|$，有 $|\sin1|\le|\sin n|+|\sin(n+1)|$。再做一次差分，由 $(n+2)^2-2(n+1)^2+n^2=2$ 得
$$
|\sin2|\le|\sin((n+2)^2)|+2|\sin((n+1)^2)|+|\sin(n^2)|.
$$
故即使不求平均极限，每三个相邻下标也给出与位置无关的正下界。配上调和权后，按不相交的三项组比较即知发散。类似地，若 $|\cos t|\le1/2$，则 $|\cos(2t)|=|2\cos^2t-1|\ge1/2$，所以 $\sum|\cos(2^n)|/n$ 发散。

## 可提炼出的技术和思想

选[[相位差分与指数和估计|相位差分]]时还可先拆掉高次的有理系数。若 $P(n)=n^3/3+\alpha n^2$，$\alpha$ 无理，先固定 $n\bmod 3$，三次项模一便成常数，余下各列才有可以反复降次的无理首项。

## 应用和例子

取 $P(t)=t^2/\pi$，$g(u)=|\cos(\pi u)|$，有
$$
\frac1N\sum_{n=1}^N|\cos(n^2)|\to\int_0^1g(u)\,du=\frac2\pi .
$$

### 哪些多项式相位会使调和权失效

实多项式 $p$ 满足
$$
\sum_{n\ge1}\frac{|\sin p(n)|}{n}<\infty
\quad\Longleftrightarrow\quad p(n)/\pi\in\mathbb Z\quad(n=1,2,\ldots).
$$
例如 $p(x)=\pi x$ 使每一项为零。只知道次数为正还不够。

**Step 1**　写 $q(x)=p(x)/\pi=\sum_{\ell=0}^m a_\ell x^\ell$。若 $a_1,\ldots,a_m$ 均为有理数，取正整数 $d$ 使所有 $da_\ell$（$\ell\ge1$）为整数。于是
$$
q(n+d)-q(n)
=\sum_{\ell=1}^m a_\ell\big((n+d)^\ell-n^\ell\big)\in\mathbb Z.
$$
故 $|\sin p(n)|$ 以 $d$ 为周期。若任一项非零，沿等差数列重复就给出发散的子级数。

**Step 2**　否则令 $j\ge1$ 为满足 $a_j$ 无理的最大下标，取更高次项系数的公分母 $d$（无更高项时取一）。在 $n=dk+r$ 上，更高次项展开后，含 $k$ 的各项系数都是整数。模一去掉它们，剩下的首项系数 $a_jd^j$ 无理，故每个剩余类上都均等分布。于是对 $b_n=|\sin p(n)|$，
$$
\frac1N\sum_{n=1}^N b_n\to c=\int_0^1|\sin\pi x|\,dx=\frac2\pi,
\qquad
\sum_{N<n\le2N}\frac{b_n}n
\ge\frac{cN+o(N)}{2N}.
$$
这违反 Cauchy 准则。

**Step 3**　固定 $k\ge1$，令 $b_n=\prod_{j=1}^k|\sin(n^j)|$，有
$$
b_n\ge b_n^2=2^{-k}\prod_{j=1}^k(1-\cos(2n^j)).
$$
除常数 $2^{-k}$ 外，积化和差后各项的相位均为 $2\sum_{j\in J}\pm n^j$，$J\ne\varnothing$。最高次无法抵消，除以 $2\pi$ 后的首项系数无理，故余弦平均为零。于是 $b_n^2$ 的平均趋于 $2^{-k}$，对平方用第二步的分块估计即可。

> [[00 渐近分析与求和总览|09 · 渐近分析与求和]]　›　[[00 渐近分析与求和总览#11 · 有理逼近与模一等分布|有理逼近与模一等分布]]　·　专题内顺序 **03 / 03**

---
[[Weyl 等分布判别法与无理旋转|上一页]]　·　[[数学分析导读|数学分析导读]]
