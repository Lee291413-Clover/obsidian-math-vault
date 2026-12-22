---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
aliases:
  - 三角阵列的反向Toeplitz结论
  - 逐列极限与部分和极限
  - "06 反向Toeplitz视角：逐列收敛加行和一致有界"
  - "08 反向Toeplitz视角：逐列收敛加行和一致有界"
理论块: 极限理论
理论代码: L
块内顺序: 8
块内总数: 53
知识大类: "数列与迭代"
大类序号: 2
专题: "Toeplitz 定理、加权平均与卷积"
专题序号: 2
专题内顺序: 7
专题内总数: 7
顺序: 36
---

## theorem

设实（或复）三角阵列 $\{a_{nk}\}_{1\le k\le n}$ 满足以下三项条件：

1. 每个固定列收敛：对每个 $k \ge 1$，极限 $a_k := \lim_{n\to\infty} a_{nk}$ 存在且有限；
2. 行和收敛：极限 $A := \lim_{n\to\infty} \sum_{k=1}^{n} a_{nk}$ 存在且有限；
3. 绝对行和一致有界：存在与 $n$ 无关的常数 $M \ge 0$，使得对一切 $n \ge 1$ 都有 $\sum_{k=1}^{n} \lvert a_{nk} \rvert \le M$。

则列极限序列 $a = (a_k)_{k=1}^{\infty} \in \ell^1$（且 $\sum_{k=1}^{\infty} \lvert a_k \rvert \le M$），并且对任意收敛数列 $z_n \to z$，加权和 $\sum_{k=1}^{n} a_{nk} z_k$ 的极限存在，满足

$$
\lim_{n\to\infty} \sum_{k=1}^{n} a_{nk} z_k
= \sum_{k=1}^{\infty} a_k (z_k - z) + zA
= \sum_{k=1}^{\infty} a_k z_k + z\left(A - \sum_{k=1}^{\infty} a_k\right). \tag{1}
$$

## 直观理解

在 [[Toeplitz定理：趋集中的加权平均保持极限|Toeplitz 定理]] 里，权重逐列趋于零，全部质量不断向无穷远处移动，因此有限位置上的初值对极限毫无贡献。本命题放开了“列极限为零”的限制，并允许 $a_{nk}$ 任意变号：第 $n$ 行的总质量一方面在固定列 $k$ 处稳定下来（留下 $a_k$），另一方面仍可能有一部分质量随 $n$ 不断往右漂移、逃逸到无穷远处。

这使极限天然分裂成两种贡献。对于趋零分量 $w_k = z_k - z$，漂移到无穷远处的质量乘上趋零的尾项终归消失，唯有驻留在固定列上的质量 $a_k$ 起作用，形成绝对收敛的级数 $\sum_{k=1}^{\infty} a_k (z_k - z)$；对于常数分量 $z$，每行无论驻留还是漂移的质量都一并计入，因此乘以总行和极限 $A$。改写为 $\sum_{k=1}^{\infty} a_k z_k + z\bigl(A - \sum_{k=1}^{\infty} a_k\bigr)$ 后，差值 $A - \sum_{k=1}^{\infty} a_k$ 恰好度量了“从有限列漏到无穷远”的那份净质量。

真正拦住无限维失控的仍然是条件 3。仅靠行和收敛，无法阻止正负权重在远端彼此抵消的同时各自膨胀到无穷大；一旦缺少一致的 $\ell^1$ 界，即使输入是趋零数列，尾部放大的振荡也能把极限摧毁。

## proof

**Step 1**　由绝对行和界推出列极限可和

固定任意正整数 $K$。对一切 $n \ge K$，由非负性及条件 3 得

$$
\sum_{k=1}^{K} \lvert a_{nk} \rvert
\le \sum_{k=1}^{n} \lvert a_{nk} \rvert
\le M.
$$

因左侧仅有固定的 $K$ 项，结合条件 1 令 $n \to \infty$，得

$$
\sum_{k=1}^{K} \lvert a_k \rvert
= \lim_{n\to\infty} \sum_{k=1}^{K} \lvert a_{nk} \rvert
\le M.
$$

再令 $K \to \infty$，即证 $\sum_{k=1}^{\infty} \lvert a_k \rvert \le M$，故 $a = (a_k) \in \ell^1$。从而对任意有界数列 $(w_k)$，级数 $\sum_{k=1}^{\infty} a_k w_k$ 绝对收敛（其绝对值和不超过 $M \sup_k \lvert w_k \rvert$）。

