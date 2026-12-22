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
专题内顺序: 5
专题内总数: 9
顺序: 404
---

## theorem

设 $m$ 是大于 $n/2$ 的整数，$f\in C_c^\infty(\mathbb R^n)$，记
$$
A=\sum_{|\nu|=m}\|D^\nu f\|_2^2,\qquad B=\|f\|_2^2,\qquad \theta=\frac{n}{2m}.
$$
则 $\|f\|_\infty^2\le C_{n,m} A^\theta B^{1-\theta}$。若 $2<p<2+4m/n$，置 $s=n(p-2)/(4m)$，则有
$$
\int|f|^p\le C A+B^{q/2},\qquad q=\frac{p-2s}{1-s}>p .
$$
对任意开集内的光滑紧支函数作零延拓，可取相同的常数。

## 证明

**Step 1**　先作一个与 Fourier 变换无关的估计。设 $\alpha<n/2<\beta$，记 $M_j=\||\xi|^jg\|_2$。以 $R>0$ 为界，内外分别插入 $|\xi|^{-\alpha}$ 和 $|\xi|^{-\beta}$，用 Cauchy 不等式及[[34 径向积分公式|径向积分公式]]得
$$
\|g\|_1\le C\left(R^{n/2-\alpha}M_\alpha+R^{n/2-\beta}M_\beta\right).
$$
两个平方权的径向积分分别为 $\int_0^R r^{n-1-2\alpha}\,dr$ 和 $\int_R^\infty r^{n-1-2\beta}\,dr$。令 $R^{\beta-\alpha}=M_\beta/M_\alpha$，得到
$$
\|g\|_1\le C M_\alpha^{(\beta-n/2)/(\beta-\alpha)}
 M_\beta^{(n/2-\alpha)/(\beta-\alpha)} .
$$
这里只需考虑两范数有限且非零的情形。

**Step 2**　取 $g=Uf$ 为[[平方可积函数的 Fourier 变换与正算子的可逆性|酉归一化的 Fourier 变换]]，$\alpha=0,\ \beta=m$。由等距性和多项式展开，
$$
M_0^2=B,\qquad
M_m^2=\sum_{|\nu|=m}\frac{m!}{\nu!}\|\xi^\nu Uf\|_2^2
=\sum_{|\nu|=m}\frac{m!}{\nu!}\|D^\nu f\|_2^2\le m! A .
$$
因反演公式给出 $\|f\|_\infty\le(2\pi)^{-n/2}\|Uf\|_1$，第一条结论成立。

**Step 3**　留出一个平方积分，其余用峰值控制，
$$
\int|f|^p\le B\|f\|_\infty^{p-2}\le C A^s B^{p/2-s}.
$$
记前式常数为 $C_0>0$。因 $0<s<1$，由凹函数 $t^s$ 在 $1$ 处的切线估计，对 $Y>0,\ X\ge0$ 有
$$
t^s\le1+s(t-1),\qquad t=X/Y
\ \Longrightarrow\ X^sY^{1-s}\le sX+(1-s)Y.
$$
$Y=0$ 时不等式也成立。由 $q(1-s)=p-2s$ 得
$$
\begin{aligned}
C_0 A^s B^{p/2-s}
&=(C_0^{1/s}A)^s(B^{q/2})^{1-s}\\
&\le sC_0^{1/s}A+(1-s)B^{q/2}
\le CA+B^{q/2}.
\end{aligned}
$$
又 $q-p=s(p-2)/(1-s)>0$。紧支集落在开集内部，作零延拓后仍光滑，各积分不变。

## 证明的直观思路

导数在高频区有用，原函数的平方积分在低频区有用。若只用一种权，取倒数以后至少有一端发散。切开两端以后，选择使两部分贡献相当的半径，指数便由尺度决定。

## 复盘

最后一次[[杨氏不等式与赫尔德积分不等式|加权乘积估计]]让 $A$ 的幂次变回一。为此，分配给 $A$ 的权只能是 $s$，留给 $B$ 的权随之确定。

$p=2+4m/n$ 时第三步仍给出乘积估计，但 $A$ 已经是一次幂，不能再靠 Young 不等式分开。扩大 $q$ 也需要额外条件。在整个空间把 $f$ 换成 $R^{-n/2}f(x/R)$ 再调节振幅，就能分别检验大、小尺度。

