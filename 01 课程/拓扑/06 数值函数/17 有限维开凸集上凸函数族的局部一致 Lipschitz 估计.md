---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 319
---

## proposition

设 $\Omega\subseteq\mathbb R^d$ 开且凸，$\mathcal F$ 是其上有限实值凸函数族。若对每个 $x$ 有 $\sup_{f\in\mathcal F} f(x)<\infty$，并且某个 $c\in\Omega$ 满足 $\inf_{f\in\mathcal F} f(c)>-\infty$，则在任一紧子集上有共同的界和 Lipschitz 常数。因此若 $f_n$ 逐点收敛到有限函数 $f$，则 $f$ 凸且收敛在紧集上一致。

## 证明

**Step 1**

取 $\Omega$ 内的闭立方体。每个点都是顶点的凸组合，故
$$
f(x)\le \max_{v\text{ 为顶点}} f(v)\le \max_v\sup_{h\in\mathcal F}h(v)<\infty.
$$
每个紧集由有限个这样的立方体的内部覆盖，故有共同上界。

**Step 2**

取非空紧集 $K$，选 $r,\eta>0$ 使 $K'=K+\overline B(0,r)\subseteq\Omega$ 且 $\overline B(c,\eta)\subseteq\Omega$。令
$$
R=\max_{x\in K'}\|x-c\|,\qquad \lambda=\frac{\eta}{1+R},\qquad
y_x=c+\lambda(c-x).
$$
则 $\|y_x-c\|\le\lambda R<\eta$。由第一步，取全族在 $\overline B(c,\eta)$ 上的共同上界 $M_0$，记 $m_0=\inf_{f\in\mathcal F}f(c)$。由凸性，
$$
(1+\lambda)f(c)\le\lambda f(x)+f(y_x)
\ \Longrightarrow\ f(x)\ge\frac{(1+\lambda)m_0-M_0}{\lambda}
\quad(x\in K').
$$
结合 $K'$ 上的共同上界，取 $M$ 使全族在 $K'$ 上满足 $|f|\le M$。

**Step 3**

对不同的 $x,z\in K$，令 $e=(z-x)/|z-x|$。沿直线比较从 $x-re$ 到 $x$、从 $x$ 到 $z$ 及从 $z$ 到 $z+re$ 的三条割线，
$$
-2M/r\le\frac{f(z)-f(x)}{|z-x|}\le2M/r .
$$
若 $f_n\to f$ 逐点且有限，凸不等式和上述 Lipschitz 界都可逐点取极限。对 $K$ 取有限 $\delta$ 网 $S$，则
$$
\sup_K|f_n-f|\le\max_{x\in S}|f_n(x)-f(x)|+4M\delta/r.
$$
先令 $n\to\infty$ 再令 $\delta\downarrow0$ 即可。

![[拓扑·从一个下界到一族凸函数的斜率控制.svg]]

## 证明的直观思路

凸性只从端点推上界。为得到下界，把一个值已知不太低的固定点写成待估点与另一点的凸组合。再将待比较的两点向两端各延长同一距离，外侧割线就能同时限制中间的斜率。

## 复盘

逐点收敛只在有限多个顶点和一个中心上提供数值界，有限维性用在立方体有有限多个顶点。最后一步是[[20 等度连续中的共同邻域|等度连续]]加有限近似的通常方法。若定义域包含边界，只能无条件地在相对内部作上述推断。$x^n$ 在 $[0,1]$ 上凸且逐点收敛，极限在 $1$ 间断。

## 可提炼出的技术和思想

计算[[凸性与支撑线：从割线单调到正则性|割线斜率]]时，最危险的是分母 $|z-x|$ 任意小。沿同一条直线往两端各延长 $r$，比较用的两根割线就有固定的水平长度。更精确地，只要全族在 $K'$ 上的振幅不超过 $L$，便可把 $2M/r$ 换成 $L/r$。给每个函数分别加上任意常数，所得斜率界仍然相同。

---
[[16 非负凹函数锥的极端射线与格序|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[18 非负卷积核与凸函数的光滑逼近|下一页]]