> [!note]- Remark
> 将三角阵列在 $k > n$ 处补零，这一步实质上是计数测度空间 $\mathbb{N}$ 上的离散 [[33 Fatou 引理]]：$\sum_{k=1}^{\infty} \liminf_{n\to\infty} \lvert a_{nk} \rvert \le \liminf_{n\to\infty} \sum_{k=1}^{n} \lvert a_{nk} \rvert \le M$。它只证明了总质量不会凭空增加，并未阻止质量在 $n \to \infty$ 时向无穷远处泄漏，因此不能推出 $\sum a_k = A$。

**Step 2**　趋零序列情形的截断估计

先设 $w_k \to 0$，记

$$
U_n := \sum_{k=1}^{n} a_{nk} w_k,
\qquad
V := \sum_{k=1}^{\infty} a_k w_k.
$$

由 Step 1，$V$ 绝对收敛。任给 $\varepsilon > 0$，存在正整数 $N$ 使得对一切 $k > N$ 都有 $\lvert w_k \rvert \le \varepsilon$。对任意 $n > N$，把差值拆成固定的前 $N$ 项与随 $n$ 延伸的尾段，再用三角不等式放大：

$$
\begin{aligned}
\left\lvert U_n - \sum_{k=1}^{n} a_k w_k \right\rvert
&\le \sum_{k=1}^{N} \lvert a_{nk} - a_k \rvert \, \lvert w_k \rvert
+ \sum_{k=N+1}^{n} \lvert a_{nk} - a_k \rvert \, \lvert w_k \rvert \\
&\le \sum_{k=1}^{N} \lvert a_{nk} - a_k \rvert \, \lvert w_k \rvert
+ \varepsilon \left(\sum_{k=N+1}^{n} \lvert a_{nk} \rvert + \sum_{k=N+1}^{n} \lvert a_k \rvert\right) \\
&\le \sum_{k=1}^{N} \lvert a_{nk} - a_k \rvert \, \lvert w_k \rvert + 2M\varepsilon.
\end{aligned} \tag{2}
$$

固定 $N$ 令 $n \to \infty$：前段仅有 $N$ 项，逐列收敛 $a_{nk} \to a_k$ 使它趋于零，故

$$
\limsup_{n\to\infty} \left\lvert U_n - \sum_{k=1}^{n} a_k w_k \right\rvert \le 2M\varepsilon.
$$

由 $\varepsilon > 0$ 的任意性，得 $U_n - \sum_{k=1}^{n} a_k w_k \to 0$。又因为部分和 $\sum_{k=1}^{n} a_k w_k \to V$，故 $U_n \to V$。

> [!note]- Remark
> 此处与 Toeplitz 定理证明的关键差异在于参照对象：当 $a_k \equiv 0$ 时直接估计 $\lvert U_n - 0 \rvert$ 即可；现在 $a_k$ 不必为零，因此改为将 $U_n$ 与极限级数的同阶部分和 $\sum_{k=1}^n a_k w_k$ 作差，再把尾段绝对质量分别用条件 3 和 Step 1 的上界 $M$ 封顶。该论证本质上是在做 [[逐项收敛与尾部一致收敛的差距]] 里的双段截断。

**Step 3**　一般收敛序列的平移分解

对任意收敛数列 $z_k \to z$，记 $w_k := z_k - z$，则 $w_k \to 0$。利用线性性把加权和拆为两项：

$$
\sum_{k=1}^{n} a_{nk} z_k
= \sum_{k=1}^{n} a_{nk} w_k + z \sum_{k=1}^{n} a_{nk}.
$$

由 Step 2，第一项收敛至 $\sum_{k=1}^{\infty} a_k (z_k - z)$；由条件 2，第二项收敛至 $zA$。相加即得

$$
\lim_{n\to\infty} \sum_{k=1}^{n} a_{nk} z_k
= \sum_{k=1}^{\infty} a_k (z_k - z) + zA.
$$

再因 $a \in \ell^1$ 且 $(z_k)$ 有界，级数 $\sum_{k=1}^{\infty} a_k z_k$ 与 $\sum_{k=1}^{\infty} a_k$ 各自绝对收敛，拆开括号即得 (1) 的第二种写法。$\square$

> [!note]- Remark
> 这一步利用了收敛数列空间 $c = c_0 \oplus \operatorname{span}\{\mathbf{1}\}$ 的直和结构：在 $c_0$ 上泛函极限完全由逐列极限决定，而常序列 $\mathbf{1} = (1,1,\dots)$ 不属于 $c_0$，恰好需要条件 2 单独指定它上面的取值 $A$。

