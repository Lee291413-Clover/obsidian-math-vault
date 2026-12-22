---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 240
---

## theorem

设 $f\in L^1_{\mathrm{loc}}(\mathbb R^d)$，定义非中心极大函数
$$
M_u f(x)=\sup_{B\ni x}\frac1{m(B)}\int_B |f(y)|\,dy
$$
其中 $B$ 遍历包含 $x$ 的开球。与[[03 Hardy–Littlewood 极大函数|中心极大函数]]的关系为
$$
Hf\le M_u f\le2^d Hf.
$$
$M_u f$ 下半连续。若 $f\in L^1$，则
$$
m\{M_u f>\alpha\}\le\frac{3^d}{\alpha}\|f\|_1\quad(\alpha>0),\qquad
M_u f<\infty\quad\text{几乎处处}.
$$

## 证明

**Step 1**　中心球也是候选球。若 $x\in B(z,r)$，则
$$
B(z,r)\subseteq B(x,2r),\qquad
\frac{\int_{B(z,r)}|f|}{m(B(z,r))}
\le2^d A_{2r}|f|(x).
$$
故比较式成立。又
$$
E_\alpha=\{M_u f>\alpha\}
=\bigcup\left\{B:\int_B|f|>\alpha m(B)\right\}
$$
是开集，所以 $M_u f$ 下半连续。

**Step 2**　对任意紧集 $K\subseteq E_\alpha$，取上面开球的有限子覆盖。由[[22 三倍球覆盖引理|三倍球覆盖引理]]，有两两不交的原球 $B_j$ 使
$$
K\subseteq\bigcup_j 3B_j,\qquad
m(K)\le3^d\sum_j m(B_j)
\le\frac{3^d}{\alpha}\sum_j\int_{B_j}|f|
\le\frac{3^d}{\alpha}\|f\|_1.
$$
对 $K$ 取上确界，再令 $\alpha\to\infty$ 即得结论。

## 证明的直观思路

若先把每个球换成以 $x$ 为心的球，再用[[04 Hardy–Littlewood 极大不等式|中心极大不等式]]，会多出 $2^d$。其实非中心情形下一只合格的球同时为它包含的每个点作证。直接从这些球中选不交子族，一次放大就够了。

## 复盘

$3^d$ 来自覆盖，与定义里的中心条件无关，也不声称最优。一维时用[[22 三倍球覆盖引理|两族区间覆盖]]可将常数降到 $2$，每族上的积分至多为 $\|f\|_1$。对 $f=\chi_{(0,1)}$，中心平均在 $0$ 至多为 $1/2$，而区间 $(-\varepsilon,1)$ 上的平均趋于 $1$，故 $M_u f(0)=1$。

## 可提炼出的技术和思想

[[不交子族与放大覆盖]]中，积分估计只在原球上进行。若要得到 $1<p<\infty$ 的强型结论，使用[[按水平截断与分布函数积分]]，有
$$
m\{M_u f>\alpha\}\le\frac{2\cdot3^d}{\alpha}\int_{\{|f|>\alpha/2\}}|f|,\qquad
\|M_u f\|_p^p\le\frac{2^p3^dp}{p-1}\|f\|_p^p.
$$

## 注意

### 弱型估计的阶不能改善

若 $\|f\|_1>0$，取 $R\ge1$ 使 $a=\int_{B(0,R)}|f|>0$。记 $v_d=m(B(0,1))$，则对 $|x|\ge1$，
$$
M_u f(x)\ge Hf(x)\ge\frac{a}{v_d(|x|+R)^d}\ge\frac{a}{v_d(1+R)^d|x|^d}.
$$
径向积分含有 $\int_1^\infty dr/r$，所以两者均不可积。若 $f$ 支于单位球且 $\|f\|_1=1$，令 $c=(2^dv_d)^{-1}$，则对 $0<\alpha<c/2$，
$$
m\{M_u f>\alpha\}\ge m\{1<|x|<(c/\alpha)^{1/d}\}
=v_d(c/\alpha-1)\ge\frac{1}{2^{d+1}\alpha}.
$$

### 甚至未必局部可积

在 $0<|t|\le1/2$ 时令 $f(t)=1/(|t|\log^2(1/|t|))$，其余各点令 $f(t)=0$。则
$$
\int_0^x f(t)\,dt=\frac1{\log(1/x)}\quad(0<x\le1/2),\qquad \|f\|_1=\frac2{\log2}.
$$
中心区间 $(0,2x)$ 已有
$$
M_u f(x)\ge Hf(x)\ge\frac{1}{2x\log(1/x)}.
$$
右端在原点附近的积分发散。原来可积的对数平方经一次平均只剩一重对数。

---
[[04 Hardy–Littlewood 极大不等式|上一页]]　·　[[实分析导读|实分析目录]]　·　[[06 球平均的几乎处处收敛（Lebesgue 微分推论）|下一页]]
