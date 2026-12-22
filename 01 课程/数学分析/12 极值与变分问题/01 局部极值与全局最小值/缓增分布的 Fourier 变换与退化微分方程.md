---
tags:
  - math
  - 数学分析
  - 类型/命题
  - 细讲
知识大类: "极值与变分问题"
大类序号: 12
专题: "局部极值与全局最小值"
专题序号: 1
专题内顺序: 6
专题内总数: 8
顺序: 550
---

## proposition

设 $w>0$。考虑实轴上的方程
$$
x u''+(1-w^2x)u=0.
$$
在缓增分布中，它的全部解由一个常数 $c\in\mathbb C$ 决定。每个解都是连续且属于 $L^1\cap L^2$ 的函数。采用 $\widehat u(\xi)=\int_{\mathbb R}u(x)e^{-ix\xi}\,dx$ 的约定，有
$$
\widehat u(\xi)=
\frac{c}{1+\xi^2/w^2}
\exp\left(-\frac{i}{w}\arctan\frac{\xi}{w}\right).
$$
当 $c\ne0$ 时，
$$
\frac{\left|\int_{\mathbb R}u(x)\,dx\right|^2}
{\int_{\mathbb R}|u(x)|^2\,dx}=\frac4w .
$$

## 直观理解

在 $x=0$ 处二阶导数的系数消失。若先除以 $x$，就得另想办法说明左右两段怎样接上。改到频率变量里，乘 $x$ 对应求导，二阶导数对应乘 $-\xi^2$，最高阶项的系数变为始终非零的 $\xi^2+w^2$。这里一开始并不知道解是否可积，需要先说明变换对什么对象有意义。

## 证明

**Step 1**　把求导与 Fourier 变换转到试验函数上

记 $\mathcal S$ 为所有满足下列条件的光滑函数 $\varphi$ 组成的空间，
$$
p_{j,k}(\varphi)=\sup_{x\in\mathbb R}(1+|x|)^j|\varphi^{(k)}(x)|<\infty
\qquad(j,k=0,1,\ldots).
$$
缓增分布是 $\mathcal S$ 上的线性泛函 $u$，其绝对值可由有限个 $p_{j,k}$ 之和乘常数控制。用双线性配对 $\langle u,\varphi\rangle$，普通函数对应积分 $\int u\varphi$。依照[[平方平均差商、弱导数与 Fourier 乘子|弱导数]]把导数移给试验函数的做法，定义
$$
\begin{aligned}
\langle u',\varphi\rangle&=-\langle u,\varphi'\rangle,\\
\langle a u,\varphi\rangle&=\langle u,a\varphi\rangle,\\
\langle\widehat u,\varphi\rangle&=\langle u,\widehat\varphi\rangle .
\end{aligned}
$$
只要光滑的 $a$ 及其各阶导数各自至多按多项式增长，乘积求导公式就保证第二式有意义。最后一式中，对 $\widehat\varphi$ 求 $k$ 次导数，再分部积分 $j$ 次，得到
$$
|\xi^j\partial_\xi^k\widehat\varphi(\xi)|
\le\int_{\mathbb R}\left|\frac{d^j}{dx^j}(x^k\varphi(x))\right|\,dx.
$$
把乘积展开，用 $(1+|x|)^{-2}$ 的可积性，右边由有限个 $p_{k+2,\ell}$ 之和乘常数控制。对 $0$ 至 $j$ 各次幂一起估计即可控制 $p_{j,k}(\widehat\varphi)$。所以变换仍在 $\mathcal S$ 中。由[[44 高斯核逼近与 Fourier 反演定理|Fourier 反演]]，反变换是取正指数再除以 $2\pi$，在试验函数及其对偶上都成立。

**Step 2**　解频率变量中的一阶方程

