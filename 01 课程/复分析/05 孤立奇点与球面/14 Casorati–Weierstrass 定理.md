---
tags:
- math
- 复分析
- 类型/定理
顺序: 129
来源: 补充推论与讲解
---

## theorem

**Casorati–Weierstrass 定理。** 若 $a$ 是本性奇点，那么对任意 $b\in\mathbb C$、任意 $\varepsilon>0$，在每个足够小的去心邻域中都有点 $z$ 满足 $|f(z)-b|<\varepsilon$。

## proof

**Step 1**　反证：假设存在 $b\in\mathbb C$、$\varepsilon>0$ 与去心邻域 $\mathring{U}_r(a)$，使 $f$ 避开 $b$ 的 $\varepsilon$-圆盘；平移后取倒数构造有界全纯函数 $g$：

$$
\forall z\in\mathring{U}_r(a):\quad |f(z)-b|\ge\varepsilon>0 \implies g(z):=\frac{1}{f(z)-b}\in\mathcal{O}\bigl(\mathring{U}_r(a)\bigr),\quad |g(z)|\le\frac{1}{\varepsilon}.
$$

由[[02 可去奇点定理|可去奇点定理]]，$g$ 可唯一全纯延拓至整个圆盘 $U_r(a)$，且显然 $g\not\equiv 0$：

$$
g \in \mathcal{O}\bigl(U_r(a)\bigr), \qquad g\not\equiv 0, \qquad f(z) = b + \frac{1}{g(z)}\quad \bigl(z\in\mathring{U}_r(a)\bigr).
$$

**Step 2**　按 $g(a)$ 是否为零分类讨论，回推 $f$ 在 $a$ 处的奇点类型：

$$
\begin{aligned}
g(a)\ne 0 &\implies f(z)=b+\frac{1}{g(z)}\text{ 在 } a\text{ 处全纯（可去奇点）}, \\
g(a)=0 &\implies g(z)=(z-a)^k u(z)\quad \bigl(k\in\mathbb{Z}_{\ge 1},\ u\in\mathcal{O}(U_r(a)),\ u(a)\ne 0\bigr) \\
&\implies f(z)=b+\frac{1/u(z)}{(z-a)^k}\text{ 在 } a\text{ 处有 } k\text{ 阶极点}.
\end{aligned}
$$

（因 $g\not\equiv 0$，零点阶数 $k$ 必有限。）两种情形均与 $a$ 是本性奇点矛盾，定理得证。

## 证明的直观思路

若某个小圆盘整个不在像集中，则平移使该圆盘中心移至原点后，函数值与零之间便保持正距离；取倒数即得去心邻域内的有界全纯函数，从而可套用可去奇点定理导出矛盾。

## 复盘

“不稠密”比“漏掉一个值”多了一段正距离。正是这段距离使 $1/(f-b)$ 一致有界。若只知道 $f\ne b$，倒数虽然全纯，却可能在奇点附近仍然无界。

## 应用和例子

例如 $e^{1/z}$ 能任意逼近 $0$，却始终不取 $0$。可见「稠密」本身并不能回答究竟漏掉多少个值；要得到原稿中更强的结论，还需借助[[16 大 Picard 定理与本性奇点的值域|大 Picard 定理与本性奇点的值域]]。

---
[[13 孤立奇点的有界性与极限判别|上一页]]　·　[[复分析导读|复分析目录]]　·　[[15 Picard 定理的球面长度估计|下一页]]
