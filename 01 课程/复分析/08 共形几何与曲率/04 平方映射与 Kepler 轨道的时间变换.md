---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 196
---

## proposition

单位质量的粒子满足 $\ddot z=-kz$，令 $E=(|\dot z|^2+k|z|^2)/2$。在避开原点的时间区间上作变换

$$
w=z^2,\qquad d\tau=|z|^2\,dt.
$$

则

$$
\frac{d^2w}{d\tau^2}=-4E\frac{w}{|w|^3}.
$$

特别地，吸引的各向同性谐振子的非退化椭圆轨道，变为以原点为一个焦点的平方反比吸引轨道。

## 直观理解

![[07 数学插图/复分析专题/正反圆周运动合成中心椭圆.png|600]]

取 $k=1$，解为 $z=pe^{it}+qe^{-it}$。通过转动坐标、平移时间原点和选择行进方向，非退化情形可取 $p>q\ge0$。于是 $z=(p+q)\cos t+i(p-q)\sin t$，两个焦点为 $\pm2\sqrt{pq}$。

![[07 数学插图/复分析专题/平方映射将椭圆中心变为焦点.png|600]]

$$
w=p^2e^{2it}+q^2e^{-2it}+2pq.
$$

前两项形成的椭圆焦点为 $\pm2pq$，平移后一个焦点恰为 $0$。原轨道走一圈，像轨道已经走了两圈。

## 证明

**Step 1**　设 $k\in\mathbb R$，令 $h=\Im(\bar z\dot z)$。由运动方程，

$$
\begin{aligned}
\dot E&=\Re\big(\overline{\dot z}(\ddot z+kz)\big)=0,\\
\dot h&=\Im\big(|\dot z|^2+\bar z\ddot z\big)=0.
\end{aligned}
$$

写 $z=re^{i\theta}$，则 $h=r^2\dot\theta$。由[[02 复数乘法、内积与有向面积|有向面积公式]]，面积速度为 $h/2$。

> [!note]- Remark
> 对空间有心力也有 $(\mathbf r\times\dot{\mathbf r})'=\mathbf r\times\ddot{\mathbf r}=0$。当角动量非零时，轨道位于垂直于它的固定平面。在平面极坐标中，切向加速度为 $2\dot r\dot\theta+r\ddot\theta=(r^2\dot\theta)'/r$，它为零恰好等价于面积定律。

**Step 2**　$w=z^2$ 且 $z\ne0$。取 $d\tau/dt=|z|^2$，则

$$
\Im(\bar w\dot w)=2|z|^2 h,\qquad
\Im(\bar w w_\tau)=2h,\qquad
w_\tau=\frac{2\dot z}{\bar z}.
$$

**Step 3**　再用 $d/d\tau=|z|^{-2}d/dt$，

$$
\begin{aligned}
w_{\tau\tau}
&=\frac{2}{|z|^2}\frac{\ddot z\bar z-|\dot z|^2}{\bar z^2}
=-\frac{4E}{|z|^2\bar z^2}
=-4E\frac{z^2}{|z|^6}
=-4E\frac w{|w|^3}.
\end{aligned}
$$

## 证明的直观思路

形状是一条椭圆，尚不足以确定力的大小。只改位置、不改时间，半径向量扫面积的速度一般不再恒定，甚至不能保证加速度指向焦点。先让新运动也满足面积定律，时间的改法就只差一个常数。

## 复盘

$k<0$ 时由实指数解叠加，非退化轨道为中心双曲线，像仍满足同一公式。$E>0$ 时为吸引，$E<0$ 时为排斥，$E=0$ 时像作匀速直线运动。时间换元在碰撞点退化，不能直接跨过。

## 补充

![[07 数学插图/复分析专题/中心力的切向分量和法向分量.png|600]]

若法线与向心方向夹角为 $\gamma$，$h\ne0$，取引力和曲率大小，有 $F\cos\gamma=\kappa v^2,\ |h|=rv\cos\gamma$。所以

$$
F=\frac{h^2\kappa}{r^2\cos^3\gamma}.
$$

平方映射在 $z\ne0$ 保持径向与切向之间的夹角。取逆时针绕行的吸引椭圆，由[[01 共形映射下的有向曲率|曲率变换公式]]有 $\widetilde\kappa=(\kappa+\cos\gamma/r)/(2r)$。代入 $\widetilde h=2h$ 得 $\widetilde F=2(v^2+rF)/r^4=4E/|w|^2$，和直接求导一致。

## 推广

### 幂律中心力的对偶
设 $\ddot z=-k r^{A-1}z$，$A\ne-1,-3$，$m=(A+3)/2$。沿轨道连续选定 $w=z^m$，令 $d\tau=r^{2m-2}dt$，则

$$
\begin{aligned}
w_\tau&=m\dot z/\bar z^{m-1},\\
w_{\tau\tau}&=-\frac{m[k r^{A+1}+(m-1)|\dot z|^2]}{r^{2m-2}\bar z^m}
=-2m(m-1)E\frac{w}{r^{4m-2}},
\end{aligned}
$$

其中 $E=|\dot z|^2/2+kr^{A+1}/(A+1)$，且 $\bar z^m=\overline{z^m}$。因此像力大小的指数 $\widetilde A=-3+2/m$，即

$$
(A+3)(\widetilde A+3)=4.
$$

$-3<A<-1$ 时 $m(m-1)<0$，能量正负与吸引、排斥的对应颠倒。$A=-1$ 时势能为对数，$A=-3$ 时 $m=0$，这两种情况不能照搬该推导。

## 高阶/现代视角

两种运动的守恒量也会互换。像轨道的 Kepler 势能为 $-4E/|w|$，故

$$
E_{\rm K}=\tfrac12|w_\tau|^2-\frac{4E}{|w|}
=\frac{2|\dot z|^2-4E}{|z|^2}=-2k .
$$

原能量决定像问题的力常数，原力常数决定像问题的能量。若把原时间原封不动地沿用到像轨道，这个对应关系一般不成立。

---
[[03 实解析弧的 Schwarz 函数与反射|上一页]]　·　[[复分析导读|复分析目录]]　·　[[05 共形度量、测地线与高斯曲率|下一页]]
