---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 235
---

## theorem

设 $E\subseteq\mathbb R^d$ 有界。对每个 $x\in E$，给定一个以 $x$ 为球心、半径为正的开球 $B_x$。则可以从中选出至多 $N_d$ 族球，每族内部的球两两不交，且所有选出的球覆盖 $E$。常数只依赖维数。闭球版本也成立。

## 直观理解

[[22 三倍球覆盖引理|三倍球覆盖引理]]选择一族球后允许把它们放大。若要在原球上直接覆盖，重叠就难以避免。这里将目标改成只限制不同球族的数目。即使测度在放大后增长很快，也能在原球上求和。

## 证明

**Step 1**　若 $E=\varnothing$ 或某个球已覆盖 $E$，结论成立。否则记 $B_x=B(x,r_x)$，$R=\operatorname{diam}E>0$，依次处理
$$
D_k=2^{-k}R,\qquad\mathcal B_k=\{B_x:D_k/2<r_x\le D_k\},\quad k=0,1,\ldots
$$
每层只选球心尚未被覆盖的球，直到本层球心全被覆盖。按次序记 $B_i=B(x_i,r_i)$，则
$$
\begin{aligned}
i<j&\Longrightarrow |x_i-x_j|\ge r_i,\\
i<j,\ B_i,B_j\in\mathcal B_k&\Longrightarrow |x_i-x_j|>D_k/2.
\end{aligned}
$$
因 $E$ 有界，每层只需有限步。

**Step 2**　固定新球 $B(x,r)$。与它相交的先选球 $B(z,s)$ 满足
$$
s>r/2,\qquad s\le |z-x|\le s+r.
$$
记 $s<8r$ 的球数为 $M$，$s\ge8r$ 且属于 $\mathcal B_k$ 的球数为 $M_k$。由球心间距，对不交辅助球比较体积，
$$
\begin{aligned}
s<8r&\Longrightarrow |z-x|<9r,\\
M(r/4)^d&\le(9r+r/4)^d\Longrightarrow M\le37^d,\\
s\ge8r,\ B(z,s)\in\mathcal B_k&\Longrightarrow |z-x|\le D_k+r<2D_k,\\
M_k(D_k/4)^d&\le(2D_k+D_k/4)^d\Longrightarrow M_k\le9^d.
\end{aligned}
$$

> [!note]- Remark
> 第一类球心之间的距离大于 $r/2$，同层大球的球心之间的距离大于 $D_k/2$。取间距下界的一半作辅助开球的半径，便能比较体积。同层估计只能限制 $M_k$，还须知道有多少层满足 $M_k>0$。

**Step 3**　对 $s\ge8r$ 的球，每个非空层选一个代表，按层号模 $3$ 分组。同组的两层 $k<l$ 上，代表球 $B(z,s),B(w,t)$ 满足
$$
8r\le t\le D_l\le D_k/8<s/4,\qquad |z-w|\ge s.
$$
令 $u=|z-x|,\ v=|w-x|$。由余弦定理，
$$
\begin{aligned}
\cos\angle zxw
&\le\frac{(u-s)(u+s)}{2uv}+\frac v{2u}\\
&\le\frac r v+\frac{t+r}{2s}
\le\frac18+\frac9{64}<\frac12.
\end{aligned}
$$
以同组单位向量为心、半径 $1/2$ 的开球互不相交，故
$$
\begin{aligned}
\left|\frac{z-x}{u}-\frac{w-x}{v}\right|^2&=2-2\cos\angle zxw>1,\\
\#\{\text{本组的代表}\}\,(1/2)^d&\le(3/2)^d.
\end{aligned}
$$

> [!note]- Remark
> 层号相差三，半径上界就相差八倍。即使较大的球半径接近本层下界，较小的仍不到它的四分之一。由 $r\le t/8$ 和 $t\le s/4$，有 $(t+r)/(2s)\le9t/(16s)\le9/64$。所有方向向量的模都为 $1$，所以这些半径 $1/2$ 的辅助开球都包含在 $B(0,3/2)$ 内。

**Step 4**　每组至多有 $3^d$ 个代表，故
$$
\#\{i<j:B_i\cap B_j\ne\varnothing\}
\le37^d+3\cdot3^d9^d=N_d-1,\qquad N_d=1+37^d+3\cdot27^d.
$$
依次选取相交的先选球尚未用过的颜色，记各色球族为 $\mathcal C_j$。则
$$
E\subseteq\bigcup_{j=1}^{N_d}\bigcup_{B\in\mathcal C_j}B,\qquad
B,B'\in\mathcal C_j,\ B\ne B'\Longrightarrow B\cap B'=\varnothing.
$$
闭球也满足上述距离估计。

## 证明的直观思路

若只看体积，大球可以跨越无穷多个尺度，无法用同一个小球作体积单位来计数。选择次序还提供了一条下界，后来选的球心必须在先选球外。对一个同时碰到多个大球的新球，它的中心到每个大球球心的距离几乎等于该球的半径。两个相差几个尺度的大球若位于同一方向，较小的球心便早被覆盖。于是跨尺度应数方向，同尺度才数体积。

## 复盘

证明只要求每个中心有一个球，不要求有任意小的球。与[[23 Vitali 覆盖定理|Vitali 覆盖定理]]相比，代价是允许若干族重叠，所得却是逐点全覆盖。这里的常数只用于证明有限性。

## 可提炼出的技术和思想

[[不交子族与放大覆盖]]用放大球弥补遗漏。这里改为把相交的球分到不同族中，逐族估计积分，因而无须比较放大前后的测度。

## 应用和例子

设 $\lambda$ 是 $\mathbb R^d$ 上的正 Borel 测度，在每个紧集上有限，$f\in L^1(\lambda)$，$\alpha>0$。若有界集 $E$ 中每个 $x$ 都有以它为中心的球 $B_x$ 满足 $\alpha\lambda(B_x)<\int_{B_x}|f|\,d\lambda$，则
$$
\begin{aligned}
\lambda^*(E)
&\le\sum_{j=1}^{N_d}\sum_{B\in\mathcal C_j}\lambda(B)\\
&\le\frac1\alpha\sum_{j=1}^{N_d}
\int_{\bigcup_{B\in\mathcal C_j} B}|f|\,d\lambda
\le\frac{N_d}{\alpha}\|f\|_{L^1(\lambda)}.
\end{aligned}
$$
此处 $\lambda^*$ 取可测外包的下确界。每个族内的不交性足以估计积分，无须假设 $\lambda(3B)$ 与 $\lambda(B)$ 之比有界。

---
[[23 Vitali 覆盖定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[01 局部可积函数与球平均|下一页]]