## 证明的直观思路

若直接对 $a_{nk} z_k$ 在 $k$ 上交换极限与求和，移动质量会在无穷远处漏掉，导致结果偏离真实极限。破局动作分为两层：先用平移 $w_k = z_k - z$ 把可能发生质量逃逸的常数部分剥离出来交给条件 2，再在趋零序列上把 $U_n$ 与同阶部分和 $\sum_{k=1}^n a_k w_k$ 对齐作差；此时固定前 $N$ 项靠逐列收敛消去，尾部靠 $\lvert w_k \rvert \le \varepsilon$ 与两边同受 $M$ 限制的 $\ell^1$ 范数一起收口，全程无须控制质量漂移的速度。

## 复盘

- **三项条件的精确分工**：条件 3 首先经 Fatou 型论证确保 $a \in \ell^1$，并在截断时封住尾段误差；条件 1 消除前 $N$ 项并确定驻留权重 $a_k$；条件 2 补齐常序列 $\mathbf{1}$ 处由逃逸质量产生的余量 $A - \sum a_k$。
- **从 $c_0$ 到 $c$ 的一维跃升**：对任意趋零序列 $w_k \to 0$，条件 2 根本用不上，只要条件 1 与条件 3 就能推出 $\sum_{k=1}^n a_{nk} w_k \to \sum_{k=1}^\infty a_k w_k$。多出来的条件 2 仅仅是在补足一维子空间 $\operatorname{span}\{\mathbf{1}\}$。
- **交换极限的定量尺度**：本命题可视作 [[交换两个极限]] 在离散加权求和上的完整模板——它同时回答了“何时可以换序”以及“不能直接换序时究竟差了哪一项”（差项正是 $z(A - \sum_{k=1}^\infty a_k)$）。

## 补充

### 四类矩阵映射判据对照

将矩阵 $T = (a_{nk})$ 看作不同数列空间之间的算子（$k > n$ 时补零），其收敛条件呈现清晰的阶梯关系：

| 矩阵定理（映射类型） | 逐列条件 | 行和条件 | 绝对行和 / 尾部条件 | 极限形式 |
| :--- | :--- | :--- | :--- | :--- |
| Toeplitz（$c \to c$，保极限） | $a_{nk} \to 0$ | $\sum_k a_{nk} \to 1$ | $\sup_n \sum_k \lvert a_{nk} \rvert < \infty$ | $z$ |
| Kojima–Schur（$c \to c$，本节） | $a_{nk} \to a_k$ | $\sum_k a_{nk} \to A$ | $\sup_n \sum_k \lvert a_{nk} \rvert < \infty$ | $\sum_k a_k z_k + z(A - \sum_k a_k)$ |
| $c_0 \to c$（趋零输入） | $a_{nk} \to a_k$ | 无需 | $\sup_n \sum_k \lvert a_{nk} \rvert < \infty$ | $\sum_k a_k w_k$ |
| Schur（$\ell^\infty \to c$，有界输入） | $a_{nk} \to a_k$ | 自动得 $A = \sum_k a_k$ | $\lim_{K\to\infty} \sup_n \sum_{k>K} \lvert a_{nk} \rvert = 0$ | $\sum_k a_k z_k$ |

### 尖锐反例与条件独立性

- **即使非负也不保证 $A = \sum a_k$**：取 $a_{nn} = 1$，其余 $a_{nk} = 0$。则每列终为零故 $a_k \equiv 0$，每行和恒为 $1$ 故 $A = 1$，但 $\sum_{k=1}^n a_{nk} z_k = z_n \to z$。公式中的 $zA$ 恰好补上了全部移动到无穷远的质量（而 [[加权级数收敛与未加权部分和的增长]] 中的 Toeplitz 权重就属于 $a_k \equiv 0, A = 1$ 的特例）。
- **缺少条件 2（行和收敛）**：取 $a_{nn} = (-1)^n$，其余为 $0$。列极限全为零且 $\sum_{k=1}^n \lvert a_{nk} \rvert = 1$，但代入常序列 $z_n \equiv 1$ 得 $\sum a_{nk} z_k = (-1)^n$ 发散。
- **行和收敛不能替代条件 3（一致绝对行和）**：令 $a_{11} = 1$，对 $n \ge 2$ 令 $a_{n,n} = n$、$a_{n,n-1} = 1-n$、其余为零；再取 $z_{2^m} = 1/m$（$m \ge 1$），其余 $z_k = 0$。此时 $a_k = 0$，每行和恒为 $1$（故 $A = 1$），然而 $\sum_{k=1}^n \lvert a_{nk} \rvert = 2n - 1$ 无界。注意到 $z_k \to 0$，且当 $n = 2^m$（$m \ge 1$）时 $n$ 为偶数、$n-1$ 为奇数（必非 $2$ 的正整数次幂），故 $z_{n-1} = 0$，于是

