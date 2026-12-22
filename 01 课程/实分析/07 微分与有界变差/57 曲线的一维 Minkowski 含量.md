---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 292
---

## theorem

设 $z:[a,b]\to\mathbb R^d$ 连续，$d\ge2$，$\Gamma=z([a,b])$，$L$ 为参数曲线的长度。记
$$
\Gamma^\delta=\{x:\operatorname{dist}(x,\Gamma)<\delta\},\qquad
Q(\delta)=\frac{m_d(\Gamma^\delta)}{v_{d-1}\delta^{d-1}},
$$
$v_j$ 为 $j$ 维单位球体积。以 $\mathcal M_*(\Gamma),\mathcal M^*(\Gamma)$ 分别记 $Q(\delta)$ 在 $\delta\downarrow0$ 时的下极限、上极限。两者相等且有限时称共同值为一维 Minkowski 含量。

若 $L<\infty$，则 $\mathcal M^*(\Gamma)\le L$。若曲线**准简单**，即删去有限多个参数值后映射为单射，则 $L\le\mathcal M_*(\Gamma)$。故对准简单曲线，有限含量存在当且仅当曲线可求长，此时含量等于长度。

## 直观理解

在平面里，一条短线段的 $\delta$ 邻域由宽 $2\delta$ 的长条和两端的半圆组成。对整条曲线，邻域体积会忽略重复走过的部分。准简单条件容许下图这样的有限次交叉，又排除了沿同一段反复行走。

![[07 数学插图/实分析/有限自交的准简单曲线.png]]

![[07 数学插图/实分析/曲线的开邻域.png]]

## 证明

**Step 1**　记 $c_\delta=v_{d-1}\delta^{d-1}$。经平移、旋转设两端为 $0,\Delta e_1$，$\Delta\ge0$。由介值定理，
$$
0<t<\Delta\Longrightarrow
\exists y_t\in\mathbb R^{d-1},\quad (t,y_t)\in\Gamma,\quad
B_{d-1}(y_t,\delta)\subseteq(\Gamma^\delta)_t.
$$
由[[09 Tonelli 定理|Tonelli 定理]]，
$$
m_d(\Gamma^\delta)\ge\int_0^\Delta m_{d-1}((\Gamma^\delta)_t)\,dt
\ge\Delta c_\delta.
$$

![[07 数学插图/实分析/弦方向投影与邻域截面.png]]

**Step 2**　设曲线准简单。对任一分割 $P$，记折线长为 $L(P)$。添入全部例外参数得 $\{t_j\}$，再由连续性取
$$
[a_j,b_j]\subset(t_{j-1},t_j),\qquad
\sum_j|z(b_j)-z(a_j)|\ge L(P)-\varepsilon.
$$
各 $\Gamma_j=z([a_j,b_j])$ 为两两不交的紧集。对充分小的 $\delta$，
$$
\begin{aligned}
\bigsqcup_j\Gamma_j^\delta&\subseteq\Gamma^\delta,\\
Q(\delta)&\ge\sum_j\frac{m_d(\Gamma_j^\delta)}{c_\delta}
\ge\sum_j|z(b_j)-z(a_j)|\ge L(P)-\varepsilon.
\end{aligned}
$$
故 $\mathcal M_*(\Gamma)\ge\sup_P L(P)=L$。

> [!note]- Remark
> 加入分点后，三角不等式保证折线长只增不减。再把每个小区间的两端略向内移，有限条弦的总损失可小于 $\varepsilon$。此时例外参数已全部避开，若有两条以上子弧，只须取 $2\delta<\min_{i\ne j}\operatorname{dist}(\Gamma_i,\Gamma_j)$。

**Step 3**　对由 $n$ 条线段 $S_j$ 顺次相接的折线 $P$，记接点为 $x_j$。由圆柱及两端半球的体积公式，
$$
\begin{aligned}
m_d(S_j^r)&=c_r\ell(S_j)+v_dr^d,\qquad
B(x_j,r)\subseteq S_j^r\cap S_{j+1}^r,\\
m_d(P^r)&\le\sum_{j=1}^n m_d(S_j^r)-(n-1)v_dr^d
=c_r L(P)+v_dr^d.
\end{aligned}
$$

> [!note]- Remark
> 每接入一条线段，只从它新增的体积中扣掉一个接点球。即使不同接点球彼此重叠，这个估计仍成立，因为每次比较的都是新线段的邻域与此前全部邻域的并。

