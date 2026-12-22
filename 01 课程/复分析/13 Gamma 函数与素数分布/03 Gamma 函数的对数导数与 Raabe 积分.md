---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 271
---

## proposition

令 $\psi=\Gamma'/\Gamma$。避开 $0,-1,-2,\ldots$，有

$$
\psi(s)=-\gamma-\frac1s+\sum_{n=1}^\infty\left(\frac1n-\frac1{n+s}\right),\qquad
\psi'(s)=\sum_{n=0}^\infty\frac1{(s+n)^2}.
$$

因而 $\log\Gamma(x)$ 在 $x>0$ 严格凸，且

$$
\int_x^{x+1}\log\Gamma(t)\,dt=x\log x-x+\tfrac12\log(2\pi).
$$

## 证明

**Step 1**　对[[02 倒 Gamma 函数的规范乘积与增长阶|倒 Gamma 乘积]]取负的[[05 全纯函数的无穷乘积与对数导数|对数导数]]。当 $|s|\le R,\ n>2R$，

$$
\left|\frac1n-\frac1{n+s}\right|\le2R/n^2,\qquad
|(s+n)^{-2}|\le4/n^2 .
$$

故可逐项求导，$\psi'(x)>0$。

**Step 2**　记左侧积分为 $I(x)$，由[[01 Gamma 函数的亚纯延拓与反射公式|递推与反射公式]]，

$$
I'(x)=\log\Gamma(x+1)-\log\Gamma(x)=\log x,\qquad
\log\Gamma(t)=-\log t+O(1)\quad(t\downarrow0).
$$

故 $I(0)$ 存在。由[[17 对数正弦积分与圆周上的对数平均|对数正弦积分]]，

$$
2I(0)=\int_0^1(\log\pi-\log\sin(\pi t))dt=\log(2\pi).
$$

因而 $I(x)-I(0)=\int_0^x\log t\,dt=x\log x-x$。

**Step 3**　由 $\log\Gamma(1)=\log\Gamma(2)=0$ 及严格凸性，$\log\Gamma$ 在 $[2,\infty)$ 递增。于是 $n\ge3$ 时

$$
I(n-1)\le\log\Gamma(n)\le I(n)
\quad\Longrightarrow\quad
\log\Gamma(n)=n\log n-n+O(\log n).
$$

## 证明的直观思路

递推式只比较相隔一的两个值，直接求导得到的仍是一个差分方程。若把未知函数在长度一的区间上积分，再对左端点求导，恰好只剩这两个端点，问题就变成普通的积分。那个不随平移改变的常数由反射对称性确定。

## 复盘

将 $\psi$ 的级数代入 $1$ 与 $1/2$，利用奇偶分拆

$$
\sum_{k=1}^n\frac1{2k-1}=H_{2n}-\tfrac12 H_n
=\tfrac12\log n+\tfrac12\gamma+\log2+o(1),
$$

得到 $\psi(1)=-\gamma,\ \psi(1/2)=-\gamma-2\log2$。这里的 $\gamma$ 与[[Euler 常数与调和和式|调和和的常数项]]相同，特别地 $\Gamma'(1)=-\gamma$。

## 应用和例子

Raabe 积分精确地确定了一段上的平均。若要恢复逐点的 $1/(12s)$ 修正项，可对 $\psi$ 的级数逐阶求和，最后用正实轴上的高斯积分确定常数，见[[04 复平面扇形中的 Stirling 公式|扇形中的 Stirling 公式]]。

---
[[02 倒 Gamma 函数的规范乘积与增长阶|上一页]]　·　[[复分析导读|复分析目录]]　·　[[04 复平面扇形中的 Stirling 公式|下一页]]
