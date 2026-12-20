---
tags:
  - math
  - 数学分析
  - 反常积分
  - 单调性
  - 细讲
aliases:
  - 根号测试
  - "13 根号测试：单调趋向零且根号f比x可积推出f可积"
  - "37 根号测试：单调趋向零且根号f比x可积推出f可积"
状态: 已精修
created: 2026-12-18
updated: 2026-12-19
理论块: 定积分理论
理论代码: I
块内顺序: 37
块内总数: 62
知识大类: "反常积分与含参积分"
大类序号: 8
专题: "非负函数的积分判别与临界阶"
专题序号: 1
专题内顺序: 5
专题内总数: 6
---

## 命题

设 $f:[0,\infty)\to[0,\infty)$ 单调递减且 $\lim_{x\to+\infty}f(x)=0$。若

$$
\int_0^\infty g(x)\,dx<\infty,\qquad\text{其中 }g(x)=\sqrt{\frac{f(x)}{x}},
$$

则 $\int_0^\infty f(x)\,dx<\infty$。

## 直观理解

单看函数值大小，在 $f(x)\to 0$ 时有 $\sqrt{f(x)}\gg f(x)$，似乎 $g(x)=\sqrt{f(x)/x}$ 反而比 $f(x)$ 更大，直接比较行不通；但实际上分母里还有一个 $\sqrt{x}$。当 $f(x)\sim x^{-\alpha}$ 时，$g(x)\sim x^{-(\alpha+1)/2}$，两者恰好同在 $\alpha>1$ 时可积——而在抽象函数情形下，**单调递减性**把 $\int g<\infty$ 蕴含的尾部面积约束强行转化成了对 $f$ 衰减速度的硬性压制：利用 $g$ 在尺度区间 $[A/4,A]$ 上的小面积，先压出 $\sqrt{xf(x)}\to 0$，再把 $f$ 拆成“趋零因子 $\sqrt{xf}$”与“已知可积因子 $g$”的乘积，从而一举锁死 $\int f<\infty$。

## 证明

### Step 1：利用尾段积分与单调性压出 $\sqrt{xf(x)}\to 0$

由 $f\ge 0$ 知 $g\ge 0$，且 $\int_0^\infty g(x)\,dx<\infty$。由反常积分的 Cauchy 收敛准则，

$$
\lim_{A\to+\infty}\int_{A/4}^A g(x)\,dx=0.
$$

因为在 $[A/4,A]$ 上 $f$ 单调递减，所以对一切 $x\in[A/4,A]$ 均有 $f(x)\ge f(A)$，从而

$$
\int_{A/4}^A g(x)\,dx\ge\sqrt{f(A)}\int_{A/4}^A x^{-1/2}\,dx=\sqrt{f(A)}\cdot 2\bigl(\sqrt{A}-\sqrt{A/4}\bigr)=\sqrt{Af(A)}.
$$

由于左端趋于 $0$ 且 $\sqrt{Af(A)}\ge 0$，夹逼即得 $\lim_{A\to+\infty}\sqrt{Af(A)}=0$，即

$$
\lim_{x\to+\infty}\sqrt{x f(x)}=0.
$$

### Step 2：乘法分解完成比较判别

对一切 $x>0$，恒有代数分解式

$$
f(x)=\sqrt{x f(x)}\cdot\sqrt{\frac{f(x)}{x}}=\sqrt{x f(x)}\,g(x).
$$

由 Step 1，存在 $X>0$ 使得对一切 $x\ge X$ 均有 $\sqrt{x f(x)}\le 1$，于是

$$
0\le f(x)\le g(x)\qquad(x\ge X).
$$

因为 $\int_X^\infty g(x)\,dx<\infty$，由正函数比较判别法得 $\int_X^\infty f(x)\,dx<\infty$；又 $f$ 在 $[0,X]$ 上单调有界因而常义可积，故 $\int_0^\infty f(x)\,dx<\infty$。