**Step 4**　设 $L<\infty$。由一致连续性选内接折线 $P$，使各段曲线的直径小于 $\varepsilon$，则
$$
\begin{aligned}
\Gamma^\delta&\subseteq P^{\delta+\varepsilon},\qquad L(P)\le L,\\
m_d(\Gamma^\delta)&\le c_{\delta+\varepsilon}L+v_d(\delta+\varepsilon)^d.
\end{aligned}
$$
固定 $\delta$ 令 $\varepsilon\downarrow0$，得
$$
Q(\delta)\le L+\frac{v_d}{v_{d-1}}\delta
\quad\Longrightarrow\quad\mathcal M^*(\Gamma)\le L.
$$

## 证明的直观思路

求下界时，若把每小段的邻域体积相加，交叉处就会重复计算。先固定有限条弦，把所有接点和交点附近很短的一段剪掉，剩下互不相交的紧弧就有了正距离。求上界时重叠反而有利，每加一段折线都可以扣掉接点球，最后只需多算一次端部体积。

## 复盘

准简单性只用于下界。沿同一线段走一个来回，轨迹含量等于线段长度，参数曲线长度却是它的两倍。上界保持成立，反向估计失效。

## 其它视角

### 用切线逼近平面曲线

取[[56 弧长参数化与几乎处处的单位切向量|弧长参数]] $\gamma:[0,L]\to\mathbb R^2$。固定 $0<\varepsilon<1$。在不可微点补 $\gamma'=0$，在区间外将 $\gamma$ 作常值延拓。函数
$$
u_n(s)=\sup_{0<|h|<1/n}\left|\frac{\gamma(s+h)-\gamma(s)}h-\gamma'(s)\right|
$$
可测，因为可将 $h$ 限于有理数。由几乎处处可导和 Egorov 定理，可取 $m(E)<\varepsilon$ 和 $r_\varepsilon>0$，在 $E^c\cap[0,L]$ 上同时有 $|\gamma'|=1$ 和
$$
|\gamma(s+h)-\gamma(s)-h\gamma'(s)|\le\varepsilon|h|\qquad(0<|h|<r_\varepsilon).
$$

将区间分为长度 $\rho<r_\varepsilon$ 的小段，末段可较短。若一段中有 $s_0\notin E$，以该点切线为横轴，它的 $\delta$ 邻域包含在长 $\rho+2\varepsilon\rho+2\delta$、宽 $2\varepsilon\rho+2\delta$ 的矩形内。

![[07 数学插图/实分析/切线坐标下的局部矩形.png]]

其余各段的邻域包含于半径 $\rho+\delta$ 的圆内，这样的段至多 $\varepsilon/\rho+1$ 个。因此
$$
m_2(\Gamma^\delta)\le
(L/\rho+1)(\rho+2\varepsilon\rho+2\delta)(2\varepsilon\rho+2\delta)
+(\varepsilon/\rho+1)\pi(\rho+\delta)^2.
$$
设 $\rho=\delta/\sqrt\varepsilon$。固定 $\varepsilon$ 先令 $\delta\downarrow0$，得
$$
\mathcal M^*(\Gamma)\le
L(1+2\varepsilon+2\sqrt\varepsilon)(1+\sqrt\varepsilon)
+\frac\pi2\sqrt\varepsilon(1+\sqrt\varepsilon)^2.
$$
再令 $\varepsilon\downarrow0$。尺度的选择同时让直线逼近误差 $\varepsilon\rho/\delta$ 和端部误差 $\delta/\rho$ 都等于 $\sqrt\varepsilon$。

## 可提炼出的技术和思想

[[共同加细法]]在这里用于把有限个例外参数全部变成分点。[[分段估计]]中平衡两项误差的做法则解释了另一证明中为什么分段长度应当大于邻域半径，又不能大到使切线近似失效。

从[[内外平行集与边界层估计]]看，平面曲线若恰为一个开集的边界，可以从两侧分别计算这条宽度为 $2\delta$ 的带状区域。自交或重走时，邻域体积仍只计算并集。

## 应用和例子

若平面曲线满足 $|z(t)-z(u)|\le A|t-u|^\alpha$，$1/2\le\alpha\le1$，$A>0$，则按长度 $(\delta/A)^{1/\alpha}$ 分割参数区间，末段允许缩短。各段像的直径至多 $\delta$，故
$$
m_2(\Gamma^\delta)
\le4\pi\delta^2\big(1+(b-a)(A/\delta)^{1/\alpha}\big)
=O(\delta^{2-1/\alpha}).
$$
$A=0$ 时像是单点。若 $\alpha>1/2$，轨迹的平面面积必为零。临界指数 $1/2$ 时此估计只得到有界性。

---
[[56 弧长参数化与几乎处处的单位切向量|上一页]]　·　[[实分析导读|实分析目录]]　·　[[58 平面等周不等式与边界的 Minkowski 含量|下一页]]
