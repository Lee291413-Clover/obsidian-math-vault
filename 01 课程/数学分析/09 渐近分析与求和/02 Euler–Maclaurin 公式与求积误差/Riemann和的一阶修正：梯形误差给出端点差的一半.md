---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 方法/泰勒展开
  - 细讲
aliases:
  - Riemann和的一阶修正
  - 右端点求积偏差
  - 梯形误差的O(n^-2)阶
  - "21 Riemann和的一阶修正：梯形误差给出端点差的一半"
  - "12 Riemann和的一阶修正：梯形误差给出端点差的一半"
理论块: 渐近分析理论
理论代码: A
块内顺序: 12
块内总数: 45
知识大类: "渐近分析与求和"
大类序号: 9
专题: "Euler–Maclaurin 公式与求积误差"
专题序号: 2
专题内顺序: 4
专题内总数: 5
---

## 命题

设 $f\in C^2[0,1]$，记步长 $h=\frac{1}{n}$，右端点 Riemann 和记为 $T_n:=\frac{1}{n}\sum_{k=1}^{n}f\!\left(\frac{k}{n}\right)$。则成立渐近展开

$$
\frac{1}{n}\sum_{k=1}^{n}f\!\left(\frac{k}{n}\right)=\int_0^1 f(x)\,\mathrm{d}x+\frac{f(1)-f(0)}{2n}+O\!\left(\frac{1}{n^2}\right), \tag{1}
$$

等价地有极限式

$$
\lim_{n\to\infty}n\left(\frac{1}{n}\sum_{k=1}^{n}f\!\left(\frac{k}{n}\right)-\int_0^1 f(x)\,\mathrm{d}x\right)=\frac{f(1)-f(0)}{2}. \tag{2}
$$

若仅假设 $f\in C^1[0,1]$，$(2)$ 式依然成立（此时余项为 $o(1/n)$）；而在 $f\in C^2[0,1]$ 下，梯形求积公式 $T_{\mathrm{trap}}=T_n-\frac{h}{2}\bigl[f(1)-f(0)\bigr]$ 恰好消去 $O(1/n)$ 一阶偏差，使误差提升至 $O(1/n^2)$。

## 直观理解：
以线性函数 $f(x)=x$ 为例，右端点和为 $\frac{1}{n}\sum_{k=1}^n\frac{k}{n}=\frac{1}{2}+\frac{1}{2n}$，与积分 $\frac{1}{2}$ 相比恰好高出 $\frac{1}{2n}$。对一般光滑函数，在每个宽度为 $h=1/n$ 的小区间 $[x_{k-1},x_k]$ 上，用右端点值 $f(x_k)$ 代替曲线时，切线斜率 $f'(x_k)$ 会在矩形与曲边梯形之间留下一个面积约为 $\frac{1}{2}h^2 f'(x_k)$ 的“小直角三角形”。

单个小区间上的三角形误差虽只有 $O(h^2)$，但 $n$ 个区间累加起来便放大成 $O(h)=O(1/n)$ 的总偏差：$
\frac{h}{2}\sum_{k=1}^n f'(x_k)h\approx\frac{h}{2}\int_0^1 f'(x)\,\mathrm{d}x=\frac{f(1)-f(0)}{2n}$。所有内部起伏都在导数积分中相互抵消，最终只有两个端点的函数值之差 $f(1)-f(0)$ 决定一阶误差。

## 证明

### Step 1：在每个小区间右端点作带积分余项的 Taylor 展开

令 $x_k=kh$、$I_k=[x_{k-1},x_k]$（$k=1,\dots,n$）。因为 $f\in C^2[0,1]$，在每个区间 $I_k$ 上把 $f(x)$ 在右端点 $x_k$ 处作一阶 Taylor 展开并附带积分余项：

$$
f(x)=f(x_k)+(x-x_k)f'(x_k)+R_k(x),
\qquad
R_k(x)=\int_{x_k}^{x}(x-t)f''(t)\,\mathrm{d}t.
$$

记 $M:=\|f''\|_{\infty}=\max_{t\in[0,1]}|f''(t)|$。当 $x\in I_k$ 时，$t$ 介于 $x$ 与 $x_k$ 之间，故

$$
|R_k(x)|\le M\int_x^{x_k}(t-x)\,\mathrm{d}t=\frac{M}{2}(x_k-x)^2.
$$

> [!note]- Remark
> 这里选择在右端点 $x_k$ 处展开而非中点或左端点，是为了让常数项直接对应右端点 Riemann 和中的采样值 $f(x_k)$；一次项 $(x-x_k)f'(x_k)$ 则是“小三角形”偏差的精确代数表达。

### Step 2：逐段积分并控制二次余项总和

