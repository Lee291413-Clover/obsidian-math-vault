---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 249
---

## definition

设 $f(z)=\sum_{n\ge0}c_nz^n\not\equiv0$ 为整函数，$M(r)=\max_{|z|=r}|f(z)|$，定义增长阶

$$
\rho=\inf\{\sigma>0:\exists A,B>0,\ \forall r\ge0,\ M(r)\le A e^{Br^\sigma}\}
$$

（空集下确界为 $+\infty$）。固定 $\sigma>0$。上述增长界成立当且仅当

$$
\limsup_{n\to\infty} n^{1/\sigma}|c_n|^{1/n}<\infty.
$$

若增长界成立，按重数计非零根 $a_j$，则 $n(r)=\#\{j:0<|a_j|\le r\}=O(r^\sigma)$。若 $\rho<\infty$，则

$$
\sum_j |a_j|^{-s}<\infty \qquad(s>\rho).
$$

## 证明

**Step 1**　对 $n\ge1$ 由[[34 Cauchy 估计|Cauchy 估计]]，取 $r^\sigma=n/(B\sigma)$，

$$
|c_n|\le A e^{Br^\sigma}r^{-n}
=A\left(\frac{eB\sigma}{n}\right)^{n/\sigma}.
$$

**Step 2**　反过来设 $|c_n|\le (C n^{-1/\sigma})^n$，$n\ge1$。对 $r>0$，

$$
\begin{aligned}
\sup_{x>0}\left(x\log(2Cr)-\frac x\sigma\log x\right)&=\frac{(2Cr)^\sigma}{e\sigma},\\
\sum_{n\ge1}|c_n|r^n
&\le\sum_{n\ge1}2^{-n}\exp\frac{(2Cr)^\sigma}{e\sigma}.
\end{aligned}
$$

**Step 3**　设 $f=z^m g$，$g(0)\ne0$。由[[03 Jensen 公式与零点的积分计数|Jensen 公式]]，$r\ge1$ 时

$$
n(r)\log 2\le\log A+B(2r)^\sigma-m\log(2r)-\log|g(0)|.
$$

选 $\rho<\sigma<s$，则

$$
\sum_{|a_j|\ge1}|a_j|^{-s}
\le\sum_{k\ge0}2^{-ks} n(2^{k+1})
\le C'\sum_{k\ge0}2^{-k(s-\sigma)}<\infty .
$$

## 证明的直观思路

在同一条圆上估计全部 Taylor 系数，只能看见某个固定的几何衰减率。整函数允许每一项另选圆周。把 $r^{-n}$ 的下降与 $e^{Br^\sigma}$ 的上升相平衡，就能看出第 $n$ 项自然对应的半径。反过来若每项只用全体中的最大值估计，无穷次相加仍会发散，所以预先从每项提出一个 $2^{-n}$。

## 复盘

增长界是对函数的上界，零点过密则会迫使函数长得足够快。$\sin\pi z$ 的非零根为 $\pm n$，$\cos\sqrt z=\sum(-1)^n z^n/(2n)!$ 的根为 $\pi^2(n+1/2)^2$，$n\ge0$。由指数表示分别有 $M(r)\le e^{\pi r},e^{\sqrt r}$，而根数分别与 $r,\sqrt r$ 同阶，故阶为 $1,1/2$，临界倒幂和都发散。收敛的倒幂和正是[[08 Weierstrass 因子分解与指定零点的整函数|规范乘积]]的收敛条件。

同样是选半径，目标可能完全不同。估计 $c_n$ 时要让上界尽量小。估计零点乘积的倒数时，先要让整条圆周远离各根。这里得到的 $\sum_j|a_j|^{-s}<\infty$ 正好使[[避零圆周的选取与例外集估计|被排除的半径区间]]长度之和有限。

## 注意

下确界未必达到。例如取 $c_n=(\log(n+1)/n)^n$，$n\ge1$。根值判别知级数整，系数条件在所有 $\sigma>1$ 时成立，在 $\sigma=1$ 时失败。它的阶仍为一。

## 应用和例子

非零多项式的阶为零。$b\ne0,\ k\ge1$ 时 $\max_{|z|=r}|\exp(bz^k)|=\exp(|b|r^k)$，故阶为 $k$。$\exp(e^z)$ 沿正实轴已超出任意有限阶。若 $\alpha>0$，

$$
\int_1^n\log x\,dx\le\log(n!)\le\int_1^n\log x\,dx+\log n
\ \Longrightarrow\
(n!)^{-\alpha/n}\sim(e/n)^\alpha,
$$

因而 $\sum z^n/(n!)^\alpha$ 的阶为 $1/\alpha$。

### 快速衰减与整延拓
取 $\alpha>1,\ q=\alpha/(\alpha-1)$。由 $\sup_{t\ge0}(rt-t^\alpha/2)=C_\alpha r^q$，

$$
F(z)=\int_{\mathbb R}e^{-|t|^\alpha}e^{-izt}\,dt,\qquad
|F(z)|\le e^{C_\alpha|z|^q}\int_{\mathbb R}e^{-|t|^\alpha/2}\,dt .
$$

同一估计在紧集上可用[[05 含参积分的全纯性与紧集一致控制|含参积分的全纯判别]]。取 $c>0$ 使 $(2c)^\alpha\le c/2$。当 $y>0$，在 $c y^{q-1}\le t\le2cy^{q-1}$ 上，$yt-t^\alpha\ge cy^q/2$，全实轴被积函数为正，故

$$
F(iy)\ge c y^{q-1} e^{cy^q/2}.
$$

由此阶恰为 $q$。这里使用角频率，若核写作 $e^{2\pi i\nu t}$，自变量是 $z=-2\pi\nu$。$\alpha=2$ 时可与[[01 Fourier 变换的频率约定与高斯积分的平移|高斯积分的精确公式]]对照。

估出 $\log M(r)=O(r^2)$ 只能说明阶至多为二。[[11 Theta 级数与半格点乘积的增长阶|Theta 级数与半格点乘积]]分别从单个 Fourier 系数和零点计数得到下界，这两种方法都避开了复数项之间的抵消。

---
[[03 Jensen 公式与零点的积分计数|上一页]]　·　[[复分析导读|复分析目录]]　·　[[05 全纯函数的无穷乘积与对数导数|下一页]]
