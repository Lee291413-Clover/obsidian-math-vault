---
tags:
- math
- 数学分析
- 类型/定义
出处: 数分.docx
原稿段: 130–131
理论块: 渐近分析理论
理论代码: A
aliases:
- "24 Euler 常数与调和和式"
- "15 Euler 常数与调和和式"
块内顺序: 15
块内总数: 45
知识大类: "渐近分析与求和"
大类序号: 9
专题: "调和和式、Euler 常数与对数修正"
专题序号: 3
专题内顺序: 1
专题内总数: 4
顺序: 378
原稿链接: "[数分.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%95%B0%E5%88%86.docx)"
---

## definition

Euler常数,Catalan常数

$$
\gamma:=\mathop{\lim}\limits_{n\to\infty}(\sum\limits_{1}^{n}\frac{1}{k}-\ln n)=0.5772\cdots
$$

## 直观理解

调和和 $H_n=1+1/2+\cdots+1/n$ 与 $\ln n$ 都发散，它们的差却逐渐稳定。极限 $\gamma=\lim_{n\to\infty}(H_n-\ln n)\approx0.57721566$ 称为 Euler–Mascheroni 常数。

## proof

**Step 1**　令 $a_n=H_n-\ln n$，则相邻两项之差为

$$
a_{n+1}-a_n=\frac1{n+1}-\int_n^{n+1}\frac{dt}{t}<0.
$$

**Step 2**　另一方面，将每个区间 $[k,k+1]$ 上的不等式 $\frac1k\ge\int_k^{k+1}\frac{dt}{t}$ 累加，得 $H_n\ge\int_1^{n+1}\frac{dt}{t}=\ln(n+1)>\ln n$。故 $\{a_n\}$ 严格递减且有下界 $0$，极限存在。

## 证明的直观思路

把调和和与积分画在同一坐标系下：由于 $1/t$ 严格递减，每个单位区间上以左、右端点高度作出的矩形面积分别构成该段积分的上界与下界。比较相邻两项之差可证单调性，对整个区间累加则得到下界。

## 复盘

每个单位区间上矩形面积与对数积分之差同号，适合证明单调性。把相邻两端的矩形面积之差作为上界，误差和便能望远镜相消，既保证极限存在，也便于估计剩余误差。

## 补充

### 从存在性到误差估计

若进一步关注收敛速度，在每个小区间 $[k,k+1]$ 上，曲边梯形面积与右端点矩形面积之差不超过两矩形之差 $\frac1k-\frac1{k+1}$。将 $k\ge n$ 的误差累加，由[[望远镜求和]]即得 $0<a_n-\gamma\le1/n$，这相当于把[[积分比较与凝聚判别|积分比较与凝聚判别]]与望远镜求和结合起来。注意 $\gamma$ 与[[Gamma 积分与阶乘|Gamma 积分与阶乘]]中的函数 $\Gamma$ 虽记号相近，但含义不同。

例如取 $n=100$，即使不知道 $\gamma$ 的精确数值，也能立刻断定 $H_{100}-\ln100$ 对 $\gamma$ 的高估不超过 $0.01$。

## 应用和例子

### 阶乘插值在一点的导数
把 $H_N-\log N$ 写进[[02 倒 Gamma 函数的规范乘积与增长阶|倒 Gamma 函数的规范乘积]]，它成为线性指数的系数。由[[03 Gamma 函数的对数导数与 Raabe 积分|对数导数公式]]及 $\Gamma(1)=1$，

$$
-\gamma=\Gamma'(1)=\int_0^\infty e^{-t}\log t\,dt .
$$

零端 $|\log t|/\sqrt t$ 可积，无穷端有指数衰减，故可在 $1$ 附近对参数求导。

### 调和数来自哪些下标

令 $x\downarrow0$，$N=\lfloor1/x\rfloor$。在 $n\le N$ 时，$|\sin(nx)|=nx+O((nx)^3)$，因而
$$
\begin{aligned}
\sum_{n\ge1}\frac{|\sin(nx)|}{n^2}
&=xH_N\\
&+O\!\left(x^3\sum_{n\le N}n\right)
+O\!\left(\sum_{n>N}n^{-2}\right)\\
&=x\log(1/x)+O(x).
\end{aligned}
$$
直接把每项都换成 $nx$ 会引入发散的调和级数。下标 $1/x$ 同时决定了局部展开的适用范围和尾和的大小。

### 二项式与取整函数中的调和数

要求含 $1/k$ 的交错二项式和，用 $\int_0^1 t^{k-1}\,dt$ 代替它，就能先对二项式求和，再将结果展开为有限几何级数。
$$
\sum_{k=1}^n(-1)^{k+1}\binom nk\frac1k
=\int_0^1\frac{1-(1-t)^n}{t}\,dt
=\int_0^1\sum_{j=0}^{n-1}u^j\,du=H_n .
$$

另一个例子中，$g(x)=\lfloor2/x\rfloor-2\lfloor1/x\rfloor$ 虽在零点附近无限次跳跃，取值却只有 $0,1$。在 $[\delta,1]$ 上只有有限个间断点，余段的长度至多为 $\delta$，故任意补一个有限的 $g(0)$ 都可作黎曼积分。令 $t=1/x$，$g(1/t)$ 恰好在每个整数区间的后半段为一。因此
$$
\begin{aligned}
\lim_{n\to\infty}\frac1n\sum_{k=1}^n g(k/n)
&=\int_0^1 g(x)\,dx
=\sum_{j=1}^\infty\left(\frac{2}{2j+1}-\frac1{j+1}\right)\\
&=\lim_{N\to\infty}\left(2H_{2N+1}-H_N-H_{N+1}-1\right)
=2\ln2-1 .
\end{aligned}
$$
最后一步必须保留三个调和数的截断关系，单独取极限会丢失有限的差。

### 调和数第一次超过给定高度

若 $k_n=\min\{j:H_j\ge n\}$，则 $0\le H_{k_n}-n<1/k_n$。代入 $H_k=\ln k+\gamma+O(1/k)$ 得 $\ln k_n=n-\gamma+O(1/k_n)$，故 $k_n\sim e^{n-\gamma}$。再利用 $e^t=1+O(t)$（$t\to0$），
$$
k_n=e^{n-\gamma}\big(1+O(1/k_n)\big)=e^{n-\gamma}+O(1),\qquad
\frac{k_{n+1}}{k_n}\to e .
$$

> [[00 渐近分析与求和总览|09 · 渐近分析与求和]]　›　[[00 渐近分析与求和总览#03 · 调和和式、Euler 常数与对数修正|调和和式、Euler 常数与对数修正]]　·　专题内顺序 **01 / 04**

---
[[数学分析导读|数学分析导读]]　·　[[部分和与对数积分之差：差分分解判收敛|下一页]]
