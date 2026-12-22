---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
知识大类: "微分与中值定理"
大类序号: 4
专题: "积分中值与加权平均"
专题序号: 11
专题内顺序: 2
专题内总数: 6
顺序: 165
---

## theorem

设 $g$ 在 $[a,b]$ 非减，$f$ 为有界实函数。记 $P$ 的分点为 $a=x_0<\cdots<x_n=b$，$I_j=[x_{j-1},x_j]$，$\Delta_jg=g(x_j)-g(x_{j-1})$，$\|P\|=\max_j|I_j|$。若当 $\|P\|\to0$ 时
$$
S(P,\xi)=\sum_j f(\xi_j)\Delta_jg\longrightarrow A
\quad(\xi_j\in I_j\text{ 任取}),
$$
则称 $f$ 关于 $g$ 可积，记 $A=\int_a^b f\,dg$。下列条件等价。

1. 这个积分存在。
2. $\displaystyle\lim_{\|P\|\to0}\sum_j\operatorname{osc}_{I_j} f\,\Delta_jg=0$，其中振幅等于上确界减下确界。
3. $f$ 的间断点集对下述测度 $\mu$ 为零测集。

令 $s$ 在 $(g(a),g(b))$ 上按长度计量，置 $q(s)=\inf\{x:g(x)\ge s\}$，$\mu(E)=|\{s:q(s)\in E\}|$，先对 Borel 集定义再完备化。此时 $\int_a^b f\,dg=\int f\,d\mu$。

## 证明

**Step 1**　固定分割，标记和的上、下确界之差正是
$$
U(P)-L(P)=\sum_j\operatorname{osc}_{I_j}f\,\Delta_jg.
$$
因而第一条推出第二条。任取两分割 $P,Q$，公共加细后下和不减、上和不增，故 $L(P)\le U(Q)$。若第二条成立，则 $\sup_P L(P)=\inf_Q U(Q)$，所有细分割的标记和趋向这个数。

**Step 2**　记 $\omega_f(x)$ 为 $f$ 在 $x$ 的相对邻域振幅的下确界。对 $c>0$，$\{\omega_f<c\}$ 开，故
$$
D_f=\bigcup_{m\ge1}\{\omega_f\ge1/m\}\quad\text{是 Borel 集}.
$$
若 $\mu(D_f)=0$，由 $f$ 在 $D_f^c$ 上连续及 $\mu$ 完备，$f$ 可测。$q$ 非减，且
$$
g(x_{j-1})<s\le g(x_j)\ \Longrightarrow\ q(s)\in I_j .
$$
在这段上令 $l_P(s)=\inf_{I_j}f,\ u_P(s)=\sup_{I_j}f$。当 $\|P\|\to0$ 时，
$$
\begin{aligned}
l_P(s)&\le f(q(s))\le u_P(s),\\
u_P(s)-l_P(s)&\longrightarrow0\quad(q(s)\notin D_f),\\
0\le U(P)-L(P)&=\int_{g(a)}^{g(b)}(u_P-l_P)\,ds\longrightarrow0 .
\end{aligned}
$$
最后一步用[[49 控制收敛定理|控制收敛定理]]，上界为 $2\sup|f|$。两端积分都趋于 $\int f(q(s))\,ds=\int f\,d\mu$。

> [!note]- Remark
> 即使 $g$ 在 $x_{j-1}$ 处右跳，$q(s)$ 也可能正好等于左端点。这里必须用闭区间 $I_j$ 取上、下确界。

**Step 3**　反之，设第二条成立。$\mu$ 有限，所以
$$
A=\{x:\mu(\{x\})>0\}
=\bigcup_{m\ge1}\{x:\mu(\{x\})\ge1/m\}
$$
至多可数。选取 $\|P_n\|\to0$，使所有内分点避开 $A$。删去这些内分点在 $q$ 下的原像，只删去了零测集。其余的 $q(s)$ 都在对应 $I_j$ 的相对内部，故
$$
0\le\int\omega_f\,d\mu
=\int\omega_f(q(s))\,ds
\le U(P_n)-L(P_n)\longrightarrow0.
$$
于是 $\mu(D_f)=0$。若 $g$ 为常数，所有标记和与 $\mu$ 均为零。

