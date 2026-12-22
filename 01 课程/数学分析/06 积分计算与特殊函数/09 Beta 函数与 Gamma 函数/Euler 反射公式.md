---
tags:
- math
- 数学分析
- 类型/公式
- 细讲
出处: 数分.docx
原稿段: 115–116
理论块: 定积分理论
理论代码: I
aliases:
- "23 Euler 反射公式"
- "24 Euler 反射公式"
块内顺序: 24
块内总数: 62
知识大类: "积分计算与特殊函数"
大类序号: 6
专题: "Beta 函数与 Gamma 函数"
专题序号: 9
专题内顺序: 4
专题内总数: 5
顺序: 250
原稿链接: "[数分.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%95%B0%E5%88%86.docx)"
---

## theorem

$$
B(l,1-l)=\frac{\pi}{\sin l\pi}
$$

## 直观理解

当 $0<\Re s<1$ 时，令 $x=u/(1+u)$，两个幂的指数之和恰好使分母只剩一次，

$$
B(s,1-s)=\int_0^\infty\frac{u^{s-1}}{1+u}\,du=\frac{\pi}{\sin\pi s}.
$$

由[[Beta 与 Gamma 积分|Beta 与 Gamma 积分]]及 $\Gamma(1)=1$，这也是 $\Gamma(s)\Gamma(1-s)$ 的值。例如取 $s=1/2$，$\Gamma(1/2)$ 是正数，所以 $\Gamma(1/2)=\sqrt\pi$。

## proof

### 为什么会出现正弦

记所求实积分为 $I = \int_0^\infty \frac{x^{s-1}}{1+x}\,dx$（其中 $0<\Re s<1$）。

**Step 1**　（选定分支与割线两侧的边界值）　沿正实轴割开复平面，取辐角分支 $0<\arg z<2\pi$，定义单值解析函数

$$
f(z) = \frac{z^{s-1}}{1+z} = \frac{\exp\bigl((s-1)(\ln|z|+i\arg z)\bigr)}{1+z}.
$$

当 $z$ 分别从上半平面（$\arg z\downarrow 0$）与下半平面（$\arg z\uparrow 2\pi$）趋近正实轴上的点 $x>0$ 时，边界值差一个相位因子 $e^{2\pi i s}$：

$$
f(x+i0) = \frac{x^{s-1}}{1+x}, \qquad f(x-i0) = \frac{e^{2\pi i(s-1)}x^{s-1}}{1+x} = e^{2\pi i s}\frac{x^{s-1}}{1+x}.
$$

**Step 2**　（钥匙孔围道与大小圆弧估计）　取 $0<\varepsilon<1<R$，沿割开的圆环 $\varepsilon<|z|<R$ 的正向边界 $\Gamma_{\varepsilon,R}$（严格说先离割线小角度 $\delta>0$，再令 $\delta\downarrow 0$）积分，分解为割线上侧 $L_+$（由 $\varepsilon$ 到 $R$）、外圆弧 $C_R$（逆时针）、割线下侧 $L_-$（由 $R$ 到 $\varepsilon$）与内圆弧 $C_\varepsilon$（顺时针）四段：

$$
\oint_{\Gamma_{\varepsilon,R}} f(z)\,dz = \int_\varepsilon^R f(x+i0)\,dx + \int_{C_R} f(z)\,dz - \int_\varepsilon^R f(x-i0)\,dx + \int_{C_\varepsilon} f(z)\,dz.
$$

记 $\sigma=\Re s\in(0,1)$。在圆弧上 $|z^{s-1}| = |z|^{\sigma-1}e^{-(\Im s)\arg z} \le M|z|^{\sigma-1}$（$M=\max(1,e^{-2\pi\Im s})$），由此估计大小圆弧积分：

$$
\begin{aligned}
\left|\int_{C_\varepsilon} f(z)\,dz\right| &\le \frac{M\varepsilon^{\sigma-1}}{1-\varepsilon}\cdot 2\pi\varepsilon = O(\varepsilon^\sigma) \xrightarrow{\varepsilon\downarrow 0} 0, \\
\left|\int_{C_R} f(z)\,dz\right| &\le \frac{MR^{\sigma-1}}{R-1}\cdot 2\pi R = O(R^{\sigma-1}) \xrightarrow{R\to\infty} 0.
\end{aligned}
$$

