---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
知识大类: "函数列与函数项级数"
大类序号: 7
专题: "Fourier 级数与三角逼近"
专题序号: 7
专题内顺序: 2
专题内总数: 4
顺序: 297
---

## theorem

在 $[-\pi,\pi]$ 上记 $(f,g)=(2\pi)^{-1}\int f\bar g$，$\|f\|_2^2=(f,f)$。对任意 $f,g\in L^2$，[[Fourier 部分和、Dirichlet 核与 Fejér 平均|Fourier 部分和]]满足
$$
\|S_nf-f\|_2\longrightarrow0,\qquad
(f,g)=\sum_{k\in\mathbb Z}\widehat f(k)\overline{\widehat g(k)} .
$$
取 $g=f$ 就得到 $\|f\|_2^2=\sum_k|\widehat f(k)|^2$。特别地，全部 Fourier 系数确定函数的几乎处处等价类。

## 证明

**Step 1**　令 $e_k(x)=e^{ikx}$，直接积分得 $(e_k,e_j)=\delta_{kj}$。记 $\mathcal T_n$ 为频率绝对值不超过 $n$ 的三角多项式空间。$\widehat f(k)=(f,e_k)$，故 $f-S_nf$ 与 $\mathcal T_n$ 正交。对每个 $P\in\mathcal T_n$，
$$
\|f-P\|_2^2=\|f-S_nf\|_2^2+\|S_nf-P\|_2^2 .
$$
这说明普通部分和是同次数下平方误差最小的逼近。

**Step 2**　任给 $\varepsilon>0$。由[[36 Lp 空间中简单函数与连续函数的稠密性|连续函数在有限区间上的平方平均稠密性]]，取连续函数 $h$ 使 $\|f-h\|_2<\varepsilon/3$。在两端各长 $\delta$ 的区间内把 $h$ 改成接到零的线段，记作 $u$。取 $0<\delta<\pi$ 充分小，则
$$
\|h-u\|_2^2\le\frac{2\delta}{2\pi}(2\|h\|_\infty)^2
<(\varepsilon/3)^2 .
$$
因 $u(-\pi)=u(\pi)=0$，它的周期延拓连续。由[[Fourier 部分和、Dirichlet 核与 Fejér 平均|Fejér 定理]]取 $P=\sigma_m u$ 使 $\|u-P\|_\infty<\varepsilon/3$。对一切 $n\ge m$，由第一步及归一化测度，
$$
\|f-S_nf\|_2\le\|f-P\|_2
\le\|f-h\|_2+\|h-u\|_2+\|u-P\|_\infty<\varepsilon .
$$

> [!note]- Remark
> 两端只改两个函数值就能令它们相等，却未必得到连续的周期函数。例如 $h(x)=x$ 在接缝两侧的极限仍是 $\pi$ 和 $-\pi$。改动长度很短的两段，既能接上，又能使平方误差很小。

**Step 3**　由 Cauchy–Schwarz，$(S_nf,g)\to(f,g)$，而
$$
(S_nf,g)=\sum_{|k|\le n}\widehat f(k)\overline{\widehat g(k)} .
$$
先取 $g=f$ 得平方和公式，再对两列系数用 Cauchy–Schwarz，知右端级数绝对收敛。若两函数的系数相同，对差用平方和公式即可。

## 证明的直观思路

正交性只保证截取已有频率之后，剩下的误差不含这些频率。要排除一个与所有频率都正交的非零函数，还需要三角多项式稠密。这里不要求普通部分和自己给出一致逼近。只要平均后的和提供一个足够好的竞争者，普通部分和的平方误差就不会更大。

## 复盘

对实函数写 $f\sim a_0/2+\sum_{k\ge1}(a_k\cos kx+b_k\sin kx)$，则 $\widehat f(0)=a_0/2$，$\widehat f(\pm k)=(a_k\mp ib_k)/2$。所以
$$
\frac1\pi\int_{-\pi}^{\pi}|f|^2=\frac{a_0^2}2+\sum_{k\ge1}(a_k^2+b_k^2).
$$
用 $g=\mathbf1_{[c,d]}$ 可知 Fourier 级数能在任意子区间上逐项积分。事实上 $|\int_c^d(f-S_nf)|\le\sqrt{2\pi(d-c)}\|f-S_nf\|_2$，误差对两端点一致趋零。

