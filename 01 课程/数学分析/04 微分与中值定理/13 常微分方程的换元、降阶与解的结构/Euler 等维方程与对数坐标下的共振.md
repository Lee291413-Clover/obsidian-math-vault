---
tags:
  - math
  - 数学分析
  - 类型/方法
  - 细讲
知识大类: "微分与中值定理"
大类序号: 4
专题: "常微分方程的换元、降阶与解的结构"
专题序号: 13
专题内顺序: 6
专题内总数: 7
顺序: 180
---

## proposition

设 $x>0$，令 $t=\ln x$，$Y(t)=y(e^t)$，$D=d/dt$。则对 $k$ 阶可微的函数，
$$
x^k y^{(k)}(x)=D(D-1)\cdots(D-k+1)Y(t).
$$
因而系数为常数的 $\sum_{j=0}^k a_j x^j y^{(j)}=f(x)$ 变成常系数方程 $P(D)Y=f(e^t)$，其中 $P(s)=\sum_j a_j s(s-1)\cdots(s-j+1)$，空积为一。

## 证明

**Step 1**　由链式法则 $D=x\,d/dx$。令 $Z_j(t)=x^j y^{(j)}(x)$，则
$$
DZ_j=jx^jy^{(j)}+x^{j+1}y^{(j+1)}=jZ_j+Z_{j+1}.
$$
故 $Z_{j+1}=(D-j)Z_j$。从 $Z_0=Y$ 依次代入即得公式。

**Step 2**　若 $\lambda$ 是 $P$ 的 $m$ 重根，写 $P(s)=(s-\lambda)^mQ(s)$，$Q(\lambda)\ne0$。由 $(D-\lambda)(e^{\lambda t}V)=e^{\lambda t}V'$，
$$
P(D)(e^{\lambda t}V)
=e^{\lambda t}Q(D+\lambda)D^mV .
$$
故
$$
P(D)(e^{\lambda t}t^j)=
\begin{cases}
0,&0\le j<m,\\
m!Q(\lambda)e^{\lambda t},&j=m.
\end{cases}
$$
换回 $x$，前 $m$ 项给出齐次解 $x^\lambda(\ln x)^j$。右端为 $x^\lambda$ 时，一个特解是 $x^\lambda(\ln x)^m/(m!Q(\lambda))$。实系数时可分别取实部、虚部。

**Step 3**　设 $a_k\ne0$。若 $\sum_\mu e^{\mu t}V_\mu(t)=0$，其中 $\deg V_\mu<m_\mu$，固定根 $\lambda$，则
$$
\begin{aligned}
0&=\prod_{\mu\ne\lambda}(D-\mu)^{m_\mu}
\left(\sum_\nu e^{\nu t}V_\nu(t)\right)\\
&=e^{\lambda t}\prod_{\mu\ne\lambda}(D+\lambda-\mu)^{m_\mu}V_\lambda(t).
\end{aligned}
$$
对非零多项式，每个 $D+\lambda-\mu$ 只把首项系数乘以非零数 $\lambda-\mu$。故 $V_\lambda=0$，共得 $\sum_\lambda m_\lambda=k$ 个线性无关解。

以 $(Y,\ldots,Y^{(k-1)})^T$ 为未知量，化为 $k$ 维一阶系统。[[二阶线性方程的降阶、常数变易与响应核|逐次逼近与初值唯一性]]的估计与维数无关，故初值给出解空间到 $\mathbb C^k$ 的线性同构，这些解已张成齐次解空间。

## 证明的直观思路

横坐标乘一个常数，$x^jy^{(j)}$ 中的 $j$ 次伸缩与 $j$ 次求导产生的比例恰好抵消。用对数把伸缩写成平移，常系数就出现了。每多求一次导数，前面的 $x^j$ 也被求导一次，这解释了为什么得到下降阶乘。

## 复盘