将展开式在 $I_k=[x_{k-1},x_k]$ 上积分。常数项给出 $hf(x_k)$，一次项积分精确为

$$
\int_{x_{k-1}}^{x_k}(x-x_k)\,\mathrm{d}x=-\frac{h^2}{2},
$$

因此

$$
\int_{I_k}f(x)\,\mathrm{d}x=hf(x_k)-\frac{h^2}{2}f'(x_k)+\int_{I_k}R_k(x)\,\mathrm{d}x. \tag{3}
$$

对其中的余项积分，单段估计为

$$
\left|\int_{I_k}R_k(x)\,\mathrm{d}x\right|
\le \frac{M}{2}\int_{x_{k-1}}^{x_k}(x_k-x)^2\,\mathrm{d}x
=\frac{Mh^3}{6}.
$$

对 $k=1,\dots,n$ 求和并利用 $nh=1$，全部 $n$ 段余项的总贡献满足

$$
\left|\sum_{k=1}^{n}\int_{I_k}R_k(x)\,\mathrm{d}x\right|\le n\cdot\frac{Mh^3}{6}=\frac{Mh^2}{6}=O(h^2).
$$

> [!note]- Remark
> 单段余项原本是 $O(h^3)$，经 $n=1/h$ 段累加后只损失一阶变为 $O(h^2)$；而一次项每段为 $O(h^2)$，累加后恰好成为 $O(h)$ 主导项。

### Step 3：将导数 Riemann 和化为端点差并导出梯形误差

将 $(3)$ 式对 $k=1,\dots,n$ 求和，注意到 $T_n=h\sum_{k=1}^n f(x_k)$，可得