$$
\sum_{k=1}^{2^m} a_{2^m, k} z_k = 2^m z_{2^m} = \frac{2^m}{m} \longrightarrow +\infty,
$$

与 (1) 右侧的 $0$ 尖锐矛盾：行和内部的正负抵消掩盖了尾部绝对质量的线性增长。

## 高阶/现代视角

### 现代分析升维：Kojima–Schur 定理与单点紧化弱星极限

将三角阵列在 $k > n$ 处补零，每行定义收敛数列空间 $(c, \lVert\cdot\rVert_\infty)$ 上的连续线性泛函

$$
\Lambda_n(z) := \sum_{k=1}^{n} a_{nk} z_k \qquad (\Lambda_n \in c^*).
$$

其算子范数恰为 $\lVert \Lambda_n \rVert_{c^*} = \sum_{k=1}^{n} \lvert a_{nk} \rvert$（在 $c_0 \subset c$ 上取 $z_k = \overline{\operatorname{sgn}(a_{nk})}$，$k \le n$，其余置零即可达到）。本定理的逆命题同样成立，合称 **Kojima–Schur 定理**：极限 $\lim_{n\to\infty} \Lambda_n(z)$ 对一切 $z \in c$ 存在，**当且仅当**条件 1、2、3 同时成立。

必要性只需三行：分别将测试向量取为标准基 $e_k \in c$ 与常序列 $\mathbf{1} \in c$，立刻推出条件 1 与条件 2；再由 $\Lambda_n$ 在 Banach 空间 $c$ 上逐点收敛从而逐点有界，借助 [[13 线性泛函与连续对偶空间]] 与 [[28 逐点有界与一致有界]]（Banach–Steinhaus 定理），便得 $\sup_n \lVert \Lambda_n \rVert_{c^*} = \sup_n \sum_{k=1}^n \lvert a_{nk} \rvert < \infty$，即条件 3。充分性在泛函分析里也可以走 [[稠密子集逼近法]]：条件 3 保证算子列等度连续，而在 $c$ 中由有限支撑序列与 $\mathbf{1}$ 张成的稠密子空间上（即 $c_{00} \oplus \operatorname{span}\{\mathbf{1}\}$），条件 1 与条件 2 确保 $\Lambda_n$ 逐点收敛，从而在全空间 $c$ 上收敛到同一连续极限泛函。

更几何地说，把 $\mathbb{N}$ 作单点紧化 $\widehat{\mathbb{N}} = \mathbb{N} \cup \{\infty\}$，则 $c$ 等距同构于 $C(\widehat{\mathbb{N}})$（约定 $z(\infty) = \lim_k z_k$）。由 Riesz 表示定理，$c^*$ 中的每个泛函对应 $\widehat{\mathbb{N}}$ 上唯一的有限符号（或复）Radon 测度 $\mu = \sum_{k=1}^{\infty} a_k \delta_k + c_\infty \delta_\infty$，其全变差范数为 $\lVert \mu \rVert_{\mathrm{TV}} = \sum_{k=1}^{\infty} \lvert a_k \rvert + \lvert c_\infty \rvert$。此时 $\mu_n := \sum_{k=1}^{n} a_{nk} \delta_k$ 满足弱星收敛 $\mu_n \xrightarrow{w^*} \mu$（见 [[极限换序的拓扑连续性视角]]），其中逃逸点质量恰好是

$$
c_\infty = A - \sum_{k=1}^{\infty} a_k.
$$

而且弱星下半连续性进一步加强了 Step 1 的不等式：对任意固定 $N$ 与 $n > N$，利用

$$
\sum_{k=1}^{N} \lvert a_{nk} \rvert + \left\lvert \sum_{k=N+1}^{n} a_{nk} \right\rvert \le \sum_{k=1}^{n} \lvert a_{nk} \rvert,
$$

