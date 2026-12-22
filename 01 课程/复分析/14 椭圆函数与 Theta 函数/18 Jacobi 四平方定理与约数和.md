---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 311
---

## theorem

设 $r_k(n)=\#\{\mathbf a\in\mathbb Z^k:\sum a_j^2=n\}$。对任意 $n\ge1$，

$$
r_4(n)=8\sigma_1^*(n),\qquad
\sigma_1^*(n)=\sum_{\substack{d\mid n\\4\nmid d}}d.
$$

特别地，每个正整数都可以写成四个整数的平方和，允许有零。

## 直观理解

$\theta^4$ 的模变换带有二次因子。普通权二级数还多一个一次项，恰是证明所不允许的偏差。用两个尺度作差可以同时消去这个一次项，并从约数和中扣掉四的倍数。

## 证明

**Step 1**　令 $q=e^{\pi i\tau},\ G=G_2$。由[[09 权二 Eisenstein 级数与求和次序|权二级数的行和展开]]，

$$
\begin{aligned}
A(\tau)&=G(\tau/2)-4G(2\tau)\\
&=-\pi^2-8\pi^2\sum_{n\ge1}
\big(\sigma_1(n)-4\sigma_1(n/4)\big)q^n .
\end{aligned}
$$

约定非整数参数处 $\sigma_1$ 取零。括号正是 $\sigma_1^*(n)$。

**Step 2**　因 $G(z+1)=G(z)$、$G(-1/z)=z^2G(z)-2\pi iz$，

$$
A(\tau+2)=A(\tau),\quad
A(-1/\tau)=4\tau^2G(2\tau)-4\pi i\tau
-4\left(\tfrac{\tau^2}4G(\tau/2)-\pi i\tau\right)
=-\tau^2A(\tau).
$$

**Step 3**　记 $J(\tau)=1-1/\tau,\ v=(\tau-1)/2$。因 $J(\tau)/2=v/(2v+1)=S T_{-2}S(v)$，两次使用反演式，

$$
\begin{aligned}
G\left(\frac{v}{2v+1}\right)&=(2v+1)^2G(v)-4\pi i(2v+1),\\
4G(2J(\tau))&=\tau^2G(\tau/2)-4\pi i\tau ,\\
A(J(\tau))&=\tau^2\big(G((\tau-1)/2)-G(\tau/2)\big)
=\tau^2(16\pi^2 q+O(|q|^3)).
\end{aligned}
$$

最后一步将 $q$ 换为 $-q$，偶次系数相消。

**Step 4**　由[[10 Jacobi Theta 函数、准周期与模变换|Theta 反演与尖点展开]]，

$$
\theta(-1/\tau)^4=-\tau^2\theta(\tau)^4,\quad
\theta(J(\tau))^4\sim-16\tau^2q .
$$

由[[11 Jacobi 三重乘积公式与 Theta 零点|无零性]]，$A/\theta^4$ 是全纯不变函数，在两类尖点都趋于 $-\pi^2$。由[[15 尖点的局部坐标与有界模函数的常值性|常值性定理]]，$A=-\pi^2\theta^4$。将 $\theta^4=\sum_{n\ge0}r_4(n)q^n$ 代入，比较正次系数即得。

## 证明的直观思路

一个权二级数的换序误差不等于零，硬按高权公式变换会丢失一次项。先写下想保留的约数，就知道需要 $G(\tau/2)-4G(2\tau)$。反演时两个尺度互换，而修正项的比例恰好也为四。算术上的扣除与解析上的相消发生在同一组合中。

## 复盘

$1$ 总在允许的约数中，故 $r_4(n)>0$。当 $n=2^k,\ k\ge1$ 时仅剩 $1,2$，所以 $r_4(n)=24$。另一方面令 $N$ 为前 $m$ 个正奇数的最小公倍数，则

$$
\frac{r_4(N)}N=8\sum_{d\mid N}\frac1d\ge8\sum_{j=1}^m\frac1{2j-1}\to\infty .
$$

单个大奇素数的幂并不能使这个比值无界。

## 其它视角

### Lambert 级数
对 $|q|<1$ 及整数 $j\ge0$，由[[07 间隙幂级数与自然边界|约数生成函数]]的分组，

$$
\sum_{m\ge1}\frac{m^j q^m}{1-q^m}
=\sum_{m,k\ge1}m^j q^{mk}
=\sum_{n\ge1}\sigma_j(n)q^n .
$$

绝对和由 $(1-|q|)^{-1}\sum m^j|q|^m$ 控制。$j=1$ 时先对 $m$ 求和又得 $\sum q^k/(1-q^k)^2$。利用

$$
\frac{u}{(1-u)^2}-\frac{u}{(1+u)^2}=\frac{4u^2}{(1-u^2)^2},
$$

在偶数指标取 $u=q^{2m}$，于是

$$
\frac{\theta(\tau)^4-1}{8}
=\sum_{m\ge1}\left(\frac{q^m}{(1-q^m)^2}-\frac{4q^{4m}}{(1-q^{4m})^2}\right)
=\sum_{m\ge1}\frac{q^m}{(1+(-1)^m q^m)^2}.
$$

## 注意

三个平方并不总够。平方模八只取 $0,1,4$，三项不能和为 $7\bmod8$。若三平方和被四整除，三个平方必都被四整除（模四只能取 $0,1$）。反复除以四知 $4^a(8k+7)$ 均不可表示为三平方，$a,k\ge0$。这只证明了一个必要条件。

---
[[17 Jacobi 二平方定理与表示数|上一页]]　·　[[复分析导读|复分析目录]]　·　[[19 八平方表示数与格点的奇偶分解|下一页]]
