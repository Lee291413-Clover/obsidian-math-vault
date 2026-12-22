---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 278
---

## proposition

在积分收敛的竖带内记 $\mathcal Mf(s)=\int_0^\infty f(t)t^{s-1}dt$，$\sigma=\Re s$。有

$$
\begin{aligned}
\mathcal M(\cos)(s)&=\Gamma(s)\cos(\pi s/2) &&(0<\sigma<1),\\
\mathcal M(\sin)(s)&=\Gamma(s)\sin(\pi s/2) &&(-1<\sigma<1).
\end{aligned}
$$

正弦公式在零点取可去延拓。若 $f$ 光滑且各阶导数在无穷远比任一负幂衰减得快，则

$$
I(s)=\mathcal Mf(s)/\Gamma(s)\quad(\sigma>0)
$$

可延拓为整函数，$I(-n)=(-1)^nf^{(n)}(0)$，$n=0,1,\ldots$。这里假设 $f$ 在 $0$ 处也光滑。

## 直观理解

Fourier 变换把平移化为相位因子。换元 $u=at$ 后，$\mathcal M(f(a\,\cdot))(s)=a^{-s}\mathcal Mf(s)$，$a>0$。乘法尺度在 $x=\log t$ 坐标里正是平移。

## 证明

**Step 1**　设 $0<\sigma<1$。在第一象限的扇环上用主支，对 $e^{-w}w^{s-1}$ 积分。

![[07 数学插图/复分析专题/指数积分转向虚轴的四分之一圆环.png|302]]

小圆弧积分为 $O_s(\epsilon^\sigma)$，大圆弧由 $\cos\theta\ge1-2\theta/\pi$ 有

$$
\left|\int_{\mathrm{arc}}e^{-w}w^{s-1}dw\right|
\le C_s R^\sigma\int_0^{\pi/2}e^{-R\cos\theta}d\theta
\le C_s' R^{\sigma-1}.
$$

两弧极限均为零。虚轴向下，故 $\Gamma(s)=e^{i\pi s/2}\int_0^\infty e^{-it}t^{s-1}dt$。第四象限同理，

$$
\int_0^\infty e^{\pm it}t^{s-1}dt=e^{\pm i\pi s/2}\Gamma(s).
$$

两式作和、作差即得结论。

**Step 2**　对 $\Re s<1$，分部积分使无穷端的余项由

$$
\left|\int_R^\infty e^{\pm it}t^{s-1}dt\right|
\le R^{\sigma-1}\left(1+\frac{|s-1|}{1-\sigma}\right)
$$

控制。零端 $|\sin t|\le t$。故正弦变换在 $-1<\sigma<1$ 局部一致收敛、全纯。由[[01 Gamma 函数的亚纯延拓与反射公式|Gamma 在原点的留数]]，右侧在零点可去，再用[[04 恒等定理与解析延拓|恒等定理]]。

**Step 3**　对光滑快速衰减的 $f$，在 $\sigma>0$ 分部积分 $k$ 次，并用递推式，

$$
I(s)=\frac{(-1)^k}{\Gamma(s+k)}\int_0^\infty f^{(k)}(t)t^{s+k-1}dt .
$$

右边在 $\sigma>-k$ 全纯，重叠区域相容。取 $s=-n,\ k=n+1$，

$$
I(-n)=(-1)^{n+1}\int_0^\infty f^{(n+1)}(t)dt=(-1)^nf^{(n)}(0).
$$

> [!note]- Remark
> 例如 $f(t)=e^{-t^2}$ 时 $I(0)=1$。最后一次积分已将导数的阶数降了一阶。若在 $s=0$ 仅凭 $1/\Gamma(0)$ 的零值断定结果为零，就忽略了 Mellin 积分可能同时有极点。

## 证明的直观思路

若把 $\cos t$ 和 $\sin t$ 各自搬到虚轴，都会出现指数增长的一半。先合成单个振荡指数再选择旋转方向，才会逐渐转为衰减。在弧接近虚轴的地方，指数衰减并不一致，所缺的一次 $R^{-1}$ 来自对角度积分。

