---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 234
---

## theorem

设 $A\subseteq\mathbb R^d$，$\mathcal V$ 为轴平行的非退化闭立方体族。若对任意 $x\in A$ 和 $\delta>0$ 都有 $Q\in\mathcal V$ 满足 $x\in Q$ 且边长 $\ell(Q)<\delta$，称 $\mathcal V$ 为 $A$ 的 Vitali 覆盖。

可选至多可数个两两不交的 $Q_j\in\mathcal V$，使
$$
m^*\left(A\setminus\bigcup_j Q_j\right)=0.
$$
结论对闭球、开球也成立，球的尺度取直径。若 $0<m^*(A)<\infty$，还可对任意 $\eta>0$ 使
$$
\sum_jm(Q_j)\le(1+\eta)m^*(A).
$$

## 直观理解

[[22 三倍球覆盖引理|三倍球覆盖引理]]允许先舍弃相交的球，最后再把留下的球放大。这里要求用原来的大小覆盖到几乎处处。多出来的条件是每点附近都有任意小的候选集，能在选过有限个以后继续处理剩余部分。

## 证明

**Step 1**　设 $m^*(A)<\infty$。取开集 $U\supseteq A$，$m(U)<\infty$。对闭立方体或闭球，令
$$
F_{n-1}=\bigcup_{j<n}Q_j,\quad
\mathcal V_n=\{Q\in\mathcal V:Q\subseteq U\setminus F_{n-1}\}.
$$
若 $A\subseteq F_{n-1}$ 则停止。否则由细覆盖性及 $m(Q)=c_d\ell(Q)^d$，
$$
0<s_n:=\sup_{Q\in\mathcal V_n}\ell(Q)\le(m(U)/c_d)^{1/d}.
$$
取 $Q_n\in\mathcal V_n$ 使 $\ell(Q_n)>s_n/2$。

> [!note]- Remark
> 每个尚未覆盖的点都在开集 $U\setminus F_{n-1}$ 内，所以足够小的候选集仍可选。这里用到前面只选了有限个闭集。立方体取边长，球取直径，因而 $c_d$ 分别为 $1$ 和单位球体积的 $2^{-d}$ 倍。

**Step 2**　若选择无限继续，则
$$
c_d\sum_j\ell(Q_j)^d=\sum_jm(Q_j)\le m(U),
\qquad s_n<2\ell(Q_n)\longrightarrow0.
$$
对 $x\in A\setminus F_N$，取 $x\in Q\in\mathcal V_{N+1}$。由 $s_n\to0$，
$$
\begin{aligned}
k&=\min\{j>N:Q\cap Q_j\ne\varnothing\}<\infty,\\
Q\in\mathcal V_k&\Longrightarrow \ell(Q)\le s_k<2\ell(Q_k)
\Longrightarrow x\in Q\subseteq5Q_k.
\end{aligned}
$$

> [!note]- Remark
> 若始终不相交，就会有 $0<\ell(Q)\le s_n\to0$。在首次相交时，从 $Q_k$ 的中心经交点到 $Q$ 内任一点，距离至多为 $\ell(Q_k)/2+\ell(Q)<5\ell(Q_k)/2$。立方体用最大范数，球用欧氏范数。

**Step 3**　因此
$$
m^*\left(A\setminus\bigcup_jQ_j\right)
\le m\left(\bigcup_{k>N}5Q_k\right)
\le 5^d\sum_{k>N}m(Q_k)\longrightarrow0.
$$
当 $m^*(A)>0$ 时，按外正则性预取 $U$ 使
$$
\sum_jm(Q_j)\le m(U)<(1+\eta)m^*(A).
$$

**Step 4**　一般情形取 $U_k=k+(0,1)^d$，$k\in\mathbb Z^d$。在各 $U_k$ 内对 $A\cap U_k$ 选取 $Q_{kj}\subseteq U_k$，则
$$
m^*\left(A\setminus\bigcup_{k,j}Q_{kj}\right)
\le m\left(\mathbb R^d\setminus\bigcup_k U_k\right)
+\sum_k m^*\left((A\cap U_k)\setminus\bigcup_j Q_{kj}\right)=0.
$$
对开球先选闭包，再去掉球面，因
$$
m\left(\bigcup_j\partial B_j\right)=0,\qquad m(B_j)=m(\overline B_j).
$$

## 证明的直观思路

从全部候选中取最大的一个，最大值未必存在。只取上确界一半以上，放大倍数就从三变成五。真正重要的是，任何还没被选中集合覆盖的点，在删去任意有限个集合之后，仍可由后面某个放大块覆盖。于是必须支付的只是级数尾部的体积。

## 复盘

不交性使体积总和有限，细覆盖使尚未覆盖的点可以避开前面任意有限段。两者结合，才允许先为所有 $N$ 写下不同的外覆盖，再令总费用趋零。原集合无需可测。

## 补充

若 $A$ 可测且 $m(A)<\infty$，对任意 $\delta>0$，取前面有限多个块已有
$$
m\left(A\setminus\bigcup_{j\le N}Q_j\right)<\delta,\qquad
\sum_{j\le N}m(Q_j)>m(A)-\delta.
$$
也可单用三倍球引理证明这个有限结论。将候选开球限制在有限测度的开集内。若剩余部分测度至少 $\delta$，去掉已选球的闭包后仍可取测度大于 $\delta/2$ 的紧子集。用避开这些闭包的小球覆盖它，抽有限子覆盖并选取不交子族，每轮新增体积大于 $3^{-d}\delta/2$。开集体积有限，故必在有限轮后停止。

## 可提炼出的技术和思想

[[不交子族与放大覆盖]]的放大倍数由首次相交时的尺度比决定。这里再用[[尾并集与上极限构造]]，把未覆盖部分限制在每个放大族的尾并中。

## 应用和例子

任意多个非退化轴平行闭立方体的并 $E$ 都 Lebesgue 可测。令 $O$ 为它们的内部之并。每个 $x\in E$ 都属于某个原立方体，在其中可选含 $x$ 的任意小闭子立方体。用定理选出可数个 $Q_j$，每个 $Q_j^\circ\subseteq O$，于是
$$
E\setminus O\subseteq\left(E\setminus\bigcup_j Q_j\right)\cup\bigcup_j\partial Q_j.
$$
右边外测度为零。若允许边长为零，任意点集都可以写成单点的并，结论就不成立。


### 用任意小球计算外测度

给定 $\delta>0$，将 $A$ 用直径小于 $\delta$ 的开球覆盖，所有覆盖体积总和的下确界仍等于 $m^*(A)$。次可加性保证下界。若 $m^*(A)<\infty$，先取开集 $U\supseteq A$ 使 $m(U)<m^*(A)+\varepsilon$，只选闭包包含于 $U$ 且直径小于 $\delta$ 的开球。由定理选出不交球覆盖到仅余一个外测度零集，总量不超过 $m(U)$。

余下零集可用边长小于 $\delta/(2\sqrt d)$ 的立方体覆盖，总体积小于 $\varepsilon$。必要时先将原覆盖立方体细分，体积和不变。每个边长 $\ell$ 的立方体用同心半径 $\sqrt d\,\ell$ 的开球外包，新增总体积至多 $v_d d^{d/2}\varepsilon$。令 $\varepsilon\downarrow0$ 即得。旋转保持球和半径，故此式还直接推出 Lebesgue 外测度的旋转不变性。

---
[[22 三倍球覆盖引理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[24 Besicovitch 覆盖定理|下一页]]
