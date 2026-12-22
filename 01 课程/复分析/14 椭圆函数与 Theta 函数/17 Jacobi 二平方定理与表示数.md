---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 310
---

## theorem

设 $r_2(n)=\#\{(a,b)\in\mathbb Z^2:a^2+b^2=n\}$，符号和顺序均计入。对 $n\ge1$，记 $d_j(n)=\#\{d>0:d\mid n,\ d\equiv j\bmod4\}$，则

$$
r_2(n)=4(d_1(n)-d_3(n)).
$$

因此 $r_2(n)>0$ 当且仅当 $n$ 的素因子中每个模四余三的素数都以偶数次出现。

## 直观理解

$\theta(\tau)^2$ 把两个整数平方相加，约数函数却来自整数相乘。联系它们的中间对象是双曲正割的周期和。一方面它与高斯函数有类似的 Fourier 变换，另一方面它的分母可按几何级数展开，指数随之成为两个整数的乘积。

## 证明

**Step 1**　令 $q=e^{\pi i\tau}$。由绝对收敛，

$$
\begin{aligned}
\theta(\tau)^2&=\sum_{n\ge0}r_2(n)q^n,\\
C(\tau):=\sum_{k\in\mathbb Z}\frac1{\cos(\pi k\tau)}
&=1+4\sum_{m\ge1}\frac{q^m}{1+q^{2m}}
=1+4\sum_{m\ge1}\frac{q^m-q^{3m}}{1-q^{4m}} .
\end{aligned}
$$

故 $[q^n]C=4(d_1(n)-d_3(n))$，$n>0$。

**Step 2**　由[[04 Poisson 求和公式与高斯格点和|双曲正割的 Poisson 求和]]，先在 $\tau=it$ 上计算，再用上半平面内的恒等定理，

$$
C(-1/\tau)=(-i\tau)C(\tau),\qquad
C(1-1/\tau)=(-i\tau)\sum_{k\in\mathbb Z}\frac1{\cos(\pi(k+1/2)\tau)}.
$$

第二式在虚轴上正是 $\sum(-1)^k/\cosh(\pi k/t)=t\sum1/\cosh(\pi(k+1/2)t)$。各级数在紧集上有几何级数控制，因 $|\cos(x+iy)|\ge\sinh |y|$。

**Step 3**　由[[10 Jacobi Theta 函数、准周期与模变换|Theta 变换]]与[[11 Jacobi 三重乘积公式与 Theta 零点|Theta 无零性]]，$C/\theta^2$ 在 $\mathbb H$ 全纯，在 $S,T_2$ 下不变。$t=\Im\tau\to\infty$ 时，

$$
\begin{aligned}
C(\tau),\ \theta(\tau)^2&\longrightarrow1,\\
C(1-1/\tau)&=(-i\tau)(4e^{\pi i\tau/2}+O(e^{-3\pi t/2})),\\
\theta(1-1/\tau)^2&\sim-4i\tau e^{\pi i\tau/2}.
\end{aligned}
$$

第二行的首项来自 $k=0,-1$，用 $1/\cos w=2e^{iw}/(1+e^{2iw})$ 于 $\Im w>0$。故由[[15 尖点的局部坐标与有界模函数的常值性|尖点可去与常值性]]，$C/\theta^2=1$。比较系数即得。

**Step 4**　令 $\chi$ 为[[23 Dirichlet 特征的正交性与剩余类筛选|模四的非主特征]]，由乘法性

$$
\frac{r_2(n)}4=\sum_{d\mid n}\chi(d)
=\prod_{p^a\parallel n}(1+\chi(p)+\cdots+\chi(p)^a).
$$

$p=2$ 处因子为一，$p\equiv1\bmod4$ 时为 $a+1$，$p\equiv3\bmod4$ 时为 $\mathbf1_{\{2\mid a\}}$。

## 证明的直观思路

直接为每个格点构造约数，既要处理符号，又要解释余三类为什么作减法。若先把所有半径一起放入幂级数，问题就变成两种生成函数相等。反演规律使比值具有对称性，但若忘了另一个尖点，仍可能在边界处无界。

## 复盘

$r_2(5)=8$，分别来自 $(\pm1,\pm2)$ 和 $(\pm2,\pm1)$。一般素数 $p\equiv1\bmod4$ 时 $r_2(p)=8$，因坐标不会为零或等模，恰为一种表示的八个对称像。$r_2(5^k)=4(k+1)$ 无界，$r_2(3^{2k+1})=0$。另外由[[02 复数乘法、内积与有向面积|复数乘法与模]]，两个可表示数的乘积仍可表示。

## 应用和例子

### 本原勾股数组
设 $a^2+b^2=c^2$，三者为正整数且 $(a,b)=1$。平方模四只能是 $0,1$，故一奇一偶。令 $a$ 奇，则 $c$ 奇，且

$$
\frac{c-a}2\frac{c+a}2=(b/2)^2,\qquad
\gcd((c-a)/2,(c+a)/2)=1.
$$

公因子同时整除 $a,c$，从而其每个素因子还整除 $b$，故等式成立。两因子各为平方 $n^2,m^2$，于是

$$
a=m^2-n^2,\quad b=2mn,\quad c=m^2+n^2.
$$

反向由 $(m+in)^2=(m^2-n^2)+2mni$ 取模即得。若允许 $m=n$ 或某个参数为零，就会得到退化的整数解。要得到本原正整数解，可取 $m>n>0$，互素且奇偶相异，此时 $a$ 为奇数，任何同时整除 $a,b$ 的奇素数都将整除 $m,n$。

---
[[16 椭圆函数的判别式与 Dedekind η 乘积|上一页]]　·　[[复分析导读|复分析目录]]　·　[[18 Jacobi 四平方定理与约数和|下一页]]