## 补充

### 在临界维数叠加许多尺度

取 $n=2,m=1$，此时 $m=n/2$。由[[欧氏开集上的光滑单位分解|光滑截断]]取 $\phi\in C_c^\infty(\mathbb R^2)$，使 $\phi=1$ 于单位圆盘，$\phi=0$ 于半径二的圆盘外。令
$$
f_N(x)=\frac1{\sqrt N}\sum_{j=1}^N\phi(2^j x).
$$
原点处每项取值相同，所以 $f_N(0)=\sqrt N$。但第 $j$ 项的梯度只在 $2^{-j}<|x|<2^{1-j}$ 内可能非零，各环带互不重叠。二维换元使
$$
\int |2^j\nabla\phi(2^j x)|^2\,dx=\int|\nabla\phi|^2.
$$
故 $\|\nabla f_N\|_2^2=\|\nabla\phi\|_2^2$，同时
$$
\|f_N\|_2\le\frac{\|\phi\|_2}{\sqrt N}\sum_{j=1}^N2^{-j}\longrightarrow0 .
$$
所有函数甚至都支在同一闭圆盘内，但函数值没有统一上界。单独缩放一个函数时，梯度能量恰好不变。把不同尺度叠在一起，函数值在原点相加，梯度却分布在互不重叠的环带上，临界情形的困难才显出来。

## 可提炼出的技术和思想

[[伸缩检验与量纲平衡|伸缩检验]]能预告插值指数。真正估常数时，把频率在 $R$ 处分开，先列出低频的体积幂和高频的尾积分幂，再按[[分段估计]]平衡两项。高频积分处于对数发散的端点时，调整 $R$ 无法补救。

## 应用和例子

### 有界区间上哪些幂次可行

在 $[-1,1]$ 设 $f\in C^1$ 且两端为零，$d\mu=w\,dx$，$w$ 有正的上下界，例如固定方差的高斯权。令 $A=\int|f'|^2d\mu$，$B=\int|f|^2d\mu$。对 $q>p>2$，存在与 $f$ 无关的 $C$ 使 $\int|f|^p d\mu\le CA+B^{q/2}$ 的充要条件是
$$
p<6,\qquad q\ge\frac{2p+4}{6-p}.
$$
由[[全直线上的一维 Sobolev 不等式与最佳常数|一维峰值估计]]作用于零延拓，有 $\|f\|_\infty^2\le C\sqrt{AB}$。第三步取 $s=(p-2)/4$ 给出临界的 $q_0=(2p+4)/(6-p)$。若 $q>q_0$，在 $B\ge1$ 时直接放大幂次，在 $B<1$ 时用 $B^{q_0/2}\le B\le C A$，末一步由[[两端零值：在中点分开并用两侧斜率估计函数平方|两端零值的积分界]]及权上下界得到。

反过来，取非零 $\phi\in C_c^\infty(-1,1)$，$f_\varepsilon(x)=\varepsilon^{-1/2-2/(q-2)}\phi(x/\varepsilon)$。换元 $x=\varepsilon t$，利用权的上下界有
$$
\begin{aligned}
A&\asymp\varepsilon^{-2-4/(q-2)},&
 B&\asymp\varepsilon^{-4/(q-2)},\\
B^{q/2}&\asymp\varepsilon^{-2-4/(q-2)},&
 \int|f_\varepsilon|^p\,d\mu&\asymp\varepsilon^{1-p/2-2p/(q-2)}.
\end{aligned}
$$
当 $\varepsilon\downarrow0$，左边不能长得更快，故
$$
1-\frac p2-\frac{2p}{q-2}\ge-2-\frac4{q-2}
\quad\Longleftrightarrow\quad q(6-p)\ge2p+4 .
$$

> [[00 渐近分析与求和总览|09 · 渐近分析与求和]]　›　[[00 渐近分析与求和总览#07 · 振荡积分与周期平均|振荡积分与周期平均]]　·　专题内顺序 **05 / 09**

---
[[Heisenberg 不等式与高斯函数的等号条件|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[快速周期调制的平均：非零频率被平均掉|下一页]]