$$
\int_0^1 f(x)\,\mathrm{d}x=T_n-\frac{h}{2}\left(h\sum_{k=1}^{n}f'(x_k)\right)+O(h^2),
$$

即

$$
T_n-\int_0^1 f(x)\,\mathrm{d}x=\frac{h}{2}\left(h\sum_{k=1}^{n}f'(x_k)\right)+O(h^2). \tag{4}
$$

再把同样的思路应用于连续函数 $f'\in C^1[0,1]$：由于 $f''$ 有界，$f'$ 的右端点 Riemann 和满足

$$
h\sum_{k=1}^{n}f'(x_k)=\int_0^1 f'(x)\,\mathrm{d}x+O(h)=f(1)-f(0)+O(h).
$$

将其代回 $(4)$ 式，得

$$
T_n-\int_0^1 f(x)\,\mathrm{d}x=\frac{h}{2}\bigl(f(1)-f(0)+O(h)\bigr)+O(h^2)=\frac{f(1)-f(0)}{2n}+O\!\left(\frac{1}{n^2}\right),
$$

即得 $(1)$ 与 $(2)$。最后，梯形公式满足

$$
T_{\mathrm{trap}}=\frac{h}{2}\sum_{k=1}^{n}\bigl[f(x_{k-1})+f(x_k)\bigr]=T_n-\frac{h}{2}\bigl[f(1)-f(0)\bigr],
$$

从而 $T_{\mathrm{trap}}-\int_0^1 f(x)\,\mathrm{d}x=O(h^2)=O(1/n^2)$。

> [!note]- Remark
> 若将本步中的 $h\sum f'(x_k)$ 仅用连续性估计为 $f(1)-f(0)+o(1)$，则得到 $O(1/n)$ 主项与 $o(1/n)$ 余项；利用 $f'\in C^1[0,1]$ 进一步写出 $O(h)$ 偏差，便立即把总余项精确锁定为 $O(1/n^2)$。

## 证明的直观思路

证明通过“逐段 Taylor 展开 + 导数和再积分”揭示误差结构：在每段上把 $f(x)$ 拆成右端点常数、切线一次项与二次余项，积分后一次项累积出 $\frac{h}{2}\cdot\bigl(h\sum f'(x_k)\bigr)$。其中括号内的部分恰好是 $f'$ 的 Riemann 和，因此自动收敛到净增量 $f(1)-f(0)$，而梯形法正是通过减去端点的半步长差 $\frac{h}{2}[f(1)-f(0)]$ 把这层一阶误差彻底抵消。

## 复盘

- **一阶误差的真正来源**：误差的主导项不来自内部任意采样点，而来自每个小区间上切线倾斜造成的三角形偏差，累加后经由导数积分只读出两端点之差 $f(1)-f(0)$。
- **梯形法提升一阶精度的几何本质**：右端点矩形法偏差为 $\frac{f(1)-f(0)}{2n}$，左端点矩形法偏差为 $-\frac{f(1)-f(0)}{2n}$，二者取平均即得梯形法，一阶误差正好正负抵消。
- **周期函数或端点相等时的退化**：当 $f(1)=f(0)$ 时一阶项系数为零，右端点 Riemann 和自动退化为 $O(1/n^2)$ 精度，这与 [[二阶欧拉–麦克劳林公式：周期Bernoulli核与梯形修正|二阶欧拉–麦克劳林公式]] 中周期边界项相消的机制完全一致。

## 补充

### 1. 与一阶欧拉–麦克劳林公式的直接对应

对 $g(t)=f(t/n)$ 在整数区间 $[0,n]$ 上应用 [[一阶欧拉–麦克劳林公式：用锯齿核把求和与积分连接起来|一阶欧拉–麦克劳林公式]]，有

$$
\sum_{k=0}^{n}f\!\left(\frac{k}{n}\right)=\int_0^n f\!\left(\frac{t}{n}\right)\mathrm{d}t+\frac{f(0)+f(1)}{2}+\frac{1}{n}\int_0^n b_1(t)f'\!\left(\frac{t}{n}\right)\mathrm{d}t.
$$

两边减去 $f(0)$ 并同除以 $n$，立即得到梯形公式的精确恒等式：

$$
T_{\mathrm{trap}}-\int_0^1 f(x)\,\mathrm{d}x=\frac{1}{n}\int_0^1 b_1(nx)f'(x)\,\mathrm{d}x.
$$

若 $f\in C^2[0,1]$，对该积分再分部积分一次（即引入周期 Bernoulli 核 $b_2$），便直接导出 $T_{\mathrm{trap}}-\int_0^1 f(x)\,\mathrm{d}x=\frac{f'(1)-f'(0)}{12n^2}+O(n^{-3})$。

### 2. 中点 Riemann 和的二阶精度对比

若改取区间中点 $m_k=\frac{x_{k-1}+x_k}{2}$ 作中点 Riemann 和 $M_n:=h\sum_{k=1}^n f(m_k)$，在中点处作 Taylor 展开时，一次项 $(x-m_k)f'(m_k)$ 在对称区间 $I_k$ 上的积分天然为零。因此中点法无需任何端点修正，误差直接就是 $O(1/n^2)$，且主系数 $-\frac{f'(1)-f'(0)}{24n^2}$ 的绝对值只有梯形法误差主系数的一半。

### 3. 光滑性降为 $C^1[0,1]$ 时的适用边界

若仅设 $f\in C^1[0,1]$，在每个区间 $I_k$ 上用 Lagrange 中值定理可得 $f(x)-f(x_k)=(x-x_k)f'(\xi_k(x))$，利用 $f'$ 的一致连续性可知 $\sup_{I_k}|f'(\xi)-f'(x_k)|=o(1)$。从而 $(2)$ 式依然成立，但余项只能保证 $o(1/n)$ 而不能保证 $O(1/n^2)$。

## 自检

设 $f\in C^2[0,1]$，求中点 Riemann 和与右端点 Riemann 和之差的渐近主项：

$$
\lim_{n\to\infty} n\left(\frac{1}{n}\sum_{k=1}^{n}f\!\left(\frac{k-\frac{1}{2}}{n}\right)-\frac{1}{n}\sum_{k=1}^{n}f\!\left(\frac{k}{n}\right)\right).
$$

> [!question]- 提示
> 分别写出中点法 $M_n$ 与右端点法 $T_n$ 关于 $\int_0^1 f(x)\,\mathrm{d}x$ 的渐近展开，再相减。

> [!tip]- 答案
> 对 $f\in C^2[0,1]$，中点法满足 $M_n=\int_0^1 f(x)\,\mathrm{d}x+O(n^{-2})$，而由本节 $(1)$ 式有 $T_n=\int_0^1 f(x)\,\mathrm{d}x+\frac{f(1)-f(0)}{2n}+O(n^{-2})$。两式相减得
>
> $$
> M_n-T_n=-\frac{f(1)-f(0)}{2n}+O\!\left(\frac{1}{n^2}\right),
> $$
>
> 因此所求极限为 $\frac{f(0)-f(1)}{2}$。

---

> **知识大类**　[[00 渐近分析与求和总览|09 · 渐近分析与求和]]
> **所属专题**　[[00 渐近分析与求和总览#02 · Euler–Maclaurin 公式与求积误差|Euler–Maclaurin 公式与求积误差]]　·　专题内顺序 **04 / 05**
> **专题路线**　上一篇：[[任意阶欧拉–麦克劳林公式：Bernoulli数与积分余项|03 · 任意阶欧拉–麦克劳林公式：Bernoulli数与积分余项]]　｜　下一篇：[[二重Riemann和的一阶修正：两个方向边界偏差相加|05 · 二重Riemann和的一阶修正：两个方向边界偏差相加]]　｜　[[数学分析导读|返回专题地图]]
