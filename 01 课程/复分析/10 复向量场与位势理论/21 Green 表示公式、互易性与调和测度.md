---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 245
---

## theorem

设 $D$ 为有界平面域，边界分段光滑。对 $a\in D$ 设有[[20 平面域的 Green 函数与 Riemann 映射|Green 函数]] $G_a(z)=-\log|z-a|+g_a(z)$，在边界为零，$g_a$ 在全域调和。设 $u$ 在 $D$ 内调和，$u$ 及远离 $a$ 的 $G_a$ 都连续可微到边界。则

$$
u(a)=\frac1{2\pi}\int_{\partial D}u(\zeta)Q_a(\zeta)\,ds,\qquad
Q_a=-\partial_nG_a .
$$

$n$ 是光滑边界点的单位外法向，有限个角点不影响积分。若 $b\in D\setminus\{a\}$ 且 $G_b$ 也满足同样条件，则 $G_a(b)=G_b(a)$。权重 $d\omega_a=Q_a\,ds/(2\pi)$ 为概率测度。

## 直观理解

![[07 数学插图/复分析专题/共形映射与边界单位长度热流.png|600]]

若能将 $a$ 映到圆心，圆周上一小段弧长对应的概率就是它占整周的比例。变回原域，边界的单位长度权重自然乘上伸缩率。还可以直接从通量守恒得到这个权重，因而即使域有洞，也能作同样的计算。

## 证明

**Step 1**　设 $U$ 是挖去小圆盘后的区域。设 $u,v$ 在 $U$ 内调和，且均属于 $C^1(\overline U)$。则

$$
X=u\nabla v-v\nabla u\in C^1(U)\cap C(\overline U),\qquad
\operatorname{div}X=u\Delta v-v\Delta u=0.
$$

在光滑边界点附近取小矩形，使域内一侧为 $y>\varphi(x)$。取紧支于矩形内的光滑函数 $\eta$，令 $X_h(x,y)=X(x,y+h)$。当 $h>0$ 充分小时，$\eta X_h$ 在矩形外补零后就在 $\overline U$ 的邻域内连续可微。由[[Green 公式|散度形式的 Green 公式]]，

$$
\int_{\partial U}\eta X_h\cdot n\,ds
=\int_U\operatorname{div}(\eta X_h)\,dA
=\int_U\nabla\eta\cdot X_h\,dA .
$$

在 $\operatorname{supp}\eta\cap\overline U$ 上 $X_h\to X$ 一致，故上式对 $X$ 也成立。若 $\eta$ 紧支于域内，可直接取 $h=0$。

**Step 2**　记角点集为 $A$。若无角点，取 $\chi_r\equiv1$，否则取光滑截断函数 $0\le\chi_r\le1$，使

$$
\chi_r(z)=
\begin{cases}
0,&d(z,A)\le r,\\
1,&d(z,A)\ge2r,
\end{cases}
\qquad |\nabla\chi_r|\le C/r.
$$

在 $\operatorname{supp}\chi_r\cap\overline U$ 附近取从属于上述矩形与域内小盘的有限光滑单位分拆 $\{\psi_j\}$。在第一步令 $\eta=\chi_r\psi_j$ 并求和。因角点只有有限个，$\nabla\chi_r$ 的支集面积为 $O(r^2)$，故

$$
\left|\int_{\partial U}\chi_r X\cdot n\,ds\right|
=\left|\int_U\nabla\chi_r\cdot X\,dA\right|
\le \frac Cr\|X\|_\infty\,O(r^2)=O(r).
$$

令 $r\downarrow0$，由有界收敛得 $\int_{\partial U}X\cdot n\,ds=0$。

> [!note]- Remark
> 为什么要平移？$X$ 已经含有一阶导数，边界上未必还能对它求导。先向内平移再乘截断函数，散度里就只剩下 $\nabla\eta\cdot X_h$。取极限时只用到 $X$ 的连续性。

**Step 3**　取 $U=D\setminus\overline{B(a,\epsilon)}$，$v=G_a$。孔边的外法向指向圆心，故

$$
\begin{aligned}
G_a&=-\log\epsilon+O(1),& \partial_n G_a&=1/\epsilon+O(1),\\
u&=u(a)+O(\epsilon),& \partial_n u&=O(1).
\end{aligned}
$$

由 $G_a|_{\partial D}=0$ 和第二步，

$$
\begin{aligned}
0&=\int_{\partial D}u\,\partial_nG_a\,ds
+\int_{\partial B(a,\epsilon)}(u\,\partial_nG_a-G_a\,\partial_nu)\,ds\\
&=\int_{\partial D}u\,\partial_nG_a\,ds+2\pi u(a)+O(\epsilon|\log\epsilon|).
\end{aligned}
$$

令 $\epsilon\downarrow0$ 即得表示公式。

> [!note]- Remark
> 站在挖孔后的区域看，朝孔心走才是向外。因此孔边有 $\partial_n(-\log r)=-\partial_r(-\log r)=1/r$。把这一圈的通量移到等式另一边，外边界的密度便是 $-\partial_nG_a$。

