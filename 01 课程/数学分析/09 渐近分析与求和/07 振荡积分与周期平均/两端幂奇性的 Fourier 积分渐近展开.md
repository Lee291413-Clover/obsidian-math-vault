---
tags:
  - math
  - 数学分析
  - 类型/方法
  - 细讲
知识大类: "渐近分析与求和"
大类序号: 9
专题: "振荡积分与周期平均"
专题序号: 7
专题内顺序: 2
专题内总数: 9
顺序: 401
---

## theorem

设 $a<b,\ \lambda,\mu>0$，$m$ 为正整数，$f\in C^m[a,b]$。记
$$
A(u)=(b-a-u)^{\mu-1}f(a+u),\qquad
B(u)=(b-a-u)^{\lambda-1}f(b-u)
$$
为两端附近由区间内部取值的函数。则 $s\to+\infty$ 时，
$$
\begin{aligned}
&\int_a^b e^{isx}(x-a)^{\lambda-1}(b-x)^{\mu-1}f(x)\,dx\\
={}&e^{isa}\sum_{j=0}^{m-1}
\frac{A^{(j)}(0)\Gamma(j+\lambda)e^{i\pi(j+\lambda)/2}}{j!\,s^{j+\lambda}}\\
&+e^{isb}\sum_{j=0}^{m-1}
\frac{B^{(j)}(0)\Gamma(j+\mu)e^{-i\pi(j+\mu)/2}}{j!\,s^{j+\mu}}
+O(s^{-m}).
\end{aligned}
$$
这里只把幂次严格低于 $m$ 的项看作已确定的渐近系数。

## 证明

**Step 1**　取 $0<3\delta<b-a$，设 $\chi$ 光滑，$u\le\delta$ 时为一，$u\ge2\delta$ 时为零。将振幅分别乘以
$$
\chi(x-a),\quad\chi(b-x),\quad1-\chi(x-a)-\chi(b-x).
$$
第三项在两端附近恒零，分部积分 $m$ 次后为 $O(s^{-m})$。

> [!note]- Remark
> 取 $\rho(t)=e^{-1/t}$（$t>0$），$t\le0$ 时置零。正半轴上每阶导数都是 $1/t$ 的多项式乘 $e^{-1/t}$，趋近零时均比任意正幂更小。故可取 $\chi(u)=\rho(2\delta-u)/(\rho(2\delta-u)+\rho(u-\delta))$，分母始终为正。

**Step 2**　左端令 $u=x-a$，写
$$
A(u)=\sum_{j<m} A^{(j)}(0)u^j/j!+R(u).
$$
对各阶导数分别用 Taylor 公式，有 $R^{(k)}(u)=O(u^{m-k})$（$0\le k\le m$）。令 $H(u)=\chi(u)u^{\lambda-1}R(u)$，则
$$
H^{(k)}(u)=O(u^{m+\lambda-1-k}).
$$
所以前 $m-1$ 阶及零阶的端值都为零，$H^{(m)}$ 可积。在 $[\varepsilon,2\delta]$ 上分部积分 $m$ 次，再令 $\varepsilon\downarrow0$，余项为 $O(s^{-m})$。

**Step 3**　由[[11 端点幂函数的 Laplace 积分与光滑截断|带光滑截断的端点幂积分]]，对 $\nu>0$，
$$
\int_0^\infty e^{\pm isu}u^{\nu-1}\chi(u)\,du
=\Gamma(\nu)e^{\pm i\pi\nu/2}s^{-\nu}+O(s^{-m}).
$$
左端各项取 $\nu=j+\lambda$ 和正号。右端换元 $u=b-x$，同样处理 $B$，取 $\nu=j+\mu$ 和负号，合并即得。

## 证明的直观思路

[[Riemann–Lebesgue引理：绝对可积函数的振荡积分趋零|Riemann–Lebesgue 引理]]只能说明极限为零。若直接分部积分，负幂在端点的边界项甚至没有意义。用截断把两个端点分开后，在每端只展开光滑的那一部分，奇异幂连同振荡一起精确积分。每减去一阶，余项就多一阶消失，最终足够分部积分。

## 复盘

两端的相位方向相反。若用 $x$ 而非向内的 $u$ 写右端导数，还要乘 $(-1)^j$。当 $\lambda=\mu=1$ 时首项恰为 $(e^{isb}f(b)-e^{isa}f(a))/(is)$，可借此核对符号。对称区间上两端等强的贡献相加会出现余弦振荡，如[[07 Bessel 函数的端点贡献与振荡渐近|Bessel 函数的两端贡献]]。

## 其它视角

### 半圆权的余弦积分为何多衰减半阶

记 $w(x)=\sqrt{1-x^2}$，$0\le x\le1$。因 $w$ 绝对连续且 $\int_0^1|w'|=1$，一次分部积分便得
$$
\left|\int_0^1 w(x)\sin(kx)\,dx\right|\le2/k .
$$
换成余弦以后，两端的边界项都消失，余下
$$
\int_0^1 w(x)\cos(kx)\,dx
=\frac1k\int_0^1\frac{x\sin(kx)}{\sqrt{1-x^2}}\,dx .
$$
对 $k>1$，令 $b=1-1/k$。末段按绝对值估计，积分不超过 $\sqrt{1-b^2}\le\sqrt{2/k}$。前段令 $g(x)=x/\sqrt{1-x^2}$，它非负递增，分部积分给出
$$
\left|\int_0^b g(x)\sin(kx)\,dx\right|
\le\frac{g(b)+\int_0^bg'(x)\,dx}k
=\frac{2g(b)}k\le\frac2{\sqrt k}.
$$
再乘外面的 $1/k$ 即得余弦积分为 $O(k^{-3/2})$。这也指出直接对 $w$ 分部积分两次会在哪里失败，$w'$ 在右端点并无有限极限。

## 可提炼出的技术和思想

若两端奇性的幂次相同，不能先把两端分别取绝对值再判定主项。先用[[局部化与穷竭|局部化]]分出两个端点，保留各自的相位 $e^{isa},e^{isb}$，相加之后再看是否存在抵消。

> [[00 渐近分析与求和总览|09 · 渐近分析与求和]]　›　[[00 渐近分析与求和总览#07 · 振荡积分与周期平均|振荡积分与周期平均]]　·　专题内顺序 **02 / 09**

---
[[Riemann–Lebesgue引理：绝对可积函数的振荡积分趋零|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[平方可积函数的 Fourier 变换与正算子的可逆性|下一页]]
