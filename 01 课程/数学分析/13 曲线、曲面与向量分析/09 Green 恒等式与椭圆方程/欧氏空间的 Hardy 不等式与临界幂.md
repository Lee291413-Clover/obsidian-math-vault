---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
知识大类: "曲线、曲面与向量分析"
大类序号: 13
专题: "Green 恒等式与椭圆方程"
专题序号: 9
专题内顺序: 5
专题内总数: 7
顺序: 602
---

## theorem

设 $n\ge3$。若实函数 $u\in H^1(\mathbb R^n)$，则
$$
\int_{\mathbb R^n}\frac{|u(x)|^2}{\|x\|^2}\,dx
\le \frac4{(n-2)^2}\int_{\mathbb R^n}\|\nabla u\|^2\,dx.
$$
常数最佳，只有零函数取等。这里 $H^1$ 指 $u\in L^2$ 且每个一阶弱偏导 $g_j$ 均属于 $L^2$，即对一切 $\phi\in C_c^\infty$，$\int u\,\partial_j\phi=-\int g_j\phi$。这与[[变分基本引理与一维弱导数|一维弱导数]]使用同一分部积分约定。

## 证明

**Step 1**　先取 $u\in C_c^\infty$。记 $r=\|x\|,\ \alpha=(n-2)/2$。直接求导得 $\operatorname{div}(x/r^2)=(n-2)/r^2$。在 $r>\varepsilon$ 处对 $u^2x/r^2$ 用[[Gauss 散度定理|散度定理]]，外边界在支集之外，内边界积分的绝对值至多为 $\|u\|_\infty^2|\mathbb S^{n-1}|\varepsilon^{n-2}$。令 $\varepsilon\downarrow0$，得
$$
2\int u\frac{x}{r^2}\cdot\nabla u=-(n-2)\int\frac{u^2}{r^2}.
$$
两边均可积。将它代入平方展开，
$$
\int\left\|\nabla u+\alpha\frac{x}{r^2}u\right\|^2
=\int\|\nabla u\|^2-\alpha^2\int\frac{u^2}{r^2}.
$$

**Step 2**　对 $u\in H^1$，取[[欧氏开集上的光滑单位分解|光滑截断]] $\chi$，在单位球内为一，在半径二的球外为零。令 $\chi_R(x)=\chi(x/R)$，$v_R=\chi_Ru$。以 $\chi_R\phi$ 检验弱导数，得
$$
\nabla v_R=\chi_R\nabla u+u\nabla\chi_R,\qquad
\|u\nabla\chi_R\|_2\le R^{-1}\|\nabla\chi\|_\infty\|u\|_2 .
$$
由控制收敛，$v_R\to u$ 于 $H^1$。取光滑紧支的单位质量磨光核 $\eta_\delta$，以 $\eta_\delta(x-\cdot)$ 检验得
$$
\nabla(\eta_\delta*v_R)=\eta_\delta*\nabla v_R .
$$
由[[23 近似恒等与卷积的 Lp 收敛|近似恒等的平方平均收敛]]，取 $\delta_k>0$ 使 $u_k=\eta_{\delta_k}*v_k$ 满足
$$
u_k\in C_c^\infty,\qquad
\|u_k-u\|_{H^1}\le 1/k+\|v_k-u\|_{H^1}\to0 .
$$
第一步用于 $u_k-u_j$，得
$$
\begin{aligned}
\alpha\|(u_k-u_j)/r\|_2&\le\|\nabla u_k-\nabla u_j\|_2\to0,\\
\|(u_k-u)/r\|_{L^2(r>\varepsilon)}&\le\varepsilon^{-1}\|u_k-u\|_2\to0.
\end{aligned}
$$
故 $u_k/r$ 在 $L^2$ 中有极限，取 $\varepsilon=1,1/2,\ldots$ 知极限为 $u/r$。平方恒等式逐项取极限即可。

> [!note]- Remark　为什么要用两条估计？
> 在每个固定的 $r>\varepsilon$ 上，乘 $1/r$ 是有界操作。单靠第二条，界会在 $\varepsilon\downarrow0$ 时失效。第一条先保证全空间里有极限，第二条只用来辨认它。

**Step 3**　若取等，在 $\mathbb R^n\setminus\{0\}$ 上以 $r^\alpha\phi$ 检验弱导数，则
$$
\nabla(r^\alpha u)=r^\alpha\left(\nabla u+\alpha xu/r^2\right)=0.
$$
在闭包避开原点的小球内磨光，所得函数在稍小的球上梯度为零。常数函数构成闭子空间，取局部 $L^2$ 极限，再用相交小球和连通性，得 $u=Cr^{-\alpha}$ 几乎处处成立。由于
$$
\int_{B_1}\frac{u^2}{r^2}\,dx
=C^2|\mathbb S^{n-1}|\int_0^1 r^{n-3-2\alpha}\,dr
\quad(C\ne0),\qquad n-3-2\alpha=-1,
$$
而左端有限，只能有 $C=0$。