**Step 4**　对 $b\ne a$，取 $u=G_b,\ v=G_a$，同时挖两孔。外边界上两函数都为零，内圈贡献分别趋于 $2\pi G_b(a)$ 和 $-2\pi G_a(b)$，故

$$
0=2\pi(G_b(a)-G_a(b)).
$$

**Step 5**　$G_a$ 在小孔边界为正，外边界为零，由[[12 调和函数的平均值性质与强极值原理|极小值原理]]有 $G_a\ge0$。在光滑边界点 $\zeta$，沿内法向取极限，

$$
Q_a(\zeta)=\lim_{t\downarrow0}\frac{G_a(\zeta-tn)-G_a(\zeta)}t\ge0.
$$

取 $u=1$ 得

$$
\frac1{2\pi}\int_{\partial D}Q_a\,ds=1 .
$$

## 证明的直观思路

只对 $\nabla G_a$ 用散度定理，只能算出流过整条边界的热量。若乘上想求的温度 $u$，散度中又多出 $\nabla u\cdot\nabla G_a$。这个混合项对交换两函数完全对称，所以交换后相减，内部项恰好消失。小圆周上剩下的 $1/\epsilon$ 抵消周长，就能单独取出 $u(a)$。

## 复盘

![[07 数学插图/复分析专题/点热源出发角与边界温度的加权平均.png|600]]

沿着热流线看向边界，出发角宽为 $d\theta$ 的流管在源附近携带通量 $d\theta$。若它抵达光滑边界，出口处同一通量便是 $Q_a\,ds$。因此边界弧的权重是穿过它的通量占总通量 $2\pi$ 的比例。

## 其它视角

### 用圆周上的角度表示调和测度

设 $E$ 为单位圆盘，$D$ 为有界 Jordan 域，$f:D\to E$ **双全纯**，$f(a)=0$，记 $F=f^{-1}$。由 $G_a=-\log|f|$，盘中从圆心向外的半径对应原域的热流线 $F(re^{i\theta})$。由[[11 Jordan 域上共形映射的边界延拓|边界延拓定理]]，$F$ 在闭盘上连续。对 $u\circ F$ 先在 $r<1$ 的圆周取平均，再令 $r\uparrow1$，便得

$$
u(a)=\lim_{r\uparrow1}\frac1{2\pi}\int_0^{2\pi}u(F(re^{i\theta}))\,d\theta
=\frac1{2\pi}\int_0^{2\pi}u(F(e^{i\theta}))\,d\theta.
$$

对调和函数 $u$，这里的边界条件只需连续性。要把角度改写成弧长密度，还需考察边界导数。若 $f$ 在某段光滑边界上正则共形延拓，沿边界取正向。切向和外法向都按同一倍率伸缩，后者映为单位圆的径向，又有 $-\partial_r(-\log r)|_{r=1}=1$，因此在该段上

$$
d\theta=|f'(\zeta)|\,ds=Q_a(\zeta)\,ds.
$$

> [!note]- Remark
> [[32 单叶函数的局部一致极限|单叶性]]只保证在像域上能取逆。例如 $f(z)=z/2$ 在单位盘上单叶，固定圆心且能延至边界，但像盘半径只有 $1/2$。单位圆周上的点都没有盘内或盘边的原像。

![[07 数学插图/复分析专题/圆心平均、圆盘与半平面及一般域的对应.png|600]]

圆盘的弧长权重是[[02 圆盘的 Poisson 积分与 Schwarz 公式|Poisson 核]]，在上半平面由 $Q_a(x)=2\Im a/|x-a|^2$ 得[[04 上半平面与水平带的 Poisson 核|实轴上的核]]。后者也可直接从圆盘变换得到，避免在无界域漏掉无穷远的边界项。对一般域，已知 $G_a$ 就能算出 $\omega_a$。反过来，要求 $G_a$，只须求边值为 $\log|\zeta-a|$ 的调和修正项。

## 应用和例子

### 圆环的两个边界分支

在 $D=\{r<|z|<R\}$ 上，内圈恒温 $1$，外圈恒温 $0$。函数 $\log |z|$ 在圆环上单值调和，因此

$$
u(z)=\frac{\log(R/|z|)}{\log(R/r)},\qquad
\omega_a(\{|z|=r\})=\frac{\log(R/|a|)}{\log(R/r)} .
$$

由极值原理，$u$ 是这组边值的唯一解。内圈的调和测度就是这组边值在 $a$ 处的解值。在满足本页假设的 Green 表示中，外圈积分恰好为零。在 $|a|=\sqrt{rR}$ 上，两圈的权重各为一半。圆环不能双全纯地映满圆盘，按通量计算的调和测度仍然有意义。

---
[[20 平面域的 Green 函数与 Riemann 映射|上一页]]　·　[[复分析导读|复分析目录]]　·　[[01 Runge 有理逼近与多项式逼近定理|下一页]]
