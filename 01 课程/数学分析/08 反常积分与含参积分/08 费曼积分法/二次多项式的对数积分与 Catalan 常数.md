---
tags:
- math
- 数学分析
- 类型/例子
- 费曼积分法
- 细讲
aliases:
- "二次对数积分与正切三倍角"
知识大类: "反常积分与含参积分"
大类序号: 8
专题: "费曼积分法"
专题序号: 8
方法分组: "对称换元与反三角函数的参数积分"
专题内顺序: 9
专题内总数: 27
顺序: 346
---

## proposition

记 $G=\displaystyle\sum_{k=0}^\infty(-1)^k/(2k+1)^2$。求

$$
I=\int_0^\infty\frac{\ln(1+x+x^2)}{1+x^2}\,dx
=\frac{\pi}{3}\ln(2+\sqrt3)+\frac43G .
$$

## 直观理解

分母 $1+x^2$ 提示令 $x=\tan t$。分子中的二次式与分母只差一个 $x$，所以将它们相除，会出现 $1+\frac12\sin 2t$。此时只要知道 $\ln(1+a\sin u)$ 的平均值如何随 $a$ 改变。

## 证明

**Step 1**　分离对数正弦积分

原被积函数在零点附近为 $O(x)$，在无穷远为 $O(x^{-2}\ln x)$。令 $x=\tan t$，由[[对数正弦积分与三个换元|对数余弦积分]]及倍角对称性，

$$
\begin{aligned}
I&=\int_0^{\pi/2}\left[-2\ln\cos t
+\ln\left(1+\tfrac12\sin2t\right)\right]dt\\
&=\pi\ln2+F(1/2),\qquad
F(a)=\int_0^{\pi/2}\ln(1+a\sin u)\,du .
\end{aligned}
$$

**Step 2**　把参数改写为角度

对 $1/2\le a<1$，参数偏导连续，由[[互余角配对与正弦对数商积分|正弦一次分母的积分]]，

$$
a F'(a)=\frac\pi2-\frac{\arccos a}{\sqrt{1-a^2}}.
$$

设 $a=\cos\theta$，$0<\theta\le\pi/3$。记 $L(v)=\ln(\sec v+\tan v)$，则 $L'(v)=\sec v$，从而

$$
\begin{aligned}
\frac d{d\theta} F(\cos\theta)&=-\frac\pi2\tan\theta+\theta\sec\theta,\\
F(\cos\theta)&=F(1)+\frac\pi2\ln\cos\theta
+\theta L(\theta)-\int_0^\theta L(v)\,dv .
\end{aligned}
$$

**Step 3**　确定端点值和剩余积分

由[[Catalan 常数与对数三角积分]]，令 $T(s)=\int_0^s\ln\tan t\,dt$，则

$$
\begin{aligned}
T(\pi/4)&=-G,\qquad T(\pi/2-s)=T(s),\\
\int_0^{\pi/4}\ln\cos t\,dt&=-\frac\pi4\ln2+\frac G2,\\
F(1)&=\frac\pi2\ln2+4\int_0^{\pi/4}\ln\cos t\,dt
=2G-\frac\pi2\ln2 .
\end{aligned}
$$

因 $L(v)=\ln\tan(\pi/4+v/2)$，记 $h=\pi/12$，有

$$
\int_0^{\pi/3} L(v)\,dv
=2[T(5h)-T(3h)]=2[T(h)+G].
$$

**Step 4**　用三倍角确定 $T(h)$

对 $0<t<h$，

$$
\tan 3t=\tan t\,\tan(\pi/3-t)\tan(\pi/3+t).
$$

各因子均正，取对数积分得

$$
\begin{aligned}
-\frac G3
&=\frac13 T(3h)=T(h)+T(5h)-T(3h)
=2T(h)+G,\\
T(h)&=-\frac{2G}{3},\qquad
\int_0^{\pi/3}L(v)\,dv=\frac{2G}{3}.
\end{aligned}
$$

取 $\theta=\pi/3$，代回可得

$$
\begin{aligned}
I&=\pi\ln2+\left(2G-\frac\pi2\ln2\right)
-\frac\pi2\ln2+\frac\pi3\ln(2+\sqrt3)-\frac{2G}3\\
&=\frac{\pi}{3}\ln(2+\sqrt3)+\frac43G .
\end{aligned}
$$

## 证明的直观思路

若只想消掉分母，很容易想到对 $a(1+x^2)+x$ 中的 $a$ 求导。但从 $0$ 走到 $1$，二次式要经历两实根、重根和共轭复根三种情形。改为固定 $1+x^2$，只改变一次项的系数，整个计算便能在同一个角度区间内进行。

难点随后变成了 $\pi/12$ 处的对数正切积分。它的三倍是 $\pi/4$，而这个端点已经对应 $G$。三倍角乘积式中的另外两个区间又正好相接，经互余角反射回到 $\pi/12$，因此只需解一个一次方程。

## 复盘

参数的起点可以选在更有对称性的位置。这里从 $a=1$ 出发，$1+\sin u=2\cos^2(\pi/4-u/2)$ 能直接算出积分常数。换成角度以后，唯一的新端点来自 $1/2=\cos(\pi/3)$。

## 其它视角

若保留最初的参数位置，令
$$
H(a)=\int_0^\infty\frac{\ln(a(1+x^2)+x)}{1+x^2}\,dx .
$$
由[[对数权积分的倒数对称性]]，$H(0)=0$。在 $0\le a\le1$ 上，分子的绝对值不超过 $|\ln x|+\ln(1+x+x^2)$，所以 $H$ 在零点连续。对 $a>0$，局部取 $a\ge\delta>0$ 即可用 $1/[\delta(1+x^2)]$ 控制偏导。令 $y=2ax+1$，则

$$
\begin{aligned}
H'(a)&=2\int_1^\infty\frac{dy}{y^2+4a^2-1}\\
&=\begin{cases}
\displaystyle\frac1r\ln\frac{1+r}{1-r},\quad r=\sqrt{1-4a^2},
&0<a<1/2,\\[3pt]
2,&a=1/2,\\[3pt]
\displaystyle\frac{2\arctan s}{s},\quad s=\sqrt{4a^2-1},
&a>1/2.
\end{cases}
\end{aligned}
$$

$H'(a)$ 在 $a\downarrow0$ 时以对数量级发散。若从 $H(0)$ 出发，就必须把 $\int_0^1 H'(a)\,da$ 看成反常积分。

> [[00 反常积分与含参积分总览|08 · 反常积分与含参积分]]　›　[[费曼积分法]]　·　专题内顺序 **09 / 27**

---
[[互余角配对与正弦对数商积分|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[反正切根式积分与正方形上的对称换序|下一页]]
