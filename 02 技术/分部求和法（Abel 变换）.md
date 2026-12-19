---
tags:
- math
- 类型/技术
- tool_idea
- 细讲
---

处理乘积级数 $\sum a_k b_k$ 时，若 $b_k$ 剧烈振荡但部分和易于估计，而 $a_k$ 本身未必绝对可求和、变化却很平缓，就可以设法把差分算子转移到 $a_k$ 上。

## 从三项看出公式

令部分和 $B_k=\sum_{j=m}^kb_j$（约定 $B_{m-1}=0$），以 $m=1$ 的前三项为例展开：

$$
\begin{aligned}&a_1B_1+a_2(B_2-B_1)+a_3(B_3-B_2)\\&\quad =(a_1-a_2)B_1+(a_2-a_3)B_2+a_3B_3.\end{aligned}
$$

按相同 $B_k$ 合并系数，便得到 [[15 Abel 变换与振荡求和|Abel 变换]] 及其直接可用的上界估计：

$$
\left|\sum_{k=m}^n a_k b_k\right|\le\max_{m\le k\le n}|B_k|\left(|a_n|+\sum_{k=m}^{n-1}|a_{k+1}-a_k|\right).
$$

若 $a_k\downarrow0$，括号内的变差经[[望远镜求和]]恰好化简为 $a_m$，于是尾和的大小完全受控于 $a_m$ 与部分和的上界。

## 例子

考虑级数 $\sum_{k\ge1} e^{ikx}/k$，取 $a_k=1/k$、$b_k=e^{ikx}$。只要 $x\notin2\pi\mathbb Z$，等比求和便得

$$
|B_k|=\left|e^{imx}\frac{1-e^{i(k-m+1)x}}{1-e^{ix}}\right|\le\frac2{|1-e^{ix}|}.
$$

在区间 $[\delta,2\pi-\delta]$（$0<\delta<\pi$）上，$|1-e^{ix}|=2\sin(x/2)\ge 2\sin(\delta/2)$，故尾和至多为 $1/[m\sin(\delta/2)]$，级数从而一致收敛。反之，若允许 $x$ 趋近 $0$，对每个固定 $m$ 取 $x=1/(10m)$，则从 $m$ 到 $2m$ 各项的实部均至少为 $\cos(1/5)/k$，这段尾和具有正下界，不可能一致趋于 $0$。

## 同一件事的连续版本

对应的连续形式是分部积分：将 $\int a\,dB$ 改写为端点项减去 $\int B\,da$。当原函数 $B$ 一致有界时，剩余工作只需控制 $a$ 的总变差，详见[[37 有界变差的分部积分|有界变差的分部积分]]与[[06 含参反常积分的 Abel 与 Dirichlet 判别|含参反常积分的 Abel 与 Dirichlet 判别]]。
