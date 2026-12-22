---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
知识大类: "函数列与函数项级数"
大类序号: 7
专题: "函数项级数与幂级数的一致收敛"
专题序号: 4
专题内顺序: 8
专题内总数: 9
顺序: 285
---

## theorem

设实级数 $\sum_{n\ge0}a_n$ 的 Abel 和为 $A$。若存在 $B\ge0$，使得充分大的 $n$ 满足 $na_n\ge-B$，则 $\sum a_n=A$。特别地，$a_n=O(1/n)$ 已足够。

同样，若 $f$ 实值且在 $[0,\infty)$ 局部可积，$\int_0^\infty e^{-st}f(t)\,dt$ 对 $s>0$ 收敛，$s\downarrow0$ 时趋于 $A$，且最终 $tf(t)\ge-B$，则 $\int_0^\infty f(t)\,dt=A$。

## 证明

**Step 1**　先证连续形式。把一个固定有限区间上的 $f$ 改成零，两种积分的极限都减去同一常数，故可设 $tf(t)\ge-B$ 处处成立。记 $F(s)=\int_0^\infty e^{-st}f(t)\,dt$。负部在无穷远被 $B/t$ 控制，乘上指数后绝对可积，正部于是也可积。在 $s\ge s_0>0$ 上，$t^j e^{-st}\le C_{j,s_0}e^{-s_0t/2}$（$j=1,2$），可逐次求导，
$$
F'(s)=-\int_0^\infty t e^{-st}f(t)\,dt,\qquad
F''(s)\ge -B\int_0^\infty t e^{-st}\,dt=-\frac B{s^2}.
$$

**Step 2**　证明 $sF'(s)\to0$。固定 $0<h<1/2$，在 $[(1-h)s,(1+h)s]$ 上有 $F''\ge-4B/s^2$。在 $s$ 处向两边写一阶 Taylor 公式，
$$
\frac{F(s)-F((1-h)s)}h-2Bh
\le sF'(s)\le
\frac{F((1+h)s)-F(s)}h+2Bh .
$$
固定 $h$ 令 $s\downarrow0$。因 $F(0+)$ 存在，两端的差商都趋零，故
$$
-2Bh\le\liminf_{s\downarrow0}sF'(s)
\le\limsup_{s\downarrow0}sF'(s)\le2Bh .
$$
再令 $h\downarrow0$，得 $sF'(s)\to0$。

**Step 3**　取 $g(t)=tf(t)+B\ge0$。由第二步，
$$
s\int_0^\infty e^{-st}g(t)\,dt=B-sF'(s)\longrightarrow B .
$$
由[[非负系数的 Hardy–Littlewood Tauber 定理|非负函数的 Hardy–Littlewood 定理]]取 $\rho=1$，得到 $X^{-1}\int_0^X g(t)\,dt\to B$。减去 $B$ 即有 $X^{-1}\int_0^X tf(t)\,dt\to0$，由[[Abel 和还原为普通和的 Tauber 判据|Tauber 充要判据]]知原积分收敛到 $A$。

**Step 4**　对级数，令 $f(t)=a_n$（$n\le t<n+1$）。当 $n\ge1$ 充分大时，$tf(t)\ge-(n+1)B/n\ge-2B$。对 $s>0$，幂级数在 $e^{-s}$ 绝对收敛，逐段积分得
$$
\int_0^\infty e^{-st}f(t)\,dt=\frac{1-e^{-s}}s\sum_{n\ge0}a_ne^{-ns}\longrightarrow A.
$$
应用刚证出的连续形式，取整数截断 $\int_0^{N+1}f=\sum_{n=0}^N a_n\to A$ 即可。

## 证明的直观思路

单侧条件没有要求正项很小，直接逐项估计会丢掉抵消。把目标换成 $tf(t)$ 的平均，就能加上常数 $B$ 得到非负的函数。它的 Laplace 积分只多了一次求导。真正的困难是从函数有极限过渡到导数的估计，第一步中的二阶导数下界恰好阻止一次斜率在短区间里任意向下跳。

## 复盘

只凭 $F(0+)$ 存在无法推出 $sF'(s)\to0$，如 $F(s)=s\sin(1/s)$。证明里向左右各取一个相对步长 $hs$，同一个二阶导数下界给出斜率的上下两界。若只取一侧，就会漏掉其中一个方向。

## 补充

### 单侧 Tauber 条件中指数一的锐性

对任意 $0<\alpha<1$，可以同时有 $a_n\to0,\ a_n\ge-n^{-\alpha}$（$n\ge1$）和 Abel 和为零，普通部分和却不收敛。

直接安排部分和 $S_n$。对充分大的 $N=2^k$，取 $m=\lceil(2N)^\alpha\rceil$，使 $2m<N$。在 $N\le n\le N+2m$ 上取
$$
S_n=1-\frac{|n-N-m|}{m},
$$
其余地方取零。各段互不重叠。置 $a_0=0,\ a_n=S_n-S_{n-1}$。非零增量的绝对值为 $1/m\le(2N)^{-\alpha}\le n^{-\alpha}$，但每一段的中点都达到一，两端都是零。

记 $B_n=\sum_{j=0}^nS_j$。每段总和至多为 $2m$，按二的幂累加得 $B_n=O(n^\alpha)=o(n)$。对 $0<r<1$ 两次分部求和，
$$
\sum_{n\ge0}a_nr^n=(1-r)^2\sum_{n\ge0}B_nr^n\longrightarrow0 .
$$
事实上，尾部用 $B_n\le\varepsilon n$ 及 $(1-r)^2\sum n r^n=r$，有限段则直接取极限。峰高始终为一，但所占的长度比例趋于零，Abel 平均就看不到这些峰了。

## 可提炼出的技术和思想

与[[从平均恢复单项的单侧估计|慢下降条件]]相同，$na_n\ge-B$ 先把一段内可能向下的总偏差限制住。区别在于已知的是 Abel 平均，还须证明某种普通截断平均收敛，不能直接把 Abel 和当成算术平均的极限。

> [[00 函数列与函数项级数总览|07 · 函数列与函数项级数]]　›　[[00 函数列与函数项级数总览#04 · 函数项级数与幂级数的一致收敛|函数项级数与幂级数的一致收敛]]　·　专题内顺序 **08 / 09**

---
[[非负系数的 Hardy–Littlewood Tauber 定理|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[实解析函数的导数判据与零点孤立性|下一页]]
