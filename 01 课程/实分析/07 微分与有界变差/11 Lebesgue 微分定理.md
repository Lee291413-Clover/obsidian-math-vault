---
tags:
- math
- 实分析
- 类型/定理
- 细讲
aliases:
- 勒贝格微分定理
顺序: 246
出处: 实分析.docx
原稿段: 1164–1167
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

The Lebesgue Differentiation Theorem: $f\in L_{\mathrm{loc}}^{1}$ , $\forall x\in L_{f}$

have 

$$
\begin{aligned}&\mathop{\lim}\limits_{r\to0}\frac{1}{m(E_{r})}\int_{E_{r}}|f(y)-f(x)|dy=0\\&\quad \Rightarrow\mathop{\lim}\limits_{r\to0}\frac{1}{m(E_{r})}\int_{E_{r}} f(y)dy=f(x)\end{aligned}
$$

这里的 $E_r$ 是[[10 向一点规则收缩的集合族|向一点规则收缩的集合族]]，$x$ 为[[07 Lebesgue 点|Lebesgue 点]]。

## 直观理解

### 这个定理加强在哪里

结合[[08 Lebesgue 点的几乎处处存在性|Lebesgue 点的几乎处处存在性]]可知，除去同一个与集合族无关的零测集外，在每一点 $x$ 处，只要集合族 $\{E_r\}$ 规则地收缩于 $x$，其上的平均都收敛到 $f(x)$——不再局限于以 $x$ 为中心的对称球，甚至不必包含 $x$ 本身。

## proof

**Step 1**

$\alpha>0$ , 

$$
\begin{aligned}&\frac{1}{m(E_{r})}\int_{E_{r}}|f(y)-f(x)|dy\\&\quad \le\frac{1}{\alpha m(B(r,x))}\int_{B(r,x)}|f(y)-f(x)|dy\to0\end{aligned}
$$

> [!note]- Remark
> 因 $x\in L_f$，右端为趋于 $0$ 的球平均乘以与 $r$ 无关的常数 $1/\alpha$，故极限为 $0$。再由积分三角不等式，
>
> $$
> \begin{aligned}&\left|\frac{1}{m(E_r)}\int_{E_r} f-f(x)\right|\\&\quad \le\frac{1}{m(E_r)}\int_{E_r}|f(y)-f(x)|\,dy.\end{aligned}
> $$
>
> 从而立即推出普通平均也收敛到 $f(x)$。

## 证明的直观思路

把积分区域从 $E_r$ 扩大到包含它的球 $B(r,x)$ 时，只有被积函数非负才能保证积分单调增大，因此先估计绝对误差 $|f(y)-f(x)|$ 的平均。借助规则收缩条件 $m(E_r)\ge\alpha\,m(B(r,x))$，分子放大到整球后，分母只多出一个与半径无关的常数因子 $1/\alpha$；最后再用积分三角不等式回到普通平均即可。

## 复盘

### 为什么不能跳过绝对值

取符号函数 $f=\operatorname{sgn}$ 并令 $f(0)=0$。在 $x=0$ 处，所有对称球 $(-r,r)$ 上的普通平均恒等于 $0=f(0)$，但在规则收缩于 $0$ 的单侧区间 $(0,r/2]$ 上，平均恒等于 $1\neq 0$。这说明仅凭球平均收敛（正负抵消后的结果）无法推得任意规则收缩族上的平均收敛，必须在定义 [[07 Lebesgue 点|Lebesgue 点]] 时引入绝对值。

## 补充

### 回到一维

设 $F(t)=\int_0^t f(s)\,ds$。对 $h\neq 0$，差商 $\frac{F(x+h)-F(x)}{h}$ 恰好是 $f$ 在以 $x$ 和 $x+h$ 为端点的区间上的平均；该区间长度为 $|h|$，包含于开球 $B(x,2|h|)$ 内且占其长度的四分之一，因此当 $h\to 0$ 时构成向 $x$ 规则收缩的集合族。于是对任意 $x\in L_f$，左右差商均趋于 $f(x)$，即 $F'=f$ 几乎处处成立。详见[[48 绝对连续与积分还原|绝对连续与积分还原]]。

## 其它视角

### 可测集的密度点与拓扑边界

把函数取成 $\chi_E$。对几乎每个 $x$，以球为例，便有
$$
\lim_{r\downarrow0}\frac{m(E\cap B(x,r))}{m(B(x,r))}
=\chi_E(x).
$$
若左端等于 $1$，就称 $x$ 是 $E$ 的密度点。结论说明 $E$ 中几乎每一点都是密度点。即使换成正文允许的规则收缩集合，极限也相同。

密度点和内点有多大差别？取[[17 两种广义 Cantor 集的测度|正测度的广义 Cantor 集]] $C$。它是闭集且没有内点，所以每个点都是边界点。然而对几乎每个 $x\in C$，都有
$$
\frac{m(B(x,r)\setminus C)}{m(B(x,r))}\longrightarrow0.
$$
每个邻域里都能找到缺口，与缺口所占比例趋于零可以同时成立。前者只要求缺口存在，后者比较的却是相对大小。

## 可提炼出的技术和思想

把球平均的结论推广到形状不同的集合，先比较两个归一化权重。若 $E_r\subseteq B_r$ 且 $m(E_r)\ge\alpha m(B_r)$，则
$$
\frac{\chi_{E_r}}{m(E_r)}
\le\frac1\alpha\frac{\chi_{B_r}}{m(B_r)}.
$$
因此任何非负误差都能由球平均控制。与[[近似恒等与质量集中]]对照，这里对权重还有逐点的上界，足以在已经确定的 Lebesgue 点上比较平均值。

## 注意

### 变上限积分可导仍不保证是 Lebesgue 点

令 $f(t)=\operatorname{sgn}(\sin(1/t))$ 于 $0<|t|<1$，其余处令 $f=0$。记 $F(x)=\int_{-\infty}^x f$。设 $P(u)=\int_0^u\operatorname{sgn}(\sin v)\,dv$，因每周期积分为零，$P$ 有界。对 $0<h<1$，
$$
F(h)-F(0)=\int_{1/h}^{\infty}\frac{P'(u)}{u^2}\,du
=-h^2P(1/h)+2\int_{1/h}^{\infty}\frac{P(u)}{u^3}\,du=O(h^2).
$$
由奇性负侧同阶，故 $F'(0)=0=f(0)$。但
$$
\frac1{2h}\int_{-h}^h|f(t)-f(0)|\,dt=1.
$$
两侧差商各自收敛，依然可能只因每一侧内部有正负抵消。这里连 $f(t)+f(-t)-2f(0)$ 都恒为零，也不足以代替绝对偏差的平均。

---
[[10 向一点规则收缩的集合族|上一页]]　·　[[实分析导读|实分析目录]]　·　[[12 强极大函数的弱型失效与矩形微分反例|下一页]]
