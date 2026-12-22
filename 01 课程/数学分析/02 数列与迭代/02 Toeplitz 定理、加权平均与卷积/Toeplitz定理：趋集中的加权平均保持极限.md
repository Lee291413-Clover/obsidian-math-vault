---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
aliases:
  - Toeplitz Stolz定理
  - 非负权重平均保持极限
  - 有符号权重的Toeplitz极限
  - "01 Toeplitz定理：趋集中的加权平均保持极限"
  - "03 Toeplitz定理：趋集中的加权平均保持极限"
理论块: 极限理论
理论代码: L
块内顺序: 3
块内总数: 53
知识大类: "数列与迭代"
大类序号: 2
专题: "Toeplitz 定理、加权平均与卷积"
专题序号: 2
专题内顺序: 1
专题内总数: 7
顺序: 30
---

## theorem

设 $\mathbb{K}=\mathbb{R}$ 或 $\mathbb{C}$，无穷矩阵 $T=(t_{nk})_{n,k\ge 1}$ 的元素取自 $\mathbb{K}$（下三角矩阵即 $k>n$ 时 $t_{nk}=0$ 的情形）。称 $T$ 为 **正则矩阵（Silverman–Toeplitz 矩阵）**，若对每个收敛数列 $a=(a_k)_{k\ge 1}\subset\mathbb{K}$（记极限 $L:=\lim_{k\to\infty}a_k$）与每个 $n\ge 1$，级数 $\sum_{k=1}^\infty t_{nk}a_k$ 收敛，且

$$
\lim_{n\to\infty}\sum_{k=1}^\infty t_{nk}a_k = \lim_{k\to\infty}a_k.
$$

**定理（Silverman–Toeplitz）**　$T$ 为正则矩阵，当且仅当同时满足以下三个条件：

1. **绝对行和一致有界**：存在常数 $M<\infty$，使得

$$
\sup_{n\ge 1}\sum_{k=1}^\infty \lvert t_{nk}\rvert \le M.
$$

2. **逐列趋零**：对每个固定的 $k\ge 1$，有 $\lim_{n\to\infty}t_{nk}=0$。
3. **行和趋于 $1$**：$\lim_{n\to\infty}\sum_{k=1}^\infty t_{nk}=1$。

而且一旦条件 1–3 成立，每行级数 $\sum_{k=1}^\infty t_{nk}a_k$ 均绝对收敛。**非负特例**：当 $t_{nk}\ge 0$ 时，条件 3 自动推出条件 1（收敛数列必有界），因而仅需条件 2 与条件 3。

## 直观理解

加权平均之所以能保持原数列的极限，直观上要同时管好“位置”和“总量”两件事：随着 $n$ 增大，权重必须把越来越小的份额留在任何固定靠前的下标 $k$ 上（条件 2），同时全部权重的总和必须收拢到 $1$（条件 3）。对于非负权重（如算术平均、Cesàro 平均与单调部分和比值），这两条已经够用——因为非负性不允许正负相互抵消，总和趋于 $1$ 自然排除了局部权重爆炸的可能。

一旦允许权重取负号或复数，直觉就会遇到真正的陷阱：每一行完全可以在越来越靠后的下标上放置一正一负两个振幅巨大的脉冲（例如 $n$ 与 $1-n$），既让每个固定列最终归零，又让总权重恒等于 $1$；但只要测试数列在远处恰好只踩中正脉冲而不踩中负脉冲，加权结果就会被放大到发散。条件 1（绝对行和一致有界）正是用来封堵这种“符号抵消掩盖尾部放大”的闸门。

![[07 数学插图/数学分析专题/数析-02-01 逐列趋零与绝对行和的区别.svg]]

## proof

记符号函数 $\operatorname{sgn}(z)=z/\lvert z\rvert$（$z\ne 0$）、$\operatorname{sgn}(0)=0$，并约定标准单位数列 $e_j=(\delta_{jk})_{k\ge 1}$ 与常数列 $\mathbf{1}=(1,1,\dots)$。

**Step 1**　充分性（平移分解与头尾分段估计）

