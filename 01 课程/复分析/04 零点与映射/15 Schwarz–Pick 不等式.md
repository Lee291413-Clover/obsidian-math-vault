---
tags:
- math
- 复分析
- 类型/定理
顺序: 80
来源: 补充推论与讲解
---

## 命题

设 $f:\mathbb D\to\mathbb D$ 全纯。任取 $a,z\in\mathbb D$，则

$$
\begin{aligned}&\left|\frac{f(z)-f(a)}{1-\overline{f(a)}f(z)}\right|\le\left|\frac{z-a}{1-\bar a z}\right|,\\&\quad \qquad \frac{|f'(a)|}{1-|f(a)|^2}\le\frac1{1-|a|^2}.\end{aligned}
$$

## proof

**Step 1**　引入[[13 圆盘内的对合 Möbius 变换|自逆的圆盘自同构]] $\phi_b(z)=\dfrac{b-z}{1-\bar b z}$，构造固定原点的复合映射：

$$
g = \phi_{f(a)}\circ f\circ \phi_a : \mathbb D\to\mathbb D,\qquad g(0)=\phi_{f(a)}\bigl(f(\phi_a(0))\bigr)=\phi_{f(a)}\bigl(f(a)\bigr)=0.
$$

由于 $\phi_a,\phi_{f(a)},f$ 均全纯，$g$ 是 $\mathbb D\to\mathbb D$ 的全纯映射且固定原点。

**Step 2**　对 $g$ 应用[[11 Schwarz 引理|Schwarz 引理]]，即 $|g(w)|\le |w|$。令 $w=\phi_a(z)$，由 $\phi_a$ 自逆有 $\phi_a(w)=z$，代入即得第一式：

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

---
[[14 单位圆盘自同构的分类|上一页]]　·　[[复分析导读|复分析目录]]　·　[[01 孤立奇点与可去奇点|下一页]]
