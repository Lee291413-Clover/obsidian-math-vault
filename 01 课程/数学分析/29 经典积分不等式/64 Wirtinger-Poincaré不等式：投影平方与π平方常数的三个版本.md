---
tags:
  - math
  - 数学分析
  - 积分不等式
  - 细讲
顺序: 432
状态: 待审
created: 2026-12-18
updated: 2026-12-18
---

## 命题

通过奇偶延拓与周期化将 $[a,b]$ 上的 $C^1$ 函数展开为 Fourier 级数，再利用 Parseval 等式比较系数平方与谐波能量，一举确立无边界约束、周期边界、两端零值三种一维 Wirtinger–Poincaré 不等式及其由最低允许频率决定的 $\pi^2$ 最优常数。

设 $f\in C^1[a,b]$，记区间长度 $L=b-a$，平均值为 $\bar f=\frac1L\int_a^b f(x)\,dx$。则按边界条件不同，成立以下三个最优不等式：

1. **自由端点（一般 $C^1$ 函数）**：
   $$
   \int_a^b \bigl(f(x)-\bar f\bigr)^2\,dx = \int_a^b f(x)^2\,dx - \frac1L\left(\int_a^b f(x)\,dx\right)^2 \le \frac{L^2}{\pi^2}\int_a^b |f'(x)|^2\,dx,
   $$
   等号成立当且仅当 $f(x)=c_1+c_2\cos\frac{\pi(x-a)}{L}$。
2. **周期端点（$f(a)=f(b)$）**：
   $$
   \int_a^b f(x)^2\,dx - \frac1L\left(\int_a^b f(x)\,dx\right)^2 \le \frac{L^2}{4\pi^2}\int_a^b |f'(x)|^2\,dx,
   $$
   等号成立当且仅当 $f(x)=c_1+c_2\cos\frac{2\pi(x-a)}{L}+c_3\sin\frac{2\pi(x-a)}{L}$。
3. **两端零值（$f(a)=f(b)=0$）**：
   $$
   \int_a^b f(x)^2\,dx \le \frac{L^2}{\pi^2}\int_a^b |f'(x)|^2\,dx,
   $$
   等号成立当且仅当 $f(x)=c\sin\frac{\pi(x-a)}{L}$。

## 直观理解

去掉均值后的方差 $\int_a^b(f-\bar f)^2\,dx$ 衡量曲线偏离水平线的程度。只要导数能量 $\int_a^b|f'|^2\,dx$ 有限，曲线就无法在有限长度 $L$ 上任意剧烈地偏离平均值；而决定“单位导数能量能换取多大方差”的核心物理量，是边界条件所允许的**最低振动频率**（最长波长）：自由端点允许在 $[a,b]$ 上只放半个余弦波（波长 $2L$，基频 $\frac{\pi}{L}$）；两端相等的周期函数必须放满一整圈波（波长 $L$，基频 $\frac{2\pi}{L}$），常数因此缩小四倍；而两端夹死在零点的曲线必须从零出发再回到零，最低只能放半个正弦波（基频 $\frac{\pi}{L}$），常数重回 $\frac{L^2}{\pi^2}$。

## 证明

### Step 1：自由端点情形——偶延拓与余弦级数展开

将 $f$ 关于左端点 $a$ 偶延拓到 $[a-L,b]$ 再以 $2L$ 为周期延拓（延拓后分段 $C^1$ 且连续，Fourier 级数可逐项求导满足 Parseval 关系）。其纯余弦级数展开为
$$
f(x) = c_0 + \sum_{n=1}^\infty c_n\cos\frac{n\pi(x-a)}{L}, \qquad c_0 = \frac1L\int_a^b f(x)\,dx = \bar f.
$$
逐项求导得 $f'(x)\sim -\sum_{n=1}^\infty \frac{n\pi}{L}c_n\sin\frac{n\pi(x-a)}{L}$。由 $[a,b]$ 上余弦与正弦族的正交性及 Parseval 等式：
$$
\int_a^b f^2\,dx - Lc_0^2 = \frac{L}{2}\sum_{n=1}^\infty c_n^2, \qquad
\int_a^b |f'|^2\,dx = \frac{L}{2}\sum_{n=1}^\infty \frac{n^2\pi^2}{L^2}c_n^2 \ge \frac{\pi^2}{2L}\sum_{n=1}^\infty c_n^2 = \frac{\pi^2}{L^2}\left(\int_a^b f^2\,dx - Lc_0^2\right).
$$
等号要求对一切 $n\ge 2$ 有 $c_n=0$，即 $f(x)=c_0+c_1\cos\frac{\pi(x-a)}{L}$。