设条件 1–3 成立。任取收敛数列 $a_k\to L$，记偏差 $y_k:=a_k-L\to 0$，则 $a$ 与 $y$ 均有界；设 $B:=\sup_{k\ge 1}\lvert y_k\rvert<\infty$。由条件 1，对每个 $n\ge 1$ 都有

$$
\sum_{k=1}^\infty \lvert t_{nk}a_k\rvert \le \left(\sup_{k\ge 1}\lvert a_k\rvert\right)\sum_{k=1}^\infty \lvert t_{nk}\rvert \le M\sup_{k\ge 1}\lvert a_k\rvert < \infty,
$$

故每行级数 $\sum_{k=1}^\infty t_{nk}a_k$（以及 $\sum_{k=1}^\infty t_{nk}$、$\sum_{k=1}^\infty t_{nk}y_k$）均绝对收敛，且可以拆分为

$$
\sum_{k=1}^\infty t_{nk}a_k - L = L\left(\sum_{k=1}^\infty t_{nk} - 1\right) + \sum_{k=1}^\infty t_{nk}y_k.
$$

由条件 3，右端第一项趋于 $0$。对第二项，任给 $\varepsilon>0$，由 $y_k\to 0$ 取 $N\in\mathbb{N}$ 使一切 $k>N$ 均满足 $\lvert y_k\rvert\le\varepsilon$。将求和按下标 $N$ 拆为前 $N$ 项与尾部：

$$
\begin{aligned}
\left\lvert\sum_{k=1}^\infty t_{nk}y_k\right\rvert
&\le \sum_{k=1}^N \lvert t_{nk}\rvert\,\lvert y_k\rvert + \sum_{k=N+1}^\infty \lvert t_{nk}\rvert\,\lvert y_k\rvert \\
&\le B\sum_{k=1}^N \lvert t_{nk}\rvert + \varepsilon\sum_{k=N+1}^\infty \lvert t_{nk}\rvert \\
&\le B\sum_{k=1}^N \lvert t_{nk}\rvert + M\varepsilon.
\end{aligned}
$$

固定 $N$ 后令 $n\to\infty$，由条件 2 可知有限项之和 $B\sum_{k=1}^N \lvert t_{nk}\rvert\to 0$，于是

$$
\limsup_{n\to\infty}\left\lvert\sum_{k=1}^\infty t_{nk}y_k\right\rvert \le M\varepsilon.
$$

由 $\varepsilon>0$ 的任意性得 $\sum_{k=1}^\infty t_{nk}y_k\to 0$，从而 $\lim_{n\to\infty}\sum_{k=1}^\infty t_{nk}a_k=L$。

> [!note]- Remark
> 对于下三角矩阵（$k>n$ 时 $t_{nk}=0$），只需把上述无穷求和改为 $\sum_{k=1}^n$ 并在拆分时要求 $n>N$，论证完全相同。当 $t_{nk}\ge 0$ 时，条件 3 说明绝对行和 $\sum_{k=1}^\infty\lvert t_{nk}\rvert=\sum_{k=1}^\infty t_{nk}$ 收敛于 $1$，从而自动一致有界，省去对条件 1 的单独检验。

**Step 2**　必要性的前两条与单行绝对可和

反之，设 $T$ 为正则矩阵。

- 固定 $j\ge 1$，取 $a=e_j$（收敛于 $0$），代入正则条件即得 $\lim_{n\to\infty}t_{nj}=0$，此即条件 2。
- 取常数列 $a=\mathbf{1}$（收敛于 $1$），代入正则条件即得 $\lim_{n\to\infty}\sum_{k=1}^\infty t_{nk}=1$，此即条件 3。
- 再验证每一固定行 $n$ 必满足 $\sum_{k=1}^\infty\lvert t_{nk}\rvert<\infty$。若否，则对某个固定的 $n$ 有 $\sum_{k=1}^\infty\lvert t_{nk}\rvert=+\infty$，于是可按顺序把 $\mathbb{N}$ 划分为两两不相交的有限连续区块 $I_r=\{k_{r-1}+1,\dots,k_r\}$（$k_0=0$），使每个区块满足