## 高阶/现代视角

### 哪些数列恰好是一组 Fourier 系数

Parseval 等式说明 Fourier 系数不丢失长度。反过来，任取 $\sum_{k\in\mathbb Z}|c_k|^2<\infty$，置 $p_n(x)=\sum_{|k|\le n}c_ke^{ikx}$。正交性使
$$
\|p_m-p_n\|_2^2=\sum_{n<|k|\le m}|c_k|^2\longrightarrow0\quad(m>n\to\infty).
$$
由[[35 Lp 空间的完备性|平方可积空间的完备性]]，存在 $f$ 使 $p_n\to f$ 于 $L^2$。固定 $k$ 再取 $n\ge |k|$，
$$
|\widehat f(k)-c_k|\le\|f-p_n\|_2\longrightarrow0 .
$$
因此 $f\mapsto(\widehat f(k))_{k\in\mathbb Z}$ 是 $L^2$ 到 $\ell^2(\mathbb Z)$ 的满射等距同构。这就是 Riesz–Fischer 定理在三角系中的形式。

例如取 $c_k=1/k$（$k\ge1$），其余为零。对应的 $f$ 确实属于 $L^2$，但 $p_n(0)=1+1/2+\cdots+1/n$ 发散。改变 $f(0)$ 也无法改变任何一个系数。由此可见，平方可和性决定的是函数的几乎处处等价类。

## 可提炼出的技术和思想

[[正交分解与最小范数代表元|正交投影]]说明在同一个有限维空间里，部分和的平方误差不超过任意竞争者。于是可以让另一种逼近方法负责证明稠密性。以后换成别的正交系，也先分清这两条证据分别从哪里来。

## 应用和例子

令 $f=\mathbf1_{[-a,a]}$，$0<a<\pi$。则 $\widehat f(0)=a/\pi$，$k\ne0$ 时 $\widehat f(k)=\sin(ka)/(\pi k)$，代入得到
$$
\sum_{k=1}^\infty\frac{\sin^2(ka)}{k^2}=\frac{a(\pi-a)}2 .
$$
取 $a=1$，将零项按连续延拓补为一，便有 $\sum_{k\in\mathbb Z}(\sin k/k)^2=\pi$。与[[正弦商的自卷积与三个正弦商的二重积分|正弦商的全轴平方积分]]相比，这里将区间指示函数按离散频率展开。

### 只估计一个余弦系数时

设 $f\in C^1[0,1]$，$k\ge1$ 为整数，$a=\int_0^1 f(x)\cos(k\pi x)\,dx$。由分部积分 $k\pi a=-\int_0^1f'(x)\sin(k\pi x)\,dx$。两式分别用 Cauchy，得
$$
|a|^4\le\frac1{4k^2\pi^2}\int_0^1 |f|^2\int_0^1 |f'|^2.
$$
取 $f(x)=\cos(k\pi x)$ 同时取等。无需展开全体系数，分别保留一个正交分量就够了。

### 非负函数的正弦和余弦系数

设 $f\ge0$ 在 $[-\pi,\pi]$ 属于 $L^p$，$1<p<\infty$，$q=p/(p-1)$。记 $a=\int f\cos x,\ b=\int f\sin x$。先把向量 $(a,b)$ 投影到自身方向，由非负性和 Hölder 不等式，
$$
\sqrt{a^2+b^2}=\max_\theta\int f(x)\cos(x-\theta)\,dx
\le\|f\|_p\left(\int_{-\pi/2}^{\pi/2}\cos^q x\,dx\right)^{1/q}.
$$
由[[Beta 积分与递推|Beta 积分]]及二维幂平均比较，
$$
|a|^p+|b|^p\le 2^{\max(1-p/2,0)}
B\!\left(\frac12,\frac{q+1}2\right)^{p-1}\int f^p .
$$
取 $f=(\cos(x-\theta)_+)^{q-1}$，$p<2$ 时让方向角为 $\pi/4$，$p\ge2$ 时为零，即同时取等。$p=1$ 时直接得到 $|a|+|b|\le\sqrt2\int f$。非负函数的系数也可以为负，所以实数幂前应先取绝对值。

