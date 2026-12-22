---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 363
---

## proposition

若 $a,b\in\ell^2(\mathbb N)$，指标从一开始，则
$$
\sum_{m,n\ge1}\frac{|a_m b_n|}{m+n}
\le \pi\|a\|_2\|b\|_2 .
$$
特别地，$a_m b_n/(m+n)$ 构成绝对可和族。

## 证明

**Step 1**

令 $w_n=n^{-1/2}$。因 $t^{-1/2}/(m+t)$ 递减，
$$
\sum_{n\ge1}\frac{w_n}{m+n}
\le\int_0^\infty\frac{dt}{\sqrt t(m+t)}
=\frac2{\sqrt m}\int_0^\infty\frac{ds}{1+s^2}
=\pi w_m ,
$$
其中 $t=ms^2$。

**Step 2**

对有限矩形先用 Cauchy–Schwarz，不足的项按零计，
$$
\begin{aligned}
\sum_{m,n}\frac{|a_m b_n|}{m+n}
&\le\left(\sum_{m,n}\frac{|a_m|^2w_n}{(m+n)w_m}\right)^{1/2}
\left(\sum_{m,n}\frac{|b_n|^2w_m}{(m+n)w_n}\right)^{1/2}\\
&\le\pi\|a\|_2\|b\|_2 .
\end{aligned}
$$
每个有限指标集都包含于有限矩形，由[[02 非负族的广义和与可和族的分组|非负族上确界定义]]即得结论。

## 证明的直观思路

直接把两个序列分开做 Cauchy 估计，会留下发散的行和 $\sum_n1/(m+n)$。插入互为倒数的权重，既能使每一行可求和，又能使求和后剩下的 $m^{-1/2}$ 与外面的因子抵消。

## 复盘

同一论证适用于任意对称非负矩阵 $K$。只要找到正权重满足 $\sum_nK_{mn}w_n\le Cw_m$，对应的双线性型就有界，常数不超过 $C$。这是 Schur 检验的对称形式。

## 补充

正文用权 $w_n=n^{-1/2}$ 推出了上界。这个权本身不属于 $\ell^2$，但它的截断恰能检验常数。取 $a_n=b_n=n^{-1/2}$（$n\le N$），其余项为零，记 $H_N=\sum_{n\le N}1/n$。则 $\|a\|_2\|b\|_2=H_N$。

固定 $m\le N$，将递减函数的和与积分反向比较，令 $u=t/m$，
$$
\begin{aligned}
\sum_{n=1}^N\frac1{\sqrt{mn}(m+n)}
&\ge\frac1m\int_{1/m}^{(N+1)/m}\frac{du}{\sqrt u(1+u)}\\
&\ge\frac\pi m-\frac{2}{m^{3/2}}-\frac{2}{\sqrt{m(N+1)}} .
\end{aligned}
$$
最后两项分别估计零点附近和无穷远处少算的积分。对 $m$ 求和时，第一项误差可求和，第二项的总和不超过 $4$。因此
$$
\pi H_N-O(1)\le\sum_{m,n\le N}\frac1{\sqrt{mn}(m+n)}\le\pi H_N .
$$
除以 $H_N\to\infty$，比值趋于 $\pi$。所以再小的常数都不可能对所有平方可和序列成立。

## 可提炼出的技术和思想

对称性使两边可用同一条幂权。[[Schur 检验与加权 Cauchy 不等式|Schur 检验]]解释了为什么在 $n^{-\alpha}$ 中会选 $\alpha=1/2$。换成下文的算术平均矩阵，行列不对称，分别选 $m^{-1/2}$ 与 $(n-1/2)^{-1/2}$，仍能得到范数上界 $2$。要检验这个上界是否最优，只须看下文的截断试验列能否使比值趋近于 $2$。

## 应用和例子

### 离散 Hardy 不等式与算术平均算子的范数

设 $a=(a_n)_{n\ge1}$ 为实或复序列，$b_0=0$，$b_n=(a_1+\cdots+a_n)/n$。则
$$
\sum_{n\ge1}|b_n|^2\le4\sum_{n\ge1}|a_n|^2 .
$$
常数 $4$ 不能减小，故算术平均算子在[[03 任意指标集上的向量值序列空间|平方可和序列空间]]上的范数恰为 $2$。

**Step 1**

由 $a_n=b_n+(n-1)(b_n-b_{n-1})$ 及恒等式
$$
2\operatorname{Re}\bigl((b_n-b_{n-1})\overline{b_n}\bigr)
=|b_n|^2-|b_{n-1}|^2+|b_n-b_{n-1}|^2,
$$
得
$$
\begin{aligned}
2\operatorname{Re}(a_n\overline{b_n})
&=|b_n|^2+n|b_n|^2-(n-1)|b_{n-1}|^2\\
&\quad +(n-1)|b_n-b_{n-1}|^2 .
\end{aligned}
$$

> [!note]- Remark
> 直接对单个平均值使用 Cauchy 不等式，只能得到
> $$
> |b_n|^2\le\frac1n\sum_{k\le n}|a_k|^2.
> $$
> 对 $n$ 求和后，每个固定的 $|a_k|^2$ 都带上发散的调和尾和。保留相邻平均值之差，才会出现可以相消的两项。

**Step 2**

记 $A_N^2=\sum_{n=1}^N|a_n|^2,\ B_N^2=\sum_{n=1}^N|b_n|^2$，其中 $A_N,B_N\ge0$。求和并使用 Cauchy 不等式，
$$
\begin{aligned}
B_N^2+N|b_N|^2+\sum_{n=1}^N(n-1)|b_n-b_{n-1}|^2
&=2\operatorname{Re}\sum_{n=1}^Na_n\overline{b_n}\\
&\le2A_N B_N .
\end{aligned}
$$
若 $B_N=0$ 则显然，否则两边约去 $B_N$，均得 $B_N\le2A_N$。令 $N\to\infty$ 即证。

**Step 3**

固定 $N\ge2$，取 $a_n=\sqrt n-\sqrt{n-1}$（$1\le n\le N$），其余项为零。记 $H_N=\sum_{n=1}^N1/n$。由
$$
\begin{aligned}
b_n&=1/\sqrt n\qquad(1\le n\le N),\\
a_n&=\frac1{\sqrt n+\sqrt{n-1}}\le\frac1{2\sqrt{n-1}}
\quad(2\le n\le N)
\end{aligned}
$$
可知
$$
\frac{\sum_{n\ge1}|b_n|^2}{\sum_{n\ge1}|a_n|^2}
\ge \frac{H_N}{1+H_{N-1}/4}\longrightarrow 4 .
$$
因此即使只考虑非负项，常数 $4$ 也不能减小。

> [!note]- Remark
> 收敛序列的算术平均只需控制极限。若赋范空间中 $s_n\to s$，选 $K$ 使 $k>K$ 时 $\|s_k-s\|<\varepsilon$。对 $n>K$，
> $$
> \left\|\frac1n\sum_{k=1}^ns_k-s\right\|
> \le\frac1n\sum_{k=1}^K\|s_k-s\|+\varepsilon .
> $$
> 先令 $n\to\infty$ 再令 $\varepsilon\downarrow0$，便知平均值仍趋于 $s$。取 $s_n$ 为级数部分和，就得到收敛级数的 Cesàro 求和性质。这里沿用了[[Toeplitz定理：趋集中的加权平均保持极限|Toeplitz 定理]]中分开首段与尾段的办法。平方和估计还需要第一步的消项。

---
[[06 可和族的控制收敛与含参求和|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[08 极大体积内接椭球与接触点分解|下一页]]
