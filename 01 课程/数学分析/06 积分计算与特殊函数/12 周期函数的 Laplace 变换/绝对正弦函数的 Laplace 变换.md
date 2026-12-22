---
tags:
  - math
  - 数学分析
  - 类型/命题
  - 方法/级数展开
  - 细讲
aliases:
  - "绝对值正弦的拉普拉斯积分：逐周期复制并求公比"
  - 绝对值正弦的拉普拉斯积分
  - 带绝对值正弦的指数积分
  - "05 绝对值正弦的拉普拉斯积分：逐周期复制并求公比"
  - "52 绝对值正弦的拉普拉斯积分：逐周期复制并求公比"
理论块: 定积分理论
理论代码: I
块内顺序: 52
块内总数: 62
知识大类: "积分计算与特殊函数"
大类序号: 6
专题: "周期函数的 Laplace 变换"
专题序号: 12
专题内顺序: 2
专题内总数: 2
顺序: 263
---

## proposition

对任意参数 $\alpha>0$，反常积分 $\int_0^\infty e^{-\alpha x}|\sin x|\,\mathrm{d}x$ 收敛，且其值为

$$
\int_0^\infty e^{-\alpha x}|\sin x|\,\mathrm{d}x=\frac{1+e^{-\alpha\pi}}{(1+\alpha^2)(1-e^{-\alpha\pi})}.
$$

特别地，当 $\alpha=1$ 时，

$$
\int_0^\infty e^{-x}|\sin x|\,\mathrm{d}x=\frac{e^\pi+1}{2(e^\pi-1)}.
$$

## 直观理解

这里的张力在于**绝对值破坏了 $\sin x$ 的光滑性与全局原函数结构**与**周期性配合指数衰减将无限积分折叠为等比级数**之间的转化。因为 $|\sin x|$ 在每个 $x=k\pi$ 处都有尖点，无法直接对整个 $[0,\infty)$ 用一次分部积分求值；然而，正弦函数在每个半周期 $[n\pi,(n+1)\pi]$ 上取绝对值后的形状完全相同，指数函数 $e^{-\alpha x}$ 每跨过一个半周期 $\pi$ 也只是整体乘上固定衰减因子 $e^{-\alpha\pi}$。这种几何自相似性把一条无穷区间上的不可微积分，精确地拆成单段积分 $J(\alpha)$ 与等比级数 $\sum_{n=0}^\infty e^{-n\alpha\pi}$ 的乘积。

## proof

**Step 1**　按周期分段并利用 Tonelli 定理交换积分与求和

由于被积函数满足 $0\le e^{-\alpha x}|\sin x|\le e^{-\alpha x}$ 且 $\int_0^\infty e^{-\alpha x}\,\mathrm{d}x=\frac{1}{\alpha}<\infty$，该反常积分绝对收敛。将 $[0,\infty)$ 划分为半周期区间 $[n\pi,(n+1)\pi]$（$n=0,1,2,\dots$）。因为每一段上被积函数非负，由 Tonelli 定理可直接交换求和与积分：

$$
\int_0^\infty e^{-\alpha x}|\sin x|\,\mathrm{d}x=\sum_{n=0}^{\infty}\int_{n\pi}^{(n+1)\pi}e^{-\alpha x}|\sin x|\,\mathrm{d}x.
$$

**Step 2**　平移变量分离公比与基准周期积分

在第 $n$ 段区间 $[n\pi,(n+1)\pi]$ 上作平移换元 $x=n\pi+t$（$0\le t\le\pi$）。此时 $e^{-\alpha x}=e^{-n\alpha\pi}e^{-\alpha t}$，且 $|\sin(n\pi+t)|=|(-1)^n\sin t|=\sin t$（因为 $t\in[0,\pi]$ 时 $\sin t\ge 0$）。于是每段积分都与基准积分成正比：

$$
\int_{n\pi}^{(n+1)\pi}e^{-\alpha x}|\sin x|\,\mathrm{d}x=e^{-n\alpha\pi}J(\alpha),\qquad J(\alpha)=\int_0^\pi e^{-\alpha t}\sin t\,\mathrm{d}t.
$$

**Step 3**　计算基准积分并求等比级数之和

对 $J(\alpha)$ 作两次分部积分求得原函数，从而

