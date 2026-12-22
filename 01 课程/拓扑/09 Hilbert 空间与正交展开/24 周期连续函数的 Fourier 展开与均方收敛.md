---
tags:
  - math
  - 拓扑
  - 类型/定理
  - 细讲
顺序: 408
---

## theorem

在 $2\pi$ 周期连续复函数空间上令
$$
(f,g)=\frac1{2\pi}\int_0^{2\pi}f(t)\overline{g(t)}\,dt,\qquad
c_n=(f,e^{int}).
$$
则 $e^{int}$，$n\in\mathbb Z$，构成标准正交基，
$$
f=\sum_{n\in\mathbb Z}c_ne^{int}\quad\text{按均方收敛},\qquad
\frac1{2\pi}\int_0^{2\pi}|f(t)|^2\,dt=\sum_n|c_n|^2 .
$$

## 证明

**Step 1**

直接积分得 $(e^{int},e^{imt})=\delta_{nm}$。在单位圆上，$z^n$，$n\in\mathbb Z$，的有限线性组合构成含常数、分离点且关于共轭封闭的代数，因为 $\bar z=z^{-1}$。由[[60 复函数代数的 Stone–Weierstrass 定理|复 Stone–Weierstrass 定理]]，该代数一致稠密。

**Step 2**

给定 $\varepsilon>0$，取三角多项式 $p$ 使 $\|f-p\|_\infty<\varepsilon$。对包含 $p$ 全部频率的有限集 $F$，由[[20 标准正交系、Bessel 不等式与 Parseval 等式|正交投影的最小误差性质]]，
$$
\left\|f-\sum_{n\in F}c_ne^{int}\right\|_2
\le\|f-p\|_2\le\|f-p\|_\infty<\varepsilon .
$$
故有限和网收敛，取平方范数即得等式。

## 证明的直观思路

能找到某个一致逼近的三角多项式，并不说明 Fourier 部分和恰好是那一个。均方误差有最优性可用，所以只需要知道存在一个足够好的竞争者。

## 复盘

若写成 $a_0+\sum_{n\ge1}(a_n\cos nt+b_n\sin nt)$，则 $a_0=c_0$，$a_n=c_n+c_{-n}$，$b_n=i(c_n-c_{-n})$，从而
$$
\|f\|_2^2=|a_0|^2+\frac12\sum_{n\ge1}(|a_n|^2+|b_n|^2).
$$
以上论证不包含逐点或一致收敛的断言。若另知部分和一致收敛，则该极限也必为 $f$，因为均方极限唯一且函数连续。

## 高阶/现代视角

若需要一致逼近，可把对称部分和 $S_jf$ 改成算术平均 $\sigma_N f=N^{-1}\sum_{j=0}^{N-1}S_jf$。同一个频率 $k$ 被计入 $N-|k|$ 次（$|k|<N$），故
$$
\begin{aligned}
\sigma_N f(x)&=\frac1{2\pi}\int_{-\pi}^{\pi} f(x-t)K_N(t)\,dt,\\
K_N(t)&=\sum_{|k|<N}\left(1-\frac{|k|}N\right)e^{ikt}
=\frac1N\left|\sum_{j=0}^{N-1}e^{ijt}\right|^2 .
\end{aligned}
$$
这个 Fejér 核非负，常数项为 $1$，所以总积分为 $2\pi$。在 $\delta\le|t|\le\pi$ 上由等比求和有 $K_N(t)\le1/(N\sin^2(\delta/2))$。将积分分成两段，记 $\omega_f(\delta)=\sup_{x,|t|\le\delta}|f(x-t)-f(x)|$，便有
$$
\|\sigma_N f-f\|_\infty
\le\omega_f(\delta)+\frac{2\|f\|_\infty}{N\sin^2(\delta/2)} .
$$
先把 $\delta$ 选小，再让 $N$ 增大，即得一致收敛。这里真正起作用的是[[近似恒等与质量集中|非负核的质量集中]]。例如对 $f(x)=e^{ix}$，平均后系数为 $1-1/N$，可见改变的是每个频率的权重。

---
[[23 极小向量系与闭线性包的独立性|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[25 Besicovitch 平均内积与实频率的正交展开|下一页]]