把试验函数上的分部积分和求导公式代入定义，得
$$
\widehat{u'}=i\xi\widehat u,\qquad \widehat{xu}=i(\widehat u)'.
$$
令 $H=\widehat u$，原方程变成
$$
-i(\xi^2H)'+H-iw^2H'=0,
\qquad
(\xi^2+w^2)H'+(2\xi+i)H=0.
$$
令 $\theta(\xi)=w^{-1}\arctan(\xi/w)$，则 $\theta'=1/(\xi^2+w^2)$。按[[一阶线性微分方程的积分因子法|积分因子法]]得
$$
\big((\xi^2+w^2)e^{i\theta(\xi)}H\big)'=0 .
$$
乘积求导法则直接由第一步的配对定义得到。这里积分因子及其倒数满足上述增长条件，因为 $\theta'$ 及其各阶导数都是在实轴上无极点的有理函数。

**Step 3**　证明导数为零的缓增分布是常数

设 $T'=0$。对 $\int\varphi=0$ 的 $\varphi\in\mathcal S$，取
$$
\psi(x)=\int_{-\infty}^x\varphi(t)\,dt=-\int_x^\infty\varphi(t)\,dt .
$$
按 $x$ 的正负选取同侧的尾积分。对任意 $j\ge0$，
$$
|\psi(x)|\le p_{j+2,0}(\varphi)\int_{|x|}^\infty(1+t)^{-j-2}dt
=\frac{p_{j+2,0}(\varphi)}{(j+1)(1+|x|)^{j+1}} .
$$
由 $\psi'=\varphi$ 知 $\psi\in\mathcal S$，故 $\langle T,\varphi\rangle=-\langle T',\psi\rangle=0$。固定积分为一的 $\rho\in\mathcal S$，对任意 $\varphi\in\mathcal S$，
$$
\left\langle T,\varphi-\rho\int\varphi\right\rangle=0
\ \Longrightarrow\
\langle T,\varphi\rangle=\langle T,\rho\rangle\int\varphi .
$$
用于第二步的乘积并将常数记作 $w^2c$，便得
$$
H(\xi)=\frac{w^2c\,e^{-i\theta(\xi)}}{\xi^2+w^2}.
$$
反向代入也成立。

**Step 4**　证明反变换是可积函数

令 $a(\xi)=(2\xi+i)/(\xi^2+w^2)$。因 $a=O(|\xi|^{-1}),\ a'=O(|\xi|^{-2})$，由第二、三步，
$$
H=O(|\xi|^{-2}),\qquad H'=-aH=O(|\xi|^{-3}),\qquad
H''=(a^2-a')H=O(|\xi|^{-4}).
$$
三者在实轴都光滑且可积。于是
$$
u(x)=\frac1{2\pi}\int_{\mathbb R}H(\xi)e^{ix\xi}\,d\xi
$$
是有界连续函数，与任意试验函数配对时由绝对可积可以交换积分，故确为原分布。分部积分两次得到
$$
|u(x)|\le\frac{\|H''\|_1}{2\pi x^2},\qquad x\ne0.
$$
结合零点附近的有界性就有 $u\in L^1\cap L^2$。

**Step 5**　从零频值和平方范数读出比值

普通 Fourier 变换与上述分布变换一致，连续性给出 $\int u=H(0)=c$。由[[平方可积函数的 Fourier 变换与正算子的可逆性|Plancherel 定理]]，
$$
\int_{\mathbb R}|u|^2
=\frac{1}{2\pi}\int_{\mathbb R}|H|^2
=\frac{w|c|^2}{2\pi}\int_{-\pi/2}^{\pi/2}\cos^2 t\,dt
=\frac{w|c|^2}{4},
$$
其中令 $\xi=w\tan t$。两式相除即得结论。

## 证明的直观思路

把解一开始就当成可积函数，会把要证明的衰减性质偷偷当成条件。把变换移到衰减很快的试验函数上，就能先求出频率表达式。随后哪一步给出连续性、哪一步给出可积性都很清楚。频率函数本身可积足以得到连续性，频率函数的二阶导数可积才在这里提供了足够快的衰减。

## 复盘

频率中的相位不影响平方范数，却决定了解在实轴上如何分布。若 $c$ 为实数，由 $H(-\xi)=\overline{H(\xi)}$ 知 $u$ 为实值。复值解的比值必须保留分子上的模，否则把解乘 $i$ 就会改变符号。

## 补充

### 缓增分布解支撑在非负半轴上的判据

当 $c\ne0$ 时，存在一个完全由 $w$ 决定的判据
$$
u|_{(-\infty,0)}=0
\quad\Longleftrightarrow\quad \frac1{2w}\ \text{为正整数}.
$$
由 Fourier 反演，在原点令 $\xi=w\tan t$，振幅与换元的因子恰好消去，得到
$$
u(0)=\frac{cw}{2\pi}\int_{-\pi/2}^{\pi/2}e^{-it/w}\,dt
=\frac{cw^2}{\pi}\sin\frac{\pi}{2w}.
$$
连续性给出必要性。反过来若 $1/(2w)=m$ 为正整数，令 $s=1+i\xi/w$，则
$$
\widehat u(\xi)=c\,\frac{(1-i\xi/w)^{m-1}}{(1+i\xi/w)^{m+1}}
=c\,\frac{(2-s)^{m-1}}{s^{m+1}} .
$$
展开后只含 $s^{-j}$，$2\le j\le m+1$。逐次分部积分可知 $s^{-j}$ 是
$$
\frac{w^j}{(j-1)!}\,x^{j-1}e^{-wx}\mathbf1_{\{x>0\}}
$$
的 Fourier 变换，因而整条负半轴上解都为零。只看 $\lvert\widehat u\rvert$ 就会丢失这个判据所依赖的相位相消。

## 可提炼出的技术和思想

要知道求导丢掉了什么，先找可作试验函数导数的函数。一次求导要求积分为零，二次求导则要求[[消失矩与局部多项式消去|零次矩和一次矩同时消失]]。事实上，若 $\varphi\in\mathcal S(\mathbb R)$ 满足这两个条件，则
$$
\psi(x)=\int_{-\infty}^x(x-t)\varphi(t)\,dt
=\int_x^\infty(t-x)\varphi(t)\,dt,\qquad
\psi''=\varphi.
$$
两种写法分别在左右两端保证 $\psi,\psi'$ 迅速衰减。因此 $T''=0$ 的分布在这类 $\varphi$ 上都为零，它只依赖 $\int\varphi$ 和 $\int t\varphi(t)\,dt$。这两个数可以独立指定，例如取积分为一的偶试验函数和它的负导数为基准，便知 $T$ 必为次数至多为一的多项式。

## 应用和例子

当 $w=1/2$ 时，$\theta=2\arctan(2\xi)$，故 $H=c/(1+2i\xi)^2$。由
$$
\int_0^\infty xe^{-(1/2+i\xi)x}\,dx
=\frac1{(1/2+i\xi)^2}
$$
得到 $u(x)=(c/4)x e^{-x/2}\mathbf1_{\{x>0\}}$。它在零点连续，导数的跳跃会给二阶分布导数添上 $(c/4)\delta_0$，其中 $\langle\delta_0,\varphi\rangle=\varphi(0)$。在两侧分别分部积分就得到这个边界项。原方程中 $x\delta_0=0$，因此接缝处也确实满足方程。

> [[00 极值与变分问题总览|12 · 极值与变分问题]]　›　[[00 极值与变分问题总览#01 · 局部极值与全局最小值|局部极值与全局最小值]]　·　专题内顺序 **06 / 08**

---
[[平方平均差商、弱导数与 Fourier 乘子|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[从积分不等式恢复系数矩阵的椭圆性|下一页]]