$$
\sum_{k\in I_r}\lvert t_{nk}\rvert \ge r^2 \qquad (r=1,2,\dots).
$$

令 $a_k:=\frac{1}{r}\overline{\operatorname{sgn}(t_{nk})}$（$k\in I_r$）。因 $\lvert a_k\rvert\le 1/r\to 0$，数列 $a$ 收敛于 $0$；然而每个区块和均满足

$$
\sum_{k\in I_r} t_{nk}a_k = \frac{1}{r}\sum_{k\in I_r}\lvert t_{nk}\rvert \ge r \longrightarrow +\infty,
$$

违背级数收敛的 Cauchy 准则，与 $\sum_{k=1}^\infty t_{nk}a_k$ 收敛矛盾。故每一行均满足 $\sum_{k=1}^\infty\lvert t_{nk}\rvert<\infty$。

> [!note]- Remark
> 对下三角矩阵或每行仅有限项非零的矩阵，单行绝对可和自动成立，可跳过第三点。第三点看似只靠初等分块构造，实则已经和泛函分析里“对部分和泛函列使用 Banach–Steinhaus 定理”起到完全相同的效果。

**Step 3**　必要性第三条（滑峰法反证绝对行和一致有界）

反设条件 1 不成立，即 $\sup_{n\ge 1}\sum_{k=1}^\infty\lvert t_{nk}\rvert=+\infty$。结合已证的条件 2 与每行绝对可和，我们用归纳法构造严格递增的行下标 $n_1<n_2<\cdots$ 与块端点 $0=K_0<K_1<K_2<\cdots$，使对每个 $r\ge 1$ 同时满足：

1. **前段泄露小**：$\sum_{k=1}^{K_{r-1}}\lvert t_{n_r,k}\rvert\le 1$（$r=1$ 时为空和 $0$）；
2. **主块权重极大**：$\sum_{k=K_{r-1}+1}^{K_r}\lvert t_{n_r,k}\rvert\ge r^2$；
3. **尾段泄露小**：$\sum_{k=K_r+1}^\infty\lvert t_{n_r,k}\rvert\le 1$。

归纳步骤如下：设 $n_{r-1},K_{r-1}$ 已定（$r=1$ 时令 $n_0=0,\ K_0=0$）。由条件 2，固定前 $K_{r-1}$ 列皆趋于 $0$，故存在 $N_r>n_{r-1}$ 使一切 $n\ge N_r$ 均满足 $\sum_{k=1}^{K_{r-1}}\lvert t_{nk}\rvert\le 1$。因前 $N_r-1$ 行的绝对和各自有限而总上确界为 $+\infty$，必存在 $n_r\ge N_r$ 使得 $\sum_{k=1}^\infty\lvert t_{n_r,k}\rvert\ge r^2+2$。再由第 $n_r$ 行级数绝对收敛，可取 $K_r>K_{r-1}$ 足够大，使尾段 $\sum_{k=K_r+1}^\infty\lvert t_{n_r,k}\rvert\le 1$。于是中段区块 $I_r:=\{K_{r-1}+1,\dots,K_r\}$ 自动满足

$$
\sum_{k\in I_r}\lvert t_{n_r,k}\rvert = \sum_{k=1}^\infty\lvert t_{n_r,k}\rvert - \sum_{k=1}^{K_{r-1}}\lvert t_{n_r,k}\rvert - \sum_{k=K_r+1}^\infty\lvert t_{n_r,k}\rvert \ge (r^2+2)-1-1 = r^2.
$$

现构造测试数列 $a=(a_k)_{k\ge 1}$：对 $k\in I_r$，令 $a_k:=\frac{1}{r}\overline{\operatorname{sgn}(t_{n_r,k})}$。区块 $\{I_r\}$ 两两不相交并覆盖全体 $\mathbb{N}$，故 $a$ 良定义、全局满足 $\lvert a_k\rvert\le 1$ 且在 $k\in I_r$ 时 $\lvert a_k\rvert\le 1/r$，从而 $\lim_{k\to\infty}a_k=0$。然而对每个 $r\ge 1$，