**Step 4**　取 $0\ne v\in C_c^\infty(0,1)$，令 $s=-\ln r/m$，$u_m=r^{-\alpha}v(s)$，在 $e^{-m}<r<1$ 之外补零。则
$$
\partial_r u_m+\frac{\alpha}{r}u_m
=-\frac1m r^{-\alpha-1}v'(s).
$$
由[[34 径向积分公式|径向积分]]及 $dr/r=-m\,ds$，记 $\sigma=|\mathbb S^{n-1}|$，
$$
\begin{aligned}
\int u_m^2/r^2&=\sigma m\int_0^1v(s)^2\,ds,\\
\int\left\|\nabla u_m+\alpha x u_m/r^2\right\|^2
&=\frac{\sigma}{m}\int_0^1|v'(s)|^2\,ds .
\end{aligned}
$$
代入第一步，
$$
\frac{\int\|\nabla u_m\|^2}{\int u_m^2/r^2}
=\alpha^2+\frac{\int_0^1|v'|^2}{m^2\int_0^1 v^2}
\longrightarrow\alpha^2 .
$$
故常数 $1/\alpha^2$ 不能减小。

## 证明的直观思路

直接试幂函数会发现，最像等号的那一个恰好对数发散。平方恒等式说明，损失全来自截断函数的导数。普通半径上只把截断往原点移动，导数也随之放大。改在对数半径上拉长过渡区，主项随长度增长，损失反而按长度的倒数衰减。

## 复盘

$n>2$ 让挖去的小球通量消失，也使平方配平的系数不为零。二维时取在原点附近恒为一的光滑紧支函数，左边已经无穷大。临界幂与最佳常数的关系还可对照[[Hardy 平均算子的积分不等式与最佳常数|一维平均算子的 Hardy 不等式]]。

## 补充

### 二维圆盘上的对数修正

设 $u\in C_c^\infty(B_R(0))$，$n=2$，$r=\|x\|$。原来的 $r^{-2}$ 在原点不可积，加上对数后有
$$
\frac14\int_{B_R}\frac{|u|^2}{r^2\ln^2(R/r)}\,dx
\le\int_{B_R}\|\nabla u\|^2\,dx.
$$
固定方向 $\omega$，置 $t=\ln(R/r)$，$v(t)=u(Re^{-t}\omega)$。此时
$$
\int_0^R\frac{|u(r\omega)|^2}{r\ln^2(R/r)}\,dr
=\int_0^\infty\frac{|v|^2}{t^2}\,dt,\qquad
\int_0^R|\partial_r u|^2r\,dr=\int_0^\infty|v'|^2\,dt .
$$
$v$ 在零附近消失，在无穷远有界。用 $(1/t)'=-1/t^2$ 分部积分，端点项都为零，因而
$$
\int_0^\infty |v|^2/t^2\,dt
=2\operatorname{Re}\int_0^\infty \bar vv'/t\,dt
\le2\|v/t\|_2\|v'\|_2 .
$$
对方向积分并加上非负的角向能量即得结论。

要检验常数，取径向函数，令 $v(t)=\sqrt{t}\,\chi((\ln t)/L)$，其中 $0\ne\chi\in C_c^\infty(\mathbb R)$，$L>0$。它在 $t$ 的两端附近都为零，换回半径后就在一个闭圆环上有支集，故所得径向函数符合条件。令 $s=(\ln t)/L$，交叉项积分为零，故
$$
\frac{\int|v'|^2}{\int|v/t|^2}
=\frac14+\frac{\int_{\mathbb R}|\chi'|^2}{L^2\int_{\mathbb R}|\chi|^2}
\longrightarrow\frac14.
$$

## 可提炼出的技术和思想

目标权重是 $r^{-2}$，先求散度与它成正比的向量场，再从平方余项反推出等号方程。若形式解在每个同倍率环带上贡献相同，[[二进环带分解|二进环带]]的层数就相当于对数长度，适合在 $\ln r$ 中作缓慢截断。

把 $w=r^{-\alpha}$ 代进[[正解变换与平方余项恒等式|正解对应的平方恒等式]]。目标权的系数变成 $\alpha(n-2-\alpha)$，在 $\alpha=(n-2)/2$ 达到最大。这一步挑出最强的候选下界。在对数半径上另做截断，才证明这个下界不能再提高。

> [[00 曲线、曲面与向量分析总览|13 · 曲线、曲面与向量分析]]　›　[[00 曲线、曲面与向量分析总览#09 · Green 恒等式与椭圆方程|Green 恒等式与椭圆方程]]　·　专题内顺序 **05 / 07**

---
[[平面紧支函数的一阶 Sobolev 不等式|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[有界平均振荡与对数函数的临界例子|下一页]]
