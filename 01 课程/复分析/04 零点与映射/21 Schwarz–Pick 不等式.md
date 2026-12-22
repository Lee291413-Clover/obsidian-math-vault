---
tags:
- math
- 复分析
- 类型/定理
顺序: 115
来源: 补充推论与讲解
---

## theorem

设 $f:\mathbb D\to\mathbb D$ 全纯。任取 $a,z\in\mathbb D$，则

$$
\begin{aligned}&\left|\frac{f(z)-f(a)}{1-\overline{f(a)}f(z)}\right|\le\left|\frac{z-a}{1-\bar a z}\right|,\\&\quad \qquad \frac{|f'(a)|}{1-|f(a)|^2}\le\frac1{1-|a|^2}.\end{aligned}
$$

## proof

**Step 1**　引入[[19 圆盘内的对合 Möbius 变换|自逆的圆盘自同构]] $\phi_b(z)=\dfrac{b-z}{1-\bar b z}$，构造固定原点的复合映射：

$$
g = \phi_{f(a)}\circ f\circ \phi_a : \mathbb D\to\mathbb D,\qquad g(0)=\phi_{f(a)}\bigl(f(\phi_a(0))\bigr)=\phi_{f(a)}\bigl(f(a)\bigr)=0.
$$

由于 $\phi_a,\phi_{f(a)},f$ 均全纯，$g$ 是 $\mathbb D\to\mathbb D$ 的全纯映射且固定原点。

**Step 2**　对 $g$ 应用[[15 Schwarz 引理|Schwarz 引理]]，即 $|g(w)|\le |w|$。令 $w=\phi_a(z)$，由 $\phi_a$ 自逆有 $\phi_a(w)=z$，代入即得第一式：

$$
\left|\frac{f(z)-f(a)}{1-\overline{f(a)}f(z)}\right| = \bigl|\phi_{f(a)}(f(z))\bigr| = |g(w)| \le |w| = |\phi_a(z)| = \left|\frac{z-a}{1-\bar a z}\right|.
$$

**Step 3**　对 $z\ne a$，将第一式两边同除以 $|z-a|$ 并令 $z\to a$，即得第二式：

$$
\frac{|f'(a)|}{1-|f(a)|^2} = \lim_{z\to a}\left|\frac{f(z)-f(a)}{z-a}\right|\frac{1}{|1-\overline{f(a)}f(z)|} \le \lim_{z\to a}\frac{1}{|1-\bar a z|} = \frac{1}{1-|a|^2}.
$$

## 证明的直观思路

先在定义域一侧将 $0$ 映到 $a$，再在值域一侧将 $f(a)$ 映回 $0$，由此构造出固定原点的复合映射，便可直接套用 Schwarz 引理；最后令 $z\to a$，即得导数估计。

## 复盘

Schwarz 引理以原点为基准。这里两端各换一次坐标，分别校正输入和输出的基点。因而被压缩的是圆盘自同构所保持的量 $\left|(z-a)/(1-\bar a z)\right|$，普通欧氏距离没有这种不变性。

## 补充

### 取等的意义

若第一式在某对 $a\ne z$ 处取等，或第二式在某一点处取等，则由 Schwarz 引理的等号情形知 $g$ 为旋转，从而 $f=\phi_{f(a)}\circ g\circ\phi_a$ 是圆盘自同构；反之，对自同构及其逆各应用一次第一式即可得等号。由此可见，全纯自映射不会增大 $\delta(z,a)=|\phi_a(z)|$，即圆盘上的伪双曲距离。

让两点合并时，严格不等号可能在极限中消失。要追踪导数估计的等号，还须回到固定圆心的复合映射。若导数估计在一点 $a$ 处取等，对 $g=\varphi_{f(a)}\circ f\circ\varphi_a$ 有

$$
|g'(0)|=\frac{|f'(a)|(1-|a|^2)}{1-|f(a)|^2}=1.
$$

由[[15 Schwarz 引理|Schwarz 引理的导数等号]]，$g$ 是旋转，所以 $f$ 为盘自同构。其余情形的无穷小估计处处严格。

## 推广

### 不同半径和半平面

若 $f$ 在 $|z|<R$ 全纯，$|f|\le M$，$M>0$，先考虑 $|f(0)|<M$ 的情形。由最大模原理，$f(Rw)/M$ 是盘自映射。应用本页结论并交叉相乘，

$$
MR|f(z)-f(0)|\le |z|\,|M^2-\overline{f(0)}f(z)|.
$$

当 $|f(0)|=M$ 时最大模原理迫使 $f$ 恒定，交叉相乘后的两边都为零，分式写法却会出现 $0/0$。在上半平面，若 $F$ 全纯且 $|F|\le1$ 且 $F(i)=0$，用 $C(z)=(z-i)/(z+i)$，则 $F\circ C^{-1}$ 满足 Schwarz 引理的条件，从而 $|F(z)|\le|C(z)|$。

## 其它视角

把伪双曲距离 $|\varphi_a(z)|$ 变为 $2\operatorname{artanh}|\varphi_a(z)|$，便是[[13 Poincaré 圆盘、双曲距离与 Schwarz–Pick 不等式|圆盘内沿曲线量出的最短距离]]。因这个变换严格递增，原来的双点估计恰好说明全纯自映射不会增加双曲距离。

![[07 数学插图/复分析专题/两端分别移至原点比较同心双曲圆.png|600]]

$f(z)=z^2$ 把 $3/4,1/2$ 的欧氏距离从 $1/4$ 增至 $5/16$，但双点不等式两侧的伪双曲距离分别为 $4/11$ 与 $2/5$。图中上下两行只差两次等距的坐标变换。

## 应用和例子

### 固定点

若 $f:E\to E$ 全纯且固定两个不同内点 $a,b$，以圆盘对合 $\varphi_a$ 共轭后，$g=\varphi_a\circ f\circ\varphi_a$ 固定 $0$ 和非零的 $\varphi_a(b)$。等号条件先得 $g$ 是旋转，第二个固定点又迫使 $g=\mathrm{id}$，故 $f=\mathrm{id}$。也可能一个内点都不固定。例如取 $C(z)=(z-i)/(z+i)$，则 $C\circ(z\mapsto z+1)\circ C^{-1}$ 是没有盘内固定点的自同构。

---
[[20 单位圆盘自同构的分类|上一页]]　·　[[复分析导读|复分析目录]]　·　[[01 孤立奇点与可去奇点|下一页]]
