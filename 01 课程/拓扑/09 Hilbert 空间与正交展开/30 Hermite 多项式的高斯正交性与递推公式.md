---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 414
---

## proposition

在实线上取权 $w(t)=e^{-t^2}$，令
$$
H_n(t)=(-1)^ne^{t^2}\frac{d^n}{dt^n}e^{-t^2}.
$$
则 $H_0=1,\ H_1=2t$，且
$$
\begin{gathered}
H_n'=2nH_{n-1},\qquad H_{n+1}=2tH_n-2nH_{n-1},\\
H_n''-2tH_n'+2nH_n=0\quad(n\ge1).
\end{gathered}
$$
它们在 $L^2(\mathbb R,w\,dt)$ 中为完全正交系，平方范数为 $2^n n!\sqrt\pi$。

## 证明

**Step 1**

对 $wH_n=(-1)^nw^{(n)}$ 求导，又对 $w'=-2tw$ 求 $n$ 阶导数，
$$
H_{n+1}=2tH_n-H_n'=2tH_n-2nH_{n-1}.
$$
于是 $H_n$ 首项为 $2^nt^n$。对第一等式求导并代入 $H_{n+1}'=2(n+1)H_n$ 得微分方程。

**Step 2**

任意多项式乘高斯权在两端趋零，故
$$
(p,H_n)_w=\int_{\mathbb R}p^{(n)}(t)e^{-t^2}\,dt .
$$
低于 $n$ 次时为零。取 $p=H_n$，由[[36 多维高斯积分|高斯积分]]得平方范数。

**Step 3**

若 $f$ 与所有 $H_n$ 正交，则与全部多项式正交。令 $g=fw$，对每个 $R>0$，
$$
\int|g(t)|e^{R|t|}\,dt\le\|f\|_w
\left(\int e^{-t^2+2R|t|}\,dt\right)^{1/2}<\infty .
$$
故可逐项积分，
$$
\widehat g(\xi)=\sum_{m\ge0}\frac{(-i\xi)^m}{m!}\int t^m g(t)\,dt=0 .
$$
由[[44 高斯核逼近与 Fourier 反演定理|Fourier 变换的唯一性]]，$g=0$ 几乎处处，故 $f=0$。乘 $w^{1/2}$ 等距映满普通 $L^2$，所以空间完备，由[[21 Hilbert 空间的正交基、维数与等距分类|正交补判据]]得完全性。

## 证明的直观思路

直接把有限区间上的多项式逼近搬到实线上，区间外的误差没有控制。考虑与所有多项式正交的函数，便可把逼近问题改写成矩的唯一性问题。分部积分时，有限区间的正交性靠端点零点消去边界项。高斯权把这一作用移到了无穷远，衰减还足以使所有矩决定 Fourier 变换，从而排除未被多项式探测到的方向。

## 复盘

第一对多项式的正交性已经用到了积分区间的对称性。若只在正半轴积分，$\int_0^\infty H_0H_1e^{-t^2}\,dt=1$，前两项已经不正交。

[[Rodrigues 公式与加权分部积分|加权分部积分]]中，$e^{-t^2}$ 对每个 $n$ 都可直接使用。若把它换成 $e^{-t}$，在半轴上先不计边界，求任意阶导数再除以权仍只是常数。高斯权的对数导数为 $-2t$，恰好使每求一次导数就多出一次幂。

## 高阶/现代视角

### 权函数在微分方程中的位置

把三类方程都写成 $-(pY_n')'=\lambda_n wY_n$，就能直接比较它们的正交性来源。

| 多项式 | 区间 | $p(t)$ | $w(t)$ | $\lambda_n$ |
| --- | --- | --- | --- | --- |
| [[28 Legendre 多项式的正交性、递推与微分方程\|Legendre]] | $[-1,1]$ | $1-t^2$ | $1$ | $n(n+1)$ |
| [[29 Laguerre 多项式与指数函数的正交展开\|Laguerre]] | $[0,\infty)$ | $te^{-t}$ | $e^{-t}$ | $n$ |
| Hermite | $\mathbb R$ | $e^{-t^2}$ | $e^{-t^2}$ | $2n$ |

在多项式上分部积分时，边界项 $pY_n'Y_m$ 都趋于零。因而
$$
\lambda_n\int Y_nY_m w\,dt
=\int pY_n'Y_m'\,dt
=\lambda_m\int Y_nY_m w\,dt .
$$
不同特征值对应的多项式正交。这里验证的是微分表达式在多项式上的对称性。若要讨论无界算子的自伴性，还须指定定义域并检查伴随算子的定义域。

### 从递推关系到量子谐振子

乘以权函数的平方根，再除以正文算出的范数，令
$$
\psi_n(t)=\frac{e^{-t^2/2}H_n(t)}{(2^n n!\sqrt\pi)^{1/2}},\qquad
a=\frac1{\sqrt2}\left(t+\frac d{dt}\right),\qquad
a^\dagger=\frac1{\sqrt2}\left(t-\frac d{dt}\right).
$$
这些 $\psi_n$ 在通常的 $L^2(\mathbb R,dt)$ 中构成标准正交基。对 $e^{-t^2/2}H_n$ 求导，$a$ 中的 $t$ 正好抵消高斯因子的导数，只剩 $H_n'$。$a^\dagger$ 则产生 $2tH_n-H_n'=H_{n+1}$。因此
$$
a\psi_0=0,\qquad a\psi_n=\sqrt n\,\psi_{n-1}\ (n\ge1),\qquad
a^\dagger\psi_n=\sqrt{n+1}\,\psi_{n+1}.
$$
在这些函数的有限线性组合上，高斯因子使分部积分没有边界项，故 $(au,v)=(u,a^\dagger v)$。取 $\hbar=m=\omega=1$，谐振子的哈密顿算子在这个子空间上满足
$$
\mathcal H=\tfrac12\left(-\frac{d^2}{dt^2}+t^2\right)
=a^\dagger a+\tfrac12 I,\qquad
\mathcal H\psi_n=(n+\tfrac12)\psi_n .
$$
其中 $\tfrac12 I$ 来自 $\frac d{dt}(tu)-t\,u'=u$。例如基态 $\psi_0=\pi^{-1/4}e^{-t^2/2}$ 被 $a$ 消去，能量仍为 $1/2$。

![[拓扑·高斯因子、节点与等间隔的谐振子能级.svg]]

---
[[29 Laguerre 多项式与指数函数的正交展开|上一页]]　·　[[拓扑导读|拓扑目录]]