$$
\begin{aligned}
\left\lvert\sum_{k=1}^\infty t_{n_r,k}a_k\right\rvert
&\ge \left\lvert\sum_{k\in I_r} t_{n_r,k}a_k\right\rvert - \sum_{k=1}^{K_{r-1}}\lvert t_{n_r,k}\rvert\,\lvert a_k\rvert - \sum_{k=K_r+1}^\infty\lvert t_{n_r,k}\rvert\,\lvert a_k\rvert \\
&\ge \frac{1}{r}\sum_{k\in I_r}\lvert t_{n_r,k}\rvert - 1 - 1 \ge r - 2 \longrightarrow +\infty.
\end{aligned}
$$

这与正则性要求的 $\lim_{n\to\infty}\sum_{k=1}^\infty t_{nk}a_k=0$ 矛盾。因此条件 1 必须成立。$\square$

> [!note]- Remark
> 注意滑峰法构造出的反例数列满足 $a_k\to 0$，它甚至不需要借助非零极限数列。这揭示了一个深刻事实：哪怕只要求矩阵把所有零极限数列映为有界数列，也足以迫使绝对行和一致有界。

## 证明的直观思路

充分性只靠“先减极限 $L$”就把问题化为零极限数列：既然每行总权重有统一上限 $M$，那么把尾部切到足够小（$\le\varepsilon$）后，无限尾项总误差就被锁在 $M\varepsilon$ 内，剩下有限前 $N$ 项再交给逐列趋零处理。反过来证必要性时，光用 $e_j$ 和 $\mathbf{1}$ 碰不到往远处漂移的巨幅脉冲；滑峰法的破局点是趁第 $n_r$ 行把绝对权重推到 $r^2+2$ 的机会，选一段彼此隔开的区间把符号逐项对齐并乘以 $1/r$——前段归零靠逐列消失，尾段归零靠单行绝对收敛，主块却只缩小 $1/r$，最终把原本趋零的数列放大到发散。

## 复盘

- **三条件分工**：条件 3 管常数主项 $L$，条件 2 清除前 $N$ 项有限偏差，条件 1 封顶无限尾部误差。
- **非负与变号的分水岭**：非负情形下条件 3 自动蕴含条件 1，只需检查两件事；允许变号后，必须额外守住 $\sup_n\sum_k\lvert t_{nk}\rvert<\infty$。
- **滑峰法模板**：每当“逐项消失 + 单个向量收敛”疑似漏掉远处增长的权重范数时，都可以用“前段等列趋零、尾段等行收敛、主块取对齐符号乘衰减因子”显式构造反例。

## 补充

对正系数[[正系数幂级数的渐近比较定理|幂级数作渐近比较]]时，参数趋于收敛半径所起的作用和行号趋于无穷相同。

### 保守矩阵与连续积分推广

- **保守矩阵（Kojima–Schur 推广）**：若把条件 2、3 放宽为逐列收敛 $t_{nk}\to c_k$ 与行和收敛 $\sum_{k=1}^\infty t_{nk}\to s$，同时保留条件 1，则对任意收敛数列 $a_k\to L$ 仍有 $\lim_{n\to\infty}\sum_{k=1}^\infty t_{nk}a_k=sL+\sum_{k=1}^\infty c_k(a_k-L)$（见 [[反向Toeplitz视角：逐列收敛加行和一致有界]]）。
- **连续积分核版**：若核族 $K_n\in L^1([0,\infty))$ 满足 $\sup_n\lVert K_n\rVert_{L^1}\le M$、对任意有限 $R>0$ 有 $\int_0^R\lvert K_n(x)\rvert\,\mathrm{d}x\to 0$、且 $\int_0^\infty K_n(x)\,\mathrm{d}x\to 1$，则对每个有界可测且满足 $\lim_{x\to\infty}f(x)=L$ 的函数 $f$，仍有 $\int_0^\infty K_n(x)f(x)\,\mathrm{d}x\to L$。

## 高阶/现代视角

### 现代分析推广：对偶范数、Banach–Steinhaus 与弱星收敛

