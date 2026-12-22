---
tags:
  - math
  - 数学分析
  - 类型/判别
  - 细讲
知识大类: "渐近分析与求和"
大类序号: 9
专题: "有理逼近与模一等分布"
专题序号: 11
专题内顺序: 2
专题内总数: 3
顺序: 427
---

## theorem

记 $e(t)=e^{2\pi i t}$，$x_j\in[0,1)$。下列三个条件等价。

1. 对每个半开区间 $I=[a,b)\subset[0,1)$，有 $N^{-1}\#\{j\le N:x_j\in I\}\to b-a$，称为等分布。
2. 对每个黎曼可积函数 $f:[0,1]\to\mathbb C$，有
$$
\frac1N\sum_{j=1}^N f(x_j)\longrightarrow\int_0^1 f(t)\,dt .
$$
3. 对每个非零整数 $k$，有 $N^{-1}\sum_{j=1}^N e(kx_j)\to0$。

## 证明

**Step 1**　记 $A_N(f)=N^{-1}\sum_{j=1}^N f(x_j)$。由第一条与线性性，半开分割上的阶梯函数满足 $A_N(g)\to\int_0^1 g$。若 $f$ 为实值，取下、上阶梯函数 $l\le f\le u$，则
$$
\int_0^1l\le\liminf_N A_N(f)\le\limsup_N A_N(f)\le\int_0^1u .
$$
由黎曼可积性，$\int_0^1(u-l)$ 可任意小。对实、虚部分别使用此结论得第二条，取 $f(t)=e(kt)$ 即得第三条。

**Step 2**　设第三条成立。对每个固定的三角多项式 $P$，有 $A_N(P)\to\int_0^1P$，因为非零频率的平均都趋零。对连续的 $1$ 周期函数 $g$，取
$$
K_m(t)=\frac1m\left|\sum_{\ell=0}^{m-1}e(\ell t)\right|^2,\qquad
P_m(x)=\int_{-1/2}^{1/2}g(x-t)K_m(t)\,dt .
$$
展开平方可知 $K_m$ 为三角多项式，常数项为 $1$。换元 $u=x-t$ 后，逐项积分可知 $P_m$ 也是三角多项式。对 $0<\delta<1/2$，
$$
\int_{-1/2}^{1/2}K_m=1,\qquad
K_m(t)\le\frac1{m\sin^2(\pi\delta)}
\quad(\delta\le |t|\le1/2).
$$
先对固定的 $m$ 让 $N\to\infty$，再按 $|t|<\delta$ 与 $|t|\ge\delta$ 估计卷积，得
$$
\begin{aligned}
\limsup_N\left|A_N(g)-\int_0^1 g\right|
&\le 2\|P_m-g\|_\infty\\
&\le 2\omega_g(\delta)+\frac{4\|g\|_\infty}{m\sin^2(\pi\delta)} .
\end{aligned}
$$
依次令 $m\to\infty$、$\delta\downarrow0$，得到连续周期函数的结论。

**Step 3**　把 $0,1$ 视作同一点。对长度在 $(0,1)$ 内的区间 $I$，在其两端各向内留 $\delta$ 作从 $0$ 到 $1$ 或从 $1$ 到 $0$ 的线性过渡，得连续周期下界 $g_-$。向外留 $\delta$ 作相同过渡，得上界 $g_+$。当 $2\delta<\min(|I|,1-|I|)$ 时，
$$
g_-\le\mathbf1_I\le g_+,\qquad
\int_0^1(g_+-g_-)\le4\delta .
$$
先对两个连续函数取平均极限，再令 $\delta\downarrow0$ 即得第一条。空区间与整区间直接成立。

> [!note]- Remark
> 若 $a=0$，周期连续的下界在 $0$ 与 $1$ 处都应取 $0$，上界则在这两点都取 $1$。把过渡区间放到圆周上，跨过端点时也只多算一小段弧长。

## 证明的直观思路

区间两端有跳跃，连续函数无法一致逼近它的示性函数。这里最终只比较平均值，可以用两条连续曲线把跳跃夹在很窄的范围内。对连续曲线，再用非负的三角多项式作局部平均，就把计数问题化成了逐个频率的抵消。

## 复盘

若只知每个区间内的频率上极限不超过区间长度，把补集拆成至多两个区间，便得到相反的下极限估计。总质量恒为 $1$，因此所有区间同时成立的单侧估计已足够。核 $K_m$ 的两项性质与[[Bernstein 多项式与连续函数的一致逼近|Bernstein 逼近]]相同，权重之和为一，远离待估点的权重趋零。

## 补充

这里的非负三角核经周期缩放就是[[Fourier 部分和、Dirichlet 核与 Fejér 平均|Fejér 核]]，它来自对普通 Fourier 部分和取算术平均。

## 推广

### 对起始相位一致的无理旋转平均

