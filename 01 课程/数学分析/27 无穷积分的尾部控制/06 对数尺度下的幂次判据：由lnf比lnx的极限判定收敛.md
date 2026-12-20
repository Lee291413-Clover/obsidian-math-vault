---
tags:
  - math
  - 数学分析
  - 反常积分
  - 细讲
aliases:
  - 对数尺度的幂次判据
顺序: 339
状态: 已精修
created: 2026-12-18
updated: 2026-12-19
---

## 命题

设 $f>0$ 在 $[a,\infty)$（$a>0$）上局部可积，且极限

$$
p=\lim_{x\to+\infty}\frac{\ln f(x)}{\ln x}\in[-\infty,+\infty]
$$

存在。则：
1. 若 $p<-1$（含 $p=-\infty$），无穷积分 $\int_a^\infty f(x)\,dx$ 收敛；
2. 若 $p>-1$（含 $p=+\infty$），无穷积分 $\int_a^\infty f(x)\,dx=+\infty$；
3. 临界值 $p=-1$ 时积分可能收敛也可能发散。

## 直观理解：

基准幂函数积分 $\int_a^\infty x^q\,dx$ 以 $q=-1$ 为绝对分水岭。比值 $\frac{\ln f(x)}{\ln x}$ 实质上是在**对数坐标下提取 $f(x)$ 的“有效幂指数”**：$f(x)=x^{\ln f(x)/\ln x}$。当有效幂指数在无穷远处严格偏离 $-1$ 时，极限定义允许我们在它与 $-1$ 之间切出一个安全缓冲幂次 $q$，从而在整段尾部上建立一致的幂函数夹逼；而当有效幂指数恰好落在 $-1$ 上时，决定敛散性的对数级修正 $\ln\ln x/\ln x$ 在除以 $\ln x$ 后被彻底抹平，判据因此失效。

## 证明

由于改变有限区间不影响敛散性，不妨设 $a>1$，从而 $\ln x>0$。

### Step 1：收敛情形（$p<-1$）——用更慢衰减的幂函数封顶

若 $p$ 有限且 $p<-1$，在 $(p,-1)$ 内取 $-q$，即取 $q$ 满足 $1<q<-p$（若 $p=-\infty$，任取 $q>1$ 即可）。由极限定义，存在 $X>a$ 使得对一切 $x\ge X$ 有

$$
\frac{\ln f(x)}{\ln x}<-q.
$$

两边同乘正数 $\ln x$ 并取指数，得一致上界

$$
0<f(x)<x^{-q}\qquad(x\ge X).
$$

因为 $q>1$，$\int_X^\infty x^{-q}\,dx<\infty$，由正函数的比较判别法即知 $\int_a^\infty f(x)\,dx<\infty$。

### Step 2：发散情形（$p>-1$）——用更小发散幂次托底

若 $p$ 有限且 $p>-1$，取 $q$ 满足 $-1<q<p$（若 $p=+\infty$，取 $q=0$ 即可）。由极限定义，存在 $X>a$ 使得对一切 $x\ge X$ 有 $\frac{\ln f(x)}{\ln x}>q$，即

$$
f(x)>x^q\qquad(x\ge X).
$$

因为 $q>-1$，$\int_X^\infty x^q\,dx=+\infty$，由 $f>0$ 即知 $\int_a^\infty f(x)\,dx=+\infty$。

### Step 3：临界情形（$p=-1$）——丢失次级对数修正

对 $f_1(x)=\frac{1}{x}$ 与 $f_2(x)=\frac{1}{x(\ln x)^2}$（$x>e$），分别有

$$
\frac{\ln f_1(x)}{\ln x}=-1\longrightarrow -1,\qquad
\frac{\ln f_2(x)}{\ln x}=-1-2\frac{\ln\ln x}{\ln x}\longrightarrow -1,
$$

然而 $\int_e^\infty\frac{dx}{x}=+\infty$，而 $\int_e^\infty\frac{dx}{x(\ln x)^2}=\left[-\frac{1}{\ln x}\right]_e^\infty=1<\infty$。$\square$

> [!note]- Remark
> - **上下极限推广**：即使 $\lim\frac{\ln f(x)}{\ln x}$ 不存在，上述证明仍直接给出：若 $\limsup_{x\to+\infty}\frac{\ln f(x)}{\ln x}<-1$，则积分收敛；若 $\liminf_{x\to+\infty}\frac{\ln f(x)}{\ln x}>-1$，则积分发散。
> - **与局部振荡的兼容**：本判别法不要求 $f$ 单调或连续，只要求 $f>0$ 且局部可积。

## 证明的直观思路

直接做等价无穷小比较需要 $\lim f(x)/x^p$ 存在且非零，条件极严；对数比值 $\frac{\ln f}{\ln x}\to p$ 则宽松得多，哪怕 $f(x)=x^{-2}\ln x$ 或 $x^{-2}e^{\sqrt{\ln x}}$ 也能轻松算出 $p=-2$。其核心机制就是利用 $p\neq -1$ 提供的“开区间余量”，把极限转化为尾部一致成立的不等式 $f(x)<x^{-q}$ 或 $f(x)>x^q$。

## 复盘

本节把幂函数比较判别法推广到了对数尺度上的“有效指数”。当遇到 $p=-1$ 的临界情形时，需要动用更精细的判别工具，例如 [[09 伸缩下的可积性：对数坐标给出指数权比值|09 伸缩下的可积性]] 与 [[10 Bertrand型积分：对数换元揭示两个端点的双重临界|10 Bertrand 型积分]]。

## 补充

### 实例对照：常见函数族的有效幂指数 $p$ 与敛散性

