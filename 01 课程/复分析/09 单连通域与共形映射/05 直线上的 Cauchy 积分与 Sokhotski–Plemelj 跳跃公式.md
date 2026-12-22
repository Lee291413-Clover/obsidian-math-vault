---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 214
---

## theorem

设 $h:\mathbb R\to\mathbb C$ 连续，支集包含于 $[-M,M]$。对 $z\notin[-M,M]$ 令

$$
g(z)=\frac1{2\pi i}\int_{\mathbb R}\frac{h(t)}{t-z}\,dt .
$$

则 $g$ 全纯且在无穷远趋零，$g(x+iy)-g(x-iy)$ 在 $y\downarrow0$ 时一致趋于 $h(x)$。
若另有 $|h(t)-h(x)|\le C|t-x|^\alpha$，$0<\alpha\le1$，则上下边值分别一致存在，

$$
g_\pm(x)=\frac1{2\pi i}\operatorname{pv}\!\int_{\mathbb R}\frac{h(t)}{t-x}\,dt\ \pm\frac12h(x).
$$

所给的跳跃量、连续边值的一致趋近及无穷远归零条件唯一确定 $g$。

## 直观理解

在 $x$ 上下各取一个点。两个积分都含有越来越尖的奇性，但作差时奇函数部分正好消掉，只剩面积为一的正核。若想分别求两个极限，就必须弄清剩余的奇函数能否靠对称抵消。

## 证明

**Step 1**　由[[05 含参积分的全纯性与紧集一致控制|含参积分的全纯性]]，在割线外的每个紧集上分母一致远离零。$|z|>M$ 时

$$
|g(z)|\le\frac{\|h\|_1}{2\pi(|z|-M)}\to0.
$$

由[[04 上半平面与水平带的 Poisson 核|半平面 Poisson 核]]，

$$
g(x+iy)-g(x-iy)=\int_{\mathbb R}P_y(u)h(x+u)\,du,\qquad
P_y(u)=\frac{y}{\pi(u^2+y^2)} .
$$

因 $\int P_y=1$，两边之差与 $h(x)$ 的误差至多 $\omega_h(\delta)+4\|h\|_\infty y/(\pi\delta)$，依次令 $y,\delta\downarrow0$。

**Step 2**　两边之和为 $(\pi i)^{-1}J_y(x)$，其中

$$
J_y=\int_{\mathbb R}h(x+u)\frac{u}{u^2+y^2}du.
$$

在 $|u|<\delta$ 的对称区间内减去 $h(x)$ 不改变积分。由 Hölder 条件，$J_y$ 与 $J_0=\operatorname{pv}\int h(x+u)\,du/u$ 的该部分各至多 $2C\delta^\alpha/\alpha$，后者减常数后绝对收敛。在其余部分，

$$
\int_{|u|\ge\delta}|h(x+u)|\left|\frac u{u^2+y^2}-\frac1u\right|du
\le \|h\|_1\,y^2/\delta^3.
$$

故 $\sup_x|J_y-J_0|\to0$。将和与差分别除以二即得。

> [!note]- Remark
> 若只知 $[-M,M]$ 上的 Hölder 界，连续且支集包含于该区间意味着 $h(\pm M)=0$，向外补零后仍满足同一个 Hölder 界。若端点不为零，补零会产生跳跃，不能直接使用这里的一致结论。

**Step 3**　若 $G$ 也满足条件，则 $G-g$ 的上下极限相同。由一致收敛，公共边值连续，且对 $x'\to x,\ y\downarrow0$ 仍有 $G(x'\pm iy)-g(x'\pm iy)$ 趋于该值。由[[06 Schwarz 反射原理与全纯函数的拼接|连续拼接原理]]，差延拓为整函数。因在无穷远趋零，由[[38 Liouville 定理|Liouville 定理]]恒为零。

## 证明的直观思路

令 $y=0$ 再积分会出现不可积的 $1/u$。先分离左右对称的部分，使奇核只乘上 $h(x+u)-h(x)$。此时需要的可积性变成 $\int_0^\delta u^{\alpha-1}du<\infty$，也就解释了连续性为何足以处理差，而求和时需额外的局部控制。

## 复盘

令 $h(t)=\max(1-|t|,0)$。在 $x=0$，主值由奇对称为零，故 $g_+(0)=1/2,\ g_-(0)=-1/2$。若将分母换成 $z-t$，两项同时变号。这里的上减下次序和 $1/(2\pi i)$ 必须一起核对。

## 应用和例子

若一个指数型整函数在实轴上衰减足够快，[[07 指数型整函数的 Borel 变换与频谱跳跃|Borel 变换]]可以沿频带以外的区域延拓。乘以 $i$ 后的上下边值之差恰是原函数的角频率谱。

---
[[04 上半平面与水平带的 Poisson 核|上一页]]　·　[[复分析导读|复分析目录]]　·　[[06 正调和函数的 Harnack 不等式与 Liouville 定理|下一页]]
