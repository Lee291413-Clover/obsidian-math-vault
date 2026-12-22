---
tags:
- math
- 数学分析
- 类型/例子
- 费曼积分法
- 细讲
aliases:
- "双伽马函数的半整数值"
知识大类: "反常积分与含参积分"
大类序号: 8
专题: "费曼积分法"
专题序号: 8
方法分组: "Beta 与 Gamma 函数的参数积分"
专题内顺序: 24
专题内总数: 27
顺序: 361
---

## proposition

记 $\gamma=\lim_{N\to\infty}(\sum_{k=1}^N1/k-\ln N)$。证明

$$
\begin{aligned}
\int_0^\infty e^{-x}\ln x\,dx&=-\gamma,\\
\int_0^\infty e^{-x^2}\ln x\,dx
&=-\frac{\sqrt\pi}{4}(\gamma+2\ln2).
\end{aligned}
$$

## 证明

**Step 1**　将两题归结为同一个导数

对 $0<b\le s\le c$，$x^{s-1}e^{-x}|\ln x|$ 在 $(0,1]$ 上由 $x^{b-1}|\ln x|$ 控制，在 $[1,\infty)$ 上由 $x^{c-1}e^{-x}\ln x$ 控制。两者均可积。由[[Gamma 积分与阶乘]]，

$$
\Gamma'(s)=\int_0^\infty x^{s-1}e^{-x}\ln x\,dx .
$$

令 $t=x^2$，两式分别等于

$$
\Gamma'(1),\qquad \frac14\int_0^\infty t^{-1/2}e^{-t}\ln t\,dt
=\frac14\Gamma'(1/2).
$$

**Step 2**　从有限乘积求对数导数

令 $\psi(s)=\Gamma'(s)/\Gamma(s)$。对正整数 $N$，由[[Beta 积分与递推]]，

$$
\begin{aligned}
G_N(s)&=\int_0^N t^{s-1}(1-t/N)^N\,dt\\
&=N^s B(s,N+1)=\frac{N^s N!}{s(s+1)\cdots(s+N)} .
\end{aligned}
$$

将被积函数在 $t>N$ 处延为零。由 $(1-t/N)^N\le e^{-t}$（$0\le t\le N$）与上述可积估计，$G_N(s)\to\Gamma(s)$，$G_N'(s)\to\Gamma'(s)$。从而

$$
\begin{aligned}
\psi(s)&=\lim_{N\to\infty}\left(\ln N-\sum_{k=0}^N\frac1{s+k}\right)\\
&=-\gamma+\sum_{k=0}^\infty
\left(\frac1{k+1}-\frac1{k+s}\right).
\end{aligned}
$$

> [!note]- Remark
> 这里只对有限乘积求导。导数的极限通过积分式另行证明，从而避开了从函数逐点收敛直接推断导数收敛的错误。$\gamma$ 的存在见[[Euler 常数与调和和式]]。

**Step 3**　分离奇数项

记 $H_N=\sum_{k=1}^N1/k$。由 $H_{2N}-H_N\to\ln2$，

$$
\begin{aligned}
\psi(1)&=-\gamma,\\
\psi(1/2)+\gamma
&=\lim_{N\to\infty}\left(H_N-2\sum_{k=0}^{N-1}\frac1{2k+1}\right)\\
&=\lim_{N\to\infty}2(H_N-H_{2N})=-2\ln2.
\end{aligned}
$$

由 $\Gamma(1)=1$ 及[[高斯积分的极坐标证法|高斯积分]]可知 $\Gamma(1/2)=\sqrt\pi$，代入第一步即得两式。

## 证明的直观思路

$\ln x$ 来自幂指数的变化。换成高斯权后，$t=x^2$ 同时改变了权和对数，一个 $1/2$ 来自 $dx$，另一个来自 $\ln x$。接下来若只用 Gamma 的递推关系，就只能比较相邻两点的导数。有限 Beta 积分还能确定函数在单点的取值，取对数后每个因子都成为一个调和项。

## 复盘

$\psi$ 是 Gamma 的相对变化率，$\Gamma'=\Gamma\psi$ 才是未经归一化的对数矩。这个区别在半整数点尤为明显，少乘 $\Gamma(1/2)$ 就会丢掉 $\sqrt\pi$。

## 补充

上面的级数还能求一次导数。在 $s\ge b>0$ 上，导数项受 $(k+b)^{-2}$ 一致控制，因此

$$
\psi'(s)=\sum_{k=0}^{\infty}\frac1{(k+s)^2}.
$$

特别地，$\psi'(1)=\zeta(2)=\pi^2/6$。也可以对[[Euler 反射公式]]取对数后求两次导数，得到 $2\psi'(1/2)=\pi^2$，再由奇偶分拆 $\psi'(1/2)=3\zeta(2)$ 确定这个值。这正是[[Beta 函数的混合偏导数与双对数积分|Beta 函数混合偏导数]]里出现的修正项。

### 相同奇性的两项相减

对 $\delta>0$，直接积分第一项，对第二项分部积分，
$$
\begin{aligned}
\int_\delta^\infty\left(\frac{e^{-x}}{1-e^{-x}}-\frac{e^{-x}}x\right)dx
&=-\ln(1-e^{-\delta})+e^{-\delta}\ln\delta
-\int_\delta^\infty e^{-x}\ln x\,dx .
\end{aligned}
$$
前两项之和为 $-\ln((1-e^{-\delta})/\delta)+(e^{-\delta}-1)\ln\delta\to0$。所以原积分为 $-\Gamma'(1)=\gamma$。必须先保留相同的截断点，否则两个对数发散项没有各自的极限。

> [[00 反常积分与含参积分总览|08 · 反常积分与含参积分]]　›　[[费曼积分法]]　·　专题内顺序 **24 / 27**

---
[[Gamma 函数的单位区间平均与 Raabe 公式|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[Beta 函数的混合偏导数与双对数积分|下一页]]
