---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 259
---

## proposition

设约分后的 $R=P/Q$ 在实轴上无极点，$\deg Q\ge\deg P+2$。在每个极点 $\alpha$ 写主部 $\sum_{j=1}^{m_\alpha} b_{\alpha,j}(z-\alpha)^{-j}$。当 $\xi\ne0$，

$$
\widehat R(\xi)=-2\pi i\,\operatorname{sgn}(\xi)
\sum_{\xi\Im\alpha<0} e^{-i\alpha\xi}
\sum_{j=1}^{m_\alpha}b_{\alpha,j}\frac{(-i\xi)^{j-1}}{(j-1)!}.
$$

对每一侧，若相应半平面无极点，变换在该侧为零。否则设最近的极点到实轴距离为 $d$，其中最高重数为 $m$。则 $|\widehat R(\xi)|=O(e^{-b|\xi|})$ 对所有 $b<d$ 成立，$b>d$ 不成立，$b=d$ 当且仅当 $m=1$。

## 证明

**Step 1**　由[[13 实轴有理积分与半圆围道|有理函数的半圆围道]]，对 $\xi>0$ 取负向下半圆，$\xi<0$ 取正向上半圆。在 $\alpha$ 处

$$
\operatorname{Res}(Re^{-iz\xi},\alpha)
=e^{-i\alpha\xi}\sum_{j=1}^{m_\alpha} b_{\alpha,j}\frac{(-i\xi)^{j-1}}{(j-1)!}.
$$

零频率可用上半圆取 $2\pi i\sum_{\Im\alpha>0} b_{\alpha,1}$。若全为简单极点，$b_{\alpha,1}=P(\alpha)/Q'(\alpha)$。

**Step 2**　固定符号 $\sigma=\pm1$，写 $\xi=\sigma t,\ t\to+\infty$。按距离及重数提取首项，

$$
e^{dt}t^{1-m}\widehat R(\sigma t)=T(t)+o(1),\qquad
T(t)=\sum_{\ell=1}^s c_\ell e^{i\omega_\ell t}.
$$

这里仅保留最近且重数最高的各点，$\omega_\ell=-\sigma\Re\alpha_\ell$ 互异，$c_\ell\ne0$。有限和有界，故有所有 $b<d$ 的估计，$m=1$ 时还可取 $b=d$。

**Step 3**　若 $b>d$ 或 $b=d,\ m>1$ 的估计成立，则 $T(t)\to0$。但不同频率的交叉积分除以区间长度趋零，

$$
\lim_{L\to\infty}\frac1L\int_0^L|T(t)|^2dt=\sum_\ell |c_\ell|^2>0,
$$

矛盾。

## 证明的直观思路

只计算一个极点时能直接看见指数衰减。有几个极点距实轴同样近，领先项就会振荡，甚至在无穷多个位置完全抵消。要否认更快的统一衰减，不需要处处有下界。只需证明这些振荡的平方平均不能消失。

## 复盘

$\widehat{(1+x^2)^{-2}}=(\pi/2)(1+|\xi|)e^{-|\xi|}$。最快指数的上确界为一，却没有常数 $C$ 使模长始终不超过 $Ce^{-|\xi|}$。这说明[[02 水平带上的全纯延拓、Fourier 衰减与反演|移线估计]]中当移线趋近奇点时，为何不能任意丢掉依赖带宽的常数。

## 应用和例子

对 $a>0$ 的 Poisson 核 $P_a(x)=a/[\pi(a^2+x^2)]$，两侧各一个简单极点，故 $\widehat P_a=e^{-a|\xi|}$。反演时分成两段，

$$
\frac1{2\pi}\int_{\mathbb R}e^{-a|\xi|}e^{ix\xi}d\xi
=\frac1{2\pi}\left(\frac1{a-ix}+\frac1{a+ix}\right)=P_a(x).
$$

---
[[02 水平带上的全纯延拓、Fourier 衰减与反演|上一页]]　·　[[复分析导读|复分析目录]]　·　[[04 Poisson 求和公式与高斯格点和|下一页]]