## 复盘

变形围道使振荡变衰减。分部积分则把危险的零端幂次提高，代价是对 $f$ 求导。两者的适用条件不同，尤其正弦和余弦不满足第三步的快速衰减条件。取 $s=0,-1/2$，

$$
\int_0^\infty\frac{\sin t}{t}dt=\frac\pi2,\qquad
\int_0^\infty\frac{\sin t}{t^{3/2}}dt=\sqrt{2\pi}.
$$

## 高阶/现代视角

### 乘法群上的 Fourier 变换

伸缩 $t\mapsto at$ 经 $t=e^x$ 化成平移 $x\mapsto x+\log a$，相应的不变积分元是 $dt/t=dx$。固定实数 $\sigma$，假设 $\int_0^\infty |f(t)|t^\sigma\,dt/t<\infty$，令 $F_\sigma(x)=e^{\sigma x}f(e^x)$，则

$$
\mathcal Mf(\sigma+i\xi)=\int_{\mathbb R}F_\sigma(x)e^{i\xi x}\,dx
=\widehat{F_\sigma}(-\xi).
$$

负号来自[[01 Fourier 变换的频率约定与高斯积分的平移|角频率约定]]。因此 Mellin 变换沿一条竖线取值，等于在对数坐标上作一次 Fourier 变换。

若 $g$ 也满足同一加权可积条件，定义乘法卷积

$$
(f*_M g)(t)=\int_0^\infty f(t/u)g(u)\,\frac{du}{u}.
$$

以 $v=t/u$ 换元，二重积分的绝对值积分等于两个加权积分的乘积，所以卷积几乎处处存在，且在 $\Re s=\sigma$ 上

$$
\mathcal M(f*_M g)(s)
=\int_0^\infty\!\!\int_0^\infty f(v)g(u)(vu)^s\frac{dv}{v}\frac{du}{u}
=\mathcal Mf(s)\mathcal Mg(s).
$$

取 $f=g=\mathbf 1_{(0,1]}$。当 $0<t\le1$ 时，被积函数非零的范围是 $t\le u\le1$，于是

$$
(f*_M f)(t)=\mathbf 1_{(0,1]}(t)\log(1/t),\qquad
\int_0^1 t^{s-1}\log(1/t)\,dt=\frac1{s^2}\quad(\Re s>0).
$$

两个简单极点相乘成为二阶极点，而原变量中多出的对数正好是区间 $[t,1]$ 在乘法不变测度下的长度。

## 应用和例子

### 对数坐标与水平带
对 $a>0$，令 $h(x)=e^{ax-e^x}$，取 $t=e^x$。按[[01 Fourier 变换的频率约定与高斯积分的平移|角频率的 Fourier 约定]]，

$$
\widehat h(\xi)=\int_{\mathbb R}e^{ax-e^x}e^{-ix\xi}dx
=\Gamma(a-i\xi),\qquad \xi=2\pi\nu .
$$

正号的振荡指数对应 $\widehat h(-\xi)$。而

$$
|h(x+iy)|=\exp(ax-e^x\cos y).
$$

包含实轴且两端都衰减的最大水平带为 $|y|<\pi/2$。边界上模为 $e^{ax}$，再向外就会出现超指数增长。由[[02 水平带上的全纯延拓、Fourier 衰减与反演|水平带移线]]，任取 $0<b<\pi/2$，

$$
|\Gamma(a-i\xi)|\le e^{-b|\xi|}\int_{\mathbb R}e^{ax-e^x\cos b}dx
=\frac{\Gamma(a)}{(\cos b)^a}e^{-b|\xi|}.
$$

---
[[09 Airy 函数的幂级数、Bessel 表示与增长阶|上一页]]　·　[[复分析导读|复分析目录]]　·　[[11 Riemann ζ 函数的亚纯延拓与函数方程|下一页]]