$$
J(\alpha)=\left[-\frac{e^{-\alpha t}(\alpha\sin t+\cos t)}{1+\alpha^2}\right]_0^\pi=\frac{1+e^{-\alpha\pi}}{1+\alpha^2}.
$$

> [!note]- Remark
> 若改用欧拉公式 $\sin t=\operatorname{Im}(e^{it})$ 计算 $J(\alpha)$，只需一次复指数积分 $\operatorname{Im}\int_0^\pi e^{(-\alpha+i)t}\,\mathrm{d}t=\operatorname{Im}\frac{-e^{-\alpha\pi}-1}{-\alpha+i}=\frac{1+e^{-\alpha\pi}}{1+\alpha^2}$，可避免分部积分中的符号失误。

由于 $\alpha>0$，几何公比 $e^{-\alpha\pi}<1$，等比级数收敛，故

$$
\int_0^\infty e^{-\alpha x}|\sin x|\,\mathrm{d}x=J(\alpha)\sum_{n=0}^{\infty}e^{-n\alpha\pi}=\frac{1+e^{-\alpha\pi}}{(1+\alpha^2)(1-e^{-\alpha\pi})}.
$$

取 $\alpha=1$，分子分母同乘 $e^\pi$ 即得 $\frac{e^\pi+1}{2(e^\pi-1)}$。

## 证明的直观思路

若试图直接对 $\int_0^\infty e^{-\alpha x}|\sin x|\,\mathrm{d}x$ 整体作分部积分，在无穷多个尖点 $x=n\pi$ 处导数不连续会导致边界项反复累积，难以一次收束。

破局的关键在于**顺应 $|\sin x|$ 的周期结构，在尖点处把积分拆开**。一旦切分到单个半周期 $[n\pi,(n+1)\pi]$ 内部，绝对值号自动脱去，同时指数函数 $e^{-\alpha x}$ 的平移不变性把 $n$ 的依赖完全剥离为公比 $e^{-n\alpha\pi}$，把所有计算压缩进唯一的一次基本积分 $J(\alpha)$ 中。

## 复盘

对比不带绝对值的 Laplace 积分：当 $\alpha=1$ 时，$\int_0^\infty e^{-x}\sin x\,\mathrm{d}x=\frac{1}{2}$。因为正半周期与负半周期在积分中相互抵消，而取绝对值后所有半周期同向叠加，结果 $\frac{e^\pi+1}{2(e^\pi-1)}$ 严格大于 $\frac{1}{2}$（当 $\alpha\to 0^+$ 时，不带绝对值的积分趋于 $1$，而带绝对值的积分以 $\frac{2}{\alpha\pi}$ 的速度发散到无穷）。

## 可提炼出的技术和思想

- [[含参积分的升维构造：微分闭环与坐标旋转]]　用 $|\sin x|$ 的周期 $\pi$ 将 Laplace 积分写成单个周期积分与等比级数的乘积。

## 应用和例子

**练习**

不重新计算基准积分，如何利用分段思路直接求出 $\int_0^\infty e^{-x}\sin x\,\mathrm{d}x=\frac{1}{2}$？

> [!question]- 提示
> 在 $[n\pi,(n+1)\pi]$ 上 $\sin(n\pi+t)=(-1)^n\sin t$，观察不取绝对值时等比级数的公比如何变化。

> [!tip]- 答案
> 按同样分段，第 $n$ 段积分为 $(-1)^n e^{-n\pi}J(1)$，其中 $J(1)=\frac{1+e^{-\pi}}{2}$。求和得 $\frac{1+e^{-\pi}}{2}\sum_{n=0}^\infty (-e^{-\pi})^n=\frac{1+e^{-\pi}}{2(1+e^{-\pi})}=\frac{1}{2}$，与直接分部积分的结果完全一致。

> [[00 积分计算与特殊函数总览|06 · 积分计算与特殊函数]]　›　[[00 积分计算与特殊函数总览#12 · 周期函数的 Laplace 变换|周期函数的 Laplace 变换]]　·　专题内顺序 **02 / 02**

---
[[周期函数的拉普拉斯积分：相邻周期按几何比衰减|上一页]]　·　[[数学分析导读|数学分析导读]]
