---
tags:
- math
- 实分析
- 类型/定义
- 细讲
顺序: 120
来源: 补充推论与讲解
原稿定位: ["原稿第 646–647 段"]
---

## definition

**定义**

给定有界函数 $f:[a,b]\to\mathbb R$。记 $I_\delta(x)=[x-\delta,x+\delta]\cap[a,b]$，在 $I_\delta(x)$ 上分别取上下确界并令 $\delta\downarrow 0$，定义局部上下包络

$$
H(x)=\lim_{\delta\downarrow0}\sup_{I_\delta(x)}f,\qquad h(x)=\lim_{\delta\downarrow0}\inf_{I_\delta(x)}f.
$$

当 $\delta$ 缩小时，上确界单调不增而下确界单调不减，故两个极限都存在；又因每个 $I_\delta(x)$ 都包含 $x$，必有 $h(x)\le f(x)\le H(x)$。差值 $H(x)-h(x)$ 正是 $f$ 在 $x$ 处的振幅，刻画了该点附近无法通过缩小邻域消除的局部振荡。

对分割 $P:a=t_0<\cdots<t_m=b$，记 $M_j,m_j$ 为 $f$ 在第 $j$ 个闭小区间 $[t_{j-1},t_j]$ 上的上下确界，并将它们分别作为半开区间 $(t_{j-1},t_j]$ 上的常值，构造阶梯函数 $G_P,g_P$（在左端点 $a$ 处单独赋值不影响积分）：

$$
\begin{aligned}G_P&=\sum_{j=1}^m M_j\mathbf1_{(t_{j-1},t_j]},&g_P&=\sum_{j=1}^m m_j\mathbf1_{(t_{j-1},t_j]},\\S_Pf&=\sum_jM_j(t_j-t_{j-1}),&s_Pf&=\sum_jm_j(t_j-t_{j-1}).\end{aligned}
$$

这里 $S_Pf=\int G_P\,dm$ 称为 Darboux 上和，$s_Pf=\int g_P\,dm$ 称为下和。

## 直观理解

$H(x)-h(x)$ 反映的是 $x$ 处无论把邻域缩得多小都无法消去的局部振荡，而 $S_P f-s_P f$ 则是各小区间振荡乘以区间长度的总和。Lebesgue 判据的核心在于：当分割不断加细时，这些离散总振荡的极限恰好就是局部振荡 $H-h$ 的积分。

## proof

### 包络为什么比原函数规整

**Step 1**　**证明 $H$ 上半连续（即 $\{H<c\}$ 在 $[a,b]$ 中相对开）。** 任取 $c\in\mathbb R$ 及 $x\in\{H<c\}$，由 $H(x)=\lim_{\delta\downarrow 0}\sup_{I_\delta(x)}f<c$ 取 $\delta>0$ 使 $\sup_{I_\delta(x)}f<c$；对任意 $y\in(x-\delta/2,x+\delta/2)\cap[a,b]$，由三角不等式可得以下邻域包含关系：

$$
\begin{aligned}
|y-x|<\frac{\delta}{2} &\implies I_{\delta/2}(y)\subseteq I_\delta(x) \\
&\implies H(y)\le \sup_{I_{\delta/2}(y)} f \le \sup_{I_\delta(x)} f < c.
\end{aligned}
$$

故 $(x-\delta/2,x+\delta/2)\cap[a,b]\subseteq\{H<c\}$，从而 $\{H<c\}$ 在 $[a,b]$ 中相对开，即 $H$ 上半连续。

**Step 2**　**由对偶性得 $h$ 下半连续，并推出 $H,h$ 均 Borel 可测。** 注意到 $h(x)=-H_{-f}(x)$，将 Step 1 用于 $-f$ 立即得 $\{h>c\}=\{H_{-f}<-c\}$ 相对开：

$$
\forall\,c\in\mathbb R:\quad \{H<c\},\ \{h>c\}\ \text{在 }[a,b]\text{ 中相对开} \implies \{H<c\},\ \{h>c\}\in\mathcal B_{[a,b]}.
$$