| 函数 $f(x)$（$x\ge e$） | $\frac{\ln f(x)}{\ln x}$ 表达式 | 极限 $p$ | $\int_e^\infty f(x)\,dx$ |
| --- | --- | --- | --- |
| $x^{-3/2}(\ln x)^{100}$ | $-\frac32+100\frac{\ln\ln x}{\ln x}$ | $-\frac32<-1$ | 收敛 |
| $e^{-\sqrt{\ln x}}$ | $-\frac{1}{\sqrt{\ln x}}$ | $0>-1$ | 发散（比任何负幂都慢） |
| $x^{-1/(\ln\ln x)}$ | $-\frac{1}{\ln\ln x}$ | $0>-1$ | 发散 |
| $e^{-(\ln x)^2}=x^{-\ln x}$ | $-\ln x$ | $-\infty<-1$ | 收敛（超多项式衰减） |
| $\frac{1}{x(\ln x)^\alpha}$ | $-1-\alpha\frac{\ln\ln x}{\ln x}$ | $-1$（临界） | $\alpha>1$ 收敛，$\alpha\le 1$ 发散 |

### 推广：次级对数判别法（解决 $p=-1$ 临界情形）

当 $p=-1$ 时，只需把被除掉的 $1/x$ 乘回来，再在 $\ln\ln x$ 尺度上测一次有效指数：

$$
p_1=\lim_{x\to+\infty}\frac{\ln\bigl(x f(x)\bigr)}{\ln\ln x}.
$$

这是因为作换元 $t=\ln x$ 后，积分化为 $\int f(e^t)e^t\,dt$，恰好把本节命题再次应用到函数 $h(t)=e^t f(e^t)$！由此立得：若 $p_1<-1$ 则收敛，若 $p_1>-1$ 则发散；若 $p_1=-1$ 则继续定义 $p_2=\lim\frac{\ln(x\ln x\cdot f(x))}{\ln\ln\ln x}$，依此类推构成无穷阶的**对数比较尺度链**。

### 高阶视角：双对数图（Log–Log Plot）与 Karamata 慢变函数

在工程与物理中，把函数画在双对数坐标系 $(\ln x,\,\ln f(x))$ 上，曲线在无穷远处的渐近斜率就是 $p=\lim\frac{\ln f(x)}{\ln x}$。若 $f(x)=x^p L(x)$ 且 $L(x)$ 满足 $\lim_{x\to\infty}\frac{L(\lambda x)}{L(x)}=1$（**Karamata 慢变函数**，如 $\ln x$、$e^{\sqrt{\ln x}}$），则必有 $\frac{\ln L(x)}{\ln x}\to0$，从而 $p$ 精确刻画了 $f$ 的幂律主阶；只有当 $p=-1$ 时，积分收敛性才完全由慢变因子 $L(x)$ 的精细尾部决定。

### 联系

- [[09 伸缩下的可积性：对数坐标给出指数权比值]]：换元 $t=\ln x$ 后，幂函数 $x^q$ 变成指数函数 $e^{qt}$，本节的“$p<-1$ 判据”在 $t$ 坐标下就是级数/积分的根值判别法。
- [[10 Bertrand型积分：对数换元揭示两个端点的双重临界]]：正是 $p=-1$ 临界区的标准测试模型。
- **无穷级数的对数判别法**：把 $x$ 换成 $n$、$f(x)$ 换成正项通项 $a_n>0$，即得级数判别法 $\lim_{n\to\infty}\frac{\ln(1/a_n)}{\ln n}>1\implies\sum a_n<\infty$。

### 应用：快速判定幂–对数–指数混合核的收敛性

对 $I(\alpha)=\int_2^\infty x^{-\alpha\ln\ln x}\,dx$（$\alpha>0$），直接计算 $\frac{\ln f(x)}{\ln x}=-\alpha\ln\ln x\to -\infty<-1$，无需寻找初等原函数即可一步断定对一切 $\alpha>0$ 收敛；同理对 $\int_2^\infty (\ln x)^{-\ln\ln x}\,dx$，有 $\frac{\ln f(x)}{\ln x}=-\frac{(\ln\ln x)^2}{\ln x}\to 0>-1$，一步断定发散（衰减慢于任意负幂 $x^{-\varepsilon}$）。

## 自检

利用本节判据判断 $\int_2^\infty\frac{(\ln x)^{10}}{x^{3/2}}\sin^2 x\,dx$ 是否收敛（注意 $\sin x$ 有零点时需如何处理？）。

> [!question]- 提示
> $\sin^2 x$ 在 $k\pi$ 处取零导致 $\ln f$ 无定义，该如何放缩去掉 $\sin^2 x$ 再使用对数幂次判据？

> [!tip]- 答案
> **收敛。** 由于 $0\le\sin^2 x\le 1$，被积函数满足 $0\le\frac{(\ln x)^{10}}{x^{3/2}}\sin^2 x\le\frac{(\ln x)^{10}}{x^{3/2}}=:g(x)$。对正函数 $g(x)$ 计算对数比值：
> $$
> \frac{\ln g(x)}{\ln x}=-\frac{3}{2}+10\frac{\ln\ln x}{\ln x}\longrightarrow -\frac{3}{2}<-1,
> $$
> 故 $\int_2^\infty g(x)\,dx<\infty$，由比较判别法原积分收敛。

---

[[05 倒数的积分收敛：原函数的平均必然发散到正无穷|上一页]]　·　[[00 无穷积分的尾部控制|本章目录]]　·　[[07 同敛比较：f与f加f一阶导数的倒数积分|下一页]]　·　[[数学分析导读|数学分析]]

## 相关页面

- [[无穷积分尾部控制与对数尺度判别]]