### 怎样处理整条半轴上的积分

在[[一阶欧拉–麦克劳林公式与周期锯齿核|正弦积分尾和]]中，将积分按周期折回单位区间，先扣掉常量，剩下的权函数就有界了。于是只需 Fourier 部分和在一个周期内平方平均收敛。

### 先投影，再处理微分方程

在单位正方形 $\Omega$ 内考虑 $\Delta u=x$，边界上 $u=0$。记 $\phi_{mn}=\sin(m\pi x)\sin(n\pi y)$，$m,n\ge1$，其平方积分为 $1/4$。先设 $u\in C^2(\overline\Omega)$。也可直接要求 $u$ 对每个双正弦函数满足下列积分等式，作为求系数的前提。由两次分部积分，
$$
\iint_\Omega u\Delta\phi_{mn}
=\iint_\Omega x\phi_{mn}
=\frac{(-1)^{m+1}(1-(-1)^n)}{mn\pi^2}.
$$
其中边界项因 $u$ 和 $\phi_{mn}$ 都在边界为零而消失。由 $\Delta\phi_{mn}=-\pi^2(m^2+n^2)\phi_{mn}$ 可知
$$
A_{mn}=4\iint_\Omega u\phi_{mn}
=\frac{4(-1)^m(1-(-1)^n)}{\pi^4mn(m^2+n^2)}.
$$

反过来，由 $m^2+n^2\ge2mn$ 知 $\sum_{m,n\ge1}|A_{mn}|<\infty$。取
$$
u_{M,N}=\sum_{m\le M,n\le N}A_{mn}\phi_{mn} .
$$
它一致收敛到边界为零的连续函数 $u$。记 $X_M,Y_N$ 为 $x$ 与常数一在 $(0,1)$ 上的正弦部分和。由系数公式 $\Delta u_{M,N}=X_M(x)Y_N(y)$。分别作奇延拓，由一维平方平均收敛及变量分离，
$$
\|\Delta u_{M,N}-x\|_{L^2(\Omega)}
\le\|X_M-x\|_2\|Y_N\|_2+\|x\|_2\|Y_N-1\|_2\longrightarrow0 .
$$
在右侧各范数都取在 $(0,1)$ 上，且 $\|Y_N\|_2$ 有界。对任意 $\psi\in C_c^\infty(\Omega)$，先对有限和分部积分，再令 $M,N\to\infty$，
$$
\iint_\Omega u\,\Delta\psi
=\lim_{M,N\to\infty}\iint_\Omega(\Delta u_{M,N})\psi
=\iint_\Omega x\psi .
$$
这就验证了方程在分布意义下成立。

### 把周期固定为一时

在 $L^2[a,b]$ 中，$\{e^{2\pi i n x}:n\in\mathbb Z\}$ 完备当且仅当 $b-a\le1$。若长度不超过一，与各项正交的函数补零到 $[a,a+1]$，所有 Fourier 系数仍为零，换元后由 Parseval 等式知它几乎处处为零。

若 $b-a>1$，取 $0<\delta<\min(1,b-a-1)$，令 $E=(a,a+\delta)$。则 $\mathbf 1_E-\mathbf 1_{E+1}$ 非零，和任一整数频率的指数函数作内积时两段正好抵消。这里说的是完备性，短于一个周期时不同指数函数一般并不正交。

> [[00 函数列与函数项级数总览|07 · 函数列与函数项级数]]　›　[[00 函数列与函数项级数总览#07 · Fourier 级数与三角逼近|Fourier 级数与三角逼近]]　·　专题内顺序 **02 / 04**

---
[[Fourier 部分和、Dirichlet 核与 Fejér 平均|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[连续函数的周期化与 Poisson 求和公式|下一页]]