因为射线族 $\{(-\infty,c):c\in\mathbb R\}$ 与 $\{(c,+\infty):c\in\mathbb R\}$ 均生成 $\mathcal B_{\mathbb R}$，故 $H,h$ 自动 Borel 可测（全程不要求 $f$ 可测）。

例如取 Dirichlet 函数 $f=\mathbf1_{\mathbb Q}$，它在每个小区间上都同时取到 $0$ 和 $1$，故 $H\equiv 1$、$h\equiv 0$，任意分割的上下和之差恒为 $b-a$。

> [!note]- Remark　半开格与闭格的记号
> 也可以在半开小区间上取确界。若取确界时排除左端点，个别分割对应的上下和确实可能改变（例如函数在某个左端点处异常偏大），但细分极限以及对全体分割取上下确界的结果并不受影响，因为收敛性证明只需在分点之外做夹逼。为与通常的 Darboux 和保持一致，正文统一用闭区间求确界，用半开区间定义阶梯函数。

## 证明的直观思路

第一部分直接用上下确界夹逼 $x$ 附近的函数值；第二部分选取一列不断加细的分割，将各小区间上的上下确界做成阶梯函数，先证它们几乎处处收敛于 $H$ 与 $h$，再交换积分与极限。

完整定理及其第 (1) 至 (3) 部分的证明见[[58 Riemann 可积的 Lebesgue 判据|Riemann 可积的 Lebesgue 判据]]，这里补充一条直接证明 $H,h$ 可测性的论证。

## 复盘

上包络把每点附近所有可能的上偏差记录下来。分割端点构成零测集，避开这些点后，越来越细的区间才能从两侧反映局部振幅。用 $H-h$ 判断 Riemann 可积性时，真正需要检验的是这个非负函数何时几乎处处为零。

## 补充

### Darboux 上下积分的一致稳定性

若 $f,g$ 有界且 $\|f-g\|_\infty\le\delta$，则每段上、下确界之差的绝对值均至多 $\delta$。所以任一分割下的上和之差、下和之差的绝对值都不超过 $(b-a)\delta$。上和取下确界、下和取上确界后，界仍然不变。若可积的 $g_n$ 一致趋于 $f$，则
$$
0\le\overline{\int_a^b} f-\underline{\int_a^b} f
\le2(b-a)\|f-g_n\|_\infty\to0.
$$
故 $f$ 仍 Riemann 可积，且积分也收敛。

## 推广

### 振荡与连续点集

设 $f:X\to(Y,d)$，其中 $X$ 是拓扑空间。定义
$$
\omega_f(x)=\inf_{U\ni x,\ U\text{ 开}}\ \sup_{y,z\in U}d(f(y),f(z)).
$$
若 $\omega_f(x)<a$，可选一个开邻域 $U$ 使像的直径小于 $a$。这个 $U$ 对其内每个点都适用，故 $\{\omega_f<a\}$ 开，即 $\omega_f$ 上半连续。由三角不等式，连续恰好等价于振荡为零。因此
$$
\{x:f\text{ 在 }x\text{ 连续}\}
=\bigcap_{n\ge1}\{\omega_f<1/n\}
$$
是 $G_\delta$ 集。这也说明为何不存在恰在有理点连续的实函数，见[[08 Borel 集与开闭集的可数运算]]。

## 可提炼出的技术和思想

先作[[共同加细法|共同加细]]，上和只能减小，下和只能增大。这样可以把分别适合估计上和、下和的两套分割同时用起来。若还要研究逐点的局部振荡，就把区间换成收缩的邻域，得到[[上下包络与单侧逼近]]中的两个包络。

---
[[55 下半连续函数的 Lipschitz 单调逼近|上一页]]　·　[[实分析导读|实分析目录]]　·　[[57 Darboux 判据与带标记 Riemann 和的等价性|下一页]]