先令 $n \to \infty$ 得 $\sum_{k=1}^N \lvert a_k \rvert + \lvert A - \sum_{k=1}^N a_k \rvert \le \liminf_{n\to\infty} \sum_{k=1}^n \lvert a_{nk} \rvert$，再令 $N \to \infty$ 便得

$$
\sum_{k=1}^{\infty} \lvert a_k \rvert + \left\lvert A - \sum_{k=1}^{\infty} a_k \right\rvert
\le \liminf_{n\to\infty} \sum_{k=1}^{n} \lvert a_{nk} \rvert \le M.
$$

## 可提炼出的技术和思想

这里把绝对行和一致有界作为条件。若改从“对每个趋零输入，行值都有界”出发，[[滑峰法与分块构造|滑峰法]]能反推出这个条件。逐列收敛恰好使每个固定前段的代价有界。

## 应用和例子

**练习**

比较两组三角阵列（其余未列项均为 $0$）：
- 第一组 $a_{nk} = \delta_{n,k}$（$n \ge 1$）；
- 第二组 $b_{11} = 1$，且 $n \ge 2$ 时 $b_{n,n} = 1$、$b_{n,n-1} = -1$。

分别考察加权和 $\sum_{k=1}^n a_{nk} z_k$ 与 $\sum_{k=1}^n b_{nk} z_k$ 在 $z \in c_0$、$z \in c$ 和 $z \in \ell^\infty$ 三类输入下的收敛性。为何第二组在 $c$ 上满足 $\Lambda_n \xrightarrow{w^*} 0$（连逃逸质量 $c_\infty$ 都归零了），却依然无法在 $\ell^\infty$ 上对所有有界序列收敛？

> [!question]- 提示
> 分别计算两组阵列对应的行序列在 $\ell^1$ 中的范数、列极限 $a_k$、行和极限 $A$，再用振荡有界序列 $z_k = (-1)^k$ 测试；对比 $\sigma(\ell^1, c_0)$、$\sigma(\ell^1, c)$ 与 $\sigma(\ell^1, \ell^\infty)$ 三种弱拓扑对尾部绝对质量的敏感程度。

> [!tip]- 答案
> 对第一组 $a_n = e_n$：$a_k = 0$，$A = 1$，$\lVert a_n \rVert_{\ell^1} = 1$。
> - 在 $c_0$ 上：$\langle a_n, w \rangle = w_n \to 0$，即 $a_n \to 0$（拓扑 $\sigma(\ell^1, c_0)$）；
> - 在 $c$ 上：$\langle a_n, z \rangle = z_n \to z = \langle \delta_\infty, z \rangle$，收敛但逃逸质量 $c_\infty = 1 \neq 0$；
> - 在 $\ell^\infty$ 上：取 $z_k = (-1)^k$ 得 $(-1)^n$ 发散。
>
> 对第二组 $b_n = e_n - e_{n-1}$（$n \ge 2$）：$b_k = 0$，$A = 0$，$\lVert b_n \rVert_{\ell^1} = 2$。
> - 在 $c_0$ 上：$\langle b_n, w \rangle = w_n - w_{n-1} \to 0$；
> - 在 $c$ 上：$\langle b_n, z \rangle = z_n - z_{n-1} \to z - z = 0$，故在 $c^*$ 中弱星收敛至零泛函，$c_\infty = 0$；
> - 在 $\ell^\infty$ 上：取 $z_k = (-1)^k$ 得 $\langle b_n, z \rangle = 2(-1)^n$，依然发散。
>
> 原因在于：在 $c$ 中，输入序列在无穷远端趋于常数，相距仅一步的 $+1$ 与 $-1$ 足以将逃逸质量完全抵消；但一旦放宽到 $\ell^\infty$，输入序列可以在相邻项之间同频变号，破坏这一抵消。从现代分析看，这正是 **Schur 性质**的写照：$\ell^1$ 中按弱拓扑 $\sigma(\ell^1, \ell^\infty)$ 收敛等价于按 $\ell^1$ 范数收敛，而 $\lVert b_n - 0 \rVert_{\ell^1} = 2 \not\to 0$，因此 $b_n$ 绝不可能在 $\ell^\infty$ 上处处收敛。

> [[00 数列与迭代总览|02 · 数列与迭代]]　›　[[00 数列与迭代总览#02 · Toeplitz 定理、加权平均与卷积|Toeplitz 定理、加权平均与卷积]]　·　专题内顺序 **07 / 07**

---
[[两两乘积的平均：平方总和减去对角项|上一页]]　·　[[数学分析导读|数学分析导读]]
