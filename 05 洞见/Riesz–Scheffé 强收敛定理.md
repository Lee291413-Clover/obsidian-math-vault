---
tags:
- math
- 类型/洞见
- 细讲
---

设 $1\le p<\infty$，$f_n,f\in L^p$ 且 $f_n\to f$ 几乎处处。若同时有范数收敛 $\|f_n\|_p\to\|f\|_p$，则必有强收敛 $\|f_n-f\|_p\to0$——前者只是两个实数的接近，后者却是函数在 $L^p$ 距离下的收敛。

## 直观理解

仅看范数（长度），$f$ 与 $-f$ 并无区别；而仅看逐点收敛，尽管每个固定位置上的值都趋于 $f(x)$，函数列仍可能在越来越窄的区域上藏起尖峰或逃往无穷远。一旦 $p$ 次方总积分恰好收敛到 $\|f\|_p^p$，就没有多余的 $L^p$ 质量可供这些异常行为藏身。

## 证明思路

用不等式 $|f_n-f|^p\le 2^{p-1}(|f_n|^p+|f|^p)$ 为误差构造一个非负上界。右端中 $|f|^p$ 固定可积，而 $|f_n|^p$ 虽然随 $n$ 变动，其积分却有已知极限 $\|f\|_p^p$。这正好契合广义控制收敛定理，也可以更直接地把「上界减误差」凑成非负函数后套用 Fatou 引理。

## 证明

**Step 1**　构造非负辅助函数 $u_n-v_n$。令 $u_n:=2^{p-1}(|f_n|^p+|f|^p)$，$v_n:=|f_n-f|^p$。由 $t\mapsto t^p$（$p\ge 1$）在 $[0,\infty)$ 上的凸性，有：

$$
\left(\frac{|f_n|+|f|}{2}\right)^p \le \frac{|f_n|^p+|f|^p}{2} \implies 0 \le v_n = |f_n-f|^p \le (|f_n|+|f|)^p \le 2^{p-1}(|f_n|^p+|f|^p) = u_n,
$$

因此 $u_n - v_n \ge 0$ 处处成立。

**Step 2**　对非负函数列 $u_n-v_n$ 应用 [[30 Fatou 引理|Fatou 引理]]。由 $f_n\to f$ 几乎处处可得 $u_n-v_n\to 2^p|f|^p - 0 = 2^p|f|^p$ 几乎处处；同时由范数收敛 $\|f_n\|_p\to\|f\|_p$ 知 $\int u_n = 2^{p-1}(\|f_n\|_p^p+\|f\|_p^p)\to 2^p\|f\|_p^p$，于是：

$$
\begin{aligned}
2^p\|f\|_p^p = \int \liminf_{n\to\infty}(u_n - v_n) &\le \liminf_{n\to\infty}\int (u_n - v_n) \\
&= \lim_{n\to\infty}\int u_n - \limsup_{n\to\infty}\int v_n \\
&= 2^p\|f\|_p^p - \limsup_{n\to\infty}\|f_n-f\|_p^p.
\end{aligned}
$$

**Step 3**　消去有限常数项得出强收敛。因 $f\in L^p$，两端共同项 $2^p\|f\|_p^p<\infty$ 可直接消去：

$$
\limsup_{n\to\infty}\|f_n-f\|_p^p \le 0 \implies \lim_{n\to\infty}\|f_n-f\|_p = 0.
$$

这正是[[45 可变控制函数与广义 DCT|可变控制函数与广义 DCT]]中的核心估计。

## 还可以放宽什么

若把几乎处处收敛放宽为依测度收敛，结论仍然成立：对任意子列，先由 [[17 Riesz 子列定理|Riesz 子列定理]] 抽出几乎处处收敛的子子列；范数收敛自动保持，因此该子子列强收敛到 $f$。再借助[[子列反证法]]，即知整列强收敛。

不过 $p=\infty$ 时结论失效：在 $(0,1)$ 上取 $f\equiv1$ 及 $f_n=\mathbf1_{[1/n,1)}$（$n\ge2$），两者范数恒为 $1$ 且逐点收敛，但 $\|f_n-f\|_\infty$ 恒等于 $1$。可对照[[08 一致极限与范数换序|一致极限与范数换序]]。
