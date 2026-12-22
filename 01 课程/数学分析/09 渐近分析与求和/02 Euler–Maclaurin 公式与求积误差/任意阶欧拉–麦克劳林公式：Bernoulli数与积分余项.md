---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 方法/分部积分
  - 方法/渐近分析
  - 细讲
aliases:
  - 任意阶欧拉–麦克劳林公式
  - n阶欧拉–麦克劳林公式
  - 高阶欧拉–麦克劳林公式
  - Bernoulli数与积分余项
  - 周期Bernoulli核
理论块: 渐近分析理论
理论代码: A
块内顺序: 45
块内总数: 45
知识大类: "渐近分析与求和"
大类序号: 9
专题: "Euler–Maclaurin 公式与求积误差"
专题序号: 2
专题内顺序: 3
专题内总数: 6
顺序: 374
---

## theorem

由母函数
$$
\frac{t e^{xt}}{e^t-1}=\sum_{r=0}^{\infty}B_r(x)\frac{t^r}{r!}\qquad (|t|<2\pi)
$$
定义 Bernoulli 多项式 $B_r(x)$，并记 Bernoulli 数 $B_r:=B_r(0)$。这里取 $B_1(1)=+\frac12$、$B_1(0)=-\frac12$，而 $r\ge2$ 时 $B_r=B_r(1)$。前几个偶指标值为
$$
B_2=\frac16,\qquad B_4=-\frac1{30},\qquad B_6=\frac1{42},\qquad B_8=-\frac1{30},\qquad B_{10}=\frac5{66},
$$
且 $B_{2r+1}=0\ (r\ge1)$。再令 $\{x\}=x-\lfloor x\rfloor$，把各阶核周期延拓为 $\mathcal B_r(x):=B_r(\{x\})$，并简记 $\Delta g:=g(b)-g(a)$。

设整数 $a<b$，$f\in C^p[a,b]$，其中 $p\ge1$。任意阶欧拉–麦克劳林公式为
$$
\sum_{k=a}^{b}f(k)
=\int_a^b f(x)\,\mathrm{d}x+\frac{f(a)+f(b)}2
+\sum_{1\le r\le\lfloor p/2\rfloor}\frac{B_{2r}}{(2r)!}\Delta f^{(2r-1)}+R_p, \tag{1}
$$
其中积分余项
$$
R_p=\frac{(-1)^{p+1}}{p!}\int_a^b\mathcal B_p(x)f^{(p)}(x)\,\mathrm{d}x. \tag{2}
$$
最常用的是偶阶 $p=2m$（$m\ge1$）：
$$
\sum_{k=a}^{b}f(k)
=\int_a^b f(x)\,\mathrm{d}x+\frac{f(a)+f(b)}2
+\sum_{r=1}^{m}\frac{B_{2r}}{(2r)!}\Delta f^{(2r-1)}
-\frac{1}{(2m)!}\int_a^b\mathcal B_{2m}(x)f^{(2m)}(x)\,\mathrm{d}x. \tag{3}
$$
$p=1$ 回到 [[一阶欧拉–麦克劳林公式与周期锯齿核|一阶公式]]，$p=2$ 回到 [[二阶欧拉–麦克劳林公式：周期Bernoulli核与梯形修正|二阶公式]]。每多保留一个 Bernoulli 修正项，需要多提供两阶连续导数；余项不是“高阶小项”的同义词，而是上式中仍然精确存在的积分。

## 直观理解

### 为什么只有偶数 Bernoulli 数留下

