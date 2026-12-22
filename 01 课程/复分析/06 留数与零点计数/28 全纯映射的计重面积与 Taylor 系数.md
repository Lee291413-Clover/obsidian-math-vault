---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 169
---

## proposition

设 $f(z)=\sum_{n=0}^\infty a_nz^n$ 在 $|z|<R$ 全纯。按覆盖次数计算的像面积满足

$$
A_f(r)=\iint_{|z|<r}|f'(z)|^2\,dx\,dy
=\pi\sum_{n=1}^\infty n|a_n|^2r^{2n},\qquad 0<r\le R.
$$

端点按极限理解，允许无穷大。若 $f$ 单叶，这就是通常的像面积。

## 证明

**Step 1**　设 $f$ 非常数。由[[12 复线性与 Cauchy–Riemann 方程|Cauchy–Riemann 方程]]，$\det Df=|f'|^2$。除去临界点集 $Z$，取可数个单叶小盘 $U_j$ 覆盖 $B_r\setminus Z$，令 $V_j=U_j\setminus\bigcup_{k<j}U_k$。由面积换元及非负求和，

$$
\iint_{B_r}|f'|^2\,dA
=\sum_j\iint_{V_j}|f'|^2\,dA
=\sum_j |f(V_j)|=\iint_{\mathbb C}\sum_j\mathbf1_{f(V_j)}\,dA.
$$

$Z$ 离散，$f(Z)$ 可数。除这些值外，被积函数就是原像数。常数函数两侧面积均为零。

> [!note]- Remark
> 在每个非临界点旁，逆函数定理保证有单叶邻域。取包含在这些邻域内、圆心坐标与半径均为有理数的圆盘，便能选成可数覆盖。

**Step 2**　取 $r<R$。导数级数在 $|z|\le r$ 上绝对一致收敛，按[[17 圆周 Fourier 系数与全纯边界值|圆周 Fourier 系数的正交关系]]逐项相乘积分，

$$
\begin{aligned}
\int_0^{2\pi}|f'(\rho e^{it})|^2dt
&=\sum_{n,m\ge1}nm a_n\bar a_m\rho^{n+m-2}\int_0^{2\pi}e^{i(n-m)t}dt\\
&=2\pi\sum_{n\ge1}n^2|a_n|^2\rho^{2n-2},\\
A_f(r)&=2\pi\sum_{n\ge1}n^2|a_n|^2\int_0^r\rho^{2n-1}\,d\rho
=\pi\sum_{n\ge1}n|a_n|^2r^{2n}.
\end{aligned}
$$

令 $r\uparrow R$，用单调收敛定理。

## 证明的直观思路

像的边界可能反复自交，逐块确定覆盖次数很麻烦。先回到原盘，以面积元的伸缩率作积分，圆对称性就能发挥作用。不同次数的幂在每条同心圆上相互正交，面积中看似无处不在的交叉项全部消失。

## 复盘

$f(z)=kz^m$ 把半径 $r$ 的圆盘覆盖到半径 $|k|r^m$ 的圆盘上 $m$ 次，恰得 $m\pi |k|^2r^{2m}$。若 $f$ 单叶且 $f(E)\subset E$，则 $\sum n|a_n|^2\le1$。去掉单叶性，$z^2$ 的像仍是整个开盘，但和已经等于 $2$。

## 其它视角

若 $r<R$，令 $C_r$ 为正向圆周。由[[08 复形式的 Green 公式与小方格积分|复 Green 公式]]，

$$
\frac1{2i}\int_{f\circ C_r}\bar w\,dw
=\frac1{2i}\int_{C_r}\bar f f'\,dz=\iint_{|z|<r}|f'|^2\,dA.
$$

边界曲线之外的每个点被覆盖几次，恰由[[25 像曲线的绕数与零极点计数|像曲线对该点的绕数]]计出。

## 应用和例子

展开中若多出 $1/z$，负一次项在有向面积中带负号。[[35 单叶函数的面积定理与 Koebe 四分之一定理|单叶函数的面积定理]]正是从这一项和正次项的差推出系数界与公共内圆盘。

### 圆盘对合
设 $\varphi_a(z)=(a-z)/(1-\bar a z)$，$s=|a|<1$。它将单位圆盘 $E$ 单叶映到自身，故

$$
\frac1\pi\int_E|\varphi_a'|^2\,dA=1.
$$

长度的局部比例为 $(1-s^2)/|1-\bar a z|^2$。在 $z=re^{it}$ 上展开几何级数及其共轭，因 $sr\le s<1$ 可逐项积分，只有同次项有贡献。

$$
\frac1{2\pi}\int_0^{2\pi}|1-\bar a r e^{it}|^{-2}dt
=\sum_{n=0}^\infty (sr)^{2n}=\frac1{1-s^2r^2}.
$$

所以

$$
\frac1\pi\int_E|\varphi_a'|\,dA
=2(1-s^2)\int_0^1\frac{r\,dr}{1-s^2r^2}
=\frac{1-s^2}{s^2}\log\frac1{1-s^2}.
$$

$s=0$ 取极限一。$s>0$ 时伸缩率非常数，由 Cauchy–Schwarz 不等式，长度比例的平均严格小于一。

---
[[27 实多项式的辐角变化与线性方程的稳定性|上一页]]　·　[[复分析导读|复分析目录]]　·　[[29 带权辐角原理与根的幂和|下一页]]