> [!note]- Remark
> - **为何选区间 $[A/4,A]$**：对于任意固定比例 $r\in(0,1)$，在 $[rA,A]$ 上积分 $x^{-1/2}$ 都等于 $2(1-\sqrt{r})\sqrt{A}$；取 $r=1/4$ 只是为了让常数系数 $2(1-1/2)$ 恰好等于 $1$，计算最简洁。
> - **逆命题不成立**：取 $f(x)=\frac{1}{(x+e)(\ln(x+e))^2}$，它正、单调递减趋于 $0$ 且 $\int_0^\infty f(x)\,dx=\frac{1}{\ln e}=1<\infty$；然而 $g(x)=\frac{1}{\sqrt{x(x+e)}\,\ln(x+e)}\sim\frac{1}{x\ln x}$，其无穷积分发散。这说明在单调递减前提下，$g$ 可积是比 $f$ 可积**严格更强**的条件。
> - **其实不需要预先假设 $\lim_{x\to+\infty}f(x)=0$**：只要 $f\ge 0$ 单调递减且 $\int_0^\infty\sqrt{f(x)/x}\,dx<\infty$，Step 1 就已经直接推出了 $xf(x)\to 0$，从而自动蕴含 $f(x)\to 0$。

## 证明的直观思路

看到已知 $\sqrt{f(x)/x}$ 可积而要推 $f(x)$ 可积，最自然的代数桥梁就是恒等式 $f(x)=\sqrt{xf(x)}\cdot\sqrt{f(x)/x}$。要让这个乘法分解生效，只需证明前面的系数 $\sqrt{xf(x)}$ 在无穷远处有界（甚至趋于零），而这恰好可以通过在尺度区间 $[A/4,A]$ 上用单调性将 $f(x)$ 统一换成右端点最小值 $f(A)$ 来直接兑现。

## 复盘

本节与 [[单调尾部衰减：x乘函数值与多一个对数因子]] 遥相呼应：在 03 节中我们用 $\int f<\infty$ 配合单调性推出 $xf(x)\to 0$；而在本节中，我们用 $\int\sqrt{f/x}<\infty$ 配合单调性同样先推出 $xf(x)\to 0$，并反过来锁死 $\int f<\infty$。下一节我们将回到振荡积分，考察周期零均值因子的条件收敛。

## 补充

### 边界辨析：条件删减后的反例与临界幂次

| 条件改动 | 结论是否仍成立 | 机制或反例 |
| --- | --- | --- |
| 去掉“$f$ 单调递减”（保留 $f\ge 0$ 连续且 $f(x)\to 0$） | **不成立** | 在 $x_n=2^n$ 处取高 $1/n$、底宽 $1$ 的窄三角峰：$\int f\sim\sum 1/n=\infty$，而 $\int\sqrt{f/x}\sim\sum n^{-1/2}2^{-n/2}<\infty$ |
| 逆命题：$g$ 可积 $\Leftarrow f$ 可积（单调递减） | **不成立** | $f(x)=\frac{1}{(x+e)\ln^2(x+e)}$ 可积，但 $\sqrt{f/x}\sim\frac{1}{x\ln x}$ 发散 |
| 将 $g(x)$ 改为 $\frac{f(x)^{1/p}}{x^{1-1/p}}$（$p>1$） | **成立** | 同样可得 $\bigl(x f(x)\bigr)^{1/p}\to 0$，再拆成 $(xf)^{(p-1)/p}\cdot g$ |

### 推广：一般 $L^p$ 幂次根号测试与包含链

1. **一般 $p$ 次根号测试**：设 $f:[0,\infty)\to[0,\infty)$ 单调递减，$p>1$。若
   $$
   \int_0^\infty \frac{f(x)^{1/p}}{x^{1-1/p}}\,dx<\infty,
   $$
   则 $\int_0^\infty f(x)\,dx<\infty$。证明完全平行：在 $[2^{-p}A,A]$ 上积分 $x^{1/p-1}$ 得 $p(1-2^{-(p-1)})A^{1/p}$，从而推出 $\bigl(Af(A)\bigr)^{1/p}\to 0$；再利用恒等式
   $$
   f(x)=\bigl(xf(x)\bigr)^{1-1/p}\cdot\frac{f(x)^{1/p}}{x^{1-1/p}}
   $$
   即由比较判别法得证（本节命题对应 $p=2$ 的情形）。
2. **与 $xf(x)\to 0$ 的包含链**：对单调递减函数 $f\ge 0$，存在严格不可逆的蕴含链
   $$
   \int_0^\infty\sqrt{\frac{f(x)}{x}}\,dx<\infty \implies \int_0^\infty f(x)\,dx<\infty \implies xf(x)\to 0,
   $$
   第二个箭头不可逆的反例是 $f(x)=\frac{1}{(x+e)\ln(x+e)}$。

### 高阶视角：Lorentz 空间与尺度不变测度 $\frac{dx}{x}$