一阶公式已经把求和与积分的差写成 $\int_a^b\mathcal B_1 f'$。$\mathcal B_1$ 是锯齿核，在每个整数点有跳跃，但它在每个周期上积分为零，所以能找到一个**连续的**周期原函数 $\mathcal B_2/2$。第一次分部积分把它变成
$$
\int_a^b\mathcal B_1f'\,\mathrm{d}x
=\frac{\mathcal B_2(b)f'(b)-\mathcal B_2(a)f'(a)}{2}-\frac12\int_a^b\mathcal B_2f''\,\mathrm{d}x.
$$
由于端点都是整数，$\mathcal B_2$ 在两端取同一个值 $B_2=\frac16$，于是读出 $\frac1{12}\Delta f'$；剩下的 $\mathcal B_2$ 仍零均值，又能连续地求出周期原函数 $\mathcal B_3/3$。可是 $\mathcal B_3$ 在整数端点的值为 $B_3=0$，再次分部积分没有新的边界项。继续求原函数，直到 $\mathcal B_4$ 才在端点取非零值 $B_4$，于是第四个 Bernoulli 数乘上 $\Delta f'''$ 出现。

因此机制并非“只取前两项猜一个公式”：每把一个零均值周期核换成它的连续周期原函数，就多分部积分一次；只有偶指标核在整数端点有非零的相同端点值。奇数指标 $>1$ 的边界值恒为零，这正是修正只含 $f',f''',f^{(5)},\ldots$ 的原因。奇偶交替的符号来自各次分部积分的符号及 $B_{2r}$ 自身符号，合起来恰是 $\frac{B_{2r}}{(2r)!}$。

## proof

**Step 1**　Bernoulli 核的导数、端点值与正交性

从母函数直接比较系数得 $B_r(1)-B_r(0)=\mathbf 1_{\{r=1\}}$、$B_r'(x)=rB_{r-1}(x)$，并且
$$
\int_0^1B_r(x)\,\mathrm{d}x=0\qquad(r\ge1).
$$
后一等式也可由 $\int_0^1e^{xt}\,\mathrm{d}x=\frac{e^t-1}{t}$ 代入母函数立刻得到。又 $\frac{t}{e^t-1}+\frac t2$ 是 $t$ 的偶函数，所以 $B_{2r+1}=0\ (r\ge1)$。对 $r\ge2$，$B_r(1)=B_r(0)$ 使周期延拓 $\mathcal B_r(x)=B_r(\{x\})$ 连续且 $1$-周期；$\mathcal B_1$ 在每个整数点有跳跃 $1$，但在非整数点有 $\mathcal B_1'=1$，在单位周期上仍零均值。对每个 $r\ge1$，在每个不穿过整数的区间上都有
$$
\mathcal B_r'(x)=r\mathcal B_{r-1}(x),\qquad
\int_0^1\mathcal B_r(u)\,\mathrm{d}u=0.
$$
取整数端点时，$r\ge2$ 有 $\mathcal B_r(a)=\mathcal B_r(b)=B_r$；特别地，
$$
\mathcal B_{2r}(a)=\mathcal B_{2r}(b)=B_{2r}\ne0,\qquad
\mathcal B_{2r+1}(a)=\mathcal B_{2r+1}(b)=0\quad(r\ge1).
$$
此外，$B_r(1-x)=(-1)^rB_r(x)$，故 $\mathcal B_{2r}$ 关于 $u=\frac12$ 偶对称。结合零均值，
$$
\int_0^1u\,\mathcal B_{2r}(u)\,\mathrm{d}u
=\int_0^1\left(u-\frac12\right)\mathcal B_{2r}(u)\,\mathrm{d}u=0. \tag{4}
$$
也就是说，每个偶周期核都同时与常数和一次函数正交；这一点将控制所有多项式余项。

**Step 2**　每次把零均值核连续化，再分部积分