若将视角升至泛函分析，记收敛数列空间 $c=\{a=(a_k):\Lambda_\infty(a):=\lim_{k\to\infty}a_k\text{ 存在}\}$ 与零极限子空间 $c_0=\{a\in c:\Lambda_\infty(a)=0\}$，赋予上确界范数 $\lVert a\rVert_\infty=\sup_{k\ge 1}\lvert a_k\rvert$，则两者均为 Banach 空间。矩阵第 $n$ 行对应线性泛函 $\Lambda_n(a)=\sum_{k=1}^\infty t_{nk}a_k$，正则性追问的正是 $\Lambda_n$ 何时在**弱星拓扑** $\sigma(c^*,c)$ 下收敛于 $\Lambda_\infty$：

- **算子范数等于行 $\ell^1$ 范数**：用截断符号向量 $u_k^{(N)}=\overline{\operatorname{sgn}(t_{nk})}$（$k\le N$）在 $c_0$ 上测试，得 $\lVert\Lambda_n\rVert_{c_0^*}=\lVert\Lambda_n\rVert_{c^*}=\sum_{k=1}^\infty\lvert t_{nk}\rvert=\lVert t_n\rVert_{\ell^1}$。
- **Banach–Steinhaus 替代滑峰法**：在必要性方向，先对固定 $n$ 的部分和泛函列 $\{S_{n,N}\}_{N\ge 1}$ 在 $c_0$ 上调用 [[28 逐点有界与一致有界|一致有界原理]] 推出 $t_n\in\ell^1$，再对 $\{\Lambda_n\}_{n\ge 1}$ 在 $c$ 上调用一次即得 $\sup_n\lVert t_n\rVert_{\ell^1}<\infty$；充分性则化归为在稠密子空间 $D=c_{00}\oplus\mathbb{K}\mathbf{1}$ 上验算基向量 $e_j,\mathbf{1}$ 再配一致范数界。
- **单点紧化测度视角**：把 $c$ 等距同构地看作 $\widehat{\mathbb{N}}=\mathbb{N}\cup\{\infty\}$ 上的连续函数空间 $C(\widehat{\mathbb{N}})$，带号测度列 $\mu_n=\sum_{k=1}^\infty t_{nk}\delta_k$ 在不同拓扑下的行为对比如下：

| 收敛模式 | 等价刻画（针对 $\mu_n=\sum_k t_{nk}\delta_k$） | 典型例子的表现 |
| --- | --- | --- |
| 全变差范数收敛 $\lVert\mu_n-\delta_\infty\rVert_{\mathrm{TV}}\to 0$ | $\mu_n$ 与 $\delta_\infty$ 相互奇异，恒有 $\lVert\mu_n-\delta_\infty\rVert_{\mathrm{TV}}=\lVert t_n\rVert_{\ell^1}+1\ge 1$ | 行和趋于 $1$ 时 $\liminf\ge 2$，永不发生 |
| 弱星收敛 $\mu_n\xrightarrow{w^*}\delta_\infty$（$\sigma(c^*,c)$） | Silverman–Toeplitz 条件 1、2、3 | 移位阵 $t_{n,n}=1$ 满足 $\delta_n\xrightarrow{w^*}\delta_\infty$ |
| 弱星收敛于 $0$（$\sigma(\ell^1,c_0)$） | 仅需条件 1、2（不要求行和趋于 $1$） | $t_{n,n}=1$ 满足 $\delta_n\xrightarrow{w^*}0$，但测 $\mathbf{1}$ 得 $1$，不弱收敛 |

## 可提炼出的技术和思想

