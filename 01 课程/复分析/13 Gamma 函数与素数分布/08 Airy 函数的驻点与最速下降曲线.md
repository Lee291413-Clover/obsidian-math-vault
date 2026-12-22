---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 276
---

## proposition

对 $s\in\mathbb R$ 令

$$
\operatorname{Ai}(s)=\frac1{2\pi}\int_{\mathbb R} e^{i(x^3/3+sx)}dx.
$$

它延拓为整函数，满足 $\operatorname{Ai}''(s)=s\operatorname{Ai}(s)$。当 $u\to+\infty$，

$$
\begin{aligned}
\operatorname{Ai}(-u)&=\frac{u^{-1/4}}{\sqrt\pi}
\left(\cos\left(\tfrac23 u^{3/2}-\tfrac\pi4\right)+O(u^{-3/4})\right),\\
\operatorname{Ai}(u)&=\frac{u^{-1/4}}{2\sqrt\pi}e^{-2u^{3/2}/3}
\left(1+O(u^{-3/2})\right).
\end{aligned}
$$

## 直观理解

相位的导数是 $x^2+s$。从负半轴走向零时，两个实驻点逐渐合拢，过零后分别移向上、下半平面。前者有两列振荡波叠加，后者要看实积分路能变形成经过哪个驻点的衰减路径。这也是方程 $y''=sy$ 在转折点两侧表现不同的原因。

## 证明

**Step 1**　记 $P_s(z)=z^3/3+sz$。对实 $s$，取 $R^2>2|s|+1$，

$$
\left|\int_R^\infty e^{iP_s(x)}dx\right|
\le\frac1{R^2+s}+\int_R^\infty\frac{2x}{(x^2+s)^2}dx=O(R^{-2}).
$$

负端同理。上移 $\delta>0$，竖边模至多
$\int_0^\delta e^{-y(R^2+s-\delta^2/3)}dy=O_\delta(R^{-2})$。

![[07 数学插图/复分析专题/Airy 积分的水平移线与有限矩形.png|600]]

故由[[20 星形域上的 Cauchy 积分定理|Cauchy 积分定理]]和[[05 含参积分的全纯性与紧集一致控制|积分的全纯性]]，

$$
\operatorname{Ai}(s)=\frac1{2\pi}\int_{\mathbb R+i\delta}e^{iP_s(z)}dz,\qquad
|e^{iP_s(x+i\delta)}|\le C_{\delta,K}e^{-\delta x^2/2}\quad(s\in K\Subset\mathbb C).
$$

可逐次求导，且 $2\pi(\operatorname{Ai}''-s\operatorname{Ai})=i\int d(e^{iP_s})=0$。

**Step 2**　令 $x=\sqrt u\,v,\ t=u^{3/2},\ \phi(v)=v^3/3-v$。则

$$
\phi'(\pm1)=0,\quad \phi(\pm1)=\mp2/3,\quad\phi''(\pm1)=\pm2.
$$

在 $[-2,2]$ 用[[12 复参数 Laplace 方法与一维驻相法|一维驻相法]]。两条尾部由 $1/\phi'\to0,\ (1/\phi')'\in L^1$ 分部积分，均为 $O(t^{-1})$。于是

$$
\operatorname{Ai}(-u)=\frac{\sqrt u}{2\pi}
\left(\sqrt{\frac\pi t}
\big(e^{-2it/3+i\pi/4}+e^{2it/3-i\pi/4}\big)+O(t^{-1})\right).
$$

**Step 3**　对正实参数，同一缩放得到 $\sqrt u(2\pi)^{-1}\int_{\mathbb R}e^{-tF(x)}dx$，其中 $F(z)=-i(z^3/3+z)$。写 $z=x+iy$，

$$
\Re F=y(1+x^2-y^2/3),\qquad
\Im F=x(y^2-1-x^2/3).
$$

在 $\Im F=0$ 中取 $y=h(x)=\sqrt{1+x^2/3}$。当 $x=\pm R,\ 0\le y\le h(R)$，

$$
\Re F\ge y(2/3+8R^2/9),\qquad
\int_0^{h(R)}|e^{-tF(\pm R+iy)}|dy\le\frac1{t(2/3+8R^2/9)}.
$$

故可将积分路改成图中的上支。

![[07 数学插图/复分析专题/经过虚单位的 Airy 最速下降曲线.png|600]]

> [!note]- Remark
> 按 $r>0$ 计，左右渐近射线的辐角依次为 $5\pi/6,\ \pi/6$。图左的角标与右边重复。另一条等相位线是虚轴，在 $i$ 附近沿它移动，$\Re F$ 减小，积分核的模反而变大。

**Step 4**　沿上支 $dz=(1+ih'(x))dx$，奇函数项积分为零。令

$$
H(x)=F(x+ih(x))=(2/3+8x^2/9)h(x)
=2/3+x^2+O(x^4),\qquad H(x)\ge2/3+8x^2/9.
$$

对 $|x|\le1$ 用中值定理，外部用高斯尾界，

$$
\begin{aligned}
\left|\int_{\mathbb R}e^{-t(H-2/3)}dx-\sqrt{\pi/t}\right|
&\le Ct\int_{-1}^1 x^4e^{-8tx^2/9}dx
+2\int_{|x|>1}e^{-8tx^2/9}dx\\
&=O(t^{-3/2}).
\end{aligned}
$$

乘回 $\sqrt u\,e^{-2t/3}/(2\pi)$ 即得。

## 证明的直观思路

正半轴上相位导数处处非零，反复分部积分只能说明积分比某些幂次还小，始终看不出指数里那个 $2/3$。进入复平面后，驻点仍在。沿穿过 $i$ 的等相位曲线，振荡消失，指数的最低值正是 $F(i)=2/3$。这条路可用，还因为两端与实轴之间的竖边积分趋于零。

## 复盘

负半轴的两项偶尔会几乎完全抵消。此时误差仍有绝对上界，却不能除以主项写成一致的相对误差。正半轴只有一个高斯峰，峰值与峰宽分别决定指数和幂次。[[鞍点附近的最速下降法|最速下降法]]说明等相位曲线在非退化驻点为什么会有两条可选的切线。

## 应用和例子

将一维定态方程 $-\hbar^2\psi''/(2m)+(V_0+Fx)\psi=E\psi$ 中的 $F$ 取正，令 $x_0=(E-V_0)/F$，$\ell=(\hbar^2/(2mF))^{1/3}$。则 $s=(x-x_0)/\ell$ 将方程化为 $d^2\psi/ds^2=s\psi$。趋向 $+\infty$ 时衰减的这支解，越过 $x_0$ 后有相位差 $\pi/4$。

---
[[07 Bessel 函数的端点贡献与振荡渐近|上一页]]　·　[[复分析导读|复分析目录]]　·　[[09 Airy 函数的幂级数、Bessel 表示与增长阶|下一页]]
