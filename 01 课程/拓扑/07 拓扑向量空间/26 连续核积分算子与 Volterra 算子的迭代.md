---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 351
---

## proposition

在 $C[0,1]$ 上令
$$
T_K f(t)=\int_0^1 K(t,s)f(s)\,ds,\qquad Vf(t)=\int_0^t f(s)\,ds.
$$
若 $K$ 连续，则无论采用一致范数还是 $L^p$ 范数，$1\le p<\infty$，$T_K$ 均紧。在一致范数下
$$
\|T_K\|=\max_t\int_0^1|K(t,s)|\,ds,\qquad \|V^n\|=1/n!\quad(n\ge1).
$$

## 证明

**Step 1**

对 $\|f\|_p\le1$ 有 $\|f\|_1\le1$，故
$$
|T_Kf(t)|\le\|K\|_\infty,\qquad
|T_Kf(t)-T_Kf(u)|\le\sup_s|K(t,s)-K(u,s)|.
$$
右边由一致连续性随 $u\to t$ 趋零。像在一致范数下由[[41 Ascoli 定理的积空间证明|Ascoli 定理]]相对紧，经恒等映射到较弱的 $L^p$ 范数下仍相对紧。这里不需要 $C[0,1]$ 在 $L^p$ 范数下完备。

**Step 2**

一致范数下的上界由积分三角不等式。取使右侧最大的 $t_0$，令 $k=K(t_0,\cdot)$，
$$
f_\varepsilon=\frac{\overline k}{|k|+\varepsilon},\quad
\|f_\varepsilon\|_\infty\le1,\qquad
0\le\int|k|-T_Kf_\varepsilon(t_0)=\int\frac{\varepsilon |k|}{|k|+\varepsilon}\le\varepsilon .
$$

**Step 3**

在三角形 $0\le s\le u\le t$ 上换序。由 $V$ 的定义及归纳法，
$$
\begin{aligned}
V^{n+1}f(t)
&=\int_0^t f(s)\int_s^t\frac{(u-s)^{n-1}}{(n-1)!}\,du\,ds\\
&=\int_0^t\frac{(t-s)^n}{n!}f(s)\,ds\qquad(n\ge1).
\end{aligned}
$$
故 $|V^nf(t)|\le t^n\|f\|_\infty/n!$，取 $f=1,t=1$ 即达上界。又
$$
\|f\|_\infty\le1\quad\Longrightarrow\quad
Vf(0)=0,\qquad |Vf(t)-Vf(s)|\le|t-s|.
$$
单位球的像一致有界且等度连续，由 Ascoli 定理知此像相对紧，故 $V$ 为紧算子。

> [!note]- Remark
> $n\ge2$ 时核 $(t-s)_+^{n-1}/(n-1)!$ 连续，$V$ 本身的核 $\mathbf1_{\{s\le t\}}$ 在对角线上不连续。这里也不能断言单位球的像闭。令
> $$
> f_j(t)=\frac{t-1/2}{\sqrt{(t-1/2)^2+j^{-2}}}.
> $$
> 则 $\|f_j\|_\infty\le1$，$Vf_j(t)=\sqrt{(t-1/2)^2+j^{-2}}-\sqrt{1/4+j^{-2}}$ 一致趋于 $|t-1/2|-1/2$。极限在 $1/2$ 处不可导，因而不可能等于任何连续函数的原函数。

**Step 4**

因 $\sum_{n\ge0}1/n!<\infty$，由[[12 有界线性算子空间 L(X,Y) 的完备性|算子空间完备性]]及[[02 Banach 空间的级数判别|绝对收敛判据]]，
$$
\begin{aligned}
(I-V)\sum_{n=0}^N V^n&=I-V^{N+1}\longrightarrow I,\\
\bigl((I-V)^{-1}g\bigr)(t)&=g(t)+\int_0^t e^{t-s}g(s)\,ds .
\end{aligned}
$$
反向乘积相同，核的指数级数一致收敛，故可逐项积分。

## 证明的直观思路

把核换成多项式后，像在有限维空间中，似乎一切都能靠算子逼近完成。困难是 $L^p$ 范数下连续函数空间不完备。先在一致范数下证明像相对紧，再换范数，极限仍是连续函数。

## 复盘

另一路是用[[60 复函数代数的 Stone–Weierstrass 定理|多项式一致逼近]]取 $P_j\to K$。每个单项式 $t^as^b$ 只产生 $t^a$ 一个方向，且 $\|T_{P_j}-T_K\|_{p\to\infty}\le\|P_j-K\|_\infty$。以一致范数空间为目标即可用[[25 紧算子的理想性质与非零特征空间|紧算子的闭性]]。

[[符号选择与算子范数的下界|选择相位]]时，无须让同一个函数使每一行都取等。在一致范数下，只要输出在一个 $t_0$ 处足够大就行。因此可以先选行，再为这一行构造近似取等的连续函数。若输出改取积分范数，孤立一点的估计就不够了。

## 高阶/现代视角

在复空间 $C[0,1]$ 上取一致范数。定义 $V$ 的**谱**为使 $\lambda I-V$ 没有有界逆的复数 $\lambda$ 全体。把正文的几何级数换成带参数的形式，对每个 $\lambda\ne0$ 都有
$$
\sum_{n=0}^{\infty}\frac{\|V^n\|}{|\lambda|^{n+1}}
=\frac{1}{|\lambda|}e^{1/|\lambda|}<\infty,\qquad
(\lambda I-V)^{-1}=\sum_{n=0}^\infty\frac{V^n}{\lambda^{n+1}} .
$$
有限部分和乘以 $\lambda I-V$ 后的余项为 $\lambda^{-N-1}V^{N+1}$，确实趋于零。

另一方面，$Vf(0)=0$ 使 $V$ 不满射，而 $Vf=0$ 经求导又推出 $f=0$。所以 $\sigma(V)=\{0\}$，却连 $0$ 也不是特征值。每个 $V^n$ 仍非零，因为 $V^n\mathbf1=t^n/n!$。这和有限维中只有零特征值的矩阵必幂零形成了区别。

## 应用和例子

满足 $\int_0^1 Tf=0$ 的唯一原函数为
$$
Tf(t)=Vf(t)-\int_0^1(1-s)f(s)\,ds
=\int_0^t sf(s)\,ds-\int_t^1(1-s)f(s)\,ds .
$$
第一式由换序和任意两原函数只差常数得到。因此 $\|T\|\le\max_t(t^2+(1-t)^2)/2=1/2$，取 $f=1,t=1$ 达到。

Volterra 算子的迭代有显式积分核，一般正算子则可以用[[27 正算子的幂估计与正逆算子|正算子的幂估计与正逆算子]]从常函数的轨道判定可逆性。

---
[[25 紧算子的理想性质与非零特征空间|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[27 正算子的幂估计与正逆算子|下一页]]