对 $C^1[a,b]$ 上的函数，一阶公式可写成
$$
\sum_{k=a}^{b}f(k)=\int_a^b f(x)\,\mathrm{d}x+\frac{f(a)+f(b)}2+\int_a^b\mathcal B_1(x)f'(x)\,\mathrm{d}x. \tag{5}
$$
先设 $f\in C^2[a,b]$。令 $P_2=\frac12\mathcal B_2$，它是连续周期函数，且 $P_2'=\mathcal B_1$（除整数点外处处成立；积分不受有限个点影响）。在每个单位区间 $[k,k+1]$ 上分部积分并求和：
$$
\begin{aligned}
\int_a^b\mathcal B_1f'\,\mathrm{d}x
&=\sum_{k=a}^{b-1}\left(\bigl[P_2(x)f'(x)\bigr]_k^{k+1}-\int_k^{k+1}P_2(x)f''(x)\,\mathrm{d}x\right)\\
&=\frac{B_2}{2}\bigl(f'(b)-f'(a)\bigr)-\frac{1}{2!}\int_a^b\mathcal B_2(x)f''(x)\,\mathrm{d}x.
\end{aligned}
$$
中间各整数点处 $P_2$ 连续，左区间的右端值与右区间的左端值完全相消，只剩 $a,b$；而 $P_2(a)=P_2(b)=\frac{B_2}{2!}$。代回 $(5)$ 就得到 $m=1$ 时的 $(3)$。

下面归纳。假设对某个 $m\ge1$ 及 $f\in C^{2m}[a,b]$，$(3)$ 成立。把其中的余项记作
$$
R_{2m}=-\frac{1}{(2m)!}\int_a^b\mathcal B_{2m}(x)f^{(2m)}(x)\,\mathrm{d}x.
$$
若 $f$ 再多有两阶连续导数，由 $\mathcal B_{2m+1}'=(2m+1)\mathcal B_{2m}$ 及 $\mathcal B_{2m+1}(a)=\mathcal B_{2m+1}(b)=0$，分部积分得
$$
R_{2m}
=\frac{1}{(2m+1)!}\int_a^b\mathcal B_{2m+1}(x)f^{(2m+1)}(x)\,\mathrm{d}x. \tag{6}
$$
这正是 $(2)$ 中 $p=2m+1$ 的余项，因此奇数阶公式已经得到。再用 $\mathcal B_{2m+2}'=(2m+2)\mathcal B_{2m+1}$ 及两端值 $\mathcal B_{2m+2}(a)=\mathcal B_{2m+2}(b)=B_{2m+2}$：
$$
\begin{aligned}
R_{2m}
&=\frac{1}{(2m+1)!}\cdot\frac{1}{2m+2}\left(\bigl[\mathcal B_{2m+2}f^{(2m+1)}\bigr]_a^b-\int_a^b\mathcal B_{2m+2}f^{(2m+2)}\,\mathrm{d}x\right)\\
&=\frac{B_{2m+2}}{(2m+2)!}\Delta f^{(2m+1)}-\frac{1}{(2m+2)!}\int_a^b\mathcal B_{2m+2}(x)f^{(2m+2)}(x)\,\mathrm{d}x.
\end{aligned}
$$
把第一项并入求和，它就是 $(3)$ 的下一个 Bernoulli 修正；第二项是新的积分余项。归纳完成，偶阶式 $(3)$ 与式 $(1)$ 中 $\lfloor p/2\rfloor=0$、式 $(6)$ 的情形合起来就是一般形式 $(1)$–$(2)$。

**Step 3**　余项界与“何时余项恰好为零”

偶 Bernoulli 数的 Fourier 展开为
$$
\mathcal B_{2m}(x)=(-1)^{m+1}\frac{2(2m)!}{(2\pi)^{2m}}\sum_{n=1}^{\infty}\frac{\cos(2\pi nx)}{n^{2m}},
\qquad
B_{2m}=(-1)^{m+1}\frac{2(2m)!}{(2\pi)^{2m}}\zeta(2m).
$$
逐项取绝对值便得 $|\mathcal B_{2m}(x)|\le |B_{2m}|$，等号在整数点成立。因此若 $M_{2m}:=\|f^{(2m)}\|_{\infty,[a,b]}$，则
$$
|R_{2m}|
\le\frac{|B_{2m}|}{(2m)!}\,(b-a)M_{2m}
=\frac{2\zeta(2m)}{(2\pi)^{2m}}\,(b-a)M_{2m}. \tag{7}
$$
$m=1,2$ 时常数分别为 $\frac1{12}$ 与 $\frac1{720}$，与二阶公式的初等估计完全一致。注意 $\zeta(2m)\to1$，故 $|B_{2m}|/(2m)!\sim2/(2\pi)^{2m}$ 指数下降；但对一般的 $C^\infty$ 函数，$M_{2m}$ 可以增长得更快。

由式 $(4)$，对任意实数 $\alpha,\beta$ 有 $\int_0^1\mathcal B_{2m}(u)(\alpha u+\beta)\,\mathrm{d}u=0$。把每个单位区间写成 $x=k+u$，则 $\mathcal B_{2m}(x)=\mathcal B_{2m}(u)$，而 $f^{(2m)}(k+u)$ 是 $u$ 的一次函数。所以
$$
f\text{ 是次数}\le2m+1\text{ 的多项式}\quad\Longrightarrow\quad R_{2m}=0.
$$
于是 $m$ 项公式对所有次数不超过 $2m+1$ 的多项式精确：$m=1$（取到 $B_2$）精确到三次，$m=2$（取到 $B_4$）精确到五次，依此类推。这是一条比“误差很小”更强的陈述。

最后要区分恒等式与无穷级数。固定 $m$ 时，$(3)$ 对每个 $C^{2m}$ 函数都是恒等式；要把 $R_{2m}$ 继续展开，必须再多两阶导数，而不能直接令 $m\to\infty$ 忽略余项。通常得到的是**渐近展开**：固定 $m$ 时余项随尺度趋小，但 Bernoulli 数本身按阶乘量级增长，高阶导数也可以增长得很快，因此不能把形式级数当作普遍收敛的等式。

## 证明的直观思路

只对 $f$ 作局部 Taylor 展开，余项会分散到许多小区间里，难以辨认哪些项会相消。分部积分要继续下去，需要把每次的核选成周期函数，使相邻区间在共同端点的贡献相消。为使下一次仍能取周期原函数，还要把这次原函数的平均值调成零。

## 复盘

每次分部积分增加一阶导数，边界上是否出现新项则看相应的 Bernoulli 数是否为零。决定在哪一阶停止时，应比较 $|R_p|$ 的实际估计。单凭已经写出的形式，不能断定继续增加阶数就会更精确。

## 补充

### 显式形式与调和数

### 1. 写到四阶、六阶时是什么样

取 $m=2$，即 $f\in C^4[a,b]$：
$$
\sum_{k=a}^{b}f(k)
=\int_a^b f(x)\,\mathrm{d}x+\frac{f(a)+f(b)}2
+\frac{\Delta f'}{12}-\frac{\Delta f'''}{720}
-\frac1{4!}\int_a^b\mathcal B_4(x)f^{(4)}(x)\,\mathrm{d}x. \tag{8}
$$
其中 $\mathcal B_4(x)=B_4(\{x\})$，$B_4(u)=u^4-2u^3+u^2-\frac1{30}$。继续显出的端点修正依次为
$$
\frac{\Delta f'}{12}-\frac{\Delta f'''}{720}+\frac{\Delta f^{(5)}}{30240}-\frac{\Delta f^{(7)}}{1209600}+\cdots,
$$
省略号始终代表尚未写出的余项，而不是可以无条件丢弃的高阶项。系数全部由 $B_{2r}/(2r)!$ 确定；例如 $B_4/4!=-\frac1{720}$，$B_6/6!=\frac1{30240}$。

这也说明了从二阶到任意阶的衔接：二阶公式把余项留成 $\mathcal B_2$ 的积分；对它继续分部积分，每多作两次就依次释放 $B_4,B_6,\ldots$。如果只多假定一阶光滑性而不增加边界项，余项就采用 $(6)$ 的正号形式；若把它再积一次，就必须同时把下一个偶 Bernoulli 边界项收进主式。两种写法描述的是同一个数，只是“边界项”和“余项”的分配不同。

### 2. 调和数的全阶展开

在 $(3)$ 中取 $f(x)=\frac1x$、$a=1$、$b=N$（整数 $N\ge2$）。此时 $f^{(j)}(x)=(-1)^j\frac{j!}{x^{j+1}}$，故
$$
f^{(2r-1)}(N)-f^{(2r-1)}(1)
=-(2r-1)!\left(N^{-2r}-1\right),
$$
而 $\int_1^N\frac{\mathrm{d}x}{x}=\ln N$、$\frac{f(1)+f(N)}2=\frac12+\frac1{2N}$。代入得
$$
H_N:=\sum_{k=1}^{N}\frac1k
=\ln N+\frac12+\frac1{2N}
+\sum_{r=1}^{m}\frac{B_{2r}}{2r}\left(1-N^{-2r}\right)+R_{2m}(N). \tag{9}
$$
余项对固定 $m$ 有有限极限。事实上，由 $f^{(2m)}(x)=(2m)!x^{-(2m+1)}$，
$$
R_{2m}(N)=-\int_1^N\mathcal B_{2m}(x)x^{-(2m+1)}\,\mathrm{d}x
\longrightarrow \ell_{2m}
:=-\int_1^\infty\mathcal B_{2m}(x)x^{-(2m+1)}\,\mathrm{d}x .
$$
因此式 $(9)$ 除去 $\ln N$ 后的常数部分有极限。把 Euler 常数定义为 $\gamma=\lim_{N\to\infty}(H_N-\ln N)$，便得到 $\gamma=\frac12+\sum_{r=1}^m\frac{B_{2r}}{2r}+\ell_{2m}$。将式 $(9)$ 减去这个等式，就有
$$
H_N=\ln N+\gamma+\frac1{2N}-\sum_{r=1}^{m}\frac{B_{2r}}{2r}\,N^{-2r}+O\!\left(N^{-2m-2}\right). \tag{10}
$$
这里的大 $O$ 项已经是原余项减去其极限后的新余项：
$$
R_{2m}(N)-\ell_{2m}=\int_N^\infty\mathcal B_{2m}(x)x^{-(2m+1)}\,\mathrm{d}x .
$$
用零均值核的周期原函数分部积分两次，首项为 $-\frac{B_{2m+2}}{2m+2}N^{-(2m+2)}$；对剩下的零均值核再积一次并估计，余下部分为 $O(N^{-(2m+3)})$。所以式 $(10)$ 中的余项确为 $O(N^{-(2m+2)})$。取 $m=4$，下一项就是 $-\frac{1}{132N^{10}}$：
$$
H_N=\ln N+\gamma+\frac1{2N}-\frac1{12N^2}+\frac1{120N^4}-\frac1{252N^6}+\frac1{240N^8}+O\!\left(N^{-10}\right). \tag{11}
$$
注意只有 $N^{-1}$ 与负偶次幂，没有 $N^{-3},N^{-5}$ 等项：它们对应的 Bernoulli 数为零。这正是“奇偶规律 + 全阶余项”在同一个例子里同时起作用。

### 周期核的大小随阶数怎样变化

令 $b_j(x)=B_j(\{x\})/j!$，$j\ge1$。它的周期平均为零，$j\ge2$ 时端点相接且在各开区间内 $b_j'=b_{j-1}$。对整数 $k\ne0$，逐次分部积分得
$$
\widehat b_1(k)=-\frac1{2\pi i k},\qquad
\widehat b_j(k)=\frac{\widehat b_{j-1}(k)}{2\pi i k}
=-\frac1{(2\pi i k)^j}.
$$
故 $j\ge2$ 时
$$
b_j(x)=-\sum_{k\ne0}\frac{e^{2\pi i kx}}{(2\pi i k)^j},\qquad
\|b_j\|_\infty\le\frac{2\zeta(j)}{(2\pi)^j}.
$$
确实，右边绝对一致收敛，与左边之差连续且所有 Fourier 系数为零。令 $K_m(t)=m^{-1}|\sum_{\ell=0}^{m-1}e^{2\pi i\ell t}|^2$，则该差与 $K_m$ 的卷积恒零。又 $\int_0^1K_m=1$，距整数至少 $\delta$ 时 $K_m\le1/(m\sin^2(\pi\delta))$，故由一致连续性卷积一致趋于该差，差只能为零。$j=1$ 时不能沿用这个绝对收敛估计，锯齿在整点还有跳跃。

## 应用和例子

**练习**

在 $(8)$ 中取 $f(x)=x^4$、$a=0,b=1$。计算右边各项贡献与余项，验证总和等于 $\sum_{k=0}^1k^4=1$。再说明：如果只知 $f\in C^3[0,1]$，$(8)$ 的余项为什么没有定义，此时应退回到哪一条公式？

> [!question]- 提示
> 逐项计算 $\int_0^1x^4\,\mathrm{d}x$、$\frac{f(0)+f(1)}2$、$\frac{f'(1)-f'(0)}{12}$、$\frac{f'''(1)-f'''(0)}{720}$，再用 $\int_0^1\mathcal B_4(x)\,\mathrm{d}x=0$。多余的光滑性对应几阶导数？

> [!tip]- 答案
> 对 $f(x)=x^4$，有
> $$
> \int_0^1x^4\,\mathrm{d}x=\frac15,\qquad
> \frac{f(0)+f(1)}2=\frac12,\qquad
> \frac{f'(1)-f'(0)}{12}=\frac4{12}=\frac13,\qquad
> \frac{f'''(1)-f'''(0)}{720}=\frac{24}{720}=\frac1{30}.
> $$
> 又 $f^{(4)}(x)=24$，而 $\mathcal B_4(x)$ 在 $[0,1]$ 上就是 $B_4(x)$，其积分为零，所以 $(8)$ 的余项
> $$
> -\frac1{4!}\int_0^1\mathcal B_4(x)\,24\,\mathrm{d}x=-\int_0^1B_4(x)\,\mathrm{d}x=0.
> $$
> 因此右边为 $\frac15+\frac12+\frac13-\frac1{30}=\frac{6+15+10-1}{30}=1$。$(8)$ 需要 $f^{(4)}$ 连续；只有 $C^3$ 时余项积分无定义，应退回到只要求 $f\in C^2$ 的 $(3)$（取 $m=1$，也就是二阶公式）。此时余项为 $-\frac12\int_0^1\mathcal B_2(x)\cdot12x^2\,\mathrm{d}x=-\frac1{30}$，前三项之和为 $\frac{31}{30}$，同样得到 $1$。这也印证了多取一个 Bernoulli 项必须多付两阶光滑性。

### 余项的收敛范围
取 $f(x)=x^{-s}$，则 $f^{(k)}(x)=(-1)^k s(s+1)\cdots(s+k-1)x^{-s-k}$。周期核有界，每多求一次导数，无穷端可积的半平面就向左扩大一格。[[13 ζ 函数的截断公式与竖带增长估计|ζ 函数的截断公式]]利用这一点逐次延拓，[[12 Bernoulli 数与 ζ 函数的整数值|偶整数值公式]]又把同一批 Bernoulli 数写成级数的精确和。

> [[00 渐近分析与求和总览|09 · 渐近分析与求和]]　›　[[00 渐近分析与求和总览#02 · Euler–Maclaurin 公式与求积误差|Euler–Maclaurin 公式与求积误差]]　·　专题内顺序 **03 / 06**

---
[[二阶欧拉–麦克劳林公式：周期Bernoulli核与梯形修正|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[黎曼和的一阶修正与梯形公式|下一页]]
