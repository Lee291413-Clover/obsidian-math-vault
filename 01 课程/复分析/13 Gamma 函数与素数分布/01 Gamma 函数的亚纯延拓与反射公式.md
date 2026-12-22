---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 269
---

## theorem

取 $t^{s-1}=e^{(s-1)\log t}$，$t>0$。在 $\Re s>0$ 上

$$
\Gamma(s)=\int_0^\infty e^{-t}t^{s-1}dt
$$

全纯，可亚纯延拓到全平面。它无零点，极点恰为 $-n$，$n=0,1,\ldots$，均为单极点，留数为 $(-1)^n/n!$。作为亚纯函数，

$$
\Gamma(s+1)=s\Gamma(s),\qquad
\Gamma(s)\Gamma(1-s)=\frac{\pi}{\sin\pi s}.
$$

## 证明

**Step 1**　对 $0<\delta\le\Re s\le M$，

$$
|e^{-t}t^{s-1}|\le e^{-t}(t^{\delta-1}+t^{M-1}).
$$

由[[05 含参积分的全纯性与紧集一致控制|含参积分的全纯性]]与分部积分，

$$
\Gamma(1)=1,\qquad \Gamma(s+1)=[-e^{-t}t^s]_0^\infty+s\Gamma(s)=s\Gamma(s).
$$

**Step 2**　当 $\Re s>-m$，$m\in\mathbb N,\ m\ge1$，令

$$
F_m(s)=\frac{\Gamma(s+m)}{\prod_{j=0}^{m-1}(s+j)}.
$$

递推式使相邻两式在重叠域上一致。对 $0\le n<m$，

$$
\operatorname{Res}_{s=-n}F_m
=\frac{(m-n-1)!}{(-1)^n n!(m-1-n)!}=\frac{(-1)^n}{n!}.
$$

**Step 3**　对 $\Re a,\Re b>0$，由[[Beta 与 Gamma 积分|总量与比例换元]]，再令 $x=v/(1+v)$，

$$
\begin{aligned}
\Gamma(a)\Gamma(b)&=\Gamma(a+b)B(a,b),\\
B(a,b)&=\int_0^\infty\frac{v^{a-1}}{(1+v)^{a+b}}\,dv .
\end{aligned}
$$

两重积分绝对收敛，因为取模后积分为 $\Gamma(\Re a)\Gamma(\Re b)$。当 $0<\Re s<1$，取 $a=s,\ b=1-s$，令 $v=e^u$。由[[16 矩形围道与指数函数的虚周期|虚周期矩形积分]]，

$$
\Gamma(s)\Gamma(1-s)=\Gamma(1)\int_{\mathbb R}\frac{e^{su}}{1+e^u}du
=\frac{\pi}{\sin\pi s}.
$$

再由[[04 恒等定理与解析延拓|恒等定理]]亚纯延拓。非整数处乘积非零，正整数处 $\Gamma(n+1)=n!$，故无零点。

> [!note]- Remark
> 递推式在 $s=0$ 应读作 $\lim_{s\to0}s\Gamma(s)=1$。在 $s=-n,\ n\ge1$ 处，两边主部相同。亚纯恒等式在这些点比较的是 Laurent 展开。

## 证明的直观思路

在左半平面直接给积分的发散部分取极限，根本不能恢复函数值。问题只发生在零端。把参数向右平移一格相当于在被积函数中多乘一个 $t$，分部积分恰把这个改善收敛性的因子换成了参数 $s$。倒过来除以 $s$，也就解释了第一处极点从何而来。

## 复盘

若想知道各极点的留数由什么决定，可在 $1$ 处分开积分。最初在右半平面上逐项积分，有

$$
\Gamma(s)=\sum_{n\ge0}\frac{(-1)^n}{n!(s+n)}
+\int_1^\infty e^{-t}t^{s-1}dt .
$$

第二项整，级数在 $|s|\le R$ 中从 $n>2R$ 起各项模至多为 $2/(n!n)$。各极点的留数就是 $e^{-t}$ 在零端的 Taylor 系数。这是[[10 Mellin 变换、振荡积分与端点导数|Mellin 变换]]中端点展开和极点对应的最简单实例。

## 补充

### 阶乘递推还缺什么条件

仅有 $F(1)=1$ 和 $F(x+1)=xF(x)$ 不能唯一确定阶乘的正实延拓。例如 $F(x)=\Gamma(x)e^{\sin(2\pi x)}$ 满足两式，在所有正整数处都与 $\Gamma$ 相同。再要求 $F>0$ 且 $\log F$ 凸，解便唯一。这是 Bohr–Mollerup 定理。

先由[[31 Young 不等式与测度空间上的 Hölder 不等式|Hölder 不等式]]对积分中两份正函数取幂，得

$$
\Gamma((1-t)x+ty)
\le\Gamma(x)^{1-t}\Gamma(y)^t,\qquad x,y>0,\ 0<t<1.
$$

再设 $\phi=\log F$ 凸。固定 $0<x\le1$，取整数 $n\ge2$。比较 $[n-1,n]$、$[n,n+x]$ 和 $[n,n+1]$ 上的割线斜率，

$$
\log(n-1)\le\frac{\phi(n+x)-\phi(n)}x\le\log n .
$$

由递推 $F(n)=(n-1)!$，$F(n+x)=x(x+1)\cdots(x+n-1)F(x)$，故

$$
\frac{(n-1)!(n-1)^x}{x(x+1)\cdots(x+n-1)}
\le F(x)\le
\frac{(n-1)!\,n^x}{x(x+1)\cdots(x+n-1)}.
$$

$\Gamma(x)$ 也在同一对界之间。两界之比 $(n/(n-1))^x\to1$，所以 $F(x)=\Gamma(x)$。递推使等式延至全部正实数。若另有右半平面上的全纯延拓，恒等定理随即确定所有复变量的值。

## 应用和例子

由 $\Gamma(\bar s)=\overline{\Gamma(s)}$ 和反射公式，

$$
\Gamma(1/2)=\sqrt\pi,\quad
|\Gamma(1/2+it)|^2=\frac{\pi}{\cosh(\pi t)},\quad
|\Gamma(1+it)|^2=\frac{\pi t}{\sinh(\pi t)} .
$$

最后一式来自 $\Gamma(1+it)=it\,\Gamma(it)$，$t=0$ 取连续值。反射公式还让[[02 倒 Gamma 函数的规范乘积与增长阶|倒 Gamma 函数]]在负半整数的增长可由正实轴上的阶乘估计。

---
[[12 复参数 Laplace 方法与一维驻相法|上一页]]　·　[[复分析导读|复分析目录]]　·　[[02 倒 Gamma 函数的规范乘积与增长阶|下一页]]
