---
tags:
  - math
  - 复分析
  - 类型/定义
  - 细讲
aliases:
  - Wirtinger 偏导数
  - Wirtinger derivative
顺序: 15
来源: 补充推论与讲解
---

## 命题

设 $D\subset\mathbb C$ 为开集，$f:D\to\mathbb C$ 在 $D$ 上实可微。记 $f_x,f_y$ 为 $f$ 对两个实坐标的偏导数，定义

$$
\partial_z f=\frac12\left(f_x-if_y\right),\qquad
\partial_{\bar z}f=\frac12\left(f_x+if_y\right).
$$

则 $f$ 在 $D$ 上全纯，当且仅当

$$
\partial_{\bar z}f(z)=0\qquad(\forall z\in D).
$$

此时 $f$ 的复导数就是 $f'(z)=\partial_z f(z)$。两个算子 $\partial_z,\partial_{\bar z}$ 对任意实可微的复值函数都有定义，并不以全纯为前提。

## 直观理解

实可微只说明 $f$ 在一点附近可以用一个实线性映射 $df$ 逼近；复可微还要求这个实线性映射恰好是“乘以某个复数”。前者可以独立指定两个实方向的像，后者一旦指定 $1$ 的像，$i$ 的像也随之确定。把增量 $h$ 写成 $h$ 与 $\bar h$ 两部分，恰好把一般实线性映射分成复线性的 $ah$ 与反线性的 $b\bar h$。全纯就是反线性部分恒为零，即 $b=\partial_{\bar z}f=0$。

## proof

**Step 1**　把实微分写成 $dz,d\bar z$ 的组合。对复增量 $h$，定义 $dz(h)=h$、$d\bar z(h)=\bar h$。由 $z=x+iy$ 得

$$
dx=\frac12(dz+d\bar z),\qquad dy=\frac1{2i}(dz-d\bar z).
$$

于是

$$
\begin{aligned}
df&=f_x\,dx+f_y\,dy\\
&=\frac{f_x-if_y}{2}\,dz+\frac{f_x+if_y}{2}\,d\bar z\\
&=\partial_z f\,dz+\partial_{\bar z}f\,d\bar z.
\end{aligned}
$$

换言之，在每一点 $a$，对任意 $h\in\mathbb C$ 都有

$$
df(a)h=\partial_z f(a)\,h+\partial_{\bar z}f(a)\,\bar h.
$$

第一项关于 $h$ 复线性，第二项关于 $h$ 反线性：$h\mapsto\bar h$ 是共轭反射，它把逆时针旋转 $90^\circ$ 变成顺时针旋转 $90^\circ$。这两项的系数正是两个 Wirtinger 导数。

> [!note]- Remark
> 这里的关键是 $f$ 实可微。若只有 $f_x,f_y$ 存在，右端未必是 $f$ 的线性近似；上述分解只是一个线性组合的恒等式。[[03 复可微与实全微分|复可微与实全微分]]中的反例仍说明：偏导数存在且满足 Cauchy–Riemann 方程，并不自动推出复可微。

**Step 2**　证明单点的判别。若 $\partial_{\bar z}f(a)=0$，则由实可微性

$$
f(a+h)-f(a)=df(a)h+o(|h|)=\partial_z f(a)\,h+o(|h|),
$$

故 $f$ 在 $a$ 复可微，且 $f'(a)=\partial_z f(a)$。

反过来，若 $f$ 在 $a$ 复可微，复导数为 $A$，则 $df(a)h=Ah$ 对所有 $h$ 成立。分别取 $h=1$ 与 $h=i$：

$$
df(a)1=f_z+f_{\bar z}=A,\qquad
df(a)i=i f_z-i f_{\bar z}=iA.
$$

第二式除以 $i$ 后与第一式相减，得到 $f_{\bar z}=0$，并且 $A=f_z$。

**Step 3**　从单点到开集。$D$ 上每一点都可套用 Step 2，所以 $f$ 在 $D$ 上处处复可微，当且仅当 $\partial_{\bar z}f$ 在 $D$ 上恒为零；前者正是 $f$ 在 $D$ 上全纯的定义。

## 证明的直观思路

直接用差商检验复可微，需要同一个极限沿所有方向都成立。实可微已经把问题化为一个线性映射：它是否与旋转 $90^\circ$ 可交换？用 $h,\bar h$ 分解后，这个交换性只取决于反线性项，也就是 $\partial_{\bar z}f$ 是否为零。剩下的只是取 $h=1,i$ 两个基向量把系数定出来；这一步同时说明，$\partial_z f$ 只有在 $\partial_{\bar z}f=0$ 时才等于复导数。

## 复盘

Wirtinger 导数的意义是把实微分的复线性部分与反线性部分分开。这样，原本由两条实方程组成的 Cauchy–Riemann 条件

$$
u_x=v_y,\qquad u_y=-v_x
$$

合并成一个复方程 $\partial_{\bar z}f=0$。见[[04 复线性与 Cauchy–Riemann 方程|复线性与 Cauchy–Riemann 方程]]。它用于计算时十分方便，但两个前提不能省略：使用判别式时 $f$ 要实可微；判断全纯时，$\partial_{\bar z}f=0$ 必须在整个开集上成立，而不是只在一个点成立。

## 注意

### 边界：共轭记号不是判据

$\bar z,|z|,|z|^2$ 本身确实不解析，但“表达式显式含有共轭就不可能解析”作为字面命题并不成立。定义

$$
g(z)=
\begin{cases}
\dfrac{|z|^2}{\bar z},&z\ne0,\\[6pt]
0,&z=0.
\end{cases}
$$

当 $z\ne0$ 时 $g(z)=z$；又 $g(z)=z$ 在 $z=0$ 连续，故 $g(z)=z$ 在全平面成立，是处处全纯的函数，尽管原始写法出现了 $|z|^2$ 与 $\bar z$。真正的判据不是有没有共轭符号，而是 $\partial_{\bar z}g$ 是否在相应开集上恒为零。

## 应用和例子

### 例：模平方只在原点复可微

取 $f(z)=|z|^2=z\bar z=x^2+y^2$。直接求偏导得 $f_x=2x$、$f_y=2y$，所以

$$
\partial_z f=x-iy=\bar z,\qquad \partial_{\bar z}f=x+iy=z.
$$

在点 $a$，$\partial_{\bar z}f(a)=a$ 只在 $a=0$ 为零。因此 $f$ 只在原点复可微，且

$$
f'(0)=\left.\partial_z f\right|_{z=0}=0.
$$

这也与差商一致：

$$
\frac{f(h)-f(0)}{h}=\frac{h\bar h}{h}=\bar h\longrightarrow0\qquad(h\to0).
$$

若 $a\ne0$，则 $\partial_{\bar z}f(a)=a\ne0$，$f$ 在 $a$ 没有复导数。任意包含原点的开圆盘内都有 $a\ne0$，所以在原点任意小的邻域内，$f$ 都不是处处复可微的。于是 $|z|^2$ 在任何非空开集上都不全纯；原点只是它的一个孤立可微点，而不是解析点。

---
[[14 局部共形与全纯非零导数的等价性|上一页]]　·　[[复分析导读|复分析目录]]　·　[[01 复值函数在实区间上的积分|下一页]]
