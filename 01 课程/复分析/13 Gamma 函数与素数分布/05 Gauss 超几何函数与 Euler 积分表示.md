---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 273
---

## definition

记 $(a)_0=1,\ (a)_n=a(a+1)\cdots(a+n-1)$。当 $c\notin\{0,-1,-2,\ldots\}$，

$$
F(a,b;c;z)={}_2F_1(a,b;c;z)=\sum_{n\ge0}\frac{(a)_n(b)_n}{(c)_n n!}z^n,\qquad |z|<1.
$$

若 $\Re c>\Re b>0$，它可沿 $\mathbb C\setminus[1,\infty)$ 单值全纯延拓，且

$$
F(a,b;c;z)=\frac{\Gamma(c)}{\Gamma(b)\Gamma(c-b)}
\int_0^1 t^{b-1}(1-t)^{c-b-1}(1-zt)^{-a}\,dt ,
$$

最后一个幂取主支。

## 证明

**Step 1**　由[[11 收敛半径与圆周边界|收敛半径判别]]，除级数终止外，半径为一。由[[02 倒 Gamma 函数的规范乘积与增长阶|二项式展开的系数]]，在 $|z|\le r<1$ 上

$$
(1-zt)^{-a}=\sum_{n\ge0}\frac{(a)_n}{n!}z^nt^n
\quad (0\le t\le1)
$$

一致绝对收敛。权重绝对可积，由[[Beta 与 Gamma 积分|Beta 积分]]，

$$
\frac{B(b+n,c-b)}{B(b,c-b)}
=\frac{\Gamma(b+n)\Gamma(c)}{\Gamma(c+n)\Gamma(b)}
=\frac{(b)_n}{(c)_n}.
$$

**Step 2**　对紧集 $K\subset\mathbb C\setminus[1,\infty)$，

$$
\{1-zt:z\in K,\ 0\le t\le1\}\cap(-\infty,0]=\varnothing .
$$

左边所用的像集紧，故 $(1-zt)^{-a}$ 一致有界。由[[05 含参积分的全纯性与紧集一致控制|含参积分定理]]，积分在割平面全纯，且第一步已证其在原盘与级数一致。

## 证明的直观思路

半径为一只能说明至少有一个圆周点妨碍直接展开，不能断定整圈都是障碍。若把系数中的 $(b)_n/(c)_n$ 认作 $t^n$ 的加权平均，就只需看一个简单幂函数的奇性。随着 $t$ 从 $1$ 降到 $0$，可能的奇点 $1/t$ 恰沿正实轴远去。

## 复盘

令 $u_n$ 为系数。相邻两项满足 $(n+1)(c+n)u_{n+1}=(a+n)(b+n)u_n$。设 $D=z\,d/dz$。把等式乘 $z^{n+1}$ 后求和，得 $D(D+c-1)F=z(D+a)(D+b)F$。用 $D^2F=z^2F''+zF'$ 展开，两边约去 $z$，

$$
z(1-z)F''+[c-(a+b+1)z]F'-abF=0 .
$$

原点处解析且 $F(0)=1$ 已逐项确定全部系数。积分适用的参数范围小于级数定义的范围。

## 应用和例子

按系数约分，

$$
\begin{aligned}
F(a,1;1;z)&=(1-z)^{-a},\\
-zF(1,1;2;z)&=\operatorname{Ln}(1-z),\\
F(1,b;1;z/b)&=(1-z/b)^{-b}\longrightarrow e^z \quad (b\to+\infty).
\end{aligned}
$$

最后的极限由 $-b\operatorname{Ln}(1-z/b)=z+O_K(1/b)$ 在每个紧集上一致成立。取 $a=b=1/2,\ c=1$，令 $t=\sin^2\theta$，得到

$$
F(1/2,1/2;1;k^2)=\frac2\pi\int_0^{\pi/2}\frac{d\theta}{\sqrt{1-k^2\sin^2\theta}}
=\frac2\pi K(k)\quad(0<k<1).
$$

这正是[[15 Landen 变换与 Gauss 算术几何平均|算术几何平均]]所计算的完全椭圆积分。

---
[[04 复平面扇形中的 Stirling 公式|上一页]]　·　[[复分析导读|复分析目录]]　·　[[06 第一类 Bessel 函数的积分表示与微分方程|下一页]]