> [!note]- Remark
> 若 $g=\mathbf1_{[c,b]}$ 且 $a<c<b$，把 $c$ 固定为每次的分点，正权重只会出现在 $c$ 左边。即使 $f(c+)\ne f(c)$，也可能看不出这次跳跃。让一个小区间跨过 $c$，才能同时检验两侧的振幅。

## 证明的直观思路

一个区间即使很短，也可能承担固定的权重。把分割搬到纵轴上，权重就变成普通长度。横轴上只剩一个点的跳跃，在纵轴上却占有整段长度，因而它上面的振幅无法忽略。

## 复盘

对 $a\le t<b$ 有 $\mu([a,t])=g(t+)-g(a)$，因为 $s<g(t+)$ 时 $q(s)\le t$，而 $s>g(t+)$ 时 $q(s)>t$。这正是[[03 Lebesgue–Stieltjes 测度|Lebesgue–Stieltjes 测度]]的右连续化。内点的质量为 $g(t+)-g(t-)$，两端的质量分别是 $g(a+)-g(a)$、$g(b)-g(b-)$。

例如 $g(x)=\lfloor x\rfloor$ 时，须在 $(a,b]$ 的每一个整数处相对连续，且
$$
\int_a^b f(x)\,d\lfloor x\rfloor=\sum_{a<k\le b}f(k).
$$

## 补充

### 只检验右端点是否足够

设 $|f|\le M$，并且对一切网格趋零的分割，右端点和都趋于同一个数 $I$。则 $f$ 在 $[a,b]$ 上 Riemann 可积，积分为 $I$。

**Step 1**　取等距分点 $x_j=a+jh$，$h=(b-a)/N$。令 $\eta(h)$ 为所有网格不超过 $2h$ 的右端点和与 $I$ 的差的绝对值上确界，故 $\eta(h)\to0$。从 $j=2,\ldots,N$ 中先只看偶数。各块 $[x_{j-2},x_j]$ 内部不交，每块可独立决定是否在后半段的 $t_j\in[x_{j-1},x_j]$ 插入分点。插入使右端点和改变
$$
(t_j-x_{j-2})[f(t_j)-f(x_j)].
$$

**Step 2**　将其余区域照原网格补齐。只在差为正的块中插点，与完全不插点相比，增量总和至多 $2\eta(h)$。因 $t_j-x_{j-2}\ge h$，独立取上确界得
$$
h\sum_{2\mid j}\big(\sup_{[x_{j-1},x_j]} f-f(x_j)\big)\le2\eta(h).
$$
只在差为负的块中插点，得到下确界的同类估计。再对奇数 $j\ge3$ 同样做一次。第一小段的振幅至多 $2M$，故
$$
0\le U(f,P_N)-L(f,P_N)\le 4\cdot 2\eta(h)+2Mh\to0 .
$$
所以 $f$ 可积，而等距分割的右端点和又趋于 $I$，故积分为 $I$。

> [!note]- Remark
> 证明要用到可自由插点的分割。若只检验等距分割，$[0,1]$ 上有理数集的示性函数的右端点和恒为 $1$，但每个区间上振幅都是 $1$，并不可积。

## 推广

$g$ 有界变差且 $f$ 连续时，按[[30 有界变差函数的 Jordan 分解|两个非减函数之差]]分解即得可积性，并有
$$
\left|\int_a^b f\,dg\right|\le \|f\|_\infty\operatorname{Var}_{[a,b]} g.
$$
若 $g(x)=g(a)+\int_a^x w(t)\,dt$ 且 $w,f$ 都 Riemann 可积，则标记和与 $\int_a^b fw$ 的差不超过 $\|w\|_\infty\sum_j |I_j|\operatorname{osc}_{I_j}f$，所以 $\int f\,dg=\int fw$。

### 普通 Riemann 积分的上下逼近

令 $g(x)=x$。有界函数 $f$ 在 $[a,b]$ 上 Riemann 可积，当且仅当对每个 $\varepsilon>0$，存在多项式 $q,p$ 满足
$$
q\le f\le p,\qquad \int_a^b(p-q)<\varepsilon.
$$
也可以把多项式换成周期为 $b-a$ 的三角多项式。

**Step 1**　由可积性取 $U(P)-L(P)<\varepsilon/3$，取 $M>\|f\|_\infty$。在每段内先画出对应上、下确界的水平线。各分点和两端改取 $M,-M$，以短线段接回水平线。过渡段总长取 $\ell<\varepsilon/(6M)$。得到首尾相接的连续函数 $l\le f\le u$，且
$$
\int_a^b(u-l)\le U(P)-L(P)+2M\ell<2\varepsilon/3 .
$$