### Step 2：周期端点情形——$L$-周期 Fourier 展开

当 $f(a)=f(b)$ 时，$f$ 可直接延拓为连续且分段 $C^1$ 的 $L$-周期函数，展开为完整三角级数：
$$
f(x) = a_0 + \sum_{n=1}^\infty \left(a_n\cos\frac{2n\pi(x-a)}{L} + b_n\sin\frac{2n\pi(x-a)}{L}\right), \qquad a_0 = \bar f.
$$
求导后基频系数为 $\frac{2n\pi}{L}$，Parseval 等式表明
$$
\int_a^b f^2\,dx - L a_0^2 = \frac{L}{2}\sum_{n=1}^\infty(a_n^2+b_n^2), \qquad
\int_a^b |f'|^2\,dx = \frac{2\pi^2}{L}\sum_{n=1}^\infty n^2(a_n^2+b_n^2) \ge \frac{4\pi^2}{L^2}\left(\int_a^b f^2\,dx - L a_0^2\right).
$$
等号仅保留 $n=1$ 的基频模态，即 $f(x)=c_1+c_2\cos\frac{2\pi(x-a)}{L}+c_3\sin\frac{2\pi(x-a)}{L}$。

### Step 3：两端零值情形——奇延拓与纯正弦级数展开

当 $f(a)=f(b)=0$ 时，将 $f$ 关于 $a$ 奇延拓到 $[a-L,b]$ 再以 $2L$ 周期延拓（因端点为零，延拓后连续且分段 $C^1$），展开为纯正弦级数：
$$
f(x) = \sum_{n=1}^\infty b_n\sin\frac{n\pi(x-a)}{L}.
$$
此时不含常数项 $b_0$，同样由 Parseval 等式立即得到
$$
\int_a^b f^2\,dx = \frac{L}{2}\sum_{n=1}^\infty b_n^2 \le \frac{L}{2}\sum_{n=1}^\infty n^2 b_n^2 = \frac{L^2}{\pi^2}\int_a^b |f'|^2\,dx,
$$
等号要求 $b_n=0$（$n\ge 2$），即 $f(x)=c\sin\frac{\pi(x-a)}{L}$。

> [!note]- Remark：为什么线性函数 $f(x)=x$ 不在自由端点情形取等
> 初看容易误以为直线 $f(x)=x$ 最“平缓”，似乎应该在自由端点情形取等。实际上对 $[0,1]$ 上的 $f(x)=x$，$\int_0^1(x-\frac12)^2\,dx=\frac1{12}$，而 $\frac{1}{\pi^2}\int_0^1 1^2\,dx=\frac{1}{\pi^2}>\frac1{12}$。原因在于 $x$ 的余弦展开含有全部奇数次高频谐波，而真正最省能量的形状是在两端水平切平（$f'(a)=f'(b)=0$）的半波余弦 $\cos\frac{\pi(x-a)}{L}$。

## 证明的直观思路

1. 平方积分与导数平方积分在频率域中完全对角化：求导只是把第 $n$ 个 Fourier 模态乘上频率因子 $\omega_n$，因此能量比就是 $\omega_n^2$。
2. 通过巧妙选择奇偶或周期延拓方式，强行把不同的边界条件翻译成正交三角基（纯余弦、全周期、纯正弦），同时不破坏函数的连续性（保证级数可逐项求导）。
3. 将每一项的模态能量用最低非零频率 $\omega_1^2$ 统一放缩，常数 $\frac{L^2}{\pi^2}$ 与 $\frac{L^2}{4\pi^2}$ 以及全部极值函数族便同时水落石出。

## 复盘

