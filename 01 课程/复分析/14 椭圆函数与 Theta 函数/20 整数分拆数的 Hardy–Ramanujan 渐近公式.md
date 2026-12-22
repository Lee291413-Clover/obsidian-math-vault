---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 313
---

## theorem

记 $p(n)$ 为正整数 $n$ 的分拆数，$K=\pi\sqrt{2/3},\ N=n-1/24$。当 $n\to\infty$，

$$
\begin{aligned}
p(n)&=\frac1{2\pi\sqrt2}\frac d{dn}\left(\frac{e^{K\sqrt N}}{\sqrt N}\right)
+O\left(e^{K\sqrt n/2}\right)\\
&=\frac{e^{K\sqrt N}}{4\sqrt3\,N}\left(1-\frac1{K\sqrt N}\right)+O(e^{K\sqrt n/2})
\sim\frac{e^{K\sqrt n}}{4\sqrt3\,n}.
\end{aligned}
$$

导数只对括号内的实变量函数求，再取整数值。

## 直观理解

在[[12 最近极点与 Taylor 系数的渐近行为|有限个极点]]的情形，可以减去主部以后扩大积分圆。分拆的生成函数却在每一个单位根附近都很大。改用 $w=e^{2\pi iz}$，单位圆就成了实轴。先围绕 $z=0$ 估计，再检查其他有理点附近合起来是否会改变首项。

## 证明

**Step 1**　由[[13 整数分拆、五边形数恒等式与递推|分拆生成函数]]和[[12 Dedekind η 函数与权二级数的变换公式|η 函数的反演]]，对 $\Im z>0$，

$$
\begin{aligned}
f(z)&=\sum_{m\ge0}p(m)e^{2\pi imz}=\frac{e^{\pi iz/12}}{\eta(z)}
=\sqrt{z/i}\,e^{\pi i/(12z)+\pi iz/12}f(-1/z),\\
p(n)&=\int_\gamma \sqrt{z/i}\, e^{\pi i/(12z)-2\pi iNz}f(-1/z)\,dz .
\end{aligned}
$$

这里 $\gamma=[-1/2+i\delta,1/2+i\delta]$。取系数只用长度为一的周期正交性。

![[07 数学插图/复分析专题/分拆系数的积分线与补全的两条短边.png|600]]

**Step 2**　记 $z=x+i\delta,\ u=\Im(-1/z)=\delta/|z|^2$。由非负系数和第一步，$y\ge1$ 时 $|f(v+iy)-1|\le(f(i)-1)e^{-2\pi(y-1)}$，$0<y<1$ 时 $|f(v+iy)|\le f(iy)\le Ce^{\pi/(12y)}$。于是

$$
e^{\pi u/12}|f(-1/z)-1|
\le C\begin{cases}
e^{-(2\pi-\pi/12)u},&u\ge1,\\
e^{\pi/(12u)},&0<u<1.
\end{cases}
$$

因 $1/u=\delta+x^2/\delta\le\delta+1/(4\delta)$，当 $0<\delta\le1$ 时，把 $f(-1/z)$ 换成 $1$ 的误差至多为 $C\exp(2\pi n\delta+\pi/(48\delta))$。取

$$
2\pi n\delta=\frac{\pi}{48\delta}
\quad\Longleftrightarrow\quad
\delta=\frac1{4\sqrt{6n}},
\qquad
2\pi n\delta+\frac{\pi}{48\delta}=\frac{K\sqrt n}{2}.
$$

> [!note]- Remark
> 为什么不直接让水平线经过鞍点？鞍点的高度为 $\mu=1/(2\sqrt{6N})$，约是这里的两倍。把 $\delta=\mu$ 代回同一个误差上界，指数变成
>
> $$
> 2\pi n\mu+\frac{\pi}{48\mu}
> =K\left(\frac{n}{2\sqrt N}+\frac{\sqrt N}{8}\right)
> =\frac58K\sqrt n+O(n^{-1/2}).
> $$
>
> 这个上界达不到所需的 $\tfrac12K\sqrt n$。先估计余项，随后只把主项的积分路变形到鞍点，就能兼顾两种要求。

**Step 3**　只对换过的积分补图中两条竖边。其上 $|z|\ge1/2$，增加量为 $O(e^{2\pi n\delta})$。取

$$
z=\mu w,\quad \mu=\frac1{2\sqrt{6N}},\quad s=2\pi N\mu=\frac\pi{12\mu},\quad
a_n=\frac1{2\mu},\quad\delta'=\delta/\mu .
$$

![[07 数学插图/复分析专题/分拆生成函数主项的缩放积分路.png|600]]

主积分成为

$$
\mu^{3/2}\int_{\Gamma}\sqrt{w/i}\,e^{-sF(w)}dw,\qquad F(w)=i(w-1/w).
$$

**Step 4**　在上半平面取根号的主支。由[[20 星形域上的 Cauchy 积分定理|Cauchy 积分定理]]，可用 $[-a_n,-1]$、从 $-1$ 到 $1$ 的上半圆及 $[1,a_n]$ 替换 $\Gamma$，全程避开 $0$。两段实轴共贡献 $O(\mu^{3/2}a_n^{3/2})=O(1)$。

![[07 数学插图/复分析专题/穿过虚单位的分拆数主弧与外侧实线段.png|491]]

置 $w=ie^{i\theta},\ \theta:\pi/2\to-\pi/2$。因 $F(w)=-2\cos\theta$，且 $\sqrt{w/i}\,dw=-e^{3i\theta/2}d\theta$，反转积分限后虚部为奇函数，半圆贡献

$$
\mu^{3/2}\int_{-\pi/2}^{\pi/2}e^{2s\cos\theta}\cos(3\theta/2)d\theta .
$$

**Step 5**　取 $v=\sin(\theta/2)$，则 $\cos(3\theta/2)=(1-4v^2)\cos(\theta/2)$。上式为

$$
\begin{aligned}
2\mu^{3/2}e^{2s}\int_{-1/\sqrt2}^{1/\sqrt2}(1-4v^2)e^{-4sv^2}dv
&=\mu^{3/2}e^{2s}\sqrt{\frac\pi s}\left(1-\frac1{2s}\right)+O(1)\\
&=\frac{e^{K\sqrt N}}{4\sqrt3\,N}\left(1-\frac1{K\sqrt N}\right)+O(1).
\end{aligned}
$$

延至全实轴时，用 $v^2\ge1/2,\ s\ge1$ 得 $e^{2s-4sv^2}\le e^{2-4v^2}$，故尾部估计一致。最后 $\sqrt N-\sqrt n=O(n^{-1/2})$。

## 证明的直观思路

若将积分线一味贴近实轴，虽然 $e^{-2\pi inz}$ 的模会下降，远离零点时 $f(-1/z)$ 的估计却迅速变差。因此先让两种误差的指数相等。控制完误差再变形主项，就可以让它穿过鞍点，与选择原积分线高度这件事分开。

## 复盘

$1/24$ 来自 $\eta$ 的前因子，$K\sqrt N$ 来自半圆上的峰高。只用[[鞍点附近的最速下降法|最速下降法]]的首项，通常还会剩下同一指数乘一个较小的幂。半角代换使振幅恰好成为二次多项式，能算尽这个峰的贡献，余下才是更低的指数尺度。要继续分辨其他有理点，须把积分路改成[[21 Farey 邻项与 Ford 圆的相切条件|相切的 Ford 圆弧]]。

---
[[19 八平方表示数与格点的奇偶分解|上一页]]　·　[[复分析导读|复分析目录]]　·　[[21 Farey 邻项与 Ford 圆的相切条件|下一页]]
