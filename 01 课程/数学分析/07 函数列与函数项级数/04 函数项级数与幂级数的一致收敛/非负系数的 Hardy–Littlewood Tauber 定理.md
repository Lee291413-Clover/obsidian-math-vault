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
专题内顺序: 7
专题内总数: 9
顺序: 284
---

## theorem

设 $a_n\ge0$，$\rho>0$，$0\le L<\infty$。若 $0<r<1$ 时幂级数收敛且
$$
\lim_{r\uparrow1}(1-r)^\rho\sum_{n\ge0}a_n r^n=L,
$$
则
$$
\lim_{N\to\infty}\frac1{N^\rho}\sum_{n=0}^N a_n=\frac{L}{\Gamma(\rho+1)} .
$$

连续情形，若 $f\ge0$ 局部可积，$F(s)=\int_0^\infty e^{-st}f(t)\,dt$ 在 $s>0$ 有限，且 $s^\rho F(s)\to L$（$s\downarrow0$），则
$$
\lim_{X\to\infty}X^{-\rho}\int_0^X f(t)\,dt=\frac{L}{\Gamma(\rho+1)} .
$$

## 证明

**Step 1**　令 $r=e^{-s}$，因 $(1-e^{-s})/s\to1$，离散情形也可写成 $s^\rho F(s)\to L$，其中 $F(s)=\sum a_n e^{-sn}$。对 $[0,1]$ 上有界的分段连续函数 $g$，记
$$
T_s(g)=s^\rho\sum_{n\ge0}a_n e^{-sn}g(e^{-sn}),\qquad
T(g)=\frac{L}{\Gamma(\rho)}\int_0^\infty e^{-u}g(e^{-u})u^{\rho-1}\,du .
$$
连续情形将 $T_s$ 中的和改成 $\int_0^\infty f(t)e^{-st}g(e^{-st})\,dt$，仍乘 $s^\rho$。两种情形的 $T_s$ 都保持不等号。

**Step 2**　对 $g(y)=y^k$，$k=0,1,\ldots$，只需改变参数，
$$
T_s(g)=s^\rho F((k+1)s)\longrightarrow\frac{L}{(k+1)^\rho}=T(g).
$$
最后一个等号是[[Gamma 积分与阶乘|Gamma 积分]]中令 $v=(k+1)u$。由线性性，对多项式也成立。若 $g$ 连续，由[[Bernstein 多项式与连续函数的一致逼近|Bernstein 多项式逼近]]取 $\|g-P\|_\infty\le\varepsilon$。于是
$$
|T_s(g)-T(g)|\le |T_s(P)-T(P)|+\varepsilon(T_s(1)+T(1)).
$$
因 $T_s(1)\to L$，先令 $s\downarrow0$，再令 $\varepsilon\downarrow0$，得到一切连续 $g$ 的结论。

**Step 3**　要把指数权去掉并恰好截在 $1/s$，取 $c=e^{-1}$，
$$
g(y)=
\begin{cases}0,&0\le y<c,\\ 1/y,&c\le y\le1.\end{cases}
$$
它在 $c$ 处跳跃。取 $0<\delta<\min(c,1-c)$，把 $\mathbf1_{[c,1]}$ 分别换成从 $c$ 到 $c+\delta$、从 $c-\delta$ 到 $c$ 线性升至一的连续函数，左侧置零、右侧置一。再各除以 $y$，零点处取零，得到连续的 $g_-\le g\le g_+$。令 $y=e^{-u}$，利用两者只在跳点附近有差别，得
$$
0\le T(g_+-g_-)\le\frac{L}{\Gamma(\rho)(c-\delta)}
\int_{c-\delta}^{c+\delta}(-\ln y)^{\rho-1}\,dy
\xrightarrow[\delta\downarrow0]{}0 .
$$
固定 $\delta$，由非负性保序，对两个连续函数用第二步，
$$
T(g_-)\le\liminf_{s\downarrow0}T_s(g)
\le\limsup_{s\downarrow0}T_s(g)\le T(g_+) .
$$
又 $T(g_-)\le T(g)\le T(g_+)$。再令 $\delta\downarrow0$，两界之差趋零，故 $T_s(g)\to T(g)$。