- [[Toeplitz定理的应用：正权滑动平均与卷积和]]：把本定理特化到单调部分和与绝对可和卷积核。
- [[Stolz 定理]]：$\frac{*}{\infty}$ 型 Stolz 判据对应三角非负权 $t_{nk}=(b_k-b_{k-1})/b_n$。
- [[01 半范数、范数与 Banach 空间]]、[[13 线性泛函与连续对偶空间]]、[[28 逐点有界与一致有界]]：现代泛函推广的对偶与一致有界框架。
- [[头尾分段与上极限截断法]]：Step 1 用截断阈值 $N$ 分离有限前段与无限尾段的跨章节通用方法。
- [[稠密子集逼近法]]、[[极限换序的拓扑连续性视角]]、[[逐项收敛与尾部一致收敛的差距]]、[[Egorov 定理与 c0 空间视角]]：刻画一致尾部控制与稠密子集延拓。
- [[滑峰法与分块构造|滑峰法]]解决的是“同一个数列”这个要求。若只有逐列有界，前段未必趋零，还能把它的上界算入下一行应超过的数值。反向考察算术平均时，[[从平均恢复单项的单侧估计|慢下降条件]]使偏差在一段内保留下来，才有可能从平均恢复单项。

## 注意

### 边界对照：删去任一条件后的最简反例

| 删去的条件 | 最简反例（未写出项为 $0$） | 失效表现 |
| --- | --- | --- |
| 条件 1（保留 2、3） | $t_{n,n}=n,\ t_{n,n-1}=1-n\ (n\ge 2),\ t_{1,1}=1$ | 取 $a_{2^m}=1/m\ (m\ge 1)$、其余为 $0$，则 $a_k\to 0$ 但 $\Lambda_{2^m}(a)=2^m/m\to\infty$ |
| 条件 2（保留 1、3） | $t_{n,1}=1$ | $\Lambda_n(a)=a_1$；取 $a=e_1$ 得 $1\not\to 0$ |
| 条件 3（保留 1、2） | $t_{n,n}=\tfrac12$ | 取 $a=\mathbf{1}$ 得 $\tfrac12\not\to 1$ |

## 应用和例子

**练习**

取边界反例中的矩阵 $t_{n,n}=n$、$t_{n,n-1}=1-n$（$n\ge 2$）、$t_{1,1}=1$（其余为 $0$）。若只把检验数列限定在所有“有限项非零数列加常数列”构成的集合 $D=\{c\mathbf{1}+u:\ u\text{ 仅有限项非零}\}$ 上，那么对每个 $a\in D$ 都有 $\sum_{k=1}^n t_{nk}a_k\to\lim_{k\to\infty}a_k$。从古典角度看为何推不到一般收敛数列？从现代泛函分析看，为什么这一现象不违背 Banach–Steinhaus 定理？

> [!question]- 提示
> 古典角度关注误差估计中的常数 $M$ 是否随 $n$ 发散；现代角度检查 $(D,\lVert\cdot\rVert_\infty)$ 是否完备，以及 Banach–Alaoglu 弱星紧球对 $\{\Lambda_n\}$ 的约束。

> [!tip]- 答案
> 古典角度看，对每个 $a\in D$ 只有固定前 $N$ 项偏离常数 $L$，因此当 $n>N+1$ 时误差项完全消失，只剩条件 3 的行和 $1$，根本用不到条件 1；但一旦遇到无穷多非零偏差的普通收敛数列（如 $a_{2^m}=1/m$），误差上界 $M\varepsilon$ 中 $M=\sup_n(2n-1)=\infty$，尾部控制彻底失效。
>
> 现代角度看，**$(D,\lVert\cdot\rVert_\infty)$ 不是完备的 Banach 空间**（$a_{2^m}=1/m$ 是 $D$ 中截断序列的一致极限却不在 $D$ 内），因此不满足 Banach–Steinhaus 定理的完备性前提，逐点收敛无法强迫 $\sup_n\lVert\Lambda_n\rVert_{D^*}=\infty$ 变有限。在弱星拓扑 $\sigma(c^*,c)$ 中，条件 1 失效也使 $\{\Lambda_n\}$ 逃出了每一个 Banach–Alaoglu 弱星紧闭球 $B_M(0)$，不再拥有弱星聚点保障。

> [[00 数列与迭代总览|02 · 数列与迭代]]　›　[[00 数列与迭代总览#02 · Toeplitz 定理、加权平均与卷积|Toeplitz 定理、加权平均与卷积]]　·　专题内顺序 **01 / 07**

---
[[数学分析导读|数学分析导读]]　·　[[Toeplitz定理的应用：正权滑动平均与卷积和|下一页]]
