---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 301
---

## definition

对 $\tau\in\mathbb H$ 及整数 $k\ge3$，定义未归一化的 Eisenstein 级数

$$
G_k(\tau)=\sum_{(n,m)\ne(0,0)}(n+m\tau)^{-k}.
$$

它在上半平面全纯，奇权时为零。若 $a,b,c,d\in\mathbb Z,\ ad-bc=1$，则

$$
G_k\left(\frac{a\tau+b}{c\tau+d}\right)=(c\tau+d)^k G_k(\tau).
$$

对偶数 $k\ge4$，令 $q=e^{2\pi i\tau}$，则

$$
G_k(\tau)=2\zeta(k)+\frac{2(-2\pi i)^k}{(k-1)!}\sum_{r\ge1}\sigma_{k-1}(r)q^r,\qquad
\sigma_j(r)=\sum_{\ell\mid r}\ell^j .
$$

## 证明

**Step 1**　由[[03 平面格点的计数与临界倒幂和|格点倒幂和]]知级数在紧集上正规收敛，奇权由 $\omega,-\omega$ 配对得零。置 $\tau'=(a\tau+b)/(c\tau+d)$，有

$$
(c\tau+d)(n+m\tau')=(dn+bm)+(cn+am)\tau.
$$

右边的指标变换为整数双射，故 $\Lambda_{\tau'}=(c\tau+d)^{-1}\Lambda_\tau$，得所述变换。由定义同样得到

$$
\wp_{\tau'}(z)=(c\tau+d)^2\wp_\tau((c\tau+d)z).
$$

**Step 2**　分出 $m=0$ 一行，其余正负行配对。由[[04 Poisson 求和公式与高斯格点和|高阶周期和公式]]，

$$
\begin{aligned}
G_k-2\zeta(k)&=2\sum_{m\ge1}\sum_{n\in\mathbb Z}(n+m\tau)^{-k}\\
&=\frac{2(-2\pi i)^k}{(k-1)!}\sum_{m,\ell\ge1}\ell^{k-1}q^{m\ell}.
\end{aligned}
$$

按 $r=m\ell$ 重排。因 $\sum_{r\ge1}r^k|q|^r<\infty$，换序合法，系数恰为[[15 Euler 乘积、Dirichlet 卷积与 Möbius 反演|约数幂和]]。

## 证明的直观思路

对每个格点分别研究 $\tau$ 的变化，公式很复杂。先把分母 $c\tau+d$ 乘回去，整张格子只换了一组基底。反过来，若想找周期函数的 Fourier 系数，就要保留水平方向，沿每一行先求和。两种看法回答的是不同问题。

## 复盘

写 $t=\Im\tau$。由 $\zeta(4)=\pi^4/90$，在 $t\ge1$ 时

$$
|G_4(\tau)-\pi^4/45|\le C e^{-2\pi t}\sum_{r\ge1}r^4e^{-2\pi(r-1)} .
$$

若 $0<t\le1$，$G_4(it)=(it)^{-4}G_4(i/t)$，故

$$
G_4(it)=t^{-4}\bigl(\pi^4/45+O(e^{-2\pi/t})\bigr).
$$

当 $k=2$，[[09 权二 Eisenstein 级数与求和次序|换序产生的附加项]]使同一证明失效。

## 补充

### 从 Laurent 系数得到三次方程
令 $\lambda$ 是最短非零格向量的长度。对 $|z|<\lambda$ 展开 $(1-z/\omega)^{-2}$。在 $|z|\le r<\lambda$ 上去常数项后的绝对和由 $C_r\sum_{\omega\ne0}|\omega|^{-3}$ 控制，故由[[04 Weierstrass ℘ 函数、半周期与分歧值|℘ 的定义]]，

$$
\wp(z)=\frac1{z^2}+\sum_{j\ge1}(2j+1)G_{2j+2}z^{2j}
=\frac1{z^2}+3G_4z^2+5G_6 z^4+O(z^6).
$$

记 $g_2=60G_4,\ g_3=140G_6$。则

$$
\wp'^2=4z^{-6}-24G_4z^{-2}-80G_6+O(z^2),\qquad
4\wp^3=4z^{-6}+36G_4z^{-2}+60G_6+O(z^2).
$$

故 $\wp'^2-4\wp^3+g_2\wp+g_3$ 在格点可去且为零，由[[01 周期格、基本平行四边形与椭圆函数的阶|双周期整函数为常数]]，

$$
\wp'^2=4\wp^3-g_2\wp-g_3,\qquad
\wp''=6\wp^2-g_2/2 .
$$

第二式先在 $\wp'\ne0$ 处求导约分，再由恒等定理补全。比较三个半周期值，$\sum e_j=0,\ \sum_{i<j} e_ie_j=-g_2/4,\ e_1e_2e_3=g_3/4$。三根互异还说明 $g_2^3-27g_3^2\ne0$。

## 应用和例子

把 $g_2^3$ 与 $27g_3^2$ 相减，变换因子相同而首项相消，得到[[16 椭圆函数的判别式与 Dedekind η 乘积|判别式的乘积公式]]。若在 $G_4$ 中只保留奇偶相异的指标，则其系数与[[19 八平方表示数与格点的奇偶分解|八平方的表示数]]相联系。

---
[[07 Weierstrass σ 函数、ζ 函数与准周期|上一页]]　·　[[复分析导读|复分析目录]]　·　[[09 权二 Eisenstein 级数与求和次序|下一页]]
