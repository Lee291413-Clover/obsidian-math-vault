---
tags:
- math
- 复分析
- 类型/定理
- 细讲
顺序: 141
出处: 复分析.docx
原稿段: 476–488
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## theorem

**Theorem:**  $f\in\mathcal{M}(\overline{\mathbb{C}})$ ,then $f$ is a rational function, $f(z)=g(z)+\sum\limits_{s\in\mathbb{C}} h_{s}(\frac{1}{z-s})$

$g$ , $h_{s}$ polynomial

## 直观理解

在每个有限极点 $s$ 处，只需记下其 Laurent 展开的负次幂主部；把这些主部全部减掉后，剩余函数在整个复平面上全纯。它究竟能有多复杂，就完全取决于剩下的最后一个点 $\infty$。

例如 $z^2+1/(z-1)^2-3/(z+2)$ 有两个有限极点，减去两处主部后只剩 $z^2$，正好对应无穷远处的二阶极点；若换成 $e^z$，有限复平面上虽无极点，但无穷远处是本性奇点，证明的第三、四步便不再适用。

## proof

**Step 1**

$f\in\mathcal{M}(\overline{\mathbb{C}})\Rightarrow S(f)$ is discrete in compact $\overline{\mathbb{C}}$ , $\Rightarrow$ $S(f)$ is finite $\Rightarrow f$ is analytic on

$\{z\in\mathbb{C}:|z|>C\ge0\}$ with a suitable $C$ ,then $S(f)\subset\overline{B}(0,C)\cup\{\infty\}$

> [!note]- Remark
> 这里的[[01 区域内没有聚点的离散集|离散]]要求在整个球面上没有聚点。若存在无穷多个有限极点，即便它们全部趋于无穷远，也会在 Riemann 球面上以 $\infty$ 为聚点，从而违背亚纯性。

**Step 2**

$$
\begin{aligned}&f(z)=\sum_{-m_{s}}^{\infty} s_{n}(z-s)^{n}:\\&\quad =\sum_{1}^{\infty} s_{n}(z-s)^{n}+h_{s}(\frac{1}{z-s})\text{,}\end{aligned}
$$

$h_{s}$ polynomial

$g(z):=f(z)-\sum\limits_{s\in\mathbb{C}\cap S(f)} h_{s}(\frac{1}{z-s})$ is analytic in $\mathbb{C}$ , $\Rightarrow g$ is entire

> [!note]- Remark
> 若约定 $h_s$ 仅收录负次幂（即 $h_s(0)=0$），则剩余的正则部分应从 $n=0$ 开始求和；原稿从 $n=1$ 开始，相当于把常数项也并入了 $h_s$。采用前一种约定时，每个有限极点的主部在无穷远处都趋于零，且减去它在其他有限点不会引入新的极点。

**Step 3**

1.if 

$$
\begin{aligned}&\{\infty\}\notin S(f)\iff\mathop{\lim}\limits_{|z|\to\infty}|f(z)|<\infty\\&\quad \Rightarrow\mathop{\lim}\limits_{|z|\to\infty}|g(z)|<\infty\Rightarrow g(z)\equiv C\end{aligned}
$$

by Liouville’s Theorem

> [!note]- Remark
> 此时 $g$ 在某个大圆盘外部有界，在剩余的紧闭圆盘上由连续性也有界，故由[[38 Liouville 定理|Liouville 定理]]知 $g$ 为常数。

**Step 4**

2.if $\{\infty\}\in S(f)\Rightarrow\{\infty\}$ is a pole of $f$ with order $m$

$g(z)=\hat{g}(z^{-1})=\sum_{-m}^{\infty} a_{n}z^{-n}$ for $|z|>r^{-1}$ , $P(z):=\sum_{-m}^{0} a_{n}z^{-n}$ is a polynomial

$F(z):=g(z)-P(z)$ is entire, $\mathop{\lim}\limits_{z\to\infty}F(z)=0$ , $\Rightarrow F(z)\equiv0$ by Liouville’s Theorem

thus $g(z)=\sum_{0}^{m} a_{-n}z^{n}$ on $\mathbb{C}$

> [!note]- Remark
> 在局部坐标 $w=1/z$ 下，$\hat g(w)=\sum_{n=-m}^{\infty}a_n w^n$。这里将 $n=0$ 的常数项也收入多项式 $P$ 中，从而使 $g-P$ 在无穷远处趋于零，于是 Liouville 定理推出的常数必为零。

**Step 5**

hence $f(z)=g(z)+\sum\limits_{s\in\mathbb{C}\cap S(f)} h_{s}(\frac{1}{z-s})$ is a rational function

## 证明的直观思路

即使每个极点的主部都只有有限项，也仍须排除有无穷多个极点。球面紧性和极点孤立性合在一起才能把问题化为有限次相减。

先由球面的紧性说明极点只有有限个，逐个减去有限极点的主部得到整函数 $g$；再在无穷远处对 $g$ 施以同样的处理。无穷远处的负次幂换回原变量 $z$ 恰好是一个多项式，将其减去后，借助 Liouville 定理即可收尾。

## 复盘

### 为什么多项式部分也可看成主部

将无穷远坐标中的负次幂 $w^{-k}$ 换回 $z$，正是 $z^k$。因此多项式 $P$ 的正次项就是 $\infty$ 处的主部，而有限极点则贡献各个分式项。若统一规定各处主部均不含常数项，则任意两个具有相同主部的球面亚纯函数之差在整个球面上全纯，因而[[24 Riemann 球面上的全纯函数必为常数|至多相差一个常数]]。

---
[[25 整函数为多项式的无穷远奇点判据|上一页]]　·　[[复分析导读|复分析目录]]　·　[[01 闭曲线的绕数|下一页]]
