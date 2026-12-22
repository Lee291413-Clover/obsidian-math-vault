---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 49
出处: 实分析.docx
原稿段: 307–316
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

**Theorem:** if $F:\mathbb{R}\to\mathbb{R}$ is any单增右连续function,then $\exists$ a unique Borel measure $\mu_{F}$ on $\mathbb{R}$

so that $\mu_{F}((a,b])=F(b)-F(a)$ for all $a,b$ . if $G$ is another such function,then $\mu_{F}$ = $\mu_{G}$ iff

$F-G=$ constant

conversely,if $\mu$ is a Borel measure on $\mathbb{R}$ that is finite on bounded Borel sets and we define

$$
F(x)=\left\{\begin{matrix}\mu((0,\quad x])&\,x>0\\0&\,x=0\\-\mu((x,\quad0])&\,x<0\end{matrix}\right.
$$

then $F$ 单增右连续and $\mu=\mu_{F}$ on $\mathcal{B}_{\mathbb{R}}$ .these measures are $\sigma$ -finite

## 直观理解

测度只记录函数在各区间上的增量，因此把整条曲线整体上下平移常数，每一段的增量都不会改变。反过来，若已知所有有界区间的测度，只需钉住基准点 $F(0)=0$，函数在各点的值便随之唯一确定；负半轴前的负号正是从 $0$ 向左反推的必然结果。

## proof

**Step 1**　**由单增右连续函数构造唯一 Borel 测度 $\mu_F$。** 由[[02 区间增量诱导的 Stieltjes 预测度|区间增量诱导的 Stieltjes 预测度]]，区间增量在有限个互不相交的左开右闭区间之并构成的代数 $\mathcal A$ 上定义预测度 $\mu_0$。记半开区间族为 $\mathcal E=\{(a,b]:-\infty<a<b<\infty\}$，满足

$$
\sigma(\mathcal A)=\sigma(\mathcal E)=\mathcal B_{\mathbb R},\qquad \mathbb R=\bigcup_{n=1}^{\infty}(-n,n],\qquad \mu_0\bigl((-n,n]\bigr)=F(n)-F(-n)<\infty.
$$

故 $\mu_0$ 是 $\sigma$-有限预测度，由[[38 预测度的扩张与唯一性|预测度的扩张与唯一性]]即得 $\mathcal B_{\mathbb R}$ 上唯一的 Borel 测度 $\mu_F$，满足 $\mu_F((a,b])=F(b)-F(a)$ 且 $\mu_F$ 为 $\sigma$-有限测度。

**Step 2**　**证明 $\mu_F=\mu_G\iff F-G=\text{常数}$。**
- 若 $\mu_F=\mu_G$，则对任意 $a<b$ 均有

$$
F(b)-F(a)=\mu_F\bigl((a,b]\bigr)=\mu_G\bigl((a,b]\bigr)=G(b)-G(a) \implies F(b)-G(b)=F(a)-G(a),
$$

故 $F-G$ 为常数。
- 反之，若 $F(x)-G(x)\equiv c$，则对一切 $a<b$ 有

$$
\mu_F\bigl((a,b]\bigr)=F(b)-F(a)=G(b)-G(a)=\mu_G\bigl((a,b]\bigr),
$$

两者在代数 $\mathcal A$ 上相等；由 Step 1 的 $\sigma$-有限扩张唯一性即得 $\mu_F=\mu_G$。

**Step 3**　**由局部有限 Borel 测度恢复 $F$。** 按定理公式定义 $F$。对任意 $a<b$，按 $0$ 的位置分三种情形验证区间增量：

$$
\begin{aligned}
0\le a<b:&\quad F(b)-F(a)=\mu\bigl((0,b]\bigr)-\mu\bigl((0,a]\bigr)=\mu\bigl((a,b]\bigr), \\
a<b\le 0:&\quad F(b)-F(a)=-\mu\bigl((b,0]\bigr)+\mu\bigl((a,0]\bigr)=\mu\bigl((a,b]\bigr), \\
a<0<b:&\quad F(b)-F(a)=\mu\bigl((0,b]\bigr)+\mu\bigl((a,0]\bigr)=\mu\bigl((a,b]\bigr).
\end{aligned}
$$

由于 $\mu$ 非负，由上式可知，对一切 $a<b$ 均有 $F(b)-F(a)\ge 0$，故 $F$ 单调递增。再验证右连续性：任取 $x\in\mathbb R$ 及 $h_n\downarrow 0$（不妨设 $0<h_n\le 1$），有

$$
(x,x+h_n]\downarrow\varnothing,\qquad \mu\bigl((x,x+1]\bigr)<\infty,
$$

由测度的上连续性立得

$$
\lim_{n\to\infty}\bigl(F(x+h_n)-F(x)\bigr)=\lim_{n\to\infty}\mu\bigl((x,x+h_n]\bigr)=\mu(\varnothing)=0,
$$

即 $F$ 右连续。至此 $\mu$ 与 $\mu_F$ 在所有有界半开区间 $(a,b]$（从而在代数 $\mathcal A$）上一致，且均 $\sigma$-有限，由扩张唯一性得 $\mu=\mu_F$。

## 证明的直观思路

先在左开右闭区间构成的代数上建立增量与预测度的对应，再借 $\sigma$ 有限测度扩张的唯一性推广到全部 Borel 集。反向则直接验证定理所构造的 $F$ 满足单调增、右连续且还原全部区间增量。

## 复盘

### 这个对应保留了哪些信息

以 $F(x)=x+\mathbf1_{[0,\infty)}(x)$ 为例，它对应的测度是通常长度加上原点处的单位点质量：普通导数几乎处处等于 $1$，完全看不见原点处的跳跃，而区间增量却把这一单位质量完整保留了下来。更极端地，[[18 Cantor–Lebesgue 函数|Cantor–Lebesgue 函数]]处处连续且几乎处处导数为零，却依然诱导一个非零测度。

Remarks:

1.该理论可用 $[a,b)$ 和左连续函数建立

2\. $\mu$ is a finite Borel measure on $\mathbb{R}$ then $\mu=\mu_{F}$

若 $\mu$ 有限，可直接取[[01 实线上 Borel 测度与分布函数的对应|累积分布函数]]，与本页取法仅差常数 $\mu((-\infty,0])$。下文对 Borel 测度再作[[05 半开区间覆盖与 Stieltjes 测度完备化|完备化]]。

## 补充

从有限区间上的标记和出发，[[Riemann–Stieltjes 积分的振幅判据与跳跃点|振幅判据]]把可积性转化为对右连续化测度几乎处处连续。

---
[[02 区间增量诱导的 Stieltjes 预测度|上一页]]　·　[[实分析导读|实分析目录]]　·　[[04 分布函数跳跃与单点测度|下一页]]
