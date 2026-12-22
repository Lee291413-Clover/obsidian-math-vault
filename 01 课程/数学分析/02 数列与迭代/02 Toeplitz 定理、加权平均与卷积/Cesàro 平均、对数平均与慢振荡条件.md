---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
知识大类: "数列与迭代"
大类序号: 2
专题: "Toeplitz 定理、加权平均与卷积"
专题序号: 2
专题内顺序: 3
专题内总数: 7
顺序: 32
---

## theorem

设 $s_n=\sum_{k=1}^n a_k$，$s_n/n\to L\in\mathbb R$。则
$$
\frac1{\log n}\sum_{k=1}^n\frac{a_k}{k}\longrightarrow L .
$$
若另有 $k(a_k-a_{k-1})\ge-C$ 对每个 $k\ge2$ 成立，其中 $C\ge0$ 为常数，则 $a_n\to L$。

## 证明

**Step 1**　写 $s_k=k(L+r_k)$，其中 $r_k\to0$。分部求和得
$$
\begin{aligned}
\sum_{k=1}^n\frac{a_k}k
&=\frac{s_n}n+\sum_{k=1}^{n-1}\frac{s_k}{k(k+1)}\\
&=L\sum_{k=1}^n\frac1k+r_n+\sum_{k=1}^{n-1}\frac{r_k}{k+1}.
\end{aligned}
$$
固定 $K$，使 $k\ge K$ 时 $|r_k|<\varepsilon$，则末项绝对值不超过 $C_K+\varepsilon\log n$。由 $\sum_{k\le n}1/k\sim\log n$ 得第一式。

**Step 2**　固定 $\lambda>1$，令 $m=\lfloor\lambda n\rfloor$、$l=\lfloor n/\lambda\rfloor$。由差分下界，
$$
\begin{aligned}
n<j\le m:\quad &a_j\ge a_n-C\log(j/n)\ge a_n-C\log\lambda,\\
l<j\le n:\quad &a_j\le a_n+C\log(n/j)\le a_n+C\log\lambda.
\end{aligned}
$$
分别求平均，
$$
\frac{s_n-s_l}{n-l}-C\log\lambda
\le a_n\le \frac{s_m-s_n}{m-n}+C\log\lambda .
$$
固定 $\lambda$ 时，$(m-n)/n\to\lambda-1$，$(n-l)/n\to1-1/\lambda$。由 $s_j=Lj+o(j)$，两段平均均趋于 $L$。故
$$
L-C\log\lambda\le\liminf_n a_n
\le\limsup_n a_n\le L+C\log\lambda.
$$
再令 $\lambda\downarrow1$。

> [!note]- Remark
> 若一开始就取 $\lambda=1+1/n$，则 $m=n+1$，右边的平均恰好是 $a_{n+1}$。即使已知 $s_n/n\to L$，也不能把这个平均换成 $L$。

## 证明的直观思路

试图用 $a_n=s_n-s_{n-1}$ 恢复单项时，两份 $o(n)$ 之差仍可能很大。改取一段长度与 $n$ 成正比的平均值，分母足以消去这两份误差。差分只有下界，向右看才能限制当前项有多高，向左看才能限制它有多低。最后再把区间的相对长度缩短，两侧误差就都趋于零。

## 复盘

从普通平均到对数平均，[[Toeplitz定理：趋集中的加权平均保持极限|正则求和法]]所需的尾部估计就够了。从平均回到单项，则要额外控制短区间内的振荡。$a_n=(-1)^n$ 的两种平均都趋零，单项却不收敛。

## 其它视角

### 从项与平均之差直接出发

写 $na_n-s_n=\sum_{j=1}^{n-1}(a_n-a_j)$。把每个 $a_n-a_j$ 展开为相邻差，$a_k-a_{k-1}$ 恰好在 $j=1,\ldots,k-1$ 时出现。若有更强的条件 $n(a_n-a_{n-1})\to0$，便得
$$
a_n-\frac{s_n}{n}
=\frac1n\sum_{k=2}^n(k-1)(a_k-a_{k-1})\to0.
$$
最后一步是对趋零数列取算术平均。若只有 $O(1/n)$ 的双侧增量界，逐项取绝对值只能说明左边有界。正文甚至只要求单侧下界，所以要改看邻近 $n$ 的两段局部平均。

## 可提炼出的技术和思想

