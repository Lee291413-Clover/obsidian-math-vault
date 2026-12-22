---
tags:
- math
- 数学分析
- 类型/公式
- 细讲
出处: 数分.docx
原稿段: 207–212
理论块: 级数理论
理论代码: R
aliases:
- "15 Abel 变换与振荡求和"
- "11 Abel 变换与振荡求和"
块内顺序: 11
块内总数: 19
知识大类: "数项级数与无穷乘积"
大类序号: 3
专题: "交错级数、Abel 变换与振荡求和"
专题序号: 4
专题内顺序: 3
专题内总数: 10
顺序: 97
原稿链接: "[数分.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%95%B0%E5%88%86.docx)"
---

## proposition

11.Abel变换:(a) $\sum\limits_{1}^{n} a_{k}b_{k}=a_{n}B_{n}-\sum\limits_{1}^{n-1} B_{k}(a_{k+1}-a_{k})$

(b)推广: 

$$
\sum\limits_{n+1}^{n+p} a_{k}b_{k}=a_{n+p}\Delta B_{n,n+p}-\sum\limits_{n+1}^{n+p-1}\Delta B_{n,k}\cdot(a_{k+1}-a_{k})\text{,}
$$

$\Delta B_{n,p}:=B_{p}-B_{n}$

(c)积分形式: $\sum\limits_{1}^{n} a_{n}f(n)=A(n)f(n)-\int_{1}^{n} A(x){f'}(x)dx$ , $A(x):=\sum\limits_{1}^{[x]} a_{k}$

这里 $B_0=0,\ B_k=\sum_{j=1}^k b_j$。积分形式左端用求和下标写作 $\sum_{k=1}^n a_kf(k)$。

## 直观理解

估计 $\sum_{k=1}^n a_k b_k$ 时，若 $b_k$ 存在正负抵消，直接逐项取绝对值会把抵消全部丢掉。例如取 $b_k=(-1)^k$，单项绝对值恒为 $1$，而部分和却只在 $-1$ 与 $0$ 之间摆动。

## proof

**Step 1**

$$
\begin{aligned}&\sum\limits_{1}^{n} a_{k}b_{k}=\sum\limits_{1}^{n} a_{k}(B_{k}-B_{k-1})\\&\quad =\sum\limits_{1}^{n} a_{k}B_{k}-\sum\limits_{1}^{n} a_{k}B_{k-1}=\sum\limits_{1}^{n} a_{k}B_{k}-\sum\limits_{0}^{n-1} a_{k+1}B_{k}\end{aligned}
$$

> [!note]- Remark
> 第二个和式用 $j=k-1$，下限从 $1$ 变成 $0$，上限从 $n$ 变成 $n-1$。首端 $B_0=0$。

**Step 2**

$$
\begin{aligned}&=a_{n}B_{n}+\sum\limits_{1}^{n-1} a_{k}B_{k}-\sum\limits_{1}^{n-1} a_{k+1}B_{k}\\&\quad =a_{n}B_{n}-\sum\limits_{1}^{n-1}(a_{k+1}-a_{k})B_{k}\end{aligned}
$$

> [!note]- Remark
> 最末一项 $a_nB_n$ 没有可以与它合并的对应项，所以单独留下。

**Step 3**

$$
\begin{aligned}&\sum\limits_{n+1}^{n+p} a_{k}b_{k}=\sum\limits_{n+1}^{n+p} a_{k}(\Delta B_{n,k}-\Delta B_{n,k-1})\\&\quad =\sum\limits_{n+1}^{n+p} a_{k}\Delta B_{n,k}-\sum\limits_{n+1}^{n+p} a_{k}\Delta B_{n,k-1}\\&\quad =\sum\limits_{n+1}^{n+p} a_{k}\Delta B_{n,k}-\sum\limits_{n}^{n+p-1} a_{k+1}\Delta B_{n,k}\end{aligned}
$$

$$
\begin{aligned}&=a_{n+p}\Delta B_{n,n+p}+\sum\limits_{n+1}^{n+p-1} a_{k}\Delta B_{n,k}-\sum\limits_{n+1}^{n+p-1} a_{k+1}\Delta B_{n,k}\\&\quad =a_{n+p}\Delta B_{n,n+p}-\sum\limits_{n+1}^{n+p-1}\Delta B_{n,k}(a_{k+1}-a_{k})\end{aligned}
$$

> [!note]- Remark
> 这里刻意减去 $B_n$，因为级数收敛时，$B_k$ 本身未必很小，$B_k-B_n$ 却可以对所有 $k>n$ 同时很小。这一步用于[[Abel 引理与部分和估计|Abel 引理与部分和估计]]。

### 积分形式

**Step 1**

设 $A(x)=\sum_{k\le x}a_k$，$f\in C^1[1,n]$。在每个子区间 $[k,k+1)$ 上 $A(x)$ 恒等于 $A(k)$，故

$$
\int_k^{k+1}A(x)f'(x)\,dx=A(k)\bigl(f(k+1)-f(k)\bigr).
$$

对 $k=1,\ldots,n-1$ 求和并整理，即得

$$
\sum_{k=1}^n a_k f(k)=A(n)f(n)-\int_1^n A(x)f'(x)\,dx.
$$

## 证明的直观思路

既然能够控制的是部分和 $B_k$，便将 $b_k$ 改写为相邻部分和之差 $B_k-B_{k-1}$；再把第二个和式的下标平移一格合并同类项，同一 $B_k$ 的系数恰好就是差分 $a_k-a_{k+1}$。

## 复盘

Abel 变换在结构上正是分部积分的离散对应：一个因子改为累积的部分和，另一个因子转而承担差分，参见[[分部求和法（Abel 变换）]]。

例如取 $b_k=(-1)^k$、$a_k=1/k$，变换后权重变为 $a_k-a_{k+1}=1/[k(k+1)]$；此时再取绝对值，面对的已是绝对可求和的 $1/k^2$ 量级。

## 补充

[[van der Corput 差分判据与多项式等分布|等分布的差分判据]]中，若 $z_{n+1}=e^{2\pi i u_n}z_n$，可将 $z_n$ 写成 $b_n(z_{n+1}-z_n)$，其中
$$
b_n=\frac1{e^{2\pi i u_n}-1}=-\frac12-\frac i2\cot(\pi u_n).
$$
当 $u_n$ 单调且全落在同一对相邻整数之间时，$b_n$ 实部恒定，虚部单调，故 $\sum_{n=M}^{N-1}|b_{n+1}-b_n|=|b_N-b_M|$。若跨过整数，余切在两侧的单调性不能连起来用。

## 推广

### 已知平均值时的加权黎曼和

设 $S_n=\sum_{j=1}^n(x_j-L)=o(n)$，$f$ 在 $[0,1]$ 上有界变差。分开有限头部和满足 $|S_k|\le\varepsilon k$ 的尾部，便知 $\max_{k\le n}|S_k|=o(n)$。令 $f_k=f(k/n)$，则
$$
\begin{aligned}
\left|\frac1n\sum_{k=1}^n(x_k-L) f_k\right|
&=\frac1n\left|S_nf_n+\sum_{k=1}^{n-1}S_k(f_k-f_{k+1})\right|\\
&\le \frac{\max_{k\le n}|S_k|}{n}\bigl(|f(1)|+\operatorname{Var}_{[0,1]} f\bigr)=o(1).
\end{aligned}
$$
有界变差函数可写成两个单调函数之差，因而黎曼可积。加回常数部分，原和 $n^{-1}\sum_{k=1}^n x_k f_k$ 趋于 $L\int_0^1f$。这里无需假设各项 $x_k$ 一致有界。

## 可提炼出的技术和思想

振幅变得慢，适合把差分放在振幅上。若连振荡项的部分和也估不出，而相位是高次多项式，可先作[[相位差分与指数和估计|相位差分]]，把部分和的平方化成低次相位的和。

## 应用和例子

### 不同的正整数至少有多大的前缀和

若 $p:\mathbb N\to\mathbb N$ 单射，$w_k$ 非负且不增，则
$$
\sum_{k=1}^N w_k p(k)\ge\sum_{k=1}^N w_k k .
$$
事实上，任意 $j$ 个不同的正整数之和至少为 $1+\cdots+j$。令 $S_j=\sum_{k=1}^j(p(k)-k)\ge0$，由分部求和，
$$
\sum_{k=1}^Nw_k(p(k)-k)
=w_NS_N+\sum_{j=1}^{N-1}(w_j-w_{j+1})S_j\ge0 .
$$
取 $w_k=k^{-2}$，右边的比较级数为调和级数，故没有双射能使 $\sum p(k)/k^2$ 收敛。不等式只要求前缀和占优，逐项的 $p(k)\ge k$ 未必成立。

> [[00 数项级数与无穷乘积总览|03 · 数项级数与无穷乘积]]　›　[[00 数项级数与无穷乘积总览#04 · 交错级数、Abel 变换与振荡求和|交错级数、Abel 变换与振荡求和]]　·　专题内顺序 **03 / 10**

---
[[递减凸权的交错和与半权极限|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[Abel 引理与部分和估计|下一页]]
