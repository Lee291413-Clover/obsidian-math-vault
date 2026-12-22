---
tags:
- math
- 数学分析
- 类型/例子
- 费曼积分法
aliases:
- "Raabe 积分公式"
知识大类: "反常积分与含参积分"
大类序号: 8
专题: "费曼积分法"
专题序号: 8
方法分组: "Beta 与 Gamma 函数的参数积分"
专题内顺序: 23
专题内总数: 27
顺序: 360
---

## proposition

$$
\int_1^3\ln\Gamma(x)\,dx=\ln\pi+3\ln2-3.
$$

更一般地，设 $a>0$，则

$$
R(a)=\int_a^{a+1}\ln\Gamma(x)\,dx
=a\ln a-a+\frac12\ln(2\pi).
$$

## 证明

**Step 1**　移动上下限

由[[Gamma 积分与阶乘|Gamma 递推公式]] $\Gamma(a+1)=a\Gamma(a)$ 及[[变限积分与含参求导]]，

$$
R'(a)=\ln\Gamma(a+1)-\ln\Gamma(a)=\ln a .
$$

因此 $R(a)=a\ln a-a+C$。

**Step 2**　用反射公式确定常数

当 $x\downarrow0$ 时，$\ln\Gamma(x)=\ln\Gamma(1+x)-\ln x=-\ln x+o(1)$，故 $R(0)$ 收敛，且 $C=\lim_{a\downarrow0} R(a)=R(0)$。由[[Euler 反射公式]]和[[对数正弦积分与三个换元]]，

$$
\begin{aligned}
2R(0)&=\int_0^1\ln[\Gamma(x)\Gamma(1-x)]\,dx\\
&=\ln\pi-\frac1\pi\int_0^\pi\ln\sin t\,dt
=\ln(2\pi).
\end{aligned}
$$

**Step 3**　拼接两个单位区间

$$
\begin{aligned}
\int_1^3\ln\Gamma(x)\,dx&=R(1)+R(2)\\
&=2\ln2-3+\ln(2\pi)\\
&=\ln\pi+3\ln2-3 .
\end{aligned}
$$

## 证明的直观思路

若在对数内部对 Gamma 函数求导，便要处理 $\Gamma'/\Gamma$。已知的递推式却只比较相距 $1$ 的两个值。因此让积分区间整体平移，导数自动成为两个端点之差，恰好能用递推式。

## 复盘

对一般的 $f$，若 $f(x+h)-f(x)$ 比 $f(x)$ 简单，就考察 $A(x)=\int_x^{x+h}f(t)\,dt$。本题中递推决定变化率，反射决定积分常数。[[03 Gamma 函数的对数导数与 Raabe 积分|Raabe 积分的另一种推导]]还可以从这个平均值研究 Gamma 函数的增长。

> [[00 反常积分与含参积分总览|08 · 反常积分与含参积分]]　›　[[费曼积分法]]　·　专题内顺序 **23 / 27**

---
[[柯西权的对数矩与倒数对称性|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[Gamma 函数的对数导数与指数权对数矩|下一页]]
