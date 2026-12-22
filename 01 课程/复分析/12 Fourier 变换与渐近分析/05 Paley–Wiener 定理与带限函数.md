---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 261
---

## theorem

设 $f:\mathbb R\to\mathbb C$ 连续且 $|f(x)|\le A/(1+x^2)$，$B\ge0$。以下条件等价。
1. $\widehat f(\xi)=0$ 当 $|\xi|>B$。
2. $f$ 有整延拓 $F$，且 $|F(z)|\le Ce^{B|z|}$。
3. $f$ 有整延拓 $F$，且 $|F(x+iy)|\le C'e^{B|y|}$。

角频率带宽为 $B$，若用 $e^{-2\pi ix\nu}$，普通频率带宽为 $M=B/(2\pi)$。满足第一条的函数称为带限函数。

## 直观理解

有限频带中的每个波 $e^{iz\xi}$，在实方向只改相位，在虚方向最多以 $e^{B|y|}$ 增长。反过来，若只知道整函数在圆周上的最大增长，未必一眼能看出沿水平线是否可积。这里必须先分清两个方向的作用。

## 证明

**Step 1**　由第一条，$\widehat f$ 连续紧支，故可积。由[[44 高斯核逼近与 Fourier 反演定理|Fourier 反演]]和[[05 含参积分的全纯性与紧集一致控制|参数积分的全纯性]]，

$$
F(z)=\frac1{2\pi}\int_{-B}^B\widehat f(\xi)e^{iz\xi}\,d\xi,\qquad
|F(x+iy)|\le\frac{\|\widehat f\|_1}{2\pi}e^{B|y|}.
$$

所以第一条推出第三条，第三条显然推出第二条。

**Step 2**　设第二条成立，取 $D=\max(1,A,C)$。在上半平面令 $H(z)=F(z)e^{iBz}/D$，在下半平面改用 $e^{-iBz}$。于各自的实、虚坐标半轴上均有 $|H|\le1$，象限内 $|H|\le e^{B|z|}$。由[[13 扇形域的 Phragmén–Lindelöf 原理与三线引理|直角域的 Phragmén–Lindelöf 原理]]，因 $1<2$，四个象限均有 $|H|\le1$，得第三条。

**Step 3**　设第三条成立，固定 $\xi>B$。在闭下半平面取