在实分析的插值理论中，单调递减函数满足 $\int_0^\infty x^{1/p-1}f(x)^{1/p}\,dx<\infty$ 刻画的是 **Lorentz 空间**的强嵌入性质。换到乘法群 Haar 测度 $\frac{dx}{x}$ 来看，条件 $\int\sqrt{f/x}\,dx=\int\sqrt{xf(x)}\,\frac{dx}{x}<\infty$ 意味着有效密度 $xf(x)$ 在对数尺度下属于 $L^{1/2}\bigl(\frac{dx}{x}\bigr)$，而 $\int f(x)\,dx=\int(xf(x))\,\frac{dx}{x}<\infty$ 只是要求 $xf(x)$ 属于 $L^1\bigl(\frac{dx}{x}\bigr)$。对于有界且趋于零的函数，$L^{1/2}$ 自然严格强于 $L^1$。

### 联系

- [[单调尾部衰减：x乘函数值与多一个对数因子]]：同样在 $[A/2,A]$ 或 $[A/4,A]$ 上利用单调性把局部积分转化为点态上界 $xf(x)\to 0$。
- **离散级数的对应版本**：若正数列 $a_n$ 单调递减且 $\sum_{n=1}^\infty\sqrt{\frac{a_n}{n}}<\infty$，则必有 $\sum_{n=1}^\infty a_n<\infty$（证明完全相同：由 Cauchy 准则 $\sum_{k=n+1}^{2n}\sqrt{a_k/k}\ge\sqrt{a_{2n}}\sum_{k=n+1}^{2n}k^{-1/2}\gtrsim\sqrt{2na_{2n}}\to 0$，从而最终有 $a_n\le\sqrt{a_n/n}$）。

### 应用：快速判断未知单调递减函数的可积性

在微分方程或渐近估计中，若已知非负递减解 $f(x)$ 满足 $\int_1^\infty\sqrt{f(x)/x}\,dx<\infty$，无需先求出 $f(x)$ 的显式衰减阶，即可直接应用本节根号测试断定 $f\in L^1[0,\infty)$ 且 $f(x)=o(1/x)$。

## 自检

如果去掉条件中的“$f$ 单调递减”（只保留 $f\ge 0$ 连续且 $f(x)\to 0$），命题是否仍然成立？

> [!question]- 提示
> 若要让 $\int f=\infty$ 而 $\int\sqrt{f/x}<\infty$，在尖峰处必须满足 $\sqrt{f/x}\ll f$，即 $x f(x)\gg 1$。在 $f(x)\to 0$ 的约束下，只要让尖峰的位置 $x_n$ 增长得比 $1/f(x_n)$ 快得多即可。

> [!tip]- 答案
> **不成立。** 取尖峰位置 $x_n=2^n$，峰高 $h_n=\frac{1}{n}\to 0$，在每个 $[2^n, 2^n+1]$ 上放置底宽为 $1$、高为 $1/n$ 的连续三角峰（其余地方为 $0$）。此时：
> - $f(x)\ge 0$ 连续且 $\lim_{x\to+\infty}f(x)=0$；
> - $\int_0^\infty f(x)\,dx=\sum_{n=1}^\infty\frac{1}{2n}=+\infty$；
> - $\int_0^\infty\sqrt{\frac{f(x)}{x}}\,dx\le\sum_{n=1}^\infty\sqrt{\frac{1/n}{2^n}}\cdot 1=\sum_{n=1}^\infty\frac{1}{\sqrt{n}\,2^{n/2}}<\infty$。
> 
> 单调性恰恰通过禁止在 $x_n=2^n$ 处孤立突起（必须把高度 $1/n$ 一直保持到 $[1,2^n]$ 整段区间），才阻止了这种反例。

---

> **知识大类**　[[00 反常积分与含参积分总览|08 · 反常积分与含参积分]]
> **所属专题**　[[00 反常积分与含参积分总览#01 · 非负函数的积分判别与临界阶|非负函数的积分判别与临界阶]]　·　专题内顺序 **05 / 06**
> **专题路线**　上一篇：[[伸缩下的可积性：对数坐标给出指数权比值|04 · 伸缩下的可积性：对数坐标给出指数权比值]]　｜　下一篇：[[同敛比较：f与f加f一阶导数的倒数积分|06 · 同敛比较：f与f加f一阶导数的倒数积分]]　｜　[[数学分析导读|返回专题地图]]

## 相关页面

- [[无穷积分尾部控制与对数尺度判别]]