在 $x^2y''-xy'+2y=18x\cos(\ln x)$ 中，$P(D)=(D-1)^2+1$。令 $Y=e^tV$，得 $V''+V=18\cos t$。直接求导可验 $V_p=9t\sin t$，所以
$$
y=x\big[C\cos(\ln x)+D_0\sin(\ln x)+9\ln x\sin(\ln x)\big].
$$
对实特征根，[[微分算子的实因子与带权 Rolle 定理|带权 Rolle 定理]]也用乘指数来处理一阶因子，那里要追踪的是零点。这里共振多出的 $t$ 回到原坐标便是 $\ln x$。对 $x<0$ 可用 $t=\ln|x|$，不能把这个坐标跨过零点使用。

## 高阶/现代视角

### 对数坐标下的频率与平方平均估计

在正半轴上，伸缩 $x\mapsto cx$（$c>0$）保持 $dx/x$。对复值函数 $y\in C_c^\infty(0,\infty)$，令
$$
\mathcal My(\xi)=\frac1{\sqrt{2\pi}}\int_0^\infty y(x)x^{-i\xi}\frac{dx}{x}.
$$
换成 $t=\ln x$，这就是 $Y(t)$ 的 Fourier 变换，也就是 $y$ 的 Mellin 变换在虚轴上的一种归一化。由分部积分和[[平方平均差商、弱导数与 Fourier 乘子|Plancherel 公式]]，记 $L=P(x\,d/dx)$，便有
$$
\begin{aligned}
\mathcal M(Ly)(\xi)&=P(i\xi)\mathcal My(\xi),\\
\int_0^\infty |Ly|^2\frac{dx}{x}
&\ge \inf_{\xi\in\mathbb R}|P(i\xi)|^2
\int_0^\infty |y|^2\frac{dx}{x}.
\end{aligned}
$$
这个下界不能再提高。固定实数 $\xi_0$ 和非零光滑紧支函数 $\chi$，取 $Y_T(t)=e^{i\xi_0t}\chi(t/T)$。每次求导落在 $\chi$ 上都多出一个 $1/T$，所以
$$
\frac{\|P(D)Y_T-P(i\xi_0)Y_T\|_2}{\|Y_T\|_2}=O(T^{-1}).
$$
令 $T\to\infty$，就能逼近任意频率给出的比值。特别是 $P$ 在虚轴上有根时，截取越来越长的一段对数振荡 $x^{i\xi_0}$ 就使能量比趋于零。

## 可提炼出的技术和思想

原方程的右端若是 $x^\lambda$，对数换元后就是 $e^{\lambda t}$。令 $Y(t)=e^{\lambda t}Z(t)$，用[[共轭变换与迭代的标准形|共轭变换]]把方程化成 $P(D+\lambda)Z=1$。若 $\lambda$ 是 $P$ 的 $m$ 重根，$P(D+\lambda)$ 中最低次的非零项恰为 $P^{(m)}(\lambda)D^m/m!$。作用于 $t^m$ 时，更高阶导数全为零，所以一个特解就是
$$
y_p(x)=\frac{x^\lambda(\ln x)^m}{P^{(m)}(\lambda)} .
$$
这也包括 $P(\lambda)\ne0$ 的情形，此时取 $m=0$。

## 应用和例子

对 $x^3y'''+2x^2y''-xy'+y=c$，$P(s)=(s-1)^2(s+1)$。若 $y(1)=c,\ y'(1)=0,\ y''(1)=1$，则 $Y(0)=c,\ Y'(0)=0,\ Y''(0)=1$，最后一式用的是 $Y''=xy'+x^2y''$。将 $Y=c+A e^{-t}+(B+Ct)e^t$ 代入便有
$$
A+B=0,\quad -A+B+C=0,\quad A+B+2C=1 .
$$
因此 $y=c+(x^{-1}-x+2x\ln x)/4$。若初始斜率非零，第二阶初值就不能照抄。

> [[00 微分与中值定理总览|04 · 微分与中值定理]]　›　[[00 微分与中值定理总览#13 · 常微分方程的换元、降阶与解的结构|常微分方程的换元、降阶与解的结构]]　·　专题内顺序 **06 / 07**

---
[[Sturm 零点分离定理与比较原理|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[二阶向后差分法的截断误差、收敛性与绝对稳定性|下一页]]
