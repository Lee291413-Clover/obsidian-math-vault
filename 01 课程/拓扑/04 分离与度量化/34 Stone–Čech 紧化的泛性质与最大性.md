---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 210
---

## theorem

设 $X$ 完全正则且 $T_1$。存在紧化 $\beta X$，使每个连续 $f:X\to K$ 在 $K$ 紧 Hausdorff 时都有唯一连续延拓 $\bar f:\beta X\to K$。这一性质将 $\beta X$ 唯一确定到固定 $X$ 的同胚。任何其他紧化都是它的连续闭商像。

## 证明

**Step 1**

令 $I=[0,1],\ J=C(X,I)$，取[[32 完全正则空间的立方体嵌入|评价嵌入]]及相应的[[33 由嵌入诱导的紧化与可延拓函数|坐标紧化]]
$$
e(x)=(u(x))_{u\in J},\qquad
\beta X=\overline{e(X)}\subseteq I^J,\qquad
\bar u=\pi_u|_{\beta X},\quad \bar u\circ e=u.
$$
若 $h:X\to\mathbb R$ 有界且连续，取 $M>0$ 使 $|h|\le M$，则
$$
u=\frac{h+M}{2M}\in J,\qquad \bar h=2M\bar u-M .
$$

> [!note]- Remark
> 有界性使整个值域能缩放到一个紧区间。连续性也不可省，因为连续延拓在 $X$ 上的限制一定连续。例如 $\mathbf1_{\mathbb Q}$ 在实线上有界，却不能这样延拓。

**Step 2**

紧 Hausdorff 空间 $K$ 有嵌入 $j:K\to I^L$。对连续 $f:X\to K$，令
$$
u_\ell=\pi_\ell\circ j\circ f,\qquad F=(\bar u_\ell)_{\ell\in L}.
$$
由积拓扑，$F$ 连续。因 $j(K)$ 紧而闭，
$$
F(\beta X)\subseteq\overline{F(e(X))}
=\overline{j(f(X))}\subseteq j(K),\qquad
\bar f=j^{-1}\circ F,\quad\bar f\circ e=f .
$$
两延拓的相等点集闭且含稠密集 $e(X)$，故延拓唯一。

**Step 3**

任取紧化 $i:X\hookrightarrow Y$，延拓为 $p:\beta X\to Y$。由[[37 紧致 Hausdorff 空间连续映射的闭性|紧到 Hausdorff 的闭映射定理]]，
$$
p\circ e=i,\qquad Y=\overline{i(X)}\subseteq p(\beta X)\subseteq Y.
$$
故 $p$ 是闭满射，从而是商映射。若 $Y$ 也有延拓性质，另有连续 $q:Y\to\beta X$ 满足 $q\circ i=e$。由唯一性，
$$
(qp)\circ e=e\ \Longrightarrow\ qp=\operatorname{id}_{\beta X},
\qquad
(pq)\circ i=i\ \Longrightarrow\ pq=\operatorname{id}_Y .
$$

## 证明的直观思路

对单个函数，直接添一个坐标就能延拓。要照顾所有紧值域，不必把所有目标空间逐一列出。紧 Hausdorff 空间自身能嵌入立方体，所以先解决所有区间值函数已经足够。

## 复盘

存在性由坐标构造，唯一性则来自稠密性。若 $f:X\to Y$、$g:Y\to Z$ 连续，把 $f$ 复合 $Y\hookrightarrow\beta Y$ 再延拓，记为 $\beta f$，则
$$
\beta(\operatorname{id}_X)=\operatorname{id}_{\beta X},\qquad
\beta(g\circ f)=\beta g\circ\beta f .
$$
等式两边只需在 $X$ 上比较。这正是函子保持恒等与复合的含义。

[[图像嵌入与边界上的极限|增加连续坐标]]可以针对一个函数修补紧化。这里希望一次解决所有紧 Hausdorff 值域的问题，先将每个目标空间嵌入立方体，就看出为什么只取 $[0,1]$ 值函数已经足够。

## 高阶/现代视角

设 $X$ 非空，记全体有界连续实函数在一致范数下的空间为 $C_b(X)$。限制映射
$$
R:C(\beta X)\longrightarrow C_b(X),\qquad R(F)=F|_X
$$
保持加法、乘法和常数。对 $f\in C_b(X)$，总有 $M$ 使 $f(X)\subseteq[-M,M]$，故 $f$ 可延拓。稠密性保证延拓唯一，并且
$$
\|F\|_\infty=\max_{\beta X}|F|=\sup_{X}|F|.
$$
即使最大值只在新添的点取得，任一略小的数也会在稠密子集上被超过。因此 $R$ 是等距代数同构。

在离散的 $\mathbb N$ 上，对[[76 单点紧化|单点紧化]]作限制只能得到收敛数列，对 $\beta\mathbb N$ 作限制则得到全部有界数列。例如 $(-1)^n$ 在前者不能连续延拓，在后者却能。

## 应用和例子

$X$ 连通则闭包 $\beta X$ 连通。反之若 $X$ 不连通，不平凡开闭集的示性函数可连续延拓为到离散二点集的满射，故 $\beta X$ 也不连通。

把开闭集的示性函数延拓到紧化，可看清[[36 离散空间的 Stone–Čech 紧化与序列的局限|离散空间的 Stone–Čech 紧化与序列的局限]]。

---
[[33 由嵌入诱导的紧化与可延拓函数|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[35 可数序数空间上连续函数的最终常值性|下一页]]