**Step 2**　用[[Bernstein 多项式与连续函数的一致逼近|多项式逼近]]或[[60 复函数代数的 Stone–Weierstrass 定理|圆周上的三角多项式逼近]]取
$$
\|P_+-u\|_\infty,\ \|P_--l\|_\infty<\delta,\qquad
4\delta(b-a)<\varepsilon/3 .
$$
令 $p=P_++\delta$、$q=P_--\delta$，则
$$
q\le l\le f\le u\le p,\qquad
\int_a^b(p-q)\le\int_a^b(u-l)+4\delta(b-a)<\varepsilon .
$$
反之，上积分与下积分之差被 $\int_a^b(p-q)$ 控制，令 $\varepsilon\downarrow0$ 即得可积性。

> [!note]- Remark
> 仅有积分平均意义的逼近不够。$[0,1]$ 上的有理数集示性函数与零的 Lebesgue 积分距离为零，但每段上确界为一、下确界为零，不能按这里的方式逐点夹逼。

## 其它视角

### 跳点处为什么要分清两种分割极限

有时把极限定义成“先选一个分割，此后只看它的加细”。正文要求一切网格足够小的分割都适用。这两种说法对普通 Riemann 积分等价，作为积分变量的 $g$ 有跳跃时却可能不同。

取 $0<c<1$，在 $[0,1]$ 上令
$$
g(x)=\mathbf1_{[c,1]}(x),\qquad f(x)=\mathbf1_{(c,1]}(x).
$$
若分割中已有点 $c$，唯一满足 $\Delta_jg=1$ 的小区间以 $c$ 为右端点，整段 $f=0$。所以这个分割的一切加细都有 $S(P,\xi)=0$。相反，若 $c$ 落在小区间内部，标记点取在 $c$ 左右两侧就分别得到零和一。这样的区间可以任意短，正文的积分不存在。

从测度看，$dg$ 对应 $\delta_c$，Lebesgue–Stieltjes 积分等于 $f(c)=0$。它只查询点值，而网格趋零的任意标记和还会查询这个点两侧的值。这正是振幅判据中需要相对连续的原因。

## 可提炼出的技术和思想

考察[[推前测度计算法|推前测度]]时，一个点的原像可以有正长度。对应地，若权函数在某点跳跃，缩小横向网格并不能消掉该点携带的权重。判断是否可积时应先检查这些点，再处理其余小区间的振幅。

## 注意

只要求存在一个分割使振幅和任意小，可能只对它的加细有效。例如 $a<c<b$，取
$$
g=\mathbf1_{[c,b]},\qquad f=\mathbf1_{(c,b]}.
$$
包含 $c$ 的分割振幅和为零，跨过 $c$ 的分割却可以分别选出 $0$ 和 $1$ 两个标记和。故用网格定义时，必须检验所有充分细的分割。

## 应用和例子

### 没有二阶导数时的积分因子

设 $f\in C^1$，$\lambda\in\mathbb R$，置 $u=e^{\lambda x}f'$，$v=f'+\lambda f$。若 $u$ 非减，则在任意内闭区间 $[s,t]$ 上，由分部积分
$$
\int_s^t e^{-\lambda x}\,du
=[e^{-\lambda x}u]_s^t+\lambda\int_s^t e^{-\lambda x}u\,dx=v(t)-v(s)\ge0 .
$$
反过来，若 $v$ 非减，同样有
$$
\int_s^t e^{\lambda x}\,dv
=[e^{\lambda x}v]_s^t-\lambda\int_s^t e^{\lambda x}v\,dx=u(t)-u(s)\ge0 ,
$$
因为 $e^{\lambda x}v=(e^{\lambda x}f)'$。这两次都只对已知单调的函数作积分，不曾假定 $f''$ 存在。

> [[00 微分与中值定理总览|04 · 微分与中值定理]]　›　[[00 微分与中值定理总览#11 · 积分中值与加权平均|积分中值与加权平均]]　·　专题内顺序 **02 / 06**

---
[[广义积分第一中值定理与非负权|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[广义积分第二中值定理：单调权的分部求和与积分表示|下一页]]
