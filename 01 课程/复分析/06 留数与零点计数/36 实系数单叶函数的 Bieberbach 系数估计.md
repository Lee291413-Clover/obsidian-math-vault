---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 177
---

## theorem

若 $f(z)=z+\sum_{n\ge2}a_nz^n$ 在单位圆盘全纯单叶且 $a_n\in\mathbb R$，则 $|a_n|\le n$。函数 $z/(1-z)^2$ 对所有阶同时取等。

## 证明

**Step 1**　$f(\bar z)=\overline{f(z)}$。若 $z\notin\mathbb R$ 而 $f(z)\in\mathbb R$，则 $f(z)=f(\bar z)$，与单叶性矛盾。因上半盘连通且 $\Im f(ir)=r+O(r^2)>0$ 对小 $r>0$ 成立，

$$
v(r,\theta)=\Im f(re^{i\theta})>0\qquad(0<r<1,\ 0<\theta<\pi).
$$

**Step 2**　由[[17 圆周 Fourier 系数与全纯边界值|圆周上的正交性]]，记 $a_1=1$，

$$
v(r,\theta)=\sum_{m\ge1}a_m r^m\sin(m\theta),\qquad
a_nr^n=\frac2\pi\int_0^\pi v(r,\theta)\sin(n\theta)\,d\theta.
$$

$0<\theta<\pi$ 时，

$$
\frac{\sin n\theta}{\sin\theta}=\sum_{j=0}^{n-1}e^{i(n-1-2j)\theta}
\quad\Longrightarrow\quad |\sin n\theta|\le n\sin\theta .
$$

**Step 3**　由 $v\ge0$，

$$
|a_n|r^n\le\frac{2n}\pi\int_0^\pi v(r,\theta)\sin\theta\,d\theta=nr .
$$

令 $r\uparrow1$。由[[35 单叶函数的面积定理与 Koebe 四分之一定理|Koebe 函数的单叶性]]及 $z/(1-z)^2=\sum_{n\ge1}nz^n$，界可达。

> [!note]- Remark
> 利用第二步，对于足够小的 $r$ 还有 $|v-r\sin\theta|\le\sin\theta\sum_{n\ge2}n|a_n|r^n=O(r^2)\sin\theta$，故 $v=r\sin\theta[1+O(r)]$ 对所有方向一致。为确定整个上半盘上的符号，第一步只需沿一条半径判断。

## 证明的直观思路

直接对 Fourier 系数取绝对值，需要知道像的大小，可是 Koebe 函数在圆盘内本来就无界。单叶性和实对称性共同保证虚部在半个盘里有固定符号。把高频正弦的模与第一项比较，就能用已经归一化的 $a_1$ 代替未知的值域上界。

## 复盘

实系数在这个证明中有两重作用。它排除了实轴以外的点映到实轴，也让虚部只出现正弦项。去掉实系数条件，第二步的实正弦展开和第一步的符号论证都不再适用。

---
[[35 单叶函数的面积定理与 Koebe 四分之一定理|上一页]]　·　[[复分析导读|复分析目录]]　·　[[01 圆反演与广义圆|下一页]]