$$
F_\epsilon(z)=\frac{F(z)}{(1+i\epsilon z)^2},\qquad
|F_\epsilon(x-iy)|\le\frac{C'e^{By}}{(1+\epsilon y)^2+\epsilon^2x^2}\quad(y\ge0).
$$

分母零点 $i/\epsilon$ 在上半平面。对任意固定 $y>0$，两条竖边积分为 $O_{\epsilon,y}(R^{-2})$。由[[02 水平带上的全纯延拓、Fourier 衰减与反演|矩形移线]]，

$$
|\widehat{F_\epsilon|_{\mathbb R}}(\xi)|
\le C'e^{-(\xi-B)y}\int_{\mathbb R}\frac{dx}{1+\epsilon^2x^2}
=\frac{\pi C'}{\epsilon}e^{-(\xi-B)y}\to0\qquad(y\to\infty).
$$

**Step 4**　在实轴 $|F_\epsilon(x)|\le|f(x)|$，支配收敛使 $\widehat f(\xi)=0$。若 $\xi<-B$，改取 $(1-i\epsilon z)^{-2}$，向上移 $y$，上界变成 $(\pi C'/\epsilon)e^{-(|\xi|-B)y}$，同理成立。

> [!note]- Remark
> 必须先固定 $\epsilon$ 再令 $y\to\infty$。辅助函数在另一半平面有极点，所用的每个矩形都只能位于选定的一侧。

## 证明的直观思路

想让 $|\xi|>B$ 的频率消失，自然会把积分线一直推到无穷远。可若直接使用 $Ce^{B|z|}$，同一条水平线上也可能出现 $e^{B|x|}$，连积分都无法估计。象限原理去掉水平方向的指数增长，分母再补上水平可积性。先解决增长的方向，才能用两种指数的大小关系决定支集。

## 复盘

$f(z)=(\sin(cz)/z)^2$ 在零点取 $c^2$，$c>0$。对 $|z|\ge1$ 由正弦的指数形式得 $|f(z)|\le e^{2c|\Im z|}$，单位盘内有界，故带宽至多 $2c$。沿虚轴 $f(iy)=\sinh^2(cy)/y^2$，增长指数恰为 $2c$，由第一步带宽不能更小。

## 补充

由第一步逐次求导，

$$
a_n=\frac{F^{(n)}(0)}{n!}
=\frac{i^n}{2\pi n!}\int_{-B}^B \xi^n\widehat f(\xi)\,d\xi,\qquad
\limsup_n(n!|a_n|)^{1/n}\le B .
$$

若只知这个系数条件，每个 $\epsilon>0$ 都有 $n!|a_n|\le C_\epsilon(B+\epsilon)^n$，从而 $|F(z)|\le C_\epsilon e^{(B+\epsilon)|z|}$。实轴仍有原衰减条件时，对每个 $B+\epsilon$ 用本定理，再取支集交，仍为 $[-B,B]$ 内的带限函数。系数的另一种解释见[[07 指数型整函数的 Borel 变换与频谱跳跃|Borel 变换及其割线跳跃]]。

## 高阶/现代视角

### 带宽与等距采样

在本页的衰减条件下，若 $B>0$，只知道间距为 $h=\pi/B$ 的样本 $f(nh)$，就能恢复整条函数。这个间距来自频率区间 $[-B,B]$ 的长度。

**Step 1**　把 $\widehat f|_{[-B,B]}$ 作周期 $2B$ 的延拓。因 $\widehat f$ 连续且在区间外为零，两端都为零。按 $e^{-inh\xi}$ 展开时，由反演公式，系数为

$$
c_n=\frac1{2B}\int_{-B}^B\widehat f(\xi)e^{inh\xi}\,d\xi
=h f(nh).
$$

由 $|f(x)|\le A/(1+x^2)$ 知 $\sum_n|c_n|<\infty$。级数一致收敛，和函数与原函数之差的全部 Fourier 系数为零，故差恒为零。这里可将 $h\xi$ 作为角变量，对差用[[17 圆周 Fourier 系数与全纯边界值|圆周上的 Poisson 平均]]，每个半径的平均都为零，令半径趋于一即可。

**Step 2**　把这个级数代回主证明中的整延拓积分。令 $\operatorname{sinc} w=\sin w/w$，在 $0$ 处取 $1$。则

$$
\begin{aligned}
F(z)&=\sum_{n\in\mathbb Z} f(nh)\,
      \frac h{2\pi}\int_{-B}^{B} e^{i(z-nh)\xi}\,d\xi\\
&=\sum_{n\in\mathbb Z} f(nh)\operatorname{sinc}\bigl(B(z-nh)\bigr).
\end{aligned}
$$

在 $|\Im z|\le Y$ 上，每个积分连同前面的 $h/(2\pi)$ 的模至多为 $e^{BY}$，故换序成立。取 $z=mh$，恰好只剩第 $m$ 项。用普通频率带宽 $M$ 表示时，$h=1/(2M)$。

**Step 3**　若采样间距改为 $H>\pi/B$，取 $\delta=(B-\pi/H)/2>0$，则

$$
F(z)=\sin(\pi z/H)\left(\frac{\sin(\delta z)}z\right)^2
$$

在原点可去，实轴上满足本页的衰减条件。由 $|\sin w|\le e^{|\Im w|}$ 先估计 $|z|\ge1$，再用闭单位盘上的有界性，得 $|F(z)|\le C e^{B|\Im z|}$。由本定理它仍是带限函数，却与零函数在所有 $nH$ 处取值相同。

## 应用和例子

若只要求频谱没有负半轴，[[06 单侧频谱与上半平面的有界全纯延拓|单侧频率定理]]对应闭上半平面的有界延拓。若右端函数在时间轴上紧支，它的变换反而可以整延拓，这使[[08 常系数微分方程的 Fourier 移线解法|常系数微分方程]]能够沿任一不碰特征根的水平线取特解。

---
[[04 Poisson 求和公式与高斯格点和|上一页]]　·　[[复分析导读|复分析目录]]　·　[[06 单侧频谱与上半平面的有界全纯延拓|下一页]]
