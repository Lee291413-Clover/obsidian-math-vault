---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
aliases:
  - 多维 Riemann–Lebesgue 引理
  - L¹ 函数的 Fourier 变换
顺序: 208
---

## lemma

对 $f\in L^1(\mathbb R^d)$ 定义
$$
\widehat f(\xi)=\int_{\mathbb R^d}f(x)e^{-ix\cdot\xi}\,dx.
$$
则 $\|\widehat f\|_\infty\le\|f\|_1$，$\widehat f$ 一致连续，且当 $|\xi|\to\infty$ 时 $\widehat f(\xi)\to0$。若 $g\in L^1(\mathbb R^d)$，则 $\widehat{f*g}=\widehat f\,\widehat g$。

## 直观理解

频率越大，沿频率方向只要平移很短的距离，振荡因子就能变成原来的相反数。可积函数的小平移在积分意义下几乎没有改变。将这两件事合在一起，就能把振荡抵消写成一个定量估计。

## 证明

**Step 1**　由 $|e^{-ix\cdot\xi}|=1$ 及控制收敛定理，

$$
\begin{aligned}
\|\widehat f\|_\infty&\le\|f\|_1,\\
\sup_\xi|\widehat f(\xi+h)-\widehat f(\xi)|
&\le\int |f(x)|\,|e^{-ix\cdot h}-1|\,dx\xrightarrow[h\to0]{}0,
\end{aligned}
$$

其中共同可积上界为 $2|f|$。

**Step 2**　设 $\xi\ne0$，取 $h=\pi\xi/|\xi|^2$。由换元及[[21 L1 空间中平移的连续性|平移连续性]]，

$$
\begin{aligned}
\widehat{\tau_hf}(\xi)&=e^{-ih\cdot\xi}\widehat f(\xi)=-\widehat f(\xi),\\
2|\widehat f(\xi)|&=|\widehat{f-\tau_hf}(\xi)|
\le\|f-\tau_hf\|_1\xrightarrow[|\xi|\to\infty]{}0,
\end{aligned}
$$

因为 $|h|=\pi/|\xi|\to0$。

> [!note]- Remark
> 若平移整整一个周期，差分的 Fourier 变换在这个频率恰好为零，无法估计原积分。平移半周期使相位反号，相减后恰好还剩两倍原积分。

**Step 3**　由[[22 L1 卷积的存在性与范数估计|卷积的绝对积分估计]]，$\iint|f(x-y)g(y)|\,dy\,dx=\|f\|_1\|g\|_1<\infty$。用 Fubini 定理并令 $u=x-y$，

$$
\begin{aligned}
\widehat{f*g}(\xi)
&=\iint f(x-y)g(y)e^{-ix\cdot\xi}\,dy\,dx\\
&=\int g(y)e^{-iy\cdot\xi}\,dy\int f(u)e^{-iu\cdot\xi}\,du\\
&=\widehat f(\xi)\widehat g(\xi).
\end{aligned}
\qquad\square
$$

## 证明的直观思路

想令 $|\xi|\to\infty$，积分号内的指数却没有点态极限。若先取绝对值，又会失去振荡的信息。需要另写一个与原积分相等、振荡方向却刚好相反的式子。让平移量依赖于频率，正好能使相位始终相差半个周期，同时平移量趋于零。

## 复盘

频率增量趋零时，控制收敛处理的是指数因子的变化。频率趋于无穷时，改用平移连续性处理振幅的变化。二者都只依赖 $L^1$ 范数，不要求可微。与一维的[[Riemann–Lebesgue引理：绝对可积函数的振荡积分趋零|分部积分与稠密逼近证法]]相比，半周期平移不必先选一个光滑近似。

## 高阶/现代视角

### 卷积算子的平面波

为什么卷积经过 Fourier 变换会变成乘法？先固定 $g\in L^1(\mathbb R^d)$，令 $T_g f=g*f$。对频率 $\xi$，选取平面波 $e_\xi(x)=e^{ix\cdot\xi}$。由于平移只改变它的相位，
$$
\begin{aligned}
T_ge_\xi(x)
&=\int g(y)e^{i(x-y)\cdot\xi}\,dy\\
&=e^{ix\cdot\xi}\int g(y)e^{-iy\cdot\xi}\,dy
=\widehat g(\xi)e_\xi(x).
\end{aligned}
$$
因此一个频率的输入经过卷积后，频率保持原样，振幅和相位的变化都记在 $\widehat g(\xi)$ 里。Riemann–Lebesgue 引理说明，可积核对足够高频的平面波响应趋于零。

这里有个空间上的区别。平面波的模恒为 $1$，在 $\mathbb R^d$ 上不属于 $L^1$ 或 $L^2$。上式对[[22 L1 卷积的存在性与范数估计|作用于有界函数的卷积算子]]是严格的特征函数等式，不能据此声称平面波是 $L^2(\mathbb R^d)$ 中的特征向量。取[[44 高斯核逼近与 Fourier 反演定理|高斯热核]]时，频率因子恰为 $e^{-t|\xi|^2}$，从中还能算出不同频率衰减的时间尺度。

## 可提炼出的技术和思想

用[[平移差分法]]时，先从需要的相位反求位移。令 $h\cdot\xi=\pi$，再沿 $\xi$ 方向取最短的 $h$。这样
$$
2|\widehat f(\xi)|\le\|\tau_h f-f\|_1,\qquad |h|=\pi/|\xi|.
$$
若还能证明右边为 $O(|h|^\alpha)$，就同时得到了 $O(|\xi|^{-\alpha})$ 的衰减率。平移一整个周期则会把左边也消掉。

## 应用和例子

### 卷积没有可积的单位元

若 $I\in L^1$ 满足对每个 $f\in L^1$ 都有 $f*I=f$，则对任意 $\xi$，取 $f(x)=e^{ix\cdot\xi}\chi_{[0,1]^d}(x)$ 就有 $\widehat f(\xi)=1$，故 $\widehat I(\xi)=1$。这与无穷远处趋零矛盾。[[44 高斯核逼近与 Fourier 反演定理|高斯核]]只能在极限意义下充当单位元。

### Cantor–Lebesgue 定理

若 $\sum_{n\ge1}(a_n\cos nx+b_n\sin nx)$ 的实系数级数在正测度集上收敛，可先截取有限正测度部分 $E$。令 $r_n=(a_n^2+b_n^2)^{1/2}$。若某子列 $r_{n_j}\ge c>0$，由通项趋零可知 $\cos(n_jx+\theta_j)\to0$ 在 $E$ 上成立，其中相位选成通项为 $r_{n_j}\cos(n_jx+\theta_j)$。但
$$
\int_E\cos^2(nx+\theta)\,dx
=\frac{m(E)}2+\frac12\Re\!\left(e^{2i\theta}\widehat{\chi_E}(-2n)\right)
\longrightarrow\frac{m(E)}2
$$
对任意随 $n$ 变化的相位都成立。这与上述子列上的控制收敛矛盾，故 $a_n,b_n\to0$。

---
[[42 高斯函数的余弦变换|上一页]]　·　[[实分析导读|实分析目录]]　·　[[44 高斯核逼近与 Fourier 反演定理|下一页]]
