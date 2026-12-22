---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 266
---

## theorem

设 $f$ 连续，存在 $a,b,C>0$ 满足

$$
|f(x)|\le Ce^{-a x^2},\qquad
|\widehat f(\xi)|\le Ce^{-b\xi^2}.
$$

用 $e^{-ix\xi}$ 的角频率约定，则 $ab=1/4$ 时 $f$ 为 $e^{-ax^2}$ 的常数倍，$ab>1/4$ 时 $f\equiv0$。若只假设可测，结论对几乎处处的代表成立。

## 直观理解

高斯变换中两个指数系数的乘积正好是 $1/4$。若允许任意函数，能否使两端都衰减得更快？关键问题集中在临界情形。恰好二次的增长与象限角宽相配，普通的象限最大模论证在这里失去效力。

## 证明

**Step 1**　写 $b_0=1/(4a)$。由[[05 含参积分的全纯性与紧集一致控制|含参积分的全纯性]]及高斯配方，$H(z)=\widehat f(z)$ 整，而且

$$
|H(x+iy)|\le C\int_{\mathbb R} e^{-at^2+yt}dt=C\sqrt{\pi/a}\,e^{b_0 y^2}.
$$

设 $b\ge b_0$，令 $G(z)=e^{b_0z^2}H(z)$，则

$$
|G(x)|\le C,\qquad |G(x+iy)|\le C_1e^{b_0x^2}
$$

可取 $C_1\ge C$。

**Step 2**　在第一象限令 $G_\epsilon=Ge^{i\epsilon z^2}$，$\epsilon>0$。有

$$
|G_\epsilon|\le C_1 e^{b_0x^2-2\epsilon xy}\le C_1
\quad\text{当 } y\ge b_0x/(2\epsilon).
$$

记余下的扇形为 $S$，其开角为 $\omega_\epsilon=\arctan(b_0/(2\epsilon))<\pi/2$。实轴上用第一步，另一条边上用上式，故

$$
|G_\epsilon|_{\partial S}\le C_1,\quad
|G_\epsilon(z)|\le C_1 e^{b_0|z|^2},\quad
2<\frac{\pi}{\omega_\epsilon}.
$$

由[[13 扇形域的 Phragmén–Lindelöf 原理与三线引理|严格小于临界阶的扇形估计]]，整个第一象限均有 $|G_\epsilon|\le C_1$。

> [!note]- Remark
> 若直接取直角，临界阶恰好是 $2$。例如 $|e^{-iz^2}|=e^{2xy}$，在两轴上恒为 $1$，在 $z=r e^{i\pi/4}$ 上却等于 $e^{r^2}$。这个例子也说明第一步的估计强在哪里。固定 $x>0$ 让 $y\to\infty$，$e^{2xy}$ 不可能始终小于 $C_1e^{b_0x^2}$。

**Step 3**　令 $\epsilon\downarrow0$。第三象限同用 $+i\epsilon z^2$，第二、四象限改用 $-i\epsilon z^2$，以上推导中将 $x,y$ 换成 $|x|,|y|$。因此 $|G|\le C_1$ 于全平面。由[[38 Liouville 定理|Liouville 定理]]及[[01 Fourier 变换的频率约定与高斯积分的平移|高斯变换]]，

$$
G\equiv c,\quad \widehat f(\xi)=c e^{-b_0\xi^2}
\quad\Longrightarrow\quad f(x)=c\sqrt{a/\pi}\,e^{-a x^2}.
$$

最后用[[02 水平带上的全纯延拓、Fourier 衰减与反演|Fourier 变换唯一性]]。若 $b>b_0$ 则 $|c|\le C e^{-(b-b_0)\xi^2}\to0$。可测情形用[[44 高斯核逼近与 Fourier 反演定理|几乎处处的反演]]。

## 证明的直观思路

两轴上的界不足以控制整个象限。高斯配方却多留下了一个条件，增长上界只依赖横坐标。于是微小的因子 $e^{i\epsilon z^2}$ 已足以控制竖轴旁的一小块。余下的角再接近直角，也已经严格小于直角。常数不依赖 $\epsilon$，最后才能让这块区域重新缩到零。

## 复盘

若采用普通频率的界 $e^{-\pi Ax^2},e^{-\pi B\nu^2}$，则 $a=\pi A,\ b=B/(4\pi)$，临界条件变成 $AB=1$。当 $ab<1/4$，每个 $a\le d\le1/(4b)$ 的 $e^{-dx^2}$ 都满足给定的两个上界，唯一性确实消失。

## 其它视角

### 偶函数的降阶
若 $f$ 偶，则 $H$ 偶，故 $H(z)=h(z^2)$，$h$ 由偶次 Taylor 系数构成整函数。对 $w=re^{i\theta}$，

$$
|h(w)|\le C_1 e^{b_0r\sin^2(\theta/2)},\qquad |h(x)|\le C_1e^{-b_0 x}\quad(x\in\mathbb R).
$$

后式在负轴用 $z=i\sqrt{-x}$ 得到。固定 $0<\phi<\pi$，令 $\gamma=b_0(1+i\cot(\phi/2))$。在 $\theta=\phi$ 时 $\Re(\gamma w)=-b_0r$，在 $\theta=0$ 用正实轴衰减。于是 $e^{\gamma w}h(w)$ 在两边均有界于 $C_1$。由增长阶一小于 $\pi/\phi$，内域有同一界。令 $\phi\uparrow\pi$，再对下半平面取共轭系数，得 $e^{b_0w}h(w)$ 整且有界。若 $f$ 奇，则 $H(z)/z$ 为偶整函数，盘外保留同样的估计，盘内增大常数即可。于是 $H(z)=cz e^{-b_0z^2}$，实轴上的原界迫使 $c=0$。一般函数分成奇、偶两部分，两种界分别仍成立。

---
[[09 二次指数增长与高斯型 Fourier 衰减|上一页]]　·　[[复分析导读|复分析目录]]　·　[[11 端点幂函数的 Laplace 积分与光滑截断|下一页]]