> [!note]- Remark
> 跳点 $c$ 必须归到右侧，才能把截断端点的项算进去。离散情形 $s=1/N$ 时，$e^{-sN}=c$，若用 $\mathbf1_{(c,1]}$，得到的就是只到 $N-1$ 的和。

**Step 4**　$e^{-u}g(e^{-u})=\mathbf1_{[0,1]}(u)$，所以
$$
T(g)=\frac{L}{\Gamma(\rho)}\int_0^1u^{\rho-1}\,du
=\frac{L}{\Gamma(\rho+1)}.
$$
在 $T_s(g)$ 中分别令 $s=1/N$ 或 $s=1/X$，就是所求的截断和与积分。

## 证明的直观思路

从指数权过渡到一个硬截断，直接相减往往留下与主项同阶的误差。但已知的是参数趋零时的极限，参数换成 $2s,3s,\ldots$ 也一样知道。于是所有指数权的有限线性组合都能处理。在 $y=e^{-st}$ 这个变量里，它们恰好提供多项式。从连续函数走到截断函数时，只需再控制一个跳点。

## 复盘

$\rho=1$ 时，$(1-r)\sum a_n r^n\to L$ 推出算术平均趋于 $L$。不加条件还不能推出 $a_n\to L$。例如 $a_n=1+(-1)^n$。若另知 $a_n$ 单调，则可用相邻两段的平均从两侧逼近单项。这个区别也能从[[正系数幂级数的渐近比较定理|系数向和函数的渐近比较]]看出。

## 补充

[[单侧下界下的 Tauber 定理|单侧 Tauber 定理]]将 $tf(t)$ 加上常数变为非负函数，取 $\rho=1$ 恰好能还原其算术平均。

## 高阶/现代视角

### 放大指标后，质量如何分布

在离散情形记 $F(s)=\sum_{n\ge0}a_n e^{-sn}$。对 $X>0$，在每个 $n/X$ 处放质量 $a_n/X^\rho$，记所得测度为 $\mu_X$。对于 $u>0$，
$$
\int_0^\infty e^{-ut}\,d\mu_X(t)
=X^{-\rho}F(u/X)\longrightarrow Lu^{-\rho}
=\int_0^\infty e^{-ut}\frac{Lt^{\rho-1}}{\Gamma(\rho)}\,dt .
$$
这解释了极限密度中的幂次和 Gamma 因子。$\mu_X$ 的总质量可以无穷大，不能直接拿常数一作检验。正文先乘 $e^{-t}$ 再把 $t$ 换成 $y=e^{-t}$，正好把它变成紧区间上的有限测度。

具体地，对任意连续且有紧支集的 $\varphi$，取 $g(y)=\varphi(-\log y)/y$（$y>0$）并令 $g(0)=0$。它在零点附近恒为零，故可在正文第二步中使用。于是
$$
\int\varphi\,d\mu_X\longrightarrow
\frac{L}{\Gamma(\rho)}\int_0^\infty\varphi(t)t^{\rho-1}\,dt .
$$
极限测度在单点上没有质量，用连续函数从上、下夹住区间的示性函数就能取极限。例如 $0<a<b$ 时，
$$
X^{-\rho}\sum_{aX<n\le bX}a_n
\longrightarrow\frac L{\Gamma(\rho+1)}(b^\rho-a^\rho).
$$
这能预测长度与 $X$ 同阶的区段中有多少质量。若区段只含一项，正文里奇偶交替的例子说明同样的推论不再成立。

## 可提炼出的技术和思想

把指标条件改写为 $y=e^{-st}$ 上的门槛后，先用[[连续截断法|连续截断]]夹住跳跃，再以多项式逼近。若变换后的测度总量无界，要留出一个可积的指数权吸收逼近误差，不能直接把一致误差乘上总质量。

> [[00 函数列与函数项级数总览|07 · 函数列与函数项级数]]　›　[[00 函数列与函数项级数总览#04 · 函数项级数与幂级数的一致收敛|函数项级数与幂级数的一致收敛]]　·　专题内顺序 **07 / 09**

---
[[Abel 和还原为普通和的 Tauber 判据|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[单侧下界下的 Tauber 定理|下一页]]
