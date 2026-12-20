---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 方法/渐近分析
  - 细讲
aliases:
  - 周期尖峰核
  - 快速振荡余弦分母的积分极限
  - "33 周期尖峰核的平均：离散化后的Riemann逼近"
  - "09 周期尖峰核的平均：离散化后的Riemann逼近"
理论块: 渐近分析理论
理论代码: A
块内顺序: 9
块内总数: 45
知识大类: "渐近分析与求和"
大类序号: 9
专题: "振荡积分与周期平均"
专题序号: 7
专题内顺序: 4
专题内总数: 5
---

## 命题

对 $n\in\mathbb{N}$，定义周期尖峰权函数

$$
w_n(t):=\frac{\sqrt{n}}{1+n\cos^2(nt)},\qquad 0\le t\le 1.
$$

若函数 $f$ 在 $[0,1]$ 上 Riemann 可积，则成立极限：

$$
\lim_{n\to\infty}\int_0^1 f(t)w_n(t)\,\mathrm{d}t=\int_0^1 f(t)\,\mathrm{d}t. \tag{1}
$$

作变量替换 $t=x/n$，$(1)$ 式也可等价地写为

$$
\lim_{n\to\infty}\frac{1}{\sqrt{n}}\int_0^n\frac{f(x/n)}{1+n\cos^2 x}\,\mathrm{d}x=\int_0^1 f(t)\,\mathrm{d}t. \tag{2}
$$

## 直观理解

与趋于 Dirac $\delta$ 函数的奇异积分核不同，这里的权函数 $w_n(t)$ 并不向单一点集中：$w_n\ge 0$ 以 $\frac{\pi}{n}$ 为周期，每个周期在 $nt\equiv\frac{\pi}{2}\pmod{\pi}$ 处有一个高约 $\sqrt{n}$、宽约 $n^{-3/2}$ 的尖峰，单个周期内的面积约 $\frac{\pi}{n}$；在 $[0,1]$ 上约排列有 $\frac{n}{\pi}$ 个这样的周期，总质量恰趋于 $1$。

因此，$w_n$ 的行为更像一张随着 $n$ 增大而越来越密、总权重均匀分布的求积网格：它在每个小区间 $[a,b]\subset[0,1]$ 上分配的质量都趋于区间长度 $b-a$，从而最终提取出 $f$ 的整体积分平均，而不是某一点的局部函数值。

## 证明

### Step 1：计算单周期质量并估计任意区间的质量分布

由周期性，记单个周期 $[0,\pi/n]$ 上的质量为 $m_n$，作换元 $u=nt$ 并利用对称性与代换 $s=\tan u$：

$$
m_n:=\int_0^{\pi/n}w_n(t)\,\mathrm{d}t=\frac{1}{\sqrt{n}}\int_0^{\pi}\frac{\mathrm{d}u}{1+n\cos^2 u}=\frac{2}{\sqrt{n}}\int_0^{\pi/2}\frac{\mathrm{d}u}{1+n\cos^2 u}=\frac{2}{\sqrt{n}}\int_0^{\infty}\frac{\mathrm{d}s}{s^2+n+1}=\frac{\pi}{\sqrt{n(n+1)}}. \tag{3}
$$

可见 $m_n\sim\frac{\pi}{n}$。对任意子区间 $[a,b]\subset[0,1]$（$0\le a<b\le 1$），同样换元 $u=nt$：

$$
W_n(a,b):=\int_a^b w_n(t)\,\mathrm{d}t=\frac{1}{\sqrt{n}}\int_{na}^{nb}\frac{\mathrm{d}u}{1+n\cos^2 u}.
$$

因被积函数以 $\pi$ 为周期，区间 $[na,nb]$ 内包含 $\frac{n(b-a)}{\pi}+O(1)$ 个完整周期，两端至多剩余两个不完整周期（每段积分均非负且不超过单周期质量 $m_n$）。结合 $(3)$ 式得

$$
W_n(a,b)=\frac{n(b-a)}{\pi}m_n+O(m_n)=\frac{n(b-a)}{\sqrt{n(n+1)}}+O\!\left(\frac{1}{n}\right)\xrightarrow{n\to\infty}b-a. \tag{4}
$$

特别地 $W_n(0,1)\to 1$；由非负性，对充分大的 $n$ 存在一致上界 $W_n(a,b)\le W_n(0,1)\le 2$。

> [!note]- Remark
> 代换 $s=\tan u$ 时，$\cos^2 u=\frac{1}{1+s^2}$ 且 $\mathrm{d}u=\frac{\mathrm{d}s}{1+s^2}$，于是 $\frac{\mathrm{d}u}{1+n\cos^2 u}=\frac{\mathrm{d}s}{1+s^2+n}$，直接化为标准的反正切积分。

### Step 2：通过阶梯函数与 Darboux 夹逼推广到 Riemann 可积函数

定义正线性泛函 $I_n(f):=\int_0^1 f(t)w_n(t)\,\mathrm{d}t$。若 $s=\sum_{j=1}^m c_j\mathbf{1}_{[a_{j-1},a_j)}$ 为 $[0,1]$ 上的阶梯函数，则由 $(4)$ 式及线性性立即有

$$
\lim_{n\to\infty}I_n(s)=\sum_{j=1}^m c_j\lim_{n\to\infty}W_n(a_{j-1},a_j)=\sum_{j=1}^m c_j(a_j-a_{j-1})=\int_0^1 s(t)\,\mathrm{d}t.
$$

