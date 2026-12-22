---
tags:
  - math
  - 数学分析
  - 类型/判别
  - 细讲
知识大类: "函数列与函数项级数"
大类序号: 7
专题: "Fourier 级数与三角逼近"
专题序号: 7
专题内顺序: 4
专题内总数: 4
顺序: 299
---

## theorem

设 $f$ 是 $2\pi$ 周期可积函数。固定 $x$，若存在 $s$ 和 $0<\delta<\pi$，使
$$
\int_0^\delta\frac{|f(x+t)+f(x-t)-2s|}{t}\,dt<\infty,
$$
则对称 Fourier 部分和 $S_nf(x)\to s$。特别地，若 $f(x\pm t)$ 在 $t\downarrow0$ 时各自与单侧极限 $L_\pm$ 相差 $O(t^\alpha)$，$\alpha>0$，则和为 $(L_++L_-)/2$。

## 证明

**Step 1**　由[[Fourier 部分和、Dirichlet 核与 Fejér 平均|Dirichlet 核的卷积表示]]，$D_n$ 为偶函数且 $\int_0^\pi D_n(t)\,dt=\pi$。先用这个恒等式减去常数 $s$，再把左右半段合并，
$$
S_nf(x)-s=\frac1{2\pi}\int_0^\pi
\frac{f(x+t)+f(x-t)-2s}{\sin(t/2)}
\sin((n+1/2)t)\,dt.
$$

**Step 2**　记 $A(t)=f(x+t)+f(x-t)-2s$。分开原点附近和其余部分，
$$
\int_0^\pi\frac{|A(t)|}{\sin(t/2)}\,dt
\le\pi\int_0^\delta\frac{|A(t)|}t\,dt
+\frac1{\sin(\delta/2)}\int_\delta^\pi|A(t)|\,dt<\infty .
$$

**Step 3**　记 $g(t)=A(t)/\sin(t/2)$，$N=n+1/2$。任取 $\varepsilon>0$，选区间阶梯函数 $v=\sum_{j=1}^m c_j\mathbf1_{[a_j,b_j]}$ 使 $\|g-v\|_1<\varepsilon$。则
$$
\begin{aligned}
2\pi|S_nf(x)-s|
&\le \|g-v\|_1+\sum_{j=1}^m|c_j|
 \left|\frac{\cos(Na_j)-\cos(Nb_j)}N\right|\\
&\le\varepsilon+\frac2N\sum_{j=1}^m|c_j|.
\end{aligned}
$$
先固定 $v$ 令 $n\to\infty$，再令 $\varepsilon\downarrow0$，即得收敛。若两侧误差为 $O(t^\alpha)$，取 $2s=L_++L_-$，则 $|A(t)|/t=O(t^{\alpha-1})$ 在零点附近可积。

## 证明的直观思路

若直接对 Dirichlet 核取绝对值，分母在原点附近近似 $t/2$，估计中会出现不可积的 $1/t$。核是偶函数，因而它在同一距离处只看见左右函数值的和。先减去这个和的极限，恰好有机会抵消分母的奇性。其余地方不受奇性影响，只靠振荡就能使贡献消失。

## 复盘

这里的[[Riemann–Lebesgue引理：绝对可积函数的振荡积分趋零|Riemann–Lebesgue 引理]]用于已消去奇性的振幅。把绝对值过早放到左右两项上，可能破坏它们在零点的相消。

若 $f,g$ 在 $x$ 的一个邻域内几乎处处相同，对差函数取 $s=0$，立得 $S_nf(x)-S_ng(x)\to0$。这就是局部化原理，区间外的函数值即便完全不同也无妨。若只把 $f(x)$ 本身改成另一个数，所有系数都不变。比如 $\operatorname{sgn}(\sin x)$ 的 Fourier 级数在 $0$ 处收敛到零，与该点怎样赋值无关。

## 补充

### Dini 条件失败，部分和仍可收敛

在 $0<|t|\le\pi$ 上令 $f(t)=1/\log(e\pi/|t|)$，补 $f(0)=0$ 后作 $2\pi$ 周期延拓。它连续且为偶函数。在零点取 $s=0$，Dini 积分含有
$$
\int_0^\delta\frac{dt}{t\log(e\pi/t)}=\infty .
$$
但 $S_nf(0)\to0$。记 $N=n+1/2$，将正文第一步的积分在 $\delta$ 处分开。远端由 Riemann–Lebesgue 引理趋零。近端写成
$$
\frac1\pi\int_0^\delta w(t)\frac{\sin Nt}{t}\,dt,\qquad
w(t)=f(t)\frac{t}{\sin(t/2)} .
$$
两个因子都非负递增，$w(0+)=0$。又 $H_N(t)=\int_0^{Nt}(\sin v)/v\,dv$ 由[[Dirichlet 积分的 Laplace 参数法|Dirichlet 积分的收敛]]一致有界，记界为 $C$。分部积分后近端绝对值不超过 $2Cw(\delta)/\pi$，与 $n$ 无关。令 $\delta\downarrow0$ 即得结论。Dini 条件先取绝对值，这个例子则保留了振荡带来的抵消。

## 可提炼出的技术和思想

若积分核是偶函数，先按[[对称换元消元法|对称换元]]把左右两端配成一个和，再减去需要恢复的常数。此后才估绝对值。若两侧的误差本来异号，过早分开估计就会把可积条件无端加强。

> [[00 函数列与函数项级数总览|07 · 函数列与函数项级数]]　›　[[00 函数列与函数项级数总览#07 · Fourier 级数与三角逼近|Fourier 级数与三角逼近]]　·　专题内顺序 **04 / 04**

---
[[连续函数的周期化与 Poisson 求和公式|上一页]]　·　[[数学分析导读|数学分析导读]]
