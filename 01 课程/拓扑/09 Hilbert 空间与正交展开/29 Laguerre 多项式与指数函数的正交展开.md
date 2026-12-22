---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 413
---

## proposition

在 $[0,\infty)$ 上取权 $e^{-t}$。多项式
$$
L_n(t)=\frac{e^t}{n!}\frac{d^n}{dt^n}(e^{-t}t^n)
$$
构成标准正交基。对 $\alpha\ge0$ 有均方展开
$$
e^{-\alpha t}=\sum_{n\ge0}\frac{\alpha^n}{(1+\alpha)^{n+1}}L_n(t)
$$
其中 $\alpha=0$ 时首项系数为一。

## 证明

**Step 1**

由乘积求导，
$$
L_n(t)=\sum_{j=0}^n\binom nj\frac{(-t)^j}{j!},\qquad
L_n(0)=1,\quad [t^n]L_n=(-1)^n/n!.
$$
故首一形式 $P_n=(-1)^nn!L_n$ 满足 $P_n(0)=(-1)^nn!$。若 $n\ge1$，对 $0\le j<n$，$(e^{-t}t^n)^{(j)}$ 在零点仍含因子 $t^{n-j}$，在无穷远处为指数衰减乘以多项式。对多项式或 $f=e^{-\alpha t}$，分部积分 $n$ 次得
$$
(f,L_n)_w=\frac{(-1)^n}{n!}\int_0^\infty f^{(n)}(t)t^ne^{-t}\,dt .
$$
$n=0$ 时 $L_0=1$，上式直接成立。低于 $n$ 次的多项式与 $L_n$ 正交。取 $f=L_n$，由 $L_n^{(n)}=(-1)^n$ 及分部积分递推，
$$
\|L_n\|_w^2=\frac1{n!}\int_0^\infty t^ne^{-t}\,dt=1 .
$$

**Step 2**

令 $f(t)=e^{-\alpha t}$。对 $\alpha>0$ 取 $s=(1+\alpha)t$，
$$
c_n=(f,L_n)_w
=\frac{\alpha^n}{n!(1+\alpha)^{n+1}}\int_0^\infty s^ne^{-s}\,ds
=\frac{\alpha^n}{(1+\alpha)^{n+1}} .
$$
若 $\alpha=0$，则 $f=L_0$，$c_0=1$，其余为零。两种情形均有
$$
\sum_{n\ge0}|c_n|^2=\frac1{(1+\alpha)^2-\alpha^2}
=\frac1{1+2\alpha}=\|f\|_w^2 .
$$
由[[20 标准正交系、Bessel 不等式与 Parseval 等式|有限投影的误差恒等式]]，
$$
\left\|f-\sum_{n=0}^N c_n L_n\right\|_w^2=\|f\|_w^2-\sum_{n=0}^N|c_n|^2\to0 .
$$

> [!note]- Remark
> 这里只对一个已知的指数函数核对范数平方和。若直接对任意 $f$ 引用 Parseval 等式，就已经预设了下一步要证明的完全性。

**Step 3**

对任意带权 $L^2$ 函数 $f$，取 $u=e^{-t}$，令 $F(u)=f(-\log u)$（$u>0$），则
$$
\int_0^\infty |f(t)-p(e^{-t})|^2e^{-t}\,dt
=\int_0^1|F(u)-p(u)|^2\,du .
$$
取 $p=0$ 知 $F\in L^2[0,1]$。由 $C[0,1]$ 在 $L^2$ 中稠密及[[58 Stone–Weierstrass 定理|多项式一致逼近]]，右端可任意小。而
$$
p(e^{-t})=\sum_{k=0}^m a_ke^{-kt}
\in\overline{\operatorname{span}}\{L_n:n\ge0\}
$$
由第二步成立。因此这组正交多项式在全体带权 $L^2$ 中完全。

## 证明的直观思路

要用正交展开证明完全性，不能预先引用整个空间上的 Parseval 等式。先挑指数函数单独求出全部系数，恰好能把系数平方和算到与原范数平方相等。

## 复盘

同一个指数出现两次，分部积分时它的各阶导数仍是自身的倍数，换元时它又把无界区间变成有界区间。

[[Rodrigues 公式与加权分部积分|加权分部积分]]在两个端点上的要求不同。零点处 $e^{-t}$ 并不消失，需用 $t^n$ 抵消前 $n-1$ 阶及零阶边界项。无穷远处则靠 $e^{-t}$ 消去多项式增长。换到整条实线，左端的衰减必须另想办法。

## 补充

令 $L_n(t)=\sum_{j=0}^n a_jt^j$。由第一步的系数公式，
$$
\frac{a_{j+1}}{a_j}=-\frac{n-j}{(j+1)^2}\quad(0\le j<n).
$$
把 $a_{n+1}$ 记作零，则 $tL_n''+(1-t)L_n'+nL_n$ 的 $t^j$ 系数为 $(j+1)^2a_{j+1}+(n-j)a_j=0$。所以
$$
tL_n''+(1-t)L_n'+nL_n=0,\qquad
-(te^{-t}L_n')'=n e^{-t}L_n.
$$
后一式还解释了正交性。两端的边界项都消失，零点处靠因子 $t$，正无穷处靠指数衰减。分部积分后
$$
n(L_n,L_m)_w=\int_0^\infty te^{-t}L_n'L_m'\,dt=m(L_n,L_m)_w .
$$
这一步与[[28 Legendre 多项式的正交性、递推与微分方程|Legendre 方程]]中端点的 $1-t^2$ 消去边界项完全相同。它说明不同次数的正交性，完全性仍需正文的逼近论证。

---
[[28 Legendre 多项式的正交性、递推与微分方程|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[30 Hermite 多项式的高斯正交性与递推公式|下一页]]