**Step 3**　（留数计算与正弦化简）　围道内部仅含唯一简单极点 $z=-1=e^{i\pi}$，对应留数为

$$
\operatorname{Res}_{z=-1} f(z) = \left. z^{s-1} \right|_{z=e^{i\pi}} = e^{i\pi(s-1)} = -e^{i\pi s}.
$$

由[[00 绕数与留数定理|绕数与留数定理]]，令 $\varepsilon\downarrow 0,\ R\to\infty$ 后圆弧贡献消失，剩下割线两侧之差等于 $2\pi i$ 乘以留数：

$$
(1 - e^{2\pi i s})I = 2\pi i\,e^{i\pi(s-1)} = -2\pi i\,e^{i\pi s}.
$$

两边同除以 $1 - e^{2\pi i s} = -2i\,e^{i\pi s}\sin(\pi s)$，相位因子与负号恰好抵消，即得

$$
I = \frac{-2\pi i\,e^{i\pi s}}{-2i\,e^{i\pi s}\sin(\pi s)} = \frac{\pi}{\sin(\pi s)}.
$$

## 证明的直观思路

分母 $1+u$ 在正实轴上恒不为零，但在复平面上却有一个易于计算的简单极点 $z=-1$；与此同时，多值函数 $z^{s-1}$ 绕原点一周后会多出一个相位因子。利用正实轴作为割线将上下两侧的积分相减，就能用单个留数解出原实积分。

## 复盘

之所以沿正实轴取割线（即钥匙孔围道），正是为了让割线上下两侧的边界积分都与目标积分 $I$ 成比例；若改在右半平面作常规半圆围道，反而凑不出这样的方程。条件 $0<\Re s<1$ 同时保证了大小两段圆弧积分趋零；若想在带状区域之外继续使用反射公式，则需通过解析延拓。

## 应用和例子

在[[幂权正弦、余弦积分与正弦乘积积分|幂权三角积分]]的计算中，先用 Gamma 积分引入参数 $t$，再令 $v=t^2$。正弦与余弦两式便分别对应反射公式中的参数 $s/2$ 和 $(s+1)/2$。

### 竖带以外的延拓
[[01 Gamma 函数的亚纯延拓与反射公式|Gamma 函数的亚纯延拓]]把等式 $\Gamma(s)\Gamma(1-s)=\pi/\sin(\pi s)$ 延至整个平面，而原积分只在 $0<\Re s<1$ 收敛。取 $s=1/2+it$ 时，两因子恰好互为共轭，因而 $|\Gamma(1/2+it)|^2=\pi/\cosh(\pi t)$。

[[幂分母的 Mellin 积分与余割函数的高阶导数|幂分母的 Mellin 积分]]对反射公式的右端求高阶导数，得到一族对数矩。[[四分之一参数的 Beta 导数与根式对数积分|四分之一参数的 Beta 导数]]只需要两个互补点的对数导数之差，直接对反射公式取对数再求导即可。

### 反射公式的复参数

对 $k>0$、$\omega\in\mathbb R$，先把偶函数的余弦积分写成全轴积分的一半，令 $t=e^{2kx}$。指数衰减保证绝对收敛。取 $s=1/2+i\omega/(2k)$，则
$$
\begin{aligned}
\int_0^\infty\frac{\cos(\omega x)}{e^{kx}+e^{-kx}}\,dx
&=\frac1{4k}\int_0^\infty\frac{t^{s-1}}{1+t}\,dt
=\frac{\pi}{4k\cosh(\pi\omega/(2k))}.
\end{aligned}
$$
双曲余弦的出现源于 $\sin(\pi/2+iy)=\cosh y$，而实部 $1/2$ 正好处在反射公式允许的带状区域中间。

> [[00 积分计算与特殊函数总览|06 · 积分计算与特殊函数]]　›　[[00 积分计算与特殊函数总览#09 · Beta 函数与 Gamma 函数|Beta 函数与 Gamma 函数]]　·　专题内顺序 **04 / 05**

---
[[Beta 与 Gamma 积分|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[幂权正弦、余弦积分与正弦乘积积分|下一页]]
