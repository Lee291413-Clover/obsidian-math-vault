---
tags:
  - math
  - 数学分析
  - 类型/判别
  - 细讲
知识大类: "极限与连续性"
大类序号: 1
专题: "确界、上下极限与子列"
专题序号: 1
专题内顺序: 3
专题内总数: 6
顺序: 3
---

## theorem

设 $D\subset\mathbb R$ 无上界，$f:D\to\mathbb R$。下列两件事等价。

1. $\lim_{x\to+\infty}f(x)$ 存在且有限。
2. $\forall\varepsilon>0,\ \exists M,\ \forall x,y\in D\cap[M,\infty),\ |f(x)-f(y)|<\varepsilon$。

$D=\mathbb N$ 时即为实数列的 Cauchy 收敛准则。

## 证明

**Step 1**　若极限为 $L$，取 $M$ 使 $x\ge M$ 时 $|f(x)-L|<\varepsilon/2$。则
$$
|f(x)-f(y)|\le |f(x)-L|+|f(y)-L|<\varepsilon.
$$

**Step 2**　反之，先对 $\varepsilon=1$ 取 $M_0$，固定 $y_0\in D\cap[M_0,\infty)$。此时 $|f(x)|\le |f(y_0)|+1$。对整数 $n\ge M_0$ 令
$$
E_n=f(D\cap[n,\infty)),\qquad
I_n=[\inf E_n,\sup E_n].
$$
$E_n$ 非空有界，且 $I_{n+1}\subset I_n$。任给 $\varepsilon>0$，按 $\varepsilon/2$ 取 $M$，则
$$
n\ge\max\{M_0,M\}\quad\Longrightarrow\quad
|I_n|=\sup_{u,v\in E_n}|u-v|\le\varepsilon/2<\varepsilon .
$$
故 $|I_n|\to0$。

> [!note]- Remark
> 区间 $I_n$ 的两个端点都可能不是函数值。例如 $E=(0,1)$ 中任意两点距离都小于 $1$，但这些距离的上确界正好是 $1$。

**Step 3**　由[[单调收敛原理与闭区间套定理|闭区间套定理]]，$\bigcap_n I_n=\{L\}$。于是
$$
x\in D,\quad x\ge n\quad\Longrightarrow\quad
|f(x)-L|\le |I_n|\to0.
$$

## 证明的直观思路

若极限未知，直接估计 $|f(x)-L|$ 连比较的对象都没有。先只比较两项，就能估计包含全部尾部函数值的最小闭区间有多长。这个区间随起点向右移动而缩小，它们的公共点才是要找的极限。

## 复盘

条件中的两个自变量可以任意相距。只比较相邻项会丢掉很长一段上累积的变化。例如 $\sqrt{n+1}-\sqrt n\to0$，而 $\sqrt n$ 发散。

## 可提炼出的技术和思想

把尾部振幅记作 $\omega_n$，先任取两条趋向同一端点的点列。若沿任何这样两条点列的函数值之差都趋零，$\omega_n$ 却不趋零，就在坏的尾部中选出距离仍超过固定正数的一对点。这种[[漂移点列反证法|让检验点随下标移动]]的反证也能检出非一致收敛。

## 应用和例子

对部分和、局部可积函数的变上限积分分别使用准则，得到
$$
\begin{aligned}
\sum_{k\ge1}a_k\text{ 收敛}
&\iff \lim_{n\to\infty}\sup_{p\ge1}
\left|\sum_{k=n+1}^{n+p}a_k\right|=0,\\
\int_a^\infty g(t)\,dt\text{ 收敛}
&\iff \lim_{A\to\infty}\sup_{B>A}
\left|\int_A^B g(t)\,dt\right|=0.
\end{aligned}
$$
同一论证对有限端点也成立，只需将 $D\cap[n,\infty)$ 换成相应的单侧去心邻域。

### 相对增量的上界如何变成绝对上界

设非负连续函数 $f$ 满足 $|f(y)-f(x)|\le g(x)\max_{[x,y]}f$（$y>x$），且 $g\ge0,\ g(x)\to0$。固定 $g(X)<1/2$，在 $[X,y]$ 的最大值点 $z$ 应用条件，得到
$$
M=f(z)\le f(X)+g(X)M\le f(X)+M/2.
$$
若 $z=X$，该式也成立。故整个尾部一致有界，原式右端不超过 $2f(X)g(x)$。由 Cauchy 准则，$f$ 在无穷远有有限极限。

> [[00 极限与连续性总览|01 · 极限与连续性]]　›　[[00 极限与连续性总览#01 · 确界、上下极限与子列|确界、上下极限与子列]]　·　专题内顺序 **03 / 06**

---
[[单调收敛原理与闭区间套定理|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[确界与上下极限|下一页]]