若 $g$ 为周期一的 Riemann 可积函数，$\alpha$ 无理，则
$$
\sup_{x\in\mathbb R}\left|\frac1N\sum_{j=0}^{N-1}g(x+j\alpha)-\int_0^1g\right|\to0 .
$$
对非零频率 $k$，起始点只使几何和多出模为一的因子 $e(kx)$，故估计 $2/(N|1-e(k\alpha)|)$ 与 $x$ 无关。对实值 $g$，用[[Riemann–Stieltjes 积分的振幅判据与跳跃点|周期三角多项式的上下逼近]]选 $q\le g\le p$，使 $\int(p-q)<\varepsilon$。固定 $p,q$ 后分别取一致极限，平均值与 $\int g$ 的差的绝对值最终至多 $2\varepsilon$。复值函数对实、虚部分开处理。周期 $2\pi$、步长一的情形只需取 $\alpha=1/(2\pi)$。

## 高阶/现代视角

### 无理旋转为何只有一种不变概率分布

把相差整数的实数视为同一点，得到圆周 $\mathbb T=\mathbb R/\mathbb Z$，记 $R_\alpha x=x+\alpha$。概率测度 $\nu$ 在旋转下不变，是指 $\nu(R_\alpha^{-1}E)=\nu(E)$ 对每个 Borel 集 $E$ 成立。于是对连续函数 $g$ 有 $\int g\circ R_\alpha\,d\nu=\int g\,d\nu$。

取 $g(x)=e(kx)$，便得到
$$
(1-e(k\alpha))\int e(kx)\,d\nu(x)=0 .
$$
当 $\alpha$ 无理时，除了 $k=0$，所有积分都为零。因此 $\nu$ 与均匀分布对三角多项式的积分相同。由[[Fourier 部分和、Dirichlet 核与 Fejér 平均|Fejér 一致逼近]]，对连续函数也相同。再用上下连续函数夹住每个区间的示性函数，使两者的普通积分差任意小，就得到区间的质量恰为其长度。

有理旋转 $\alpha=p/q$（既约）则保留频率 $q$。在 $0,1/q,\ldots,(q-1)/q$ 上等分质量也得到不变概率测度，但 $\int e(qx)\,d\nu=1$。无理性在这里精确地排除了每一个非零的不变频率。

## 可提炼出的技术和思想

[[连续截断法|连续截断]]在这里要做成上下两条界。若只在区间端点附近允许误差，先让两条界的积分差小，再对固定的连续函数计算平均。直接假设采样点很少落在误差区内，会提前用到待证结论。

## 应用和例子

若 $\alpha$ 无理，$x_j=\{j\alpha\}$，则 $k\ne0$ 时
$$
\left|\frac1N\sum_{j=1}^N e(kx_j)\right|
\le\frac{2}{N|1-e(k\alpha)|}\to0 .
$$
所以每个非退化区间都包含无穷多项。取 $\alpha=1/(2\pi)$，由正弦、余弦的连续性知 $\sin n,\cos n$ 的聚点集均为 $[-1,1]$。[[Dirichlet 同时逼近定理与周期函数的近似周期|同时逼近]]保证某些时刻回到原相位附近，等分布还算出了落在每段弧内的时间比例。

### 指数里含有振荡项

级数 $\sum_{n\ge1}n^{-\alpha-\sin n}$ 在 $\alpha>2$ 收敛，在 $\alpha\le2$ 发散。前者直接用 $\alpha+\sin n\ge\alpha-1>1$。当 $\alpha<2$ 时，$\sin n\le1-\alpha$ 在圆周上对应正长度的弧，由等分布知每个充分大的 $[N,2N)$ 中至少有 $cN$ 个这样的 $n$，其贡献至少为 $c/2$。

临界 $\alpha=2$ 时，固定的弧不够小。用[[Dirichlet 同时逼近定理与周期函数的近似周期|Dirichlet 有理逼近]]取无穷多既约 $p/q$ 满足 $|1/(2\pi)-p/q|<1/q^2$。每连续 $q$ 个整数写成 $n=m+j$，$1\le j\le q$。圆周上 $m/(2\pi)+jp/q$ 模一组成等距网格，而 $n/(2\pi)$ 离对应格点不到 $1/q$。选离 $3/4$ 最近的格点，圆周距离至多为 $1/(2q)$。故有一个 $n$ 和整数 $\ell$ 使
$$
\begin{gathered}
|\theta|=\left|n-\frac{3\pi}{2}-2\ell\pi\right|
\le 2\pi\left(\frac1{2q}+\frac1q\right)=\frac{3\pi}q,\\
1+\sin n=1-\cos\theta\le\frac{9\pi^2}{2q^2}.
\end{gathered}
$$

只要 $n\le e^{q^2}$，就有 $n^{-2-\sin n}=n^{-1}\exp(-(1+\sin n)\ln n)\ge e^{-9\pi^2/2}/n$。取 $m=0,q,2q,\ldots$，把前 $\lfloor e^{q^2}/q\rfloor$ 段各留一项，得到下界
$$
\frac{e^{-9\pi^2/2}}q\sum_{j=1}^{\lfloor e^{q^2}/q\rfloor}\frac1j\longrightarrow+\infty .
$$

> [[00 渐近分析与求和总览|09 · 渐近分析与求和]]　›　[[00 渐近分析与求和总览#11 · 有理逼近与模一等分布|有理逼近与模一等分布]]　·　专题内顺序 **02 / 03**

---
[[Dirichlet 同时逼近定理与周期函数的近似周期|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[van der Corput 差分判据与多项式等分布|下一页]]
