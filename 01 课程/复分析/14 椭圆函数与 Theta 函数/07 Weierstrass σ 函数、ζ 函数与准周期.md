---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 300
---

## definition

设 $\Lambda=\mathbb Z+\tau\mathbb Z$，$\Im\tau>0$。记

$$
\begin{aligned}
\sigma_\Lambda(z)&=z\prod_{\omega\ne0}\left(1-\frac z\omega\right)
  \exp\left(\frac z\omega+\frac{z^2}{2\omega^2}\right),\\
Z(z)&=\frac{\sigma_\Lambda'(z)}{\sigma_\Lambda(z)} .
\end{aligned}
$$

乘积遍历非零格点。$\sigma_\Lambda$ 为二阶奇整函数，单零点恰在格点。$Z$ 为 Weierstrass ζ 函数，满足

$$
Z'=-\wp,\qquad Z(z+v)-Z(z)=\eta_v\quad(v\in\Lambda),\qquad
\tau\eta_1-\eta_\tau=2\pi i .
$$

这里 $\eta_v$ 为常数。

## 证明

**Step 1**　由[[03 平面格点的计数与临界倒幂和|格点计数]]与[[08 Weierstrass 因子分解与指定零点的整函数|规范乘积判据]]，乘积局部一致收敛，零点恰如所述。按 $\omega,-\omega$ 配对得奇性。当 $|z|\le R,\ R\ge2$，对 $E_2(w)=(1-w)e^{w+w^2/2}$，

$$
\log|E_2(w)|\le
\begin{cases}
2|w|^3,& |w|<1/2,\\
C|w|^2,& |w|\ge1/2 .
\end{cases}
$$

第二行用 $\log(1+|w|)\le |w|$。于是

$$
\log|\sigma_\Lambda(z)|\le\log R+
CR^2\sum_{0<|\omega|\le2R}|\omega|^{-2}
+2R^3\sum_{|\omega|>2R}|\omega|^{-3}=O_\Lambda(R^2\log R)
$$

（按上界理解）。末尾的倒立方和按倍增圆环估计为 $O_\Lambda(1/R)$。由[[04 整函数的增长阶、Taylor 系数与零点密度|零点密度的下界判别]]知阶为二。

**Step 2**　在避开格点的紧集上由[[05 全纯函数的无穷乘积与对数导数|对数导数公式]]，

$$
Z(z)=\frac1z+\sum_{\omega\ne0}
\left(\frac1{z-\omega}+\frac1\omega+\frac z{\omega^2}\right),\qquad Z'=-\wp .
$$

括号内等于 $z^2/(\omega^2(z-\omega))$，故正规收敛。因[[04 Weierstrass ℘ 函数、半周期与分歧值|℘ 的双周期性]]，$Z(z+v)-Z(z)$ 的导数恒为零。

**Step 3**　取边界避开格点的正向周期平行四边形 $P$，内有一个留数为一的单极点。两对对边相减，

$$
2\pi i=\oint_{\partial P} Z\,dz=\tau\eta_1-\eta_\tau .
$$

## 证明的直观思路

希望在每个格点只放一个简单零点，若函数双周期，基本区域内零点与极点必须等数，整函数根本做不到。先允许 $\sigma_\Lambda$ 平移时乘上指数，再取一次对数导数，偏差降为常数。再求一次导数，周期性才完全恢复。

## 复盘

对基本周期 $v=1,\tau$，函数 $\sigma_\Lambda(z+v)e^{-\eta_v z}/\sigma_\Lambda(z)$ 补去格点后无零点，对数导数为零。取 $z=-v/2$ 并用奇性，

$$
\sigma_\Lambda(z+v)=-e^{\eta_v(z+v/2)}\sigma_\Lambda(z).
$$

因此 $\eta_v=-\int_h^{h+v}\wp(z)dz$（路径避开格点），[[09 权二 Eisenstein 级数与求和次序|两种权二格点和之差]]可以直接从准周期求出。

## 应用和例子

设 $a_1,\ldots,a_d$ 和 $b_1,\ldots,b_d$ 模格互不交，重数可重复。若 $\sum(a_j-b_j)\in\Lambda$，改变一个代表使该和恰为零。则

$$
f(z)=\prod_{j=1}^d\frac{\sigma_\Lambda(z-a_j)}{\sigma_\Lambda(z-b_j)}
$$

在平移 $1,\tau$ 时指数相消，恰有这两组零点和极点。[[01 周期格、基本平行四边形与椭圆函数的阶|位置和同余的必要条件]]因而也充分。

---
[[06 椭圆积分的反演与矩形到半平面的共形映射|上一页]]　·　[[复分析导读|复分析目录]]　·　[[08 Eisenstein 级数、格基变换与椭圆函数的微分方程|下一页]]