- **核心机制**：对称周期延拓 + Fourier 正交展开与 Parseval 等式 + 最低非零特征频率估计（$n^2\ge 1$）。
- **易错点**：延拓时必须检查端点连续性，才能保证延拓函数属于分段 $C^1$ 从而使 $f'$ 的 Fourier 系数等于 $f$ 系数乘频率（例如在情形 3 若不做奇延拓而直接硬套周期展开，除非 $f'(a)=f'(b)$ 否则 $f$ 在边界仍有连续性，但纯正弦恰好同时消去了常数项）。

## 补充

### 古典视角：Sturm–Liouville 特征值问题与等周不等式

在古典变分法与数学物理中，这三个不等式恰好对应一维拉普拉斯算子 $-u''=\lambda u$ 在不同边界条件下的最小正特征值 $\lambda_1$（Rayleigh 商的极小值）：情形 1 对应 **Neumann 边值** $u'(a)=u'(b)=0$（零特征值对应常数，最小正特征值为 $\lambda_1=\frac{\pi^2}{L^2}$）；情形 2 对应 **周期边值**（$\lambda_1=\frac{4\pi^2}{L^2}$）；情形 3 对应 **Dirichlet 边值** $u(a)=u(b)=0$（$\lambda_1=\frac{\pi^2}{L^2}$）。历史上，Wirtinger 正是利用情形 2 的周期版本极其优雅地证明了平面闭曲线的**等周不等式** $L^2\ge 4\pi A$。这也与[[60 规范平方积分的函数族：有限组合在一点堆出任意大的值|规范平方积分]]形成鲜明对照：仅有 $L^2$ 范数无法控制峰值，但加上 $C^1$ 与边界约束后，最低频率便控制了整体方差。

### 现代视角：Sobolev 空间紧嵌入、谱隙（Spectral Gap）与 Poincaré 常数

从现代偏微分方程与泛函分析来看，这三式是 $H^1(a,b)\hookrightarrow L^2(a,b)$ 上的精确 **Poincaré 不等式**，其最优常数的倒数称为对应微分算子的**谱隙（spectral gap）**。在一般 $n$ 维有界凸区域 $\Omega$ 上，Neumann 边值 Poincaré 常数仍由区域直径 $D$ 统一控制（Payne–Weinberger 不等式：$\|f-\bar f\|_{L^2(\Omega)}^2 \le \frac{D^2}{\pi^2}\|\nabla f\|_{L^2(\Omega)}^2$），一维的 $\frac{L^2}{\pi^2}$ 正是这一普适几何定理的源头；而周期版本则在非线性演化方程（如 Navier–Stokes 与热方程指数衰减速率估计）中充当核心耗散界。

## 自检

> [!question]- 提示
> 1. 如果将情形 3 弱化为仅一端为零（混合边值 $f(a)=0$，而 $f(b)$ 自由），对应的最小允许波形与最优常数会变成多少？
> 2. 在情形 2（周期边界）中，如果只知道 $f$ 满足 $\int_a^b f(x)\,dx=0$，为什么可以直接写成 $\int_a^b f^2\le\frac{L^2}{4\pi^2}\int_a^b|f'|^2$？如果不满足 $f(a)=f(b)$ 却仍有 $\int_a^b f=0$，这个常数 $\frac{L^2}{4\pi^2}$ 还成立吗？

> [!tip]- 答案
> 1. 若 $f(a)=0$ 且 $f(b)$ 自由（对应混合边值 $u(a)=u'(b)=0$），最低允许波形是四分之一正弦波 $\sin\frac{\pi(x-a)}{2L}$，基频减半为 $\frac{\pi}{2L}$，因此最优常数放大四倍，变为 $\frac{4L^2}{\pi^2}$。
> 2. 当 $\int_a^b f=0$ 时，均值项 $a_0=0$ 消失，公式直接简化。但如果不满足 $f(a)=f(b)$，常数 $\frac{L^2}{4\pi^2}$ **不再成立**！例如取 $f(x)=\cos\frac{\pi(x-a)}{L}$，它满足 $\int_a^b f=0$，但 $\frac{\int f^2}{\int |f'|^2}=\frac{L^2}{\pi^2} > \frac{L^2}{4\pi^2}$；此时只能适用情形 1 的常数 $\frac{L^2}{\pi^2}$。

---

[[63 绝对偏差的中位数最小性：单调函数的L1中心|上一页]]　·　[[00 经典积分不等式|本章目录]]　·　[[数学分析导读|数学分析]]