现取任意 Riemann 可积函数 $f$ 及任意 $\varepsilon>0$。由 Darboux 可积判别法，存在阶梯函数 $g\le f\le h$ 使 $\int_0^1(h(t)-g(t))\,\mathrm{d}t<\varepsilon$。利用 $w_n\ge 0$ 的保序性，有

$$
I_n(g)\le I_n(f)\le I_n(h).
$$

对 $n$ 取上下极限，并利用 $g,h$ 为阶梯函数时的极限结论：

$$
\int_0^1 g(t)\,\mathrm{d}t\le\liminf_{n\to\infty}I_n(f)\le\limsup_{n\to\infty}I_n(f)\le\int_0^1 h(t)\,\mathrm{d}t.
$$

又 $\int_0^1 g\le\int_0^1 f\le\int_0^1 h$ 且两者之差小于 $\varepsilon$，故 $\limsup_{n\to\infty}|I_n(f)-\int_0^1 f|\le\varepsilon$。由 $\varepsilon>0$ 的任意性即证 $(1)$ 式。

## 证明的直观思路

如果在原始变量 $x$ 中试图把 $\frac{1}{\sqrt{n}(1+n\cos^2 x)}$ 视为固定振幅乘以快速振荡相位来直接套用 Riemann–Lebesgue 引理，就会立刻碰壁：参数 $n$ 同时在控制峰高、峰宽与周期密度，分母本身并不存在固定的 $L^1$ 平均函数。破局之道是先算出单周期面积 $m_n\sim\frac{\pi}{n}$，证明权函数在任意区间 $[a,b]$ 上的质量收敛于长度 $b-a$，再借助阶梯函数与 Darboux 上下和的夹逼直接完成向一切 Riemann 可积函数的过渡。

## 复盘

- **对函数光滑性的极低要求**：证明仅用到 $f$ 的 Riemann 可积性与权函数 $w_n$ 的非负性及均匀质量分布，不需要 $f$ 连续或可微。
- **Darboux 夹逼的边界**：阶梯函数上下夹逼依赖有界性与 Riemann 可积性，不能原样照搬到仅 Lebesgue $L^1$ 可积的无界函数（反例：在尖峰位置 $nt\equiv\frac{\pi}{2}\pmod{\pi}$ 附近集中质量的 $L^1$ 函数可能破坏积分收敛）。
- **周期网格的尺度平衡**：峰高 $\sqrt{n}$、峰宽 $n^{-3/2}$、周期数 $O(n)$，三者乘积 $\sqrt{n}\cdot n^{-3/2}\cdot n=1$ 恰使总质量保持常数 $1$。

## 补充

### 1. 弱收敛与 Fejér 平均视角

在测度论语言中，$(4)$ 式与 $w_n\ge 0$ 表明概率测度列 $\mu_n(\mathrm{d}t)=\frac{w_n(t)}{W_n(0,1)}\,\mathrm{d}t$ 在 $[0,1]$ 上弱收敛于 Lebesgue 测度 $\mathrm{d}t$；而在周期分析中，这等价于以越来越细的周期测度近似均匀分布。

### 2. 联系

- [[Toeplitz定理：趋集中的加权平均保持极限]]：离散序列的加权平均保持极限，而本页是连续区间上周期尖峰测度的平均保持积分。
- [[周期折点核的局部化：整周期与半个尖峰]]：同样面对带有 $\cos^2(nt)$ 分母的周期尖峰核，但当目标改为逼近边界折点或特定点值时，需精细处理整周期与半个尖峰的贡献。

## 自检

设 $f\in R[0,1]$，计算极限 $\lim_{n\to\infty}\int_0^1\frac{n^{1/2}}{1+n\sin^2(nt)}f(t)\,\mathrm{d}t$。

> [!question]- 提示
> 注意 $\sin(nt)=\cos\bigl(nt-\frac{\pi}{2}\bigr)$，仅将尖峰位置平移了半个周期，单周期积分与任意区间质量分布完全不变。

> [!tip]- 答案
> 记 $\tilde w_n(t):=\frac{\sqrt{n}}{1+n\sin^2(nt)}$。对单周期 $[0,\pi/n]$ 同样作换元 $u=nt$ 与 $s=\cot u$，得单周期质量仍为 $\frac{\pi}{\sqrt{n(n+1)}}$，从而对任意 $[a,b]\subset[0,1]$ 仍有 $\int_a^b\tilde w_n(t)\,\mathrm{d}t\to b-a$。由完全相同的 Darboux 夹逼论证，极限仍等于 $\int_0^1 f(t)\,\mathrm{d}t$。

---

> **知识大类**　[[00 渐近分析与求和总览|09 · 渐近分析与求和]]
> **所属专题**　[[00 渐近分析与求和总览#07 · 振荡积分与周期平均|振荡积分与周期平均]]　·　专题内顺序 **04 / 05**
> **专题路线**　上一篇：[[只有Cesàro平均收敛时的伸缩积分：渐近均值接管极限|03 · 只有Cesàro平均收敛时的伸缩积分：渐近均值接管极限]]　｜　下一篇：[[周期折点核的局部化：整周期与半个尖峰|05 · 周期折点核的局部化：整周期与半个尖峰]]　｜　[[数学分析导读|返回专题地图]]