[[从平均恢复单项的单侧估计|慢下降条件]]允许用整段的下降幅度代替逐项差分界。检验一个新条件时，试把它从 $n$ 加到 $\lfloor\lambda n\rfloor$，看所得损失能否随 $\lambda\downarrow1$ 一致变小。

## 应用和例子

### 平均值和末项之间的差

设 $S_0=0,\ S_n=\sum_{k=1}^n a_k$，取
$$
T_n=\frac1{n+1}\sum_{j=0}^n S_j
=\sum_{k=1}^n\left(1-\frac{k}{n+1}\right)a_k,\qquad d_n=S_n-T_n.
$$
若 $\sum_{n\ge1}|d_n|^2<\infty$，则 $\sum a_n$ 收敛。事实上 $(n+1)T_n=nT_{n-1}+S_n$，故
$$
\sum_{n\ge1}|T_n-T_{n-1}|=\sum_{n\ge1}\frac{|d_n|}n
\le\left(\sum_{n\ge1}|d_n|^2\right)^{1/2}
\left(\sum_{n\ge1}\frac1{n^2}\right)^{1/2}<\infty.
$$
于是 $T_n$ 有极限，$S_n=T_n+d_n$ 也有同样的极限。这里只控制误差便已同时控制了平均值自身的变化。

### 用平方平均消除正负抵消

若 $|a_n|\le M$，$A_n=(a_1+\cdots+a_n)/n$，且 $\sum |A_n|^2/n<\infty$，则 $A_n\to0$。固定 $K$，有
$$
\frac1N\sum_{n=1}^N|A_n|^2\le\frac{KM^2}N+\sum_{n>K}\frac{|A_n|^2}n .
$$
对 $N$ 取上极限，所得上界只有右边的尾和。再让 $K\to\infty$，即得平方平均趋零。又 $n|A_n-A_{n-1}|=|a_n-A_{n-1}|\le2M$，故 $n\big||A_n|^2-|A_{n-1}|^2\big|\le4M^2$。对 $|A_n|^2$ 用本页的反向结论即可。

### 从带权和读出几乎处处的极限

设实可测函数 $f_n$ 逐点几乎处处有界，$A_N=N^{-1}\sum_{n=1}^Nf_n$，$\phi$ 是非负的局部 Lipschitz 函数。若
$$
\sum_{N=1}^\infty\frac1N\int\phi(A_N)\,d\mu<\infty ,
$$
则 $\phi(A_N)\to0$ 几乎处处成立。由[[29 可数层函数的积分与逐项积分|非负级数逐项积分]]，可固定一个同时满足 $|f_n(x)|\le C$ 和 $\sum b_N/N<\infty$ 的点，其中 $b_N=\phi(A_N(x))$。对固定 $m$，有
$$
0\le\frac1N\sum_{j=1}^N b_j
\le\frac1N\sum_{j=1}^m b_j+\sum_{j>m}\frac{b_j}{j}\quad(N>m).
$$
先令 $N$、再令 $m$ 趋于无穷，知算术平均趋零。在 $[-C,C]$ 上取 Lipschitz 常数 $L$，则
$$
N|b_N-b_{N-1}|\le L|f_N(x)-A_{N-1}(x)|\le2LC .
$$
若有 $\eta>0$ 使无穷多个 $N$ 满足 $b_N\ge\eta$，取 $\delta>0$ 使 $2LC\delta\le\eta/2$。记 $M=\lfloor(1+\delta)N\rfloor$，则
$$
N\le j\le M\ \Longrightarrow\
b_j\ge b_N-2LC\sum_{\ell=N+1}^j\frac1\ell\ge\eta/2 .
$$
于是沿这些 $N$ 有
$$
\frac1M\sum_{j=1}^M b_j\ge\frac{(M-N+1)\eta}{2M}\longrightarrow
\frac{\delta\eta}{2(1+\delta)}>0
$$
右端的正极限与算术平均趋零矛盾。故 $b_N\to0$。$C,L$ 均可随 $x$ 改变。

> [[00 数列与迭代总览|02 · 数列与迭代]]　›　[[00 数列与迭代总览#02 · Toeplitz 定理、加权平均与卷积|Toeplitz 定理、加权平均与卷积]]　·　专题内顺序 **03 / 07**

---
[[Toeplitz定理的应用：正权滑动平均与卷积和|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[两个趋零序列的卷积：绝对可和尾项控制整体|下一页]]
